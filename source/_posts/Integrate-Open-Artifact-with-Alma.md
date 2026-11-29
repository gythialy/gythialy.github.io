---
title: 把 Open Artifact 接进 Alma：从 skill 到会话桥接
tags:
  - Alma
  - Open Artifact
  - Tools
  - Workflow
categories: Notes
date: 2026-11-29 18:18:35
updated: 2026-11-29 19:09:00 +0800
---

Open Artifact 负责承载设计画布、文档、白板和演示稿；Alma 负责对话和任务执行。把两者接起来之后，最直接的收益是：在 Artifact 页面上留下的评论和“Send to agent”能回到**当前那个 Alma 会话**，而不是变成一条无人认领的消息。

难点也在这里：Open Artifact 的 skill 会随包管理器更新，Alma 的会话又是按 thread 隔离的。直接改上游 skill 会被覆盖；只用一套全局 session 又会把不同线程的评论串到一起。所以这里采用“上游 skill + 个人 wrapper + 每会话桥接进程”的结构。

<!-- more -->

## 整体思路

```text
Alma skill (personal wrapper)
  ├─ 先确保当前 thread 已 attach
  ├─ 再读取上游 Open Artifact skill 作为事实来源
  └─ 所有 CLI 调用都带上 harness/session 环境变量

ensure-attach.mjs
  └─ 按 thread 启动 bridge.mjs（幂等）

bridge.mjs
  ├─ 连接 Open Artifact daemon
  ├─ session.attach / session.rename / session.status
  ├─ 接收 wake.deliver
  └─ 把消息投递回当前 Alma thread
```

这个结构刻意不装 LaunchAgent，也不跑常驻 supervisor。桥接进程跟着 thread 生命周期走，删掉 thread 或 Alma 长时间不可用时自行退出。

## 1. 安装上游 skill

先安装 Open Artifact 的官方 skill，让它提供 daemon、CLI 和类型规范：

```bash
alma skill install JimLiu/open-artifact
alma skill list | rg open-artifact
```

安装后应该能看到两类路径：

```text
~/.agents/skills/open-artifact/
~/.config/alma/skills/open-artifact/
```

前者是上游内容，会被更新覆盖；后者是 Alma 个人 skill，才是我们放适配逻辑的地方。**不要修改 `~/.agents/skills/open-artifact/`**。

## 2. 建个人 wrapper skill

在 `~/.config/alma/skills/open-artifact/SKILL.md` 写一个同名 skill，Alma 会优先用它。它只做三件事：attach、加载上游说明、给 CLI 注入会话上下文。

```yaml
---
name: open-artifact
description: "Use automatically for every Open Artifact request. Ensures the current Alma thread is attached, then follows the upstream skill."
allowed-tools:
  - Read
  - Bash
  - Glob
  - Grep
---
```

正文里最关键的是调用顺序：

```bash
node ~/.config/alma/skills/open-artifact/scripts/ensure-attach.mjs
cat ~/.agents/skills/open-artifact/SKILL.md
```

第一条失败就停下，不要退化成“没注册 session 的裸调用”。第二条保证 artifact 类型、check、snapshot、comments 等规则始终跟上游一致。

所有 CLI 调用都要带上会话变量：

```bash
OPEN_ARTIFACT_HARNESS=alma \
OPEN_ARTIFACT_SESSION="$ALMA_THREAD_ID" \
node ~/.agents/skills/open-artifact/scripts/open-artifact.mjs artifact \
  '{"action":"list","scope":"types"}'
```

`comments` 和 `data` 子命令用同样的环境变量。

## 3. 写 ensure-attach：按 thread 幂等 attach

`ensure-attach.mjs` 的职责很小：确定 session、确认 daemon 在跑、检查当前 thread 是否已有可用 bridge，没有就启动一个。

```js
const session = process.env.OPEN_ARTIFACT_SESSION || process.env.ALMA_THREAD_ID || process.argv[2];

if (!session) throw new Error("No Alma thread id");

const workspace = process.env.OPEN_ARTIFACT_WORKSPACE || process.cwd();
const runDir = `${home}/.config/alma/open-artifact/run`;
const pidFile = `${runDir}/${session}.pid`;
const readyFile = `${runDir}/${session}.ready`;
```

