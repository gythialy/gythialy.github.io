---
title: Homelab 网络分段与备份恢复演练方案
tags:
  - Ubuntu
  - Docker
  - NAS
  - Backup
  - rsync
  - 恢复演练
categories: Notes
date: 2026-12-19 12:30:00 +0800
updated: 2026-12-19 12:35:00 +0800
---

本文整理 homelab 的两部分规划：网络分段（脱敏版，见第 9 节）与备份恢复演练。备份方案按三个阶段推进：先执行初始全量备份；之后每周执行一次增量备份；备份链路全部完成后做一次完整恢复演练，验证可恢复性。

脱敏说明：域名统一以 `example.com` 代指，LAN 网段以 `192.168.1.0/24` 代指，NAS 地址以 `192.168.1.10` 代指；自建服务使用通用角色名（如 `bot-app`），开源组件沿用原名。

<!-- more -->

## 1. 目标与约束

| 项 | 值 |
|---|---|
| 保护对象 | ubuntu 宿主机配置、Docker Compose 定义、容器数据卷、运行清单 |
| 第一副本 | NAS（示例地址 `192.168.1.10`），CIFS（SMB 3.1.1）挂载，只挂宿主机 |
| 备份策略 | 初始全量 → 每周增量 → 完成后完整恢复演练 |
| RPO | 7 天（每周一次增量） |
| RTO（局域网恢复） | 核心服务 1 小时内恢复 |
| 备份窗口 | 每周日 03:30（systemd timer） |

环境事实：

- 宿主机：Ubuntu 24.04.5，内核 6.8.0-155，Docker 29.10.2，Compose 5.8.1，LVM 根分区 98G（剩余约 73G）。
- 运行容器 16 个；compose 位于 `/opt/docker/dpanel/compose/{caddy,jellyfin,tailscale,tools}`、`/opt/docker/stacks/rsshub`，面板定义在 `/opt/docker/dpanel`。
- `metatube`、`jrebel` 已暂停，数据只做一次性归档，不进每周备份。
- NAS 挂载：`//NAS/<share>` 以 CIFS 挂到 `/mnt/media-a`、`/mnt/media-b`、`/mnt/media-c`、`/mnt/share`，fstab 使用 `credentials=/home/<user>/.smbcredentials,uid=1000,gid=1000`。
- CIFS 上硬链接实测可用（`ln` 后 link count 为 2），`rsync --link-dest` 去重快照方案可行。
- CIFS 不保留 Linux 属主与 xattr，文件落盘统一显示 uid 1000；属主敏感目录（999、65532、0）用 tar `--numeric-owner` 归档，并在 `OWNERS.tsv` 记录映射供恢复时 chown。

存放位置：在 DSM 新建独立共享 `backup`，宿主机挂到 `/mnt/backup`，**不挂进任何容器**。`/mnt/share` 当前挂进了 ariang 容器，用其存放备份会增加暴露面；在 `backup` 共享建好之前可临时用 `/mnt/share/backup/ubuntu`。

## 2. 备份范围

### 2.1 纳入备份

| 对象 | 路径 | 体积 | 处理方式 | 属主 |
|---|---|---:|---|---|
| Compose 与入口配置 | `/opt/docker/dpanel/compose/**`、`/opt/docker/dpanel/docker-compose.yaml`、`/opt/docker/stacks/rsshub/docker-compose.yaml`（含 `Caddyfile`、`.env`） | <1M | tar `--numeric-owner` | 1000 / 0 |
| 宿主机配置 | `/etc/docker`、`/etc/ssh/sshd_config.d`、`/etc/systemd/journald.conf.d`、`/etc/logrotate.d/rsyslog`、`/etc/sysctl.d`、`/etc/systemd/timesyncd.conf`、`/etc/netplan`、`/etc/apt/sources.list.d`、`/etc/apt/keyrings`、`/etc/fstab`、`/etc/containerd/config.toml` | <20M | tar `--numeric-owner` | 0 |
| vaultwarden | `.../tools/vaultwarden` | 2.0M | `sqlite3 .backup` + rsync | 1000 |
| uptime-kuma | `.../tools/uptime-kuma/kuma.db` 及目录 | 6M | `sqlite3 .backup` + rsync | 1000 |
| bot-app | `.../tools/magnet`（bot.db、配置） | 25M | `sqlite3 .backup` + rsync | 65532 |
| dpanel | `/opt/docker/dpanel/dpanel`（dpanel.db 31M、storage） | 65M | `sqlite3 .backup` + rsync | 0 |
| jellyfin | `.../jellyfin/config`（data/data 中 jellyfin.db 512M，metadata 2.3G） | 3.0G | jellyfin.db dump + gzip，其余 rsync | 1000 |
| caddy 证书与配置 | `.../caddy/data`、`.../caddy/config` | <1M | rsync | 1000 |
| cloudflared token | `.../tools/cloudflared` | <1K | rsync | 1000 / 65532 |
| tailscale 状态 | `.../tailscale/data` | <1M | rsync | 0 |
| 运行清单 | `docker ps -a`、`docker image ls --digests`、`docker network ls`、各项目 `docker compose config`、`dpkg --get-selections`、`apt-mark showmanual` | 小 | 生成到 `stage/manifests` | 0 |

### 2.2 排除项

| 对象 | 理由 |
|---|---|
| redis 数据（`stacks/rsshub/redis`） | 缓存，可重建 |
| flaresolverr 的 chromedriver | 可从镜像或上游重新获取 |
| 镜像本体 | 按 `manifests/images.txt` 记录 digest 重新拉取 |
| jellyfin `cache/`、`log/` | 缓存与日志，可重建 |
| docker build cache | 无状态 |
| `/mnt/*` 下的影音媒体 | 属于 NAS 自身数据，走 NAS 的备份体系 |
| metatube、jrebel 数据 | 已暂停，归档一次后不再纳入每周备份 |

备份体积估算：首次全量约 3.0G；之后每周增量只传输变化文件（sqlite dump 与少量配置/元数据变动），通常在几十 MB 到数百 MB。

## 3. 目录结构

