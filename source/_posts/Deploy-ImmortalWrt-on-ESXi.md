---
title: 在 ESXi 上部署 ImmortalWrt 软路由（独立数据盘 overlay 方案）
tags:
  - ESXi
  - ImmortalWrt
  - OpenWrt
  - 软路由
  - HomeLab
category: Notes
date: 2026-08-16 23:59:59
updated: 2026-11-30 18:20:00 +0800
---

在 VMware ESXi 上部署一台 ImmortalWrt 软路由。核心设计是把**系统盘（squashfs 只读）和数据盘（overlay 可写）分离成两块虚拟磁盘**：系统盘只管引导和系统本体，装软件、写配置、所有可变数据都落在独立数据盘上。升级系统、扩容存储都不碰系统盘。

本文按「准备 → 构建镜像 → 部署 → 验证 → 运维」的顺序写，命令行步骤都给出可直接复制的命令和验收方法。镜像用 Firmware Selector 或 GitHub Actions 构建，虚拟机用 ESXi Host Client 向导创建；CLI 只负责上传文件、查状态和串口接管。

## 1. 准备工作

### 1.1 环境假设

| 项        | 本文取值                                                   | 说明                        |
| --------- | ---------------------------------------------------------- | --------------------------- |
| 虚拟化    | VMware ESXi 8.0.1（build 21495797）                        | 开启 SSH，datastore 可写    |
| ESXi 主机 | `esxi`（SSH 别名）                                         | 需免密登录，见 1.3          |
| 存储      | `/vmfs/volumes/datastore1`                                 | 换成自己的 datastore 名     |
| 网络      | `VM Network`，LAN 段 `10.10.10.0/24`                       | 上游网关已存在，不能扰动    |
| 镜像      | ImmortalWrt 24.10.1 x86-64 `generic-squashfs-combined-efi` | 在线定制，构建过程见第 3 章 |
| 固件      | UEFI + GPT                                                 | 对应 `-efi` 镜像            |
| 工作站    | macOS / Linux，有 `curl` `scp` `nc` `python3`              | 用于构建、上传、串口接管    |

### 1.2 参数约定

下文命令使用具体值，复制到自己的环境时按下表整体替换：

| 参数          | 本文取值                | 出现位置                             |
| ------------- | ----------------------- | ------------------------------------ |
| `VM_NAME`     | `immortalwrt-test`      | 向导里的虚拟机名称、datastore 目录名 |
| `IMG_VERSION` | `24.10.1`               | 镜像下载、ImageBuilder 版本          |
| `LAN_IP`      | `10.10.10.250`          | uci-defaults 脚本、ping 验收         |
| `SERIAL_PORT` | `12345`                 | 向导的串口端口、`nc` 端口转发        |
| `VMDK_SYSTEM` | `immortalwrt-efi.vmdk`  | sata0:0，raw 映射 descriptor         |
| `VMDK_DATA`   | `immortalwrt-data.vmdk` | sata0:1，4GB thin                    |
| `VMID`        | 向导创建后查到          | `vim-cmd` 系列命令                   |

### 1.3 打通 ESXi SSH

ESXi 开启 FIPS 模式后会拒绝 ed25519 公钥，用 ECDSA 或 RSA：

```bash
ssh-keygen -t ecdsa -f ~/.ssh/id_esxi
ssh-copy-id -i ~/.ssh/id_esxi.pub esxi
```

ESXi 的 authorized_keys 不在 `~/.ssh/`，而在 `/etc/ssh/keys-root/authorized_keys`；手工放进去后必须重启 SSH 服务才生效：

```bash
ssh esxi 'cat /etc/ssh/keys-root/authorized_keys'
ssh esxi '/etc/init.d/SSH restart'
```

验收：

```bash
ssh -i ~/.ssh/id_esxi esxi 'uname -a'
```

若仍要求密码，看 `/var/log/auth.log` 里是否有 `signature algorithm ssh-ed25519 not in PubkeyAcceptedAlgorithms`——有就说明还在用 ed25519 key。

### 1.4 全流程一览