用 `pid + ready` 两个文件判断“已经连上”：

```js
function alive(pid) {
  try {
    process.kill(pid, 0);
    return true;
  } catch {
    return false;
  }
}

if (alive(oldPid) && fs.existsSync(readyFile)) {
  console.log(`Already attached to ${session}.`);
  process.exit(0);
}
```

如果 daemon 配置文件不存在，先补一次：

```bash
node ~/.agents/skills/open-artifact/scripts/open-artifact.mjs daemon ensure
```

然后以 `detached + unref` 方式启动 bridge，并等待 `.ready` 出现。这样同一 thread 重复触发 skill 不会起多份进程，不同 thread 又各自独立。

## 4. 写 bridge：把页面事件送回当前会话

`bridge.mjs` 是适配层的核心。它做四件事：

1. 连到 Open Artifact daemon 的 harness WebSocket；
2. 用 `harness: "alma"` 完成 handshake；
3. 调用 `session.attach`、`session.rename` 和周期性的 `session.status`；
4. 收到 `wake.deliver` 时，把消息投递到当前 Alma thread。

Handshake 的要点：

```js
await call("hello", {
  harness: "alma",
  token: state.token,
  protocols: { min: 1, max: 1 },
  caps: { agentName: "Alma", tools: "cli", wake: { resume: true } },
});

await call("session.attach", {
  session,
  workspace,
  title,
  status: "running",
});
```

投递消息时做去重，避免同一条评论重复唤醒会话：

```js
const key = `${message.artifactId || ""}\n${message.at || ""}\n${text}`;
if (delivered.has(key)) return { status: "delivered" };
```

心跳里同时检查 thread 是否还存在。thread 被删就 `session.detach` 并清理自己的注册；Alma 连续不可用时也主动退出。这个细节能避免留下僵尸 session。

运行文件放在 `~/.config/alma/open-artifact/run/`：

```text
<thread-id>.pid
<thread-id>.ready
bridge.log
```

## 5. 验证

先单独跑 attach：

```bash
node ~/.config/alma/skills/open-artifact/scripts/ensure-attach.mjs
```

正常输出是 `attached to <session>` 或 `already attached`。再看运行目录里是否出现当前 thread 的 `.pid` 和 `.ready`。

然后用一个只读 CLI 调用确认 session 上下文生效：

```bash
OPEN_ARTIFACT_HARNESS=alma \
OPEN_ARTIFACT_SESSION="$ALMA_THREAD_ID" \
node ~/.agents/skills/open-artifact/scripts/open-artifact.mjs artifact \
  '{"action":"list","scope":"all"}'
```

最后在 Artifact 页面上留一条评论，看它是否进入**对应 thread**。如果两个 thread 都能收到同一条评论，说明 session 没传对，先检查 CLI 的 `OPEN_ARTIFACT_SESSION`，再检查 bridge 的 ready 文件是不是旧进程遗留。

## 6. 卸载时怎么清

这套方案不写系统级服务，清理比较干净：

1. 删除个人 skill：`~/.config/alma/skills/open-artifact/`；
2. 结束当前 thread 的 bridge 进程，或让它随 thread 删除自行退出；
3. 清理 `~/.config/alma/open-artifact/` 运行状态；
4. 只在不再需要时移除 Open Artifact 里的 `alma` harness/session 注册。

不要顺手删除其他 artifact 数据——它们和 Alma 适配无关。

## 小结

把 Open Artifact 接进 Alma，真正要解决的不是“能不能启动 CLI”，而是三件事：**上游 skill 不被覆盖、评论能回当前 thread、桥接进程不变成常驻垃圾**。个人 wrapper 解决第一件，`OPEN_ARTIFACT_SESSION` 解决第二件，per-thread bridge 解决第三件。

这套模式也适合其他带会话概念的本地工具：上游能力保持纯净，适配逻辑放在个人层，进程生命周期跟会话绑定。