```
/mnt/backup/ubuntu/
├── snapshots/
│   ├── 2026-12-19/              # 初始全量
│   │   ├── stage/db/            # SQLite dump（*.sqlite.gz）+ 每库 integrity.txt
│   │   ├── stage/manifests/     # 容器/镜像/网络/包清单
│   │   ├── data/                # 数据卷文件（按原绝对路径层级）
│   │   ├── etc.tar.gz           # 宿主机配置（--numeric-owner）
│   │   ├── compose.tar.gz       # compose/Caddyfile/.env
│   │   ├── OWNERS.tsv           # 路径→uid:gid:mode 映射
│   │   ├── SHA256SUMS           # dump 与归档的校验和
│   │   └── COMPLETE             # 快照完整标记
│   ├── 2026-12-26/              # 首次增量，未变文件硬链接到上一份
│   └── ...
└── drills/                      # 恢复演练记录
```

关键机制：

- `rsync -aH --link-dest=<上一份快照>`：新快照中内容与上一份相同的文件共享 inode（硬链接），只传输变更文件；删除旧快照不影响其他快照。
- `sqlite3 <db> ".backup <dst>"`：在线一致性备份，规避 WAL 模式下直接复制数据库文件的撕裂风险。
- `tar --numeric-owner`：归档内记录数值 uid/gid，恢复时不受 CIFS 统一映射影响。
- dump 后 `gzip -6` 压缩；每库的 `PRAGMA integrity_check` 结果写入 `*.integrity.txt`，除 jellyfin 外要求 `ok`（jellyfin 源库自带两条已知异常，记 WARN 不阻断）。
- `compose.tar.gz` 用 `--exclude` 排除数据目录，只保留 yaml / env / Caddyfile 等小文件。
- `COMPLETE` 标记：只有全流程成功的快照才参与下一次增量做 `--link-dest` 基线，也才参与保留策略。
- systemd timer 调度，脚本成功后在末尾向 uptime-kuma push URL 发心跳；不推即告警。

## 4. 阶段一：初始全量备份

### 4.1 一次性前置准备

创建 DSM 共享 `backup`（只授权 smb 账号），宿主机挂载：

```bash
sudo mkdir -p /mnt/backup

# /etc/fstab 追加一行
//NAS/backup /mnt/backup cifs credentials=/home/<user>/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,_netdev,nofail 0 0

sudo mount -a
mountpoint /mnt/backup && echo mounted
```

两种存放位置的说明：

- 推荐 `/mnt/backup`（独立共享、独立权限、未挂进任何容器）。
- 临时可用 `/mnt/share/backup/ubuntu`（现成挂载点，注意 `/mnt/share` 挂在 ariang 容器内，备份目录对它可见）。

依赖检查：

```bash
command -v sqlite3 rsync tar flock curl
```

创建环境文件（root 只读，含凭据，不入 compose）：

```bash
sudo tee /etc/ubuntu-backup.env >/dev/null <<'EOF'
# 落地示例：先用现有共享 /mnt/share 的 backup/ubuntu 子目录；新建独立共享后改这两项并搬目录
NAS_MOUNT=/mnt/share
NAS_ROOT=/mnt/share/backup/ubuntu
KUMA_PUSH_URL=http://uptime-kuma:3001/api/push/<token>
EOF
sudo chmod 600 /etc/ubuntu-backup.env
```

### 4.2 备份脚本 `/opt/backup/backup-nas.sh`

首次运行（`snapshots/` 为空）自动执行全量；之后运行基于上一份 `COMPLETE` 快照做增量。