1. 构建带 uci-defaults 的定制镜像（第 3 章，在线 / 本地 / GitHub Actions）
2. 上传镜像，写 raw vmdk descriptor（4.1 / 4.2）
3. 用 ESXi 向导创建虚拟机：双盘 + vmxnet3 + 串口（4.3）
4. 查 Vmid、开机（4.4）
5. 串口观察首次启动脚本（4.5 / 4.6）
6. 验证 overlay 已切到数据盘（4.6）
7. 接通网卡并验证网络（4.7）
8. 日常升级与扩容（第 5 章）

## 2. 方案原理

ImmortalWrt 的 squashfs 镜像，根文件系统分两层：

| 层       | 挂载点     | 属性       | 内容                         |
| -------- | ---------- | ---------- | ---------------------------- |
| squashfs | `/rom`     | 只读、压缩 | 系统本体                     |
| overlay  | `/overlay` | 可写       | 装软件、改配置、所有可变数据 |

默认镜像的 overlay 是 rootfs 分区里剩余的一小块（约 150MB），装大软件容易满，而且升级时这块数据跟着镜像一起被刷掉。

本方案用 extroot 机制把 overlay 搬到独立虚拟磁盘：

- **扩容不碰系统盘**：空间不够就在 ESXi 里扩大数据盘 vmdk，再 `resize2fs`，系统盘永远不动。
- **升级不丢数据**：`sysupgrade` 只刷系统盘，数据盘原封不动，重新挂载即恢复全部配置和软件。
- **换镜像无痛**：系统盘想重刷、换版本随便折腾，数据盘一直在。

一个关键前提：overlay 切换是 `block-mount` 在启动后期做的，不是 `mount_root` 早期完成。所以 fstab 写在 overlay 里就能生效，不需要烧进只读的 squashfs——这正是「用在线 uci-defaults 脚本实现 extroot」能成立的原因。

## 3. 构建自定义 ImmortalWrt 镜像

### 3.1 构建路径怎么选

| 路径                   | 适合场景                                     | 产物                  | 本文是否使用 |
| ---------------------- | -------------------------------------------- | --------------------- | ------------ |
| 在线 Firmware Selector | 选版本/目标/包，粘贴首启脚本，网页直接出镜像 | combined-efi squashfs | ✅ 主路径    |
| 本地 ImageBuilder      | 离线复现、批量构建、固定参数留档             | 同上                  | ✅ 复现路径  |
| GitHub Actions         | 仓库里改包列表/脚本，云端出镜像并留档        | 同上                  | ✅ 自动化    |
| 全源码编译             | 改内核、加驱动、改源码 patch                 | 同上                  | ❌ 不需要    |

前三条路径共用同一份 uci-defaults 脚本（见 3.4），只是注入方式不同：在线构建粘贴到网页输入框，本地和 Actions 都放到 `files/etc/uci-defaults/`。

### 3.2 在线构建（Firmware Selector）

