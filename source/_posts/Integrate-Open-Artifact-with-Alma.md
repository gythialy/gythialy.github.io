---
title: 把 Open Artifact 接进 Alma：会话桥接与验收流水线
tags:
  - Alma
  - Open Artifact
  - Tools
  - Workflow
  - Design System
  - QA
categories: Notes
date: 2026-11-29 18:18:35
updated: 2026-11-29 23:25:00 +0800
---

[Open Artifact 官网](https://openartifact.net/) 负责承载设计画布、文档、白板和演示稿；[Alma 官网](https://alma.now/) 负责对话和任务执行。把两者接起来之后，最直接的收益是：在 Artifact 页面上留下的评论和“Send to agent”能回到**当前那个 Alma 会话**，而不是变成一条无人认领的消息。

再往前一步，这条回传通道还能承载验收判定：`verify` 把批准稿和真机截图并排，让每条结论都带原始证据，由人点 Pass / Reject / Waive，再送回 agent。于是从原始需求到整体验收，整条流水线都能在同一套会话里闭环。

<!-- more -->

## 配套代码

实现已经开源在 [Alma Open Artifact skills](https://github.com/gythialy/alma-open-artifact-skills/tree/v0.1.0)。本文只讲设计思路和可复制的提示词，具体字段、脚本和页面实现以 repo 为准。

| 本文讲的思路                 | 代码位置                                                                                                                            |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| wrapper 的调用顺序与会话注入 | [wrapper skill](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/SKILL.md)                      |
| 按 thread 幂等 attach        | [ensure-attach.mjs](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/scripts/ensure-attach.mjs) |
| 评论回传与 thread 生命周期   | [bridge.mjs](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/scripts/bridge.mjs)               |
| 验收台账的页面和字段         | [verify 类型](https://github.com/gythialy/alma-open-artifact-skills/tree/v0.1.0/artifact-types/verify)                                |
| 一份合成台账                 | [content.json 样例](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/examples/verify/content.json)                   |
| 安装、验证、卸载             | [安装文档](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/docs/install.md)                                         |
| 消息流与生命周期             | [架构文档](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/docs/architecture.md)                                    |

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

## 安装上游 skill

先安装 Open Artifact 的官方 skill，让它提供 daemon、CLI 和类型规范：

```bash
alma skill install JimLiu/open-artifact
```

装完可以用 `alma skill list | rg open-artifact` 确认。会看到两类路径：`~/.agents/skills/open-artifact/` 是上游内容，更新会覆盖；`~/.config/alma/skills/open-artifact/` 是 Alma 个人 skill，适配逻辑只放这里。**不要修改上游目录**。

## 建个人 wrapper skill

在 `~/.config/alma/skills/open-artifact/SKILL.md` 放一个同名 personal skill，Alma 会优先读它。它只做三件事：先跑 `ensure-attach.mjs` 确保当前 thread 已注册；再读上游 `SKILL.md`，让 artifact 类型、check、snapshot、comments 的规则始终跟官方一致；最后给每次 CLI 调用注入 `OPEN_ARTIFACT_HARNESS=alma` 和 `OPEN_ARTIFACT_SESSION="$ALMA_THREAD_ID"`。

顺序不能反。attach 失败就停下，不退化成“没注册 session 的裸调用”。另外，zsh 下不要用变量保存整条命令再展开，那不会按空格分词；用函数包装 `oa()` 才稳。完整的 frontmatter 和包装函数见 [wrapper skill](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/SKILL.md)。

## 写 ensure-attach：按 thread 幂等 attach

`ensure-attach.mjs` 的职责很小：确定 session、确认 daemon 在跑、检查当前 thread 是否已有可用 bridge，没有才启动。

它用 `~/.config/alma/open-artifact/run/<thread-id>.pid` 和 `.ready` 两个文件判断“已经连上”：进程活着且 ready 文件存在，就直接退出。否则先补一次 daemon 配置，再以 detached + unref 方式启动 bridge 并等待 ready 出现。这样同一 thread 重复触发不会起多份进程，不同 thread 又各自独立。实现见 [ensure-attach.mjs](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/scripts/ensure-attach.mjs)。

## 写 bridge：把页面事件送回当前会话

`bridge.mjs` 是适配层的核心，做四件事：

1. 连到 Open Artifact daemon 的 harness WebSocket；
2. 用 `harness: "alma"` 完成 handshake；
3. 调用 `session.attach`、`session.rename` 和周期性的 `session.status`；
4. 收到 `wake.deliver` 时，把消息投递到当前 Alma thread。

Handshake 带 `agentName: "Alma"`、`tools: "cli"` 和 `wake.resume`，让 daemon 知道它是一个可恢复的会话型 harness。投递消息时按 `artifactId + at + text` 去重，避免重连后同一条评论重复唤醒会话。

心跳里同时检查 thread 是否还存在。thread 被删就 detach 并清理自己的注册；Alma 连续不可用时也主动退出。这个细节能避免留下僵尸 session。运行文件放在 `~/.config/alma/open-artifact/run/`，只有 `.pid`、`.ready` 和日志，全部是本地状态。完整逻辑见 [bridge.mjs](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/skills/open-artifact/scripts/bridge.mjs)，时序见 [架构文档](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/docs/architecture.md)。

## verify 类型：把验收判定也送回会话

桥接打通后，页面上发生的任何事都能回到当前 thread。`verify` 用的就是这条通道：把批准稿和真机截图并排，逐条记录命令与原始输出，由人在页面上点 Pass / Reject / Waive，再把判定送回会话。

类型装在 user scope，不随上游 skill 更新被覆盖。它把台账存在 `content.json`，字段分工很关键：

| 字段               | 谁写   | 约束                                                        |
| ------------------ | ------ | ----------------------------------------------------------- |
| `views[]`          | agent  | `approved` / `actual` 成对；每张图写清 `source` 和 `sha256` |
| `claims[].result`  | agent  | 只按实际命令和原始输出写，不替人下结论                      |
| `claims[].verdict` | 审阅者 | Pass / Reject / Waive，agent 永不代写                       |
| `notVerified[]`    | agent  | 没条件查的项写明具体原因                                    |

亮暗两套主题各自映射、各自留证据，不从亮色反推暗色。claim id 跨修订保持稳定，否则锚点评论会指错要求。`verify` 类型只有 `info` 和 `snapshot` 两个 artifact action；类型本身用 `oa types check verify` 检查，不要调用不存在的 `check` action。完整手册见 [类型 SKILL.md](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/artifact-types/verify/SKILL.md)，数据结构见 [合成样例](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/examples/verify/content.json)。

审阅者点“把判定发给 agent”后，走的还是前面那条链路：`comments.sendToAgent` → `wake.deliver` → `session.attach` 绑定的 thread。agent 侧只读评论、只修被驳回的 claim，更新证据和 `result`，保留 `verdict`、`verdictAt`、`reviewer`，最后回复并 resolve。判定权始终在人手里。

## 验证桥接

按 [安装文档](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/docs/install.md) 单独跑一次 attach，正常输出是 `attached to <session>` 或 `already attached`，运行目录里会出现当前 thread 的 `.pid` 和 `.ready`。再用一次只读 CLI 调用确认 session 上下文生效，最后在 Artifact 页面留一条评论，看它是否进入**对应 thread**。

如果两个 thread 都能收到同一条评论，说明 session 没传对：先检查 CLI 的 `OPEN_ARTIFACT_SESSION`，再检查 bridge 的 ready 文件是不是旧进程遗留。

## 示例：从原始需求到整体验收

下面用一个虚构项目 **FocusBoard** 贯穿全流程：本地优先的桌面待办与专注计时小工具。每一步的提示词都可以直接复制，尖括号里的内容换成自己的即可。

### 适用范围与边界

适合：功能从零到一的重构、跨 UI 与后端的改动、需要留下验收证据的交付。

不适合：一句话问答、改个错别字、明确指定了文件格式的一次性导出。这类直接回答或直接改文件就好。

几条不能跳过的规矩：

1. **方案先行**。每轮先给方案和将要触碰的文件清单，拿到批准再动手。
2. **外部 skill 不改**。由包管理器安装的 skill 会被更新覆盖；冲突只在个人 skill 里路由或兜底。
3. **设计稿只走 Open Artifact**。聊天里的 HTML、临时画布、DOM 量测都只是草稿或数字补充，不能冒充 OA snapshot。
4. **亮暗成对**。参考里有亮暗两套时，分析、交付、验收都成对做；颜色分别映射，不拿亮色反相。
5. **提交与发布分开**。只在工作区改文件、先给 review；合并、tag、release 都要单独授权。

### 全流程总览

| 阶段          | owner                                                                      | 输入                     | 产物                                      | 门禁                                   |
| ------------- | -------------------------------------------------------------------------- | ------------------------ | ----------------------------------------- | -------------------------------------- |
| 需求分解      | `feature-breakdown`                                                        | 口述的原始需求           | F-ID、验收标准、UI/代码交接视图、追踪矩阵 | 先看拆解，批准后才落盘                 |
| UI 路由       | `design-router`                                                            | UI 交接视图              | owner、平台、M3/HIG 基线、呈现方式        | 只选 owner，不改文件                   |
| UI 规范与映射 | `material-design-3-ui` → `m3-platform-adapt` / `platform-design-reference` | 功能语义与目标平台       | role→token 映射、平台例外表               | 映射表先给人看                         |
| 设计画布      | `open-artifact-design-quality`                                             | 五格简报 + 映射表        | OA 设计稿、每主题一张 snapshot            | 一次快照，只修一轮                     |
| 视觉验证      | `visual-qa`                                                                | 画布/真机截图            | 带数值和证据类别的报告                    | 只读，不改源码                         |
| 验收台账      | OA `verify` 类型                                                           | 批准稿 + 实现 + 测试证据 | 可判定的 claim 列表                       | `result` 由 agent 写，`verdict` 由人写 |
| 架构设计      | `plan-weave`                                                               | 代码交接视图             | 分层、接口、错误路径、测试策略            | 计划批准后才实现                       |
| 代码实现      | `design-to-code` + 编码 agent                                              | 映射表 + 计划            | 工作区改动                                | format、lint、单测，不自行 commit      |
| 成果验收      | `verify` + 测试矩阵                                                        | 实现产物                 | Pass/Reject 与测试报告                    | CI 全绿后才合并                        |

### 原始需求

```text
我想做一个本地优先的桌面小工具：左侧是任务列表，右侧是 25 分钟专注计时；
支持亮暗主题；数据只存本机；先出功能拆解和 UI 方向，不要直接写代码。
```

注意第一句话里的“不要直接写代码”。这句话把流水线钉在了方案门上。

### 需求分解

用 `feature-breakdown`，输出是原子功能和两份交接视图：

```text
按 feature-breakdown 分解这个需求：
- 用 F-ID 标号，每个功能写清输入、输出、验收标准；
- 把本地存储、计时状态机、亮暗主题这些约束写成跨功能约束；
- 给我 UI 交接视图和代码交接视图两份；
- 先在这里展示，落盘 docs/product/ 等我批准。
```

应该看到的东西：F-ID 列表、验收标准、UI 交接视图（交给设计）、代码交接视图（交给架构）、追踪矩阵。没有批准之前，仓库里不应该多出文件。

批准后再说一句：

```text
这份拆解我批准了，按原路径落盘。
```

### UI 路由与规范

`design-router` 只负责选 owner，不写文件：

```text
按 design-router 路由 UI 交接视图：
平台是桌面应用，默认 Material Design 3 基线；
先走 m3-platform-adapt 做 role→token 映射，再决定画布 owner。
给我平台、owner、基线和将触碰的文件清单，然后停。
```

映射表要写清 role、项目 token 名、平台表达、验证方式。平台例外必须写进项目的 `docs/design/`，并注明原因；不要把项目例外升级成全局规则。

### UI 设计画布

走 `open-artifact-design-quality`，设计稿必须是 OA：

```text
按 open-artifact-design-quality 做设计画布：
- 五格简报：主体是本地 FocusBoard 用户；方向叫“安静仪表盘”，不是消费级花哨卡片；
- 字阶四级：24/18/16/13；ground 中性偏冷，一个 accent；
- 亮暗成对交付，共用布局与状态，颜色分别映射；
- 出 design 类型 OA artifact，check 通过后每块画板只取一次 snapshot。
```

交付时要说清证据类型：OA snapshot 才是设计稿证据；Compose/AVD/Simulator 截图是实现验收证据，不能混称。快照发现问题时只修一轮，不陷入无限验证循环。

### 视觉验证

`visual-qa` 只读，不改源码：

```text
用 visual-qa 检查亮暗两块画板：
- 对比度按正文 4.5:1、大字和控件边界 3:1 计算，两套主题都算；
- 中文行长 25–40 字；
- 检查左边缘对齐、分隔线只画一条；
- 报告按 finding → 主题 → 实测 → 要求 → 建议 → 证据类型 写，停止，不改文件。
```

报告里的“估算”不算数，要用对比度脚本算出数值。

### 建立验收台账

用前面那个 `verify` 类型，把批准稿和真机截图并排，每条结论带命令和原始输出。字段见“verify 类型”一节和 [合成样例](https://github.com/gythialy/alma-open-artifact-skills/blob/v0.1.0/examples/verify/content.json)，这里只写提示词：

```text
按 verify 类型建一个验收台账：
- 亮暗各一对 approved / actual 图，每张写 source 和 sha256；
- 把 visual-qa 的每条 finding 变成一个 claim，id 用 c1、c2，稳定不变；
- command 写实际命令，output 原样引用；做到什么就写什么 result，不要替我写 verdict；
- 没条件查的写进 notVerified 并说明原因；
- 亮暗各取一次 snapshot，再取一张 390px 窄屏快照。
```

`result` 是 agent 依据实际运行写出的结论；`verdict` 空着，等人在页面上点 Pass / Reject / Waive。agent 不能替人做判定，修订时也不能覆盖已经写好的判定。

### 架构设计

代码交接视图交给 `plan-weave`：

```text
按 plan-weave 做架构计划：
- 分层：UI、计时状态机、本地存储、导出；
- 每层写清接口、错误路径、状态迁移和测试策略；
- 单测覆盖计时边界与存储读写，e2e 覆盖首次启动、暂停恢复、亮暗切换；
- 只输出计划，等我批准，不改代码。
```

批准后才进入实现。计划里没写到的模块不要顺手加。

### 代码实现

`design-to-code` 把 token 落到代码，编码 agent 按计划实现：

```text
按批准的计划实现：
- 先按 design-to-code 把 token 落到项目现有主题层，保留已有命名；
- 代码注释用英文，只写约束和原因；
- 修改只放工作区，不 commit、不 push；
- 提交前跑项目里的 format 和 lint，并补单测。
```

这一阶段的产物是“可以 review 的 diff”，不是直接合并的分支。

### 整体验收

把测试结果回填到 `verify`，再做最后一轮检查：

```text
做整体验收：
- 单测/单用例回归、竞态、vet、i18n 检查、交叉构建、e2e 全跑一遍；
- 把每条命令和原始输出回填到对应 claim 的 command / output；
- 新增一张真机截图替换 actual，更新 sha256；
- 亮暗各取一次新 snapshot，注明是设计稿还是实现证据；
- 我在 verify 页面上做 Pass / Reject / Waive；被驳回的项修完再 reply + resolve，保留原 verdict。
```

验收清单建议固定成一张表：

| 项                  | 通过条件                              |
| ------------------- | ------------------------------------- |
| 单测 / 单用例       | 边界值与状态迁移有断言，全绿          |
| 竞态                | 共享状态在并发场景下无 data race      |
| vet / lint / format | 全部通过，无跳过                      |
| i18n                | 中英文案齐全，无遗留 key              |
| 交叉构建            | 目标平台都能编译                      |
| e2e                 | 首启、暂停恢复、主题切换走通          |
| 视觉                | 亮暗成对 snapshot，无裁切，对比度达标 |
| verify              | 每条 claim 有原始输出，判定由人给出   |

### 合并与发布

工作区改动先给人 review。确认后再按项目协议处理 PR：

```text
按 gh-stack 规则把这次改动发 PR：
base 用仓库默认分支，栈从底向上；
commit 用英文，标题不带句号；
CI 全绿后等我批准再合并；tag 和 release 不要自动发。
```

合并方式与发布节奏属于项目约定，不写进通用 skill。评审时只看“改了什么”和“证据是否成立”，不要把部署环境、内网地址或凭据写进提交信息。

### 常见坑

- **跳过方案门**：直接写代码，结果 UI 和架构都返工。每轮先给方案，拿到批准再动手。
- **改外部 skill**：下次更新就被覆盖。只在个人 skill 里做路由。
- **亮暗反推**：从亮色取反得到暗色，role 语义全丢。两套各自映射、各自 snapshot。
- **verify 里 agent 写了 verdict**：判定权在人手里；agent 只写 `result` 和证据。
- **claim id 改来改去**：锚点评论会指错要求。id 跨修订保持稳定。
- **把 DOM 量测当 snapshot**：数字是补充，不是视觉证据。
- **CI 没绿就合并**：先等检查全过，再按人批准的顺序合并。

## 卸载时怎么清

这套方案不写系统级服务，清理比较干净：

1. 删除个人 skill：`~/.config/alma/skills/open-artifact/`；
2. 结束当前 thread 的 bridge 进程，或让它随 thread 删除自行退出；
3. 清理 `~/.config/alma/open-artifact/` 运行状态；
4. 只在不再需要时移除 Open Artifact 里的 `alma` harness/session 注册。

不要顺手删除其他 artifact 数据——它们和 Alma 适配无关。

## 小结

把 Open Artifact 接进 Alma，真正要解决的不是“能不能启动 CLI”，而是三件事：**上游 skill 不被覆盖、评论能回当前 thread、桥接进程不变成常驻垃圾**。个人 wrapper 解决第一件，`OPEN_ARTIFACT_SESSION` 解决第二件，per-thread bridge 解决第三件。

再往上走一层，verify 让验收判定也沿这条链路回来，示例里的 skill 流水线则把需求、设计、架构、代码和验收串成可检查的交接点。这套模式也适合其他带会话概念的本地工具：上游能力保持纯净，适配逻辑放在个人层，进程生命周期跟会话绑定。