```bash
#!/usr/bin/env bash
# 每周备份：首次全量，之后增量（--link-dest 硬链接去重）
set -euo pipefail

: "${NAS_MOUNT:?}" "${NAS_ROOT:?}"
STAGE=/var/backup/staging
SNAP_ROOT=$NAS_ROOT/snapshots
DATE=${1:-$(date +%F)}
DEST=$SNAP_ROOT/$DATE
LOCK=/run/ubuntu-backup.lock

log() { echo "[$(date '+%F %T')] $*"; }

exec 9>"$LOCK"
flock -n 9 || { log "another backup is running"; exit 2; }

mountpoint -q "$NAS_MOUNT" || { log "NAS not mounted: $NAS_MOUNT"; exit 3; }
mkdir -p "$SNAP_ROOT" "$NAS_ROOT/drills"

if [ -d "$DEST" ]; then
  if [ -f "$DEST/COMPLETE" ]; then
    log "snapshot $DATE already complete"; exit 4
  fi
  log "discarding incomplete snapshot $DEST"
  rm -rf "$DEST"
fi

PREV=""
for d in $(ls -1 "$SNAP_ROOT" 2>/dev/null | sort); do
  [ -f "$SNAP_ROOT/$d/COMPLETE" ] && PREV=$d
done

rm -rf "$STAGE"
mkdir -p "$STAGE/db" "$STAGE/manifests"

log "SQLite dumps"
dump() {
  local src=$1 name=$2 strict=${3:-yes}
  sqlite3 "$src" ".backup '$STAGE/db/$name.sqlite'"
  local out
  out=$(sqlite3 "$STAGE/db/$name.sqlite" 'PRAGMA integrity_check;')
  printf '%s\n' "$out" > "$STAGE/db/$name.integrity.txt"
  if [ "$out" = ok ]; then
    log "$name integrity: ok"
  else
    log "$name integrity: WARN ($(printf '%s' "$out" | head -1))"
    if [ "$strict" = yes ]; then
      return 1
    fi
  fi
  gzip -6 "$STAGE/db/$name.sqlite"
}
dump /opt/docker/dpanel/compose/tools/vaultwarden/db.sqlite3 vaultwarden
dump /opt/docker/dpanel/compose/tools/uptime-kuma/kuma.db kuma
dump /opt/docker/dpanel/compose/jellyfin/config/data/data/jellyfin.db jellyfin no
dump /opt/docker/dpanel/dpanel/dpanel.db dpanel
dump /opt/docker/dpanel/compose/tools/magnet/bot.db magnet

log "manifests"
docker ps -a > "$STAGE/manifests/containers.txt"
docker image ls --digests > "$STAGE/manifests/images.txt"
docker network ls > "$STAGE/manifests/networks.txt"
dpkg --get-selections > "$STAGE/manifests/packages.txt"
apt-mark showmanual > "$STAGE/manifests/manual-packages.txt"
for p in caddy jellyfin tailscale tools rsshub; do
  dir=/opt/docker/dpanel/compose/$p
  [ -d "$dir" ] || dir=/opt/docker/stacks/$p
  (cd "$dir" && docker compose config) > "$STAGE/manifests/compose-$p.yaml"
done

log "ownership map"
OWNED=(
  /opt/docker/dpanel/compose/tools/vaultwarden
  /opt/docker/dpanel/compose/tools/uptime-kuma
  /opt/docker/dpanel/compose/tools/magnet
  /opt/docker/dpanel/compose/tools/cloudflared
  /opt/docker/dpanel/compose/jellyfin/config
  /opt/docker/dpanel/compose/caddy/data
  /opt/docker/dpanel/compose/caddy/config
  /opt/docker/dpanel/compose/tailscale/data
  /opt/docker/dpanel/dpanel
)
stat -c '%n	%u	%g	%a' "${OWNED[@]}" > "$STAGE/OWNERS.tsv"

mkdir -p "$DEST"

log "small files: stage"
LD_STAGE=()
[ -n "$PREV" ] && LD_STAGE=(--link-dest="$SNAP_ROOT/$PREV/stage")
rsync -aH --numeric-ids --delete "${LD_STAGE[@]}" "$STAGE/" "$DEST/stage/"

log "host configs: etc.tar.gz / compose.tar.gz"
tar --numeric-owner -C / -czf "$DEST/etc.tar.gz" \
  etc/docker etc/ssh/sshd_config.d etc/systemd/journald.conf.d \
  etc/logrotate.d/rsyslog etc/sysctl.d etc/systemd/timesyncd.conf \
  etc/netplan etc/apt/sources.list.d etc/apt/keyrings \
  etc/fstab etc/containerd/config.toml
tar --numeric-owner -C / -czf "$DEST/compose.tar.gz" \
  --exclude='opt/docker/dpanel/compose/jellyfin/config' \
  --exclude='opt/docker/dpanel/compose/jellyfin/flaresolverr-chromedriver' \
  --exclude='opt/docker/dpanel/compose/jellyfin/metatube' \
  --exclude='opt/docker/dpanel/compose/tools/vaultwarden' \
  --exclude='opt/docker/dpanel/compose/tools/uptime-kuma' \
  --exclude='opt/docker/dpanel/compose/tools/magnet' \
  --exclude='opt/docker/dpanel/compose/tools/cloudflared' \
  --exclude='opt/docker/dpanel/compose/tools/aria2' \
  --exclude='opt/docker/dpanel/compose/caddy/data' \
  --exclude='opt/docker/dpanel/compose/caddy/config' \
  --exclude='opt/docker/dpanel/compose/tailscale/data' \
  opt/docker/dpanel/compose opt/docker/dpanel/docker-compose.yaml opt/docker/stacks/rsshub

log "data volumes"
DATA=(
  opt/docker/dpanel/compose/jellyfin/config
  opt/docker/dpanel/compose/tools/vaultwarden
  opt/docker/dpanel/compose/tools/uptime-kuma
  opt/docker/dpanel/compose/tools/magnet
  opt/docker/dpanel/compose/tools/cloudflared
  opt/docker/dpanel/compose/caddy/data
  opt/docker/dpanel/compose/caddy/config
  opt/docker/dpanel/compose/tailscale/data
  opt/docker/dpanel/dpanel/dpanel
)
for rel in "${DATA[@]}"; do
  mkdir -p "$DEST/data/$rel"
  LD=()
  [ -n "$PREV" ] && [ -d "$SNAP_ROOT/$PREV/data/$rel" ] && \
    LD=(--link-dest="$SNAP_ROOT/$PREV/data/$rel")
  rsync -aH --numeric-ids --delete "${LD[@]}" "/$rel/" "$DEST/data/$rel/"
done

log "checksums"
(cd "$DEST" && sha256sum stage/db/* stage/manifests/* etc.tar.gz compose.tar.gz > SHA256SUMS)

/opt/backup/prune-snapshots.sh

date -Iseconds > "$DEST/COMPLETE"
log "snapshot $DATE complete"

if [ -n "${KUMA_PUSH_URL:-}" ]; then
  curl -fsS --max-time 10 "$KUMA_PUSH_URL" >/dev/null && log "kuma pushed"
fi
```

保留策略脚本 `/opt/backup/prune-snapshots.sh`：保留最近 12 个周快照，另对最近 6 个月各保留当月首个快照，其余删除；只处理带 `COMPLETE` 的日期目录。

```bash
#!/usr/bin/env bash
set -euo pipefail
SNAP=${NAS_ROOT:-/mnt/share/backup/ubuntu}/snapshots
[ -d "$SNAP" ] || exit 0
cd "$SNAP"

dates=$(ls -1 | grep -E '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' | sort)
keep=$(printf '%s\n' $dates | tail -12)
for m in $(printf '%s\n' $dates | cut -c1-7 | sort -u | tail -6); do
  keep+=$'\n'$(printf '%s\n' $dates | grep "^$m" | head -1)
done
printf '%s\n' $keep | sort -u > /tmp/backup-keep-list

for d in $dates; do
  [ -f "$SNAP/$d/COMPLETE" ] || continue
  grep -qx "$d" /tmp/backup-keep-list || rm -rf "$SNAP/$d"
done
rm -f /tmp/backup-keep-list
```

### 4.3 systemd 调度

```ini
# /etc/systemd/system/ubuntu-backup.service
[Unit]
Description=Weekly NAS backup (first run full, then incremental)
After=network-online.target remote-fs.target
RequiresMountsFor=/mnt/backup

[Service]
Type=oneshot
EnvironmentFile=/etc/ubuntu-backup.env
ExecStart=/opt/backup/backup-nas.sh
Nice=10
IOSchedulingClass=idle
```