**操作**：打开 [ImmortalWrt Firmware Selector](https://firmware-selector.immortalwrt.org/)，依次选版本 `24.10.1`、目标 `x86/64`、profile `generic`。

**软件包列表**填：

```text
luci luci-app-openclash block-mount kmod-fs-ext4 e2fsprogs parted
```

逐项作用：

| 包                   | 作用                                                     |
| -------------------- | -------------------------------------------------------- |
| `luci`               | Web 管理界面                                             |
| `luci-app-openclash` | 按需添加；其依赖会把默认 `dnsmasq` 替换成 `dnsmasq-full` |
| `block-mount`        | 读 fstab、执行 extroot 挂载切换                          |
| `kmod-fs-ext4`       | ext4 文件系统支持                                        |
| `e2fsprogs`          | `mkfs.ext4` / `resize2fs`                                |
| `parted`             | 数据盘分区                                               |

**首启脚本**把 3.4 的完整内容粘贴到 _Script to run on first boot (uci-defaults)_ 输入框。

**构建并下载**：点 _Request build_，等构建完成后下载生成的 `.img.gz`，解压并留档：

```bash
gunzip -c immortalwrt-24.10.1-x86-64-generic-squashfs-combined-efi.img.gz > immortalwrt.img
shasum -a 256 immortalwrt.img
```

**验收**：把版本、目标、profile、包列表、脚本内容和 sha256 一起记进部署笔记，下次才能复现同一份镜像。

### 3.3 本地 ImageBuilder 复现

**操作**：在 64 位 Linux（物理机 / VM / 容器）里构建。macOS 上最省事的做法是挂一个容器：

```bash
docker run --rm -it -v "$PWD":/work ubuntu:24.04 bash
```

**安装依赖并下载 ImageBuilder**：

```bash
apt-get update
apt-get install -y build-essential libncurses-dev zlib1g-dev gawk git \
  gettext libssl-dev xsltproc wget unzip python3 zstd

cd /work
wget https://downloads.immortalwrt.org/releases/24.10.1/targets/x86/64/immortalwrt-imagebuilder-24.10.1-x86-64.Linux-x86_64.tar.zst
tar --zstd -xf immortalwrt-imagebuilder-24.10.1-x86-64.Linux-x86_64.tar.zst
cd immortalwrt-imagebuilder-24.10.1-x86-64.Linux-x86_64
```

**确认 profile 名**（不同版本可能有差异，别凭记忆写）：

```bash
make info | head -40
```

**放首启脚本**：从 3.4 复制同一份脚本，注意可执行位：

```bash
mkdir -p files/etc/uci-defaults
cp ../99-extroot files/etc/uci-defaults/
chmod +x files/etc/uci-defaults/99-extroot
```

**构建**：

```bash
make image \
  PROFILE="generic" \
  PACKAGES="luci luci-app-openclash block-mount kmod-fs-ext4 e2fsprogs parted" \
  FILES="files"
```

**验收**：产物在 `bin/targets/x86/64/`，找到 `*-squashfs-combined-efi.img.gz`，解压后校验 sha256 与在线构建留档对比。再次构建前用 `make clean` 清掉旧产物，避免误拿上一次的镜像。

### 3.4 uci-defaults 脚本：单一来源

这份脚本是「改 IP + extroot」的唯一来源。在线构建粘贴全文；本地构建存为 `files/etc/uci-defaults/99-extroot`。

```sh
#!/bin/sh
# Guard: fstab already configured (re-run after upgrade must be harmless).
[ "$(uci -q get fstab.extroot.target)" = "/overlay" ] && exit 0

# Avoid conflicting with the existing LAN before the NIC is connected.
uci set network.lan.ipaddr='10.10.10.250'
uci set dhcp.lan.ignore='1'
uci commit network
uci commit dhcp

# SATA gives /dev/sdb; virtio/PVSCSI gives /dev/vdb.
DATA_DISK=""
for d in /dev/sdb /dev/vdb; do
  [ -b "$d" ] && { DATA_DISK="$d"; break; }
done
[ -z "$DATA_DISK" ] && exit 0
DEVICE="${DATA_DISK}1"

# Fresh install: partition, format, migrate. Existing ext4: skip migration.
if ! blkid -o value -s TYPE "$DEVICE" 2>/dev/null | grep -qE 'ext[234]'; then
  parted -s "$DATA_DISK" -- mklabel gpt mkpart extroot 2048s -2048s
  partprobe "$DATA_DISK" 2>/dev/null
  mkfs.ext4 -L extroot "$DEVICE"
  mkdir -p /mnt
  mount "$DEVICE" /mnt
  tar -C /overlay -cf - . | tar -C /mnt -xf -
  umount /mnt
fi

# Use UUID so the mount survives device-name changes.
eval "$(block info "$DEVICE" | grep -o -e 'UUID="\S*"')"
uci -q delete fstab.extroot
uci set fstab.extroot="mount"
uci set fstab.extroot.uuid="${UUID}"
uci set fstab.extroot.target="/overlay"
uci set fstab.extroot.enabled="1"
uci commit fstab

# block-mount picks up the new fstab on the next boot.
reboot
exit 0
```

分段逻辑：

| 段  | 做什么                                 | 为什么                                                                                    |
| --- | -------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1   | 幂等判断：fstab 已有 `extroot` 就退出  | 脚本里的 `reboot` 会中断执行、`exit 0` 跑不到，脚本不会被清理；不幂等就会反复跑           |
| 2   | 改 LAN IP 为 `10.10.10.250`，关 DHCP   | 默认 `192.168.1.1` + 开 DHCP，接上线就污染现有网络                                        |
| 3   | 探测数据盘（`/dev/sdb` 或 `/dev/vdb`） | 设备名随控制器变化                                                                        |
| 4   | 分区、格式化、`tar` 迁移 overlay       | **必须迁移**：IP 改动写在当前 overlay 里，不迁移就会在切换 overlay 后回退到 `192.168.1.1` |
| 5   | 用 UUID 写 fstab 的 `extroot` 挂载项   | 不依赖设备名；已是 ext4 时跳过第 4 段，用于升级恢复                                       |
| 6   | `reboot`                               | 让 block-mount 在下次启动时把 overlay 切到数据盘                                          |

### 3.5 构建侧注意点

- `luci-app-openclash` 依赖 `dnsmasq-full`，构建时替换默认 `dnsmasq` 是正常行为；clash 内核首次进 LuCI 后自行下载。
- ImageBuilder 版本必须和软件包源同版本（这里是 24.10.1），跨版本会拉不到包。
- 在线构建和本地构建都不要把脚本存成带 BOM 或 CRLF 的文件，首启脚本执行失败不会给出明显提示。
- 脚本必须可执行（`chmod +x`），否则 uci-defaults 机制不会运行它。

### 3.6 用 GitHub Actions 云端构建

**操作**：新建一个配置仓库，只需要两个文件：

```text
firmware-repo/
├── .github/workflows/build.yml
└── files/etc/uci-defaults/99-extroot   # 3.4 那份脚本，保持可执行位
```

脚本进仓库时显式设置可执行位，避免不同 checkout 环境丢权限：

```bash
git update-index --chmod=+x files/etc/uci-defaults/99-extroot
```

`build.yml` 直接用官方 ImageBuilder tarball，不依赖第三方 action：

```yaml
name: Build ImmortalWrt x86-64

on:
  workflow_dispatch:
  push:
    tags: ["v*"]

env:
  VERSION: 24.10.1
  TARGET: x86/64
  PROFILE: generic
  PACKAGES: >-
    luci luci-app-openclash block-mount kmod-fs-ext4 e2fsprogs parted

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential libncurses-dev zlib1g-dev \
            gawk git gettext libssl-dev xsltproc wget unzip python3 zstd

      - name: Download and verify ImageBuilder
        run: |
          BASE="https://downloads.immortalwrt.org/releases/${VERSION}/targets/${TARGET}"
          IB_TAR="immortalwrt-imagebuilder-${VERSION}-x86-64.Linux-x86_64.tar.zst"
          curl -fsSLO "${BASE}/${IB_TAR}"
          curl -fsSLO "${BASE}/sha256sums"
          grep " \*${IB_TAR}$" sha256sums | sha256sum -c -
          tar --zstd -xf "${IB_TAR}"

      - name: Build image
        run: |
          IB_DIR="${GITHUB_WORKSPACE}/immortalwrt-imagebuilder-${VERSION}-x86-64.Linux-x86_64"
          chmod +x "${GITHUB_WORKSPACE}/files/etc/uci-defaults/99-extroot"
          cd "${IB_DIR}"
          make image PROFILE="${PROFILE}" PACKAGES="${PACKAGES}" \
            FILES="${GITHUB_WORKSPACE}/files"

      - name: Collect artifacts
        run: |
          IB_DIR="${GITHUB_WORKSPACE}/immortalwrt-imagebuilder-${VERSION}-x86-64.Linux-x86_64"
          mkdir -p dist
          cp "${IB_DIR}"/bin/targets/x86/64/*-squashfs-combined-efi.img.gz dist/
          (cd dist && sha256sum *.img.gz > sha256.txt)
          cat dist/sha256.txt

      - uses: actions/upload-artifact@v4
        with:
          name: immortalwrt-${{ env.VERSION }}-x86-64
          path: dist/
          if-no-files-found: error
          retention-days: 30
```

触发方式：Actions 页面手动点 _Run workflow_，或推一个 `v*` tag。

**验收**：在 Actions 运行页下载 artifact，解压得到 `*-squashfs-combined-efi.img.gz` 和 `sha256.txt`：

```bash
sha256sum -c sha256.txt
gunzip -c immortalwrt-24.10.1-x86-64-generic-squashfs-combined-efi.img.gz > immortalwrt.img
```

校验通过、解压出的 `immortalwrt.img` 可直接进入 4.1。

注意点：`VERSION`、`TARGET`、`PROFILE` 和包列表改一处就要全部复核；`sha256sums` 校验这一步不能省，能挡住下载不完整或镜像源变更；artifact 默认只保留 30 天，长期留档要另发 Release。

## 4. 部署步骤

每步按「操作 → 命令 → 验收」写。命令里的 `immortalwrt-test`、`10.10.10.250` 等按 1.2 换成自己的值。

### 4.1 上传系统盘镜像

**操作**：在 datastore 上建虚拟机目录，上传解压后的 `.img`。

```bash
ssh esxi 'mkdir -p /vmfs/volumes/datastore1/immortalwrt-test'
scp immortalwrt.img esxi:/vmfs/volumes/datastore1/immortalwrt-test/
```

**验收**：确认文件大小与本地一致。

```bash
ssh esxi 'stat -c %s /vmfs/volumes/datastore1/immortalwrt-test/immortalwrt.img'
```

### 4.2 系统盘 raw vmdk descriptor

**操作**：`vmkfstools -i` 不认 raw img（报 `not a virtual disk`），改用 raw 映射 descriptor 零转换。扇区数 = 字节数 / 512，按实际文件大小生成，别照抄别人的数字：

```bash
SECTORS=$(( $(ssh esxi 'stat -c %s /vmfs/volumes/datastore1/immortalwrt-test/immortalwrt.img') / 512 ))
cat > immortalwrt-efi.vmdk <<EOF
# Disk DescriptorFile
version=1
encoding="UTF-8"
CID=fffffffe
parentCID=ffffffff
createType="vmfs"

RW ${SECTORS} FLAT "immortalwrt.img" 0

ddb.virtualHWVersion = "20"
ddb.thinProvisioned = "1"
EOF
scp immortalwrt-efi.vmdk esxi:/vmfs/volumes/datastore1/immortalwrt-test/
```

`FLAT "immortalwrt.img"` 必须与 4.1 上传的文件名完全一致；路径相对 descriptor 所在目录。

**验收**：开机后虚拟机日志出现 `DISK: OPEN ... open successful` 即识别成功；也可以先查：

```bash
ssh esxi 'grep -i "DISK: OPEN" /var/log/vmkernel.log | tail -5'
```

### 4.3 用 ESXi 向导创建虚拟机

**操作**：浏览器打开 `https://<esxi-host>/ui`（ESXi Host Client），进入「虚拟机 → 创建/注册虚拟机 → 创建新虚拟机」，按下表填：

| 向导页         | 选择                                                                                    | 原因                                         |
| -------------- | --------------------------------------------------------------------------------------- | -------------------------------------------- |
| 名称与操作系统 | 名称 `immortalwrt-test`；兼容性 ESXi 8.0；客户机 OS `Other 4.x or later Linux (64-bit)` | 这个标签才开放 vmxnet3                       |
| 固件           | 「自定义设置 → VM 选项 → 引导选项」选 EFI                                               | 对应 `-efi` 镜像                             |
| 存储           | `datastore1`                                                                            | 与 4.1 上传目录一致                          |
| CPU / 内存     | 2 vCPU / 1GB                                                                            | 足够 ImmortalWrt                             |
| 硬盘 1         | 「使用现有虚拟磁盘」→ `immortalwrt-efi.vmdk`；控制器选 **SATA**                         | `sata0:0` → `/dev/sda`（系统盘）             |
| 添加硬盘 2     | 新建 4GB、thin；控制器同为 **SATA**                                                     | `sata0:1` → `/dev/sdb`，3.4 脚本依赖这个顺序 |
| 网络适配器     | `VM Network`，类型 `vmxnet3`，**取消勾选「打开电源时连接」**                            | 默认 IP/DHCP 会污染现有 LAN                  |
| 串行端口       | 「添加其他设备 → 串行端口」→ 使用网络（服务器模式）、端口 `12345`、勾选连接             | 供 CLI 接管 console                          |
| 完成           | 保存，先别开机                                                                          | 先按下面验收配置                             |

向导无法直接识别 raw `.img`，所以 4.2 的 descriptor 仍要手写；虚拟磁盘和所有硬件配置都交给向导生成，不要手写 vmx。若该版本 Host Client 向导没有固件选项，创建后在关机状态下用「编辑设置 → VM 选项」补上 EFI。

**验收**：向导创建完会自动注册虚拟机并生成 vmx，先用 SSH 核对关键项：

```bash
VMX=/vmfs/volumes/datastore1/immortalwrt-test/immortalwrt-test.vmx
ssh esxi "grep -E 'firmware|guestOS|ethernet0.startConnected|ethernet0.virtualDev|serial0.fileName|sata0:[01].fileName' '$VMX'"
```

预期：

```text
firmware = "efi"
guestOS = "other4xlinux-64"
ethernet0.startConnected = "FALSE"
ethernet0.virtualDev = "vmxnet3"
serial0.fileName = "tcp://:12345"
sata0:0.fileName = "immortalwrt-efi.vmdk"
sata0:1.fileName = "immortalwrt-data.vmdk"
```

这里只读不写。后续任何配置变更都在关机状态下用向导改——运行中直接改 vmx，关机时 ESXi 会用内存里的旧配置写回覆盖。

### 4.4 查 Vmid 并开机

**操作**：向导已自动注册，不需要 `vim-cmd solo/registervm`。查到 Vmid 后开机：

```bash
ssh esxi 'vim-cmd vmsvc/getallvms | grep immortalwrt-test'
ssh esxi 'vim-cmd vmsvc/power.on <VMID>'
```

**验收**：

```bash
ssh esxi 'vim-cmd vmsvc/power.getstate <VMID>'
```

预期 `Powered on`。后面所有 `vim-cmd vmsvc/*` 都沿用这个 Vmid。

### 4.5 串口接管

**操作**：ImmortalWrt 的 grub 默认已启用串口（内核参数含 `console=ttyS0,115200n8`）。ESXi 串口后端监听主机的 `12345` 端口，但外部直连会被 ESXi 防火墙挡住——先把端口转发到本机，再用 `nc` 连：

```bash
ssh -N -L 12345:127.0.0.1:12345 esxi &
nc 127.0.0.1 12345
```

连上后**敲几个回车**：getty 提示符只在启动时输出一次，串口没有回放，看似「没输出」其实是假象。串口直接进 root shell，没有登录提示。

用完关掉端口转发：`kill %1`。

**验收**：回车后能看到 shell 提示符，执行 `uname -a` 有输出。

### 4.6 观察首次启动并验证 overlay

**操作**：首次启动时，首启脚本会自动执行：改 IP → 分区格式化数据盘 → 迁移 overlay → 写 fstab → `reboot`。串口里能看到 `parted` / `mkfs` / `tar` / `reboot` 的输出，确认脚本跑完、系统自动重启。串口连接可能随重启断开，重连即可。

重启后再看块设备挂载：

```bash
df -h /overlay /
grep -e /overlay /etc/mtab
block info
```

**验收**：`/overlay` 显示为数据盘约 4GB，而不是默认的 150MB；`mtab` 里能看到：

```text
/dev/sdb1 /overlay ext4 rw,relatime,data=ordered
overlayfs:/overlay / overlay rw,noatime,lowerdir=/,upperdir=/overlay/upper,workdir=/overlay/work
```

此时 `10.10.10.250` 已是脚本设的新 IP，DHCP 已关。

### 4.7 接通网卡并验证网络

**操作**：查网卡设备 key（vmxnet3 通常是 `4000`），然后接上网卡：

```bash
ssh esxi 'vim-cmd vmsvc/device.getdevices <VMID>' | grep -A3 -i vmxnet3
ssh esxi 'vim-cmd vmsvc/device.connection <VMID> 4000 1'
```

**验收**：软路由可达，且现有网络没被 DHCP 污染：

```bash
ping -c 3 10.10.10.250
```

如果已把公钥放进 ImmortalWrt 的 `/etc/dropbear/authorized_keys`（ImmortalWrt 用 dropbear，不是 OpenSSH），可顺手验驱动和多队列：

```bash
ssh root@10.10.10.250 'ethtool -i eth0 | grep driver'
ssh root@10.10.10.250 'ls /sys/class/net/eth0/queues/'
```

预期分别是 `driver: vmxnet3` 和 `rx-0` ~ `rx-3` 多队列。

## 5. 日常运维

### 5.1 sysupgrade 升级后恢复 extroot

`sysupgrade` 只刷系统盘，数据盘原封不动。升级后 overlay 回到默认位置（全新），需要把数据盘重新挂回来：

```bash
sysupgrade <新镜像>

# 升级后进入系统
block info /dev/sdb

eval "$(block info /dev/sdb1 | grep -o -e 'UUID="\S*"')"
uci -q delete fstab.extroot
uci set fstab.extroot="mount"
uci set fstab.extroot.uuid="${UUID}"
uci set fstab.extroot.target="/overlay"
uci set fstab.extroot.enabled="1"
uci commit fstab
reboot
```

重启后 overlay 回到数据盘，IP 设置、装的 openclash、所有配置原样恢复。

也可以用 3.4 那份定制镜像升级：脚本检测到数据盘已有 ext4，会跳过格式化和迁移，直接写 fstab 完成恢复。

**验收**：升级前后各跑一次 `df -h /overlay` 和 `block info`，UUID 与挂载点应一致。

### 5.2 extroot UUID mismatch

升级后日志若报 `block: extroot: UUID mismatch`，删掉数据盘上记录的旧 UUID 再重启：

```bash
mount /dev/sdb1 /mnt
rm -f /mnt/.extroot-uuid /mnt/etc/.extroot-uuid
umount /mnt
reboot
```

### 5.3 扩容数据盘

**操作**：关机后扩 vmdk（有快照要先删快照），再开机改分区和文件系统：

```bash
ssh esxi 'vim-cmd vmsvc/power.off <VMID>'
ssh esxi 'vmkfstools -X 8192m /vmfs/volumes/datastore1/immortalwrt-test/immortalwrt-data.vmdk'
ssh esxi 'vim-cmd vmsvc/power.on <VMID>'
```

进入 ImmortalWrt 后：

```bash
parted -s /dev/sdb resizepart 1 100%
partprobe /dev/sdb
resize2fs /dev/sdb1
```

若内核拒绝在挂载状态下更新分区表，可通过串口进入 failsafe 模式后再跑 `parted`，或者把数据盘挂到另一台 Linux 上操作。

**验收**：`df -h /overlay` 显示约 8GB，原有配置和软件全部还在。thin 盘的宿主机实际占用仍按需增长，不会立刻变成 8GB。

### 5.4 重建前清理

要整套重来时，先关机再注销并删除目录：

```bash
ssh esxi 'vim-cmd vmsvc/power.off <VMID>'
ssh esxi 'vim-cmd vmsvc/destroy <VMID>'
ssh esxi 'rm -rf /vmfs/volumes/datastore1/immortalwrt-test'
```

数据盘删除不可恢复，动手前确认不需要里面的配置。

## 6. 踩坑速查表

| 现象                                                                                     | 原因                                             | 修复                                    |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------ | --------------------------------------- |
| SSH 免密不生效，日志报 `signature algorithm ssh-ed25519 not in PubkeyAcceptedAlgorithms` | ESXi FIPS 拒 ed25519                             | 换 ECDSA/RSA key                        |
| `vmkfstools -i` 报 `not a virtual disk`                                                  | 不认 raw img                                     | 手写 raw mapping descriptor（4.2）      |
| 开机报 `No PCIe slot available`                                                          | vmxnet3 缺 pcieRootPort                          | 用向导重配网卡，别手写 vmx（4.3）       |
| 改了配置但开机不生效                                                                     | 运行中改 vmx 被旧配置写回覆盖                    | 关机后在向导里改，别直接编辑 vmx        |
| 串口没有任何输出                                                                         | getty 提示符早输出过，串口无回放                 | 连上后敲回车                            |
| ESXi 上改了 key 还是不能免密                                                             | authorized_keys 路径不对或未重载                 | 放 `/etc/ssh/keys-root/`，重启 SSH 服务 |
| ImmortalWrt 放 key 免密失败                                                              | 用的是 dropbear                                  | 放 `/etc/dropbear/authorized_keys`      |
| 首启脚本重复执行                                                                         | `reboot` 中断脚本，`exit 0` 没跑到，脚本没被清理 | 用 fstab 幂等判断（3.4 第 1 段）        |
| 切换 overlay 后 IP 回到 `192.168.1.1`                                                    | 改 IP 写在旧 overlay，没迁移                     | 脚本里的 `tar` 迁移不能省               |
| 数据盘找不到                                                                             | 控制器不同设备名不同                             | 脚本同时探测 `/dev/sdb` 和 `/dev/vdb`   |
| 升级后包装不上                                                                           | ImageBuilder/镜像版本与软件源不一致              | 全部锁定 24.10.1                        |
| `block: extroot: UUID mismatch`                                                          | 数据盘留有旧 UUID 记录                           | 删 `.extroot-uuid`（5.2）               |
| 数据盘挂到 SCSI 控制器                                                                   | 设备名变化，首启脚本探测不到 `/dev/sdb`          | 两块盘都挂 SATA，顺序见 4.3             |

## 7. 验收清单

| 检查项           | 命令                                                            | 预期                          |
| ---------------- | --------------------------------------------------------------- | ----------------------------- |
| Actions 产物     | 下载 artifact 后 `sha256sum -c sha256.txt`                      | 每行 `OK`                     |
| 镜像可复现       | `shasum -a 256 immortalwrt.img`                                 | 与构建留档一致                |
| 系统盘被识别     | `grep "DISK: OPEN" /var/log/vmkernel.log`                       | `open successful`             |
| 数据盘存在       | `ls -lh .../immortalwrt-data.vmdk`                              | descriptor + `-flat.vmdk`     |
| 向导配置正确     | `grep -E 'firmware\|startConnected\|sata0:[01].fileName' <vmx>` | `efi` / `FALSE` / 两块 vmdk   |
| 虚拟机已开机     | `vim-cmd vmsvc/getallvms` 查 Vmid → `power.getstate <VMID>`     | `Powered on`                  |
| 串口可用         | `nc 127.0.0.1 12345` 后回车                                     | 出现 root shell 提示符        |
| overlay 在数据盘 | `grep -e /overlay /etc/mtab`                                    | `/dev/sdb1 /overlay ext4 ...` |
| overlay 容量     | `df -h /overlay`                                                | 约 4GB（扩容后约 8GB）        |
| IP 与 DHCP       | `uci show network.lan.ipaddr; uci show dhcp.lan.ignore`         | `10.10.10.250` / `1`          |
| 网卡驱动         | `ethtool -i eth0 \| grep driver`                                | `driver: vmxnet3`             |
| 网络零干扰       | `ping -c 3 10.10.10.250` 和上游网关                             | 都 0% packet loss             |

按这套流程部署完成后，VM 首次启动自动完成 IP 修改、DHCP 关闭、数据盘分区格式化、overlay 迁移和 fstab 写入；重启后 overlay 落在独立数据盘上，网卡接通即可达。后续升级系统或扩容存储都不碰系统盘，数据盘独立保留。