```ini
# /etc/systemd/system/ubuntu-backup.timer
[Unit]
Description=Weekly NAS backup - Sunday 03:30

[Timer]
OnCalendar=Sun *-*-* 03:30:00
Persistent=true
RandomizedDelaySec=10m

[Install]
WantedBy=timers.target
```

```bash
sudo chmod 755 /opt/backup/backup-nas.sh /opt/backup/prune-snapshots.sh
sudo systemctl daemon-reload
sudo systemctl enable --now ubuntu-backup.timer
```

### 4.4 执行初始全量

```bash
sudo systemctl start ubuntu-backup.service
journalctl -u ubuntu-backup.service -f
```

验证：

```bash
SNAP=$(ls -1 /mnt/backup/ubuntu/snapshots | sort | tail -1)
echo "$SNAP"                       # 应为当天日期
ls /mnt/backup/ubuntu/snapshots/"$SNAP"
test -f /mnt/backup/ubuntu/snapshots/"$SNAP"/COMPLETE && echo complete
du -sh /mnt/backup/ubuntu/snapshots/"$SNAP"   # 期望约 3.0G
cd /mnt/backup/ubuntu/snapshots/"$SNAP" && sha256sum -c SHA256SUMS
for f in stage/db/*.sqlite; do sqlite3 "$f" 'PRAGMA integrity_check;'; done
```

预期结果：快照目录含 `stage/`、`data/`、`etc.tar.gz`、`compose.tar.gz`、`OWNERS.tsv`、`SHA256SUMS`、`COMPLETE`；`stage/db` 5 个数据库全部 `ok`。首次全量约 3.0G，千兆局域网约 5–15 分钟。全量完成后 NAS 上已有第一份可恢复副本。

## 5. 阶段二：每周增量备份

### 5.1 机制

- timer 每周日 03:30 触发 `ubuntu-backup.service`，脚本自动取上一份带 `COMPLETE` 的快照作为 `--link-dest` 基线。
- SQLite 每次重新 dump（小文件，全量写入）；数据卷与配置走 rsync 增量，未变化文件硬链接，只传输变化部分。
- `COMPLETE` 覆盖的是全部步骤：dump、manifests、rsync、校验和、保留策略清理全部通过后才写入。

### 5.2 首次增量的验证（第一次周日后）

```bash
cd /mnt/backup/ubuntu/snapshots
ls -1 | tail -3                          # 应有两份快照
du -sh "$(ls -1 | tail -2 | head -1)" "$(ls -1 | tail -1)"   # 增量目录体积远小于首份
# 未变的大文件硬链接计数 > 1 时，说明去重正常
find "$(ls -1 | tail -1)/data" -type f -size +1M -printf '%n %p\n' | head -5
```

验收标准：增量的 `COMPLETE` 存在；`SHA256SUMS` 全部 OK；增量期间没有 `rsync` 报错；kuma push 监控保持 UP。

### 5.3 监控与失败处理

| 退出码 | 含义 | 处理 |
|---|---|---|
| 0 | 成功并推送 kuma | — |
| 2 | 已有备份进程持锁 | 等待当前进程结束，稍后重试 |
| 3 | NAS 未挂载 | `sudo mount /mnt/backup` 后重试 |
| 4 | 当天快照已完成 | 无需处理；需要补做时用另一日期参数 |
| 其它 | 命令失败（rsync、sqlite dump 等） | `journalctl -u ubuntu-backup.service` 看日志；修复后手动重跑 |

- 在 uptime-kuma 里加一条 push 类型监控，名称为 `ubuntu-backup (push)`，心跳间隔 7 天、失败宽限（Retries）放宽到 12 小时；脚本只在成功结束时推送，漏跑或失败会由现有 Telegram 通知告警。
- 失败重跑：`sudo systemctl start ubuntu-backup.service`。中断留下的半成品目录没有 `COMPLETE`，下次运行会被自动删除并重做。

## 6. 阶段三：完整恢复演练

时机：初始全量完成、且至少完成一次每周增量之后执行一次；此后每季度重复一次。演练目标是用 NAS 上的快照把数据与配置完整还原，并在隔离环境里验证服务可启动、数据可读。

### 6.1 准备

```bash
SNAP=$(ls -1 /mnt/backup/ubuntu/snapshots | sort | tail -1)
SRC=/mnt/backup/ubuntu/snapshots/$SNAP
DRILL=/var/restore-drill/$(date +%F)
mkdir -p "$DRILL"
df -h /var/restore-drill    # 根分区需至少 5G 空闲（当前约 73G）
```

### 6.2 快照完整性校验

```bash
cd "$SRC" && sha256sum -c SHA256SUMS
for f in stage/db/*.sqlite; do echo -n "$f "; sqlite3 "$f" 'PRAGMA integrity_check;'; done
```

全部应为 `ok`。

### 6.3 恢复配置与文件到隔离目录

```bash
tar -xzf "$SRC/etc.tar.gz" -C "$DRILL"
tar -xzf "$SRC/compose.tar.gz" -C "$DRILL"

# 与现网对照（差异应可解释）
diff -rq "$DRILL/etc/docker" /etc/docker
diff -rq "$DRILL/etc/ssh/sshd_config.d" /etc/ssh/sshd_config.d

# 恢复数据卷到隔离目录，并按 OWNERS.tsv 还原本地属主
for rel in opt/docker/dpanel/compose/jellyfin/config opt/docker/dpanel/compose/tools/vaultwarden \
           opt/docker/dpanel/compose/tools/uptime-kuma opt/docker/dpanel/compose/tools/magnet \
           opt/docker/dpanel/compose/tools/cloudflared opt/docker/dpanel/compose/caddy/data \
           opt/docker/dpanel/compose/caddy/config opt/docker/dpanel/compose/tailscale/data \
           opt/docker/dpanel/dpanel/dpanel; do
  mkdir -p "$DRILL/$rel"
  rsync -aH "$SRC/data/$rel/" "$DRILL/$rel/"
done
while IFS=$'\t' read -r path uid gid mode; do
  [ -e "$DRILL$path" ] && chown -R "$uid:$gid" "$DRILL$path"
done < "$SRC/stage/OWNERS.tsv"
```

### 6.4 数据与服务校验

vaultwarden（临时容器指向恢复数据，不改动现网）：

```bash
docker run --rm -d --name drill-vaultwarden --user 1000:1000 \
  -p 127.0.0.1:18099:80 \
  -v "$DRILL/opt/docker/dpanel/compose/tools/vaultwarden:/data" \
  vaultwarden/server:latest
sleep 5
curl -fsS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:18099/alive
docker rm -f drill-vaultwarden
```

其余校验：

```bash
sqlite3 "$SRC/stage/db/kuma.sqlite" 'select count(*) from monitor;'          # 期望 14
sqlite3 "$SRC/stage/db/jellyfin-library.sqlite" 'PRAGMA integrity_check;'    # ok
sqlite3 "$SRC/stage/db/magnet.sqlite" 'PRAGMA integrity_check;'              # ok
sqlite3 "$SRC/stage/db/dpanel.sqlite" 'PRAGMA integrity_check;'              # ok
# Compose 配置语法校验
for p in caddy jellyfin tailscale tools rsshub; do
  d="$DRILL/opt/docker/dpanel/compose/$p"; [ -d "$d" ] || d="$DRILL/opt/docker/stacks/$p"
  (cd "$d" && docker compose config -q && echo "$p ok")
done
# Caddy 配置校验
docker run --rm -e CLOUDFLARE_API_TOKEN=x \
  -v "$DRILL/opt/docker/dpanel/compose/caddy/Caddyfile:/etc/caddy/Caddyfile:ro" \
  --entrypoint caddy ghcr.io/caddybuilds/caddy-cloudflare:alpine \
  validate --config /etc/caddy/Caddyfile --adapter caddyfile
```

### 6.5 隔离环境重建演练（首次必须做）

在 `$DRILL` 里用恢复出的 compose 与数据起一套隔离项目，验证完整启动链：

1. 复制 compose 目录到 `$DRILL/run/`，修改 caddy 的发布端口（如 `18443:443`、`18080:80`），项目名加前缀 `-p drill`，容器名加 `drill-` 前缀，避免与现网冲突。
2. `docker compose up -d` 启动 caddy、vaultwarden、jellyfin、rsshub、bot-app、uptime-kuma、flaresolverr 等。
3. 依次验证：`curl -k --resolve vault.example.com:18443:127.0.0.1 https://vault.example.com:18443/alive` 返回 200；`media.example.com` 返回 302；`status.example.com` 返回 200/302；`rss.example.com` 返回 200；kuma 监控页面能打开且 `monitor` 数量与快照一致。
4. `docker compose -p drill down` 清理。

半年一次的整机重建演练另走《恢复 runbook》：重装 Ubuntu → 按 `manifests/packages.txt` 装包 → 恢复 `/etc` → 恢复 compose → 恢复数据卷并 chown → 按序启动 caddy 与各业务栈 → 按验收清单核对。

### 6.6 验收清单

| 检查项 | 通过标准 |
|---|---|
| 快照校验 | `sha256sum -c SHA256SUMS` 全部 OK；5 个 SQLite `PRAGMA integrity_check` 均为 `ok` |
| 配置恢复 | `/etc` 关键文件与现网 diff 无意外差异 |
| vaultwarden | `/alive` 返回 200；数据库可读且用户表非空 |
| uptime-kuma | `select count(*) from monitor` 与现网一致（14） |
| jellyfin | library.db integrity_check 为 ok；隔离实例返回 302 |
| compose / Caddyfile | 所有项目 `config -q` 通过；Caddy validate 通过 |
| 恢复耗时 | 从开始到全部校验通过 ≤ 60 分钟 |
| 演练记录 | 写入 `/mnt/backup/ubuntu/drills/<日期>.md`，含快照日期、耗时、失败项与改进项 |

### 6.7 记录与清理

```bash
cat > /mnt/backup/ubuntu/drills/$(date +%F).md <<EOF
# 恢复演练记录 $(date +%F)
- 快照: $SNAP（基线全量: ...，最近增量: ...）
- 演练目录: $DRILL
- 结果: 各项通过/失败

| 检查项 | 结果 | 备注 |
|---|---|---|
| 快照校验 | | |
| vaultwarden | | |
| uptime-kuma | | |
| jellyfin | | |
| compose/caddy | | |
| 隔离重建 | | |
| 耗时 | | |
EOF

rm -rf "$DRILL"
```

## 7. 故障处理与回滚

| 现象 | 处理 |
|---|---|
| NAS 未挂载（exit 3） | `sudo mount /mnt/backup`；检查 fstab 的 `_netdev` 与 `noauto` 状态；脚本由 `RequiresMountsFor=/mnt/backup` 保证启动前挂载 |
| 备份中断留下半成品 | 目录无 `COMPLETE`，下次运行自动删除重做；手动补跑 `systemctl start ubuntu-backup.service` |
| 误删/改坏文件 | 从上一份快照取回：`rsync -aH /mnt/backup/ubuntu/snapshots/<上一日期>/data/<相对路径>/ <目标路径>/`，再按 `OWNERS.tsv` 恢复属主 |
| 快照磁盘占用异常 | 检查是否有文件每周都在变（如缓存被打进去了）；核对排除项 |
| 硬链接链的影响 | 删除任意快照不影响其他快照引用；同一未变文件在各快照间共享内容，若该文件在源端被改坏并覆盖了共享内容，所有引用它的快照都会受影响。每月执行一次 `rsync -aHn --checksum "$SRC/data/<rel>/" "<实际源目录>/"` 比对最新快照与源，发现漂移即从上一版本恢复 |
| 需要撤回整个备份调度 | `sudo systemctl disable --now ubuntu-backup.timer`；已有快照保留不动 |
| NAS 侧清理 | 只删除带 `COMPLETE` 且不在保留清单里的目录；不要手工删除快照内单个文件 |

## 8. 可选：异地第二副本

NAS 与 ubuntu 在同一机房、同一供电回路，第一副本只能应对 VM 磁盘故障与误删。按 3-2-1 原则补一份异地副本：

- 工具：`restic`（客户端加密、去重），目标 Backblaze B2 / Cloudflare R2（S3 接口）。
- 频率：每周一次，从最新 NAS 快照或源数据打包增量；保留 8 周 + 6 月。
- 凭据放 `/etc/backup/restic.env`（600），密码放密码管理器；仓库与密码分开存放。
- 每季度对异地副本做一次 `restic check` 与小文件恢复测试。

## 9. 网络分段规划（脱敏）

> 域名统一以 `example.com` 代指，LAN 网段以 `192.168.1.0/24` 代指，NAS 地址以 `192.168.1.10` 代指；容器网段为规划值；开源组件沿用原名，自建服务使用通用角色名（如 `bot-app`）。

### 9.1 目标与现状问题

目标：反代入口（caddy）保持唯一对外入口，唯一绑定宿主机 80/443 的容器；其余组件按平面分段，收紧横向可达性。

现状问题：

1. 共享入口网络 `nginx-proxy` 上挂了 13 个容器，其中一个被攻陷即可直连其余服务。
2. 3 个子域（`vault.`、`app.`、`rss.`）的 Cloudflare Tunnel origin 直连服务容器，绕过反代。
3. 4 个服务在 127.0.0.1 上留有额外端口（管理面板、aria UI、媒体服务、刮削服务）。
4. 监控容器需要跨网手工挂接（`docker network connect`）才能访问被监控端点；手工连接不进 compose，容器重建即丢失。

### 9.2 拓扑与平面

四个平面：入口、边缘（每服务独立 edge 网）、后端依赖（按业务成对）、运维与监控（internal）。

```
   LAN / tailnet / Cloudflare Tunnel（origin → caddy:443）
                          │
                      ┌───▼───┐
                      │ caddy │  唯一绑定 80/443、TLS、全部 host 路由
                      └───┬───┘
  ┌──────────┬───────────┼───────────┬─────────────┬─────────────┐
  edge-vault edge-media edge-status  edge-bot    edge-tunnel  edge-rsshub …
      │          │          │             │             │            │
 vaultwarden  jellyfin  uptime-kuma   bot-app   cloudflared     rsshub
                 │                      │                          │
          be-media: +flaresolverr    be-bot: +gotenberg      be-rsshub: +redis

  监控链路（internal）：mon-fs {uptime-kuma, flaresolverr}、mon-bot {docker-watchdog, bot-app}
  运维链路（internal）：ops {uptime-kuma, docker-watchdog}、socket-access {docker-socket-proxy, docker-watchdog}
  独立出网：egress {freshdock}
  tailscale：host 网络，LAN 子网路由不变
```

### 9.3 网络清单

| 网络 | CIDR | internal | 成员 |
|---|---|---|---|
| `edge-vaultwarden` | 172.24.10.0/24 | 否 | caddy, vaultwarden |
| `edge-jellyfin` | 172.24.20.0/24 | 否 | caddy, jellyfin |
| `edge-aria` | 172.24.30.0/24 | 否 | caddy, ariang |
| `edge-status` | 172.24.40.0/24 | 否 | caddy, uptime-kuma |
| `edge-dpanel` | 172.24.50.0/24 | 否 | caddy, dpanel |
| `edge-rsshub` | 172.24.60.0/24 | 否 | caddy, rsshub |
| `edge-bot` | 172.24.70.0/24 | 否 | caddy, bot-app |
| `edge-cloudflared` | 172.24.80.0/24 | 否 | caddy, cloudflared, uptime-kuma, docker-watchdog |
| `be-jellyfin` | 172.25.10.0/24 | 否 | jellyfin, flaresolverr |
| `be-rsshub` | 172.25.20.0/24 | 否 | rsshub, redis |
| `be-bot` | 172.25.30.0/24 | 否 | bot-app, gotenberg |
| `mon-fs` | 172.25.40.0/28 | 是 | uptime-kuma, flaresolverr |
| `mon-bot` | 172.25.50.0/28 | 是 | docker-watchdog, bot-app |
| `ops` | 172.25.60.0/28 | 是 | uptime-kuma, docker-watchdog |
| `socket-access` | 172.29.0.0/24 | 是 | docker-socket-proxy, docker-watchdog |
| `egress` | 172.25.70.0/28 | 否 | freshdock |

迁移完成后退役：`nginx-proxy`、`jellyfin`、`rsshub`、`tool`、`tools_default`。

### 9.4 组件清单与职责

| 组件 | 职责 | 新网络 | 对外入口（全部经 caddy） |
|---|---|---|---|
| caddy | 唯一入口：TLS（ACME DNS-01 通配符）、host 路由、安全头 | 全部 `edge-*` | 宿主 80/443（唯一端口绑定） |
| cloudflared | Cloudflare Tunnel 出站连接器 | edge-cloudflared | 无端口；tunnel origin 全改指 caddy |
| tailscale | tailnet 接入、LAN 子网路由 | host | 无（不变） |
| vaultwarden | 密码库 | edge-vaultwarden | `vault.example.com` → :80 |
| ariang | aria2 Web UI | edge-aria | `aria.example.com` → :8080 |
| jellyfin | 媒体服务 | edge-jellyfin + be-jellyfin | `media.example.com` → :8096 |
| flaresolverr | 反爬浏览器（媒体插件后端） | be-jellyfin + mon-fs | 不暴露 |
| rsshub | RSS 聚合 | edge-rsshub + be-rsshub | `rss.example.com` → :1200 |
| redis | rsshub 缓存 | be-rsshub | 不暴露 |
| bot-app | webhook 与文档转换触发 | edge-bot + be-bot + mon-bot | `app.example.com` → :8080 |
| gotenberg | HTML→PDF | be-bot | 不暴露 |
| uptime-kuma | 监控与通知 | edge-status + ops + edge-cloudflared + mon-fs | `status.example.com` → :3001 |
| docker-socket-proxy | Docker API 白名单代理 | socket-access | 不暴露 |
| docker-watchdog | 隧道探活与重启、kuma push | socket-access + ops + mon-bot + edge-cloudflared | 不暴露 |
| dpanel | 容器 / Compose 面板（挂 docker.sock） | edge-dpanel | `panel.example.com` → :8080（去掉 127.0.0.1 端口） |
| freshdock | 镜像自动更新（挂 docker.sock） | egress | 不暴露 |
| 已下线服务（刮削、许可） | 暂停，不进新架构 | — | — |

### 9.5 关键配置变更

Caddyfile 在通配符站点内补齐原走 tunnel 的三个 host：

```caddyfile
@vault host vault.example.com
handle @vault {
    reverse_proxy vaultwarden:80 {
        import fwd
    }
}

@app host app.example.com
handle @app {
    reverse_proxy bot-app:8080 {
        import fwd
    }
}

@rss host rss.example.com
handle @rss {
    reverse_proxy rsshub:1200 {
        import fwd
    }
}
```

Cloudflare Tunnel public hostname 的 origin 改到 caddy 的容器内 HTTP 端口（8080）。说明：`https://caddy:443` 需要为每条 hostname 配 `Origin Server Name` 以匹配通配符证书的 SNI，而该字段在当前 CF 控制台界面未提供；SNI 仍为 `caddy` 时 caddy 会以 `tls internal error` 拒绝握手。因此追加一个仅容器网可达的 8080 站点（不在宿主发布端口）：

```caddyfile
http://:8080 {
    @vault host vault.example.com
    handle @vault {
        reverse_proxy vaultwarden:80 {
            import fwd
        }
    }

    @app host app.example.com
    handle @app {
        reverse_proxy bot-app:8080 {
            import fwd
        }
    }

    @rss host rss.example.com
    handle @rss {
        reverse_proxy rsshub:1200 {
            import fwd
        }
    }

    handle {
        respond "Not Found" 404
    }
}
```

Cloudflare Tunnel public hostname 逐条改动：

| Public hostname | 现 origin | 新 Service |
|---|---|---|
| `app.example.com` | `http://bot-app:8080` | `http://caddy:8080` |
| `rss.example.com` | `http://rsshub:1200` | `http://caddy:8080` |
| `vault.example.com` | `http://vaultwarden:80` | `http://caddy:8080` |

要点：cloudflared 只换到 `edge-cloudflared` 网络，tunnel token 不变；caddy 的 443 保留给 LAN / tailnet（TLS 通配符证书），`http://:8080` 仅 `edge-*` 网内可达。

compose 网络声明（共享网络由统一脚本预创建，各项目 `external: true`）：

```yaml
services:
  vaultwarden:
    networks: [edge-vaultwarden]
  uptime-kuma:
    networks: [edge-status, ops, edge-cloudflared, mon-fs]
  docker-watchdog:
    networks: [socket-access, ops, mon-bot, edge-cloudflared]
  bot-app:
    networks: [edge-bot, be-bot, mon-bot]
  gotenberg:
    networks: [be-bot]
  cloudflared:
    networks: [edge-cloudflared]
  freshdock:
    networks: [egress]
networks:
  edge-vaultwarden: { external: true }
  edge-status:      { external: true }
  edge-cloudflared: { external: true }
  ops:              { external: true }
  mon-fs:           { external: true }
  mon-bot:          { external: true }
  be-bot:           { external: true }
  socket-access:    { external: true }
  egress:           { external: true }
```

其他调整：

- 端口：删除 ariang、jellyfin、bot-app、dpanel 在 127.0.0.1 上的发布端口；仅 caddy 保留 80/443（TCP + UDP）。
- kuma 监控：`caddy:443`、`flaresolverr:8191`、`cloudflared:20241` 保持原名，分别经 edge-status、mon-fs、edge-cloudflared 解析；`http://vaultwarden:80/alive` 的 origin 检查删除或由公网端到端监控覆盖（kuma 不加入 edge-vaultwarden）。
- watchdog 的 `ORIGIN_URL=http://bot-app:8080/healthz` 走 `mon-bot`。
- 可选：`DOCKER-USER` 默认拒绝容器访问 LAN，白名单 caddy → NAS 5000/5005、全部容器 → `192.168.1.1:53`（DNS）。

### 9.6 迁移顺序与回滚

| 阶段 | 内容 | 验证 | 中断 | 回滚 |
|---|---|---|---|---|
| 1 | Caddyfile 加三条路由，`docker exec caddy caddy reload --config /etc/caddy/Caddyfile` | 本机 `curl -k --resolve …` 三条 200/302 | 0 | 恢复 Caddyfile 备份再 reload |
| 2 | CF 控制台把三条 hostname origin 改到 `http://caddy:8080` | 公网 curl + kuma 相关监控 | 秒级 | CF 控制台改回原 origin |
| 3 | 创建 15 个新网络 | `docker network ls` | 0 | 删除空网络 |
| 4 | caddy compose 挂全部 edge 网并重建 | 全部域名探活 | 3–8 秒 | 恢复旧 caddy compose 重建 |
| 5 | 逐个服务迁网（vaultwarden → ariang → rsshub/redis → jellyfin 组 → bot 组 → kuma 组 → dpanel → cloudflared → watchdog/freshdock） | 每个服务：容器 running、域名 200/302、kuma 监控 UP | 每容器 2–5 秒 | 覆盖对应 compose 备份后 `up -d`（旧网保留） |
| 6 | 确认无成员后删除旧网络 | `docker network inspect` 成员为空 | 0 | 按备份重建旧网络 |
| 7 | 删除 127.0.0.1 端口映射 | `ss -lntp` 仅 caddy 80/443 | 每服务 2–5 秒 | 恢复 compose 端口行重建 |

回滚注意：

- 阶段 4 之后、阶段 6 之前旧网络仍保留；单步失败时恢复旧 compose 即可切回。
- cloudflared origin 由 `http://服务:端口` 换为 `http://caddy:8080`，切换前确认 caddy 的 8080 站点已生效（容器网内 `Host: <域名>` 测试 200）；切换后检查 `docker logs cloudflared --since 2m`。
- caddy admin 只监听容器内 localhost:2019，重载必须 `docker exec caddy caddy reload --config /etc/caddy/Caddyfile`。
- 迁移窗口内先停 freshdock，避免自动更新与 compose 编辑并发；完成后恢复。

## 10. 落地同步与恢复演练结果（2026-12-19）

本节记录文档方案的实际落地结果与偏差，作为下次演练的基线。

### 10.1 备份落地

- 部署完成：`/opt/backup/backup-nas.sh`、`/opt/backup/prune-snapshots.sh`、`/etc/ubuntu-backup.env`（600）、`ubuntu-backup.service/.timer`（每周日 03:30，`Persistent=true`，随机延迟 10 分钟）。
- 初始全量快照 `2026-12-19` 完成：约 3.1G，`COMPLETE` 与 `SHA256SUMS` 校验通过，耗时约 10 分钟（CIFS 写入为主）。
- 实现细节：活跃 jellyfin 库为 `data/data/jellyfin.db`（512M，dump 后 gzip 约 102M）；该源库自带两条 `integrity_check` 异常（Rowid out of order / missing index AncestorIds），按设计记 WARN 并保存到 `stage/db/jellyfin.integrity.txt`；`compose.tar.gz` 只含 yaml/env/Caddyfile（加 `--exclude` 后约 1.1M）。
- 监控：uptime-kuma 新增 push 监控 `ubuntu-backup (push)`（心跳间隔 7 天 + 1 小时、retry 1 小时 ×2，绑定原有通知，测试推送 200）。

### 10.2 网络迁移落地

- 16 个运行容器的最终网络归属与 9.3/9.4 一致；`metatube`、`jrebel` 容器已移除（compose 定义保留，`profiles: ["paused"]` + `network_mode: none`，数据卷保留）。
- 旧网络 `nginx-proxy`、`jellyfin`、`rsshub`、`tool`、`tools_default` 已删除；新网络由 `/opt/docker/networks.sh` 幂等创建。
- 宿主监听端口只剩 ssh 22、caddy 80/443（TCP+UDP）、tailscale 与 resolved DNS；ariang / jellyfin / dpanel / bot-app 的 127.0.0.1 发布端口全部移除。
- 偏差一：CF Tunnel origin 采用 `http://caddy:8080`（如 9.5 所述）。
- 偏差二：`docker-watchdog` 除 `socket-access + ops + mon-bot` 外还加入 `edge-cloudflared`。原因：它探测 `http://cloudflared:20241/ready` 与公网 `https://app.example.com/healthz`，需要 cloudflared 的 DNS 解析与互联网出口（`ops`/`mon-*`/`socket-access` 均为 internal）。
- 偏差三：原 `Vaultwarden /alive (origin)` 监控停用（kuma 不再加入 edge-vaultwarden，公网端到端监控覆盖）；kuma 重启后 14 个 active 监控全部为 up。

### 10.3 恢复演练结果（阶段三首次）

| 检查项 | 结果 | 说明 |
|---|---|---|
| 快照校验 | 通过 | `sha256sum -c SHA256SUMS` 全部 OK |
| SQLite integrity（4 库） | 通过 | dpanel / kuma / magnet / vaultwarden 均为 ok |
| SQLite integrity（jellyfin） | 已记录的 WARN | 与 `jellyfin.integrity.txt` 中两条异常一致 |
| `/etc` 恢复对照 | 通过 | 仅 `99-sysctl.conf` 符号链接的目标 `etc/sysctl.conf` 未归档，隔离目录悬空，不影响恢复 |
| vaultwarden 隔离启动 | 通过 | 用恢复数据 + dump 起临时容器（`127.0.0.1:18099`），`/alive` 200，用户数 1 |
| caddy validate | 通过 | 需用真实格式 `CLOUDFLARE_API_TOKEN` 的 env-file（占位 token 会被 cloudflare 模块拒绝） |
| compose config（5 项目） | 通过 | caddy / jellyfin / tailscale / tools / rsshub 均 OK |
| compose 漂移 | 预期 | 快照早于本次网络迁移，4 个 compose/Caddyfile 有网络相关差异 |
| 隔离全量重建（6.5） | 未做 | 快照为迁移前版本；留待 2026-12-20 首次增量后执行 |
| 演练耗时 | 约 2 分钟 | 仅校验 + 隔离恢复 + 临时容器 |

演练记录已存 `drills/2026-12-19.md`，临时目录 `/var/restore-drill/` 已清理。

### 10.4 已知问题与后续

- `docker-watchdog` 镜像 `watchdog.sh` 的重启预算函数在 `set -u` 下用双引号包了 `awk "$1 >= cutoff"`，目标 down 分支触发 `parameter not set` 并中断循环；已在仓库提 issue 与修复 PR。
- jellyfin 库两条 integrity 异常待评估（影响有限，当前不影响服务）。
- 后续新建独立 NAS `backup` 共享后，改 `/etc/ubuntu-backup.env` 的 `NAS_MOUNT`/`NAS_ROOT` 两行并搬移目录即可切换存储位置。

## 附：文件与命令速查

| 路径 | 作用 |
|---|---|
| `/opt/backup/backup-nas.sh` | 备份主脚本（首次全量 / 之后增量） |
| `/opt/backup/prune-snapshots.sh` | 快照保留策略清理 |
| `/etc/ubuntu-backup.env` | `NAS_MOUNT`、`NAS_ROOT`、`KUMA_PUSH_URL` |
| `/etc/systemd/system/ubuntu-backup.service` | 一次性备份任务 |
| `/etc/systemd/system/ubuntu-backup.timer` | 每周日 03:30 触发 |
| `/mnt/backup/ubuntu/snapshots/` | 快照目录 |
| `/mnt/backup/ubuntu/drills/` | 恢复演练记录 |
| `/var/restore-drill/` | 演练临时目录（用后删除） |

常用命令：

```bash
sudo systemctl start ubuntu-backup.service     # 手动执行一次（首次即全量）
journalctl -u ubuntu-backup.service -f         # 跟踪日志
systemctl list-timers ubuntu-backup.timer      # 下次触发时间
sudo systemctl status ubuntu-backup.timer      # 定时器状态
du -sh /mnt/backup/ubuntu/snapshots/*          # 各快照体积
```
