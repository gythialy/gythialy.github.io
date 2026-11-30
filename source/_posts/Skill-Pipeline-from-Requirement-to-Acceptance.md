---
title: 从需求到验收：用 SportEditor 实战一套 Alma skill 流水线
tags:
  - Alma
  - Workflow
  - Open Artifact
  - Material Design 3
  - QA
categories: Notes
date: 2026-11-30 17:00:38 +0800
updated: 2026-11-30 17:00:38 +0800
---

上一篇文章讲了怎么把 Open Artifact 接进 Alma，让设计稿、评论和验收判定都能回到会话。这篇换一个更硬的案例：**把一个 Android LSPosed 模块从零重建出来，并把整个过程留在需求和验收证据里**。

案例是 [SportEditor](https://github.com/gythialy/SportEditor)。它是一个管理端 App 加目标进程 Hook 的完整模块：四个目标应用、四种步数修改方式、每日上限、跨天结转、Remote Preferences 实时同步，还有诊断日志。不是做个静态界面就算完成。

下文的提示词按实战输入整理成可复制版本，输出是当时结果的摘录。它们不是事后编的“理想回答”，返工和失败也照写。

<!-- more -->

## 这次实战要解决什么

我不想再写一篇“复制提示词就能成功”的理想流程，所以给这次任务设了几条很实际的约束：

- 在独立 worktree 从零重建，不复制旧实现，也不污染原工作区。
- MVP 是完整模块，不是只做 UI；但英文、检查更新、微信分身、隐藏图标等不在范围内。
- 保持 `applicationId`、配置 key 和 Xposed 模块身份，验证升级兼容。
- 设计换成标准 Material 3，不继承旧项目的 Live Circuit / Expressive 视觉语言。
- 用 AVD 做实现验收。模拟器没有真实计步传感器，真机行为必须明确列为未验证。
- rebuild worktree 只作验证，不直接发版；通过验证的改动另起 integration 分支开 PR，未授权不 merge、不 tag、不 release。

这套流水线真正有价值的地方，是把一次大交付拆成可以停下来的交接点，并且每个交接点都有产物。

## 全流程总览

| 阶段     | owner                          | 这次留下的产物                         | 门禁                 |
| -------- | ------------------------------ | -------------------------------------- | -------------------- |
| 需求分解 | `feature-breakdown`            | F1–F12、UI/代码交接视图、追踪矩阵      | 拆解先给人看         |
| UI 路由  | `design-router`                | Android/Compose、标准 M3、OA 呈现      | 只路由，不改文件     |
| 规范映射 | `m3-platform-adapt`            | role → token → Compose 表达 → 验证     | 映射批准后落地       |
| 设计画布 | `open-artifact-design-quality` | OA v2 三页画布、亮暗快照               | check + 每页一次快照 |
| 视觉验证 | `visual-qa`                    | 对比度数值、DOM 量测、证据类别         | 只读报告             |
| 架构计划 | `plan-weave`                   | 6 任务、12 块、依赖和 review gate      | 计划先批准           |
| 实现     | `design-to-code` + 编码 agent  | 领域层、运行时、Compose UI、测试       | 不自行 commit        |
| 验收     | OA `verify`                    | approved/actual 图、claim、notVerified | verdict 由人写       |
| 记录     | 过程日志 + 博客                | 失败、返工、命令、改进建议             | 最终统一 review      |

OA 的会话桥接和安装方法见 [把 Open Artifact 接进 Alma](/Integrate-Open-Artifact-with-Alma/)。这里重点放在真实项目怎么跑。

## 先把需求拆成能验收的 F-ID

口述需求只说“从零重建 SportEditor”是不够的。第一步先把它拆成可独立演示和验收的行为。

**实战提示词：**

```text
按 feature-breakdown 分解：
- 重建完整 Android 模块，不只是管理端 UI
- 四个目标独立配置，四种模式，微信无固定
- 每日上限、抖动、跨天、重启、迁移都要有测试
- Remote Preferences 在线同步，离线 dirty 后重连
- Compose 标准 M3，亮暗成对，48dp 与窄屏可达
- 保持应用身份与配置 key，验证升级兼容
- 留存 OA 验收证据和实战文章
```

拆解后得到 12 个稳定 ID：

| F-ID | 原子功能           |
| ---- | ------------------ |
| F1   | 模块激活与框架连接 |
| F2   | 四目标独立配置     |
| F3   | 四种步数转换模式   |
| F4   | 每日预算与跨天     |
| F5   | 持久化与重启恢复   |
| F6   | 实时配置同步       |
| F7   | 首页配置体验       |
| F8   | 主题与基础设置     |
| F9   | 最小诊断           |
| F10  | 可访问与自适应呈现 |
| F11  | 升级身份兼容       |
| F12  | 验收与过程留痕     |

**实际输出摘录：**

```text
拆解结果：12 个原子功能，F1–F12
UI 交接视图：首页 / 设置 / 诊断 / 连接面板 / 确认弹窗
代码交接视图：app scaffold / domain / runtime / ui / tests / acceptance
Traceability：F-ID ↔ screen ↔ component ↔ test ↔ task
门禁：拆解先展示，用户批准后写入 docs/product/feature-breakdown.md
```

这一步最有价值的是把“看起来都懂”的需求写成 given-when-then。例如 AUTO 不是“自动加 N”，而是回调序列 `0/N/2N…`；ADD 的偏移每天只加一次；每日上限限制的是当日新增，不是传感器绝对计数。后面两次领域层返工，都是因为这些边界一开始只写在文档里，没有写成能跑的测试。

## 设计路由与 M3 映射

UI 请求先走 `design-router`。这次平台明确是 Android + Jetpack Compose，所以基线是 Material Design 3，呈现只走 Open Artifact。旧版本有两份 SportEditor 画布：一份深色蓝控制台，一份随壁纸的石板工单。它们被当作反参考，而不是继续沿用。

映射门要回答的问题很朴素：role 叫什么，项目 token 叫什么，Compose 怎么表达，怎么验证。

**实战提示词：**

```text
按 m3-platform-adapt 做 Android/Compose 映射：
- 标准 M3，不用 Expressive
- 亮暗分别映射，不反相
- 动态色 API 31+，低版本用静态方案
- 设置说明与父标签左边缘对齐，相邻分组单分隔线
- 48dp、可见焦点、状态不只靠颜色
- 先给映射表，批准后再做画布
```

批准后的映射里，页面读的是 `MaterialTheme.colorScheme` / `typography` / `shapes`，静态色值只存在于主题文件。组件里出现的 raw hex 或随手写的 `sp` 一律算漂移。

**实际输出摘录：**

```text
owner: design-router → m3-platform-adapt → open-artifact-design-quality
platform: Android / Jetpack Compose
baseline: standard Material 3, no Expressive
theme: light/dark independent role mapping
exception: compact + fontScale > 1.2 uses short strings and compact type roles
gate: mapping table approved before OA canvas creation
```

这里也发现一个流程问题：本机有一个 M3 design-system artifact，但它没有 README 和 tokens，实际上无法安装。设计画布不能假装装了它，只能使用已批准的映射表作为真源。

## OA 画布与视觉验证

设计稿是一个 OA design artifact，三个 page：

- 移动端：首页浅色、首页深色、异常状态、连接面板、设置亮暗、诊断亮暗。
- 自适应：600dp 以上 NavigationRail，840dp 以上 list-detail。
- 系统：亮暗 role、字阶、形状、组件状态、可见焦点、减少动画。

**实战提示词：**

```text
按 open-artifact-design-quality 创建 OA design：
- 12 块 artboard，分成移动端 / 自适应 / 系统三页
- 只用批准的 M3 映射，不继承旧 Live Circuit
- 亮暗关键屏成对交付，颜色分别映射
- check 通过后每页只取一次 snapshot，只修一轮
```

**实际输出摘录：**

```text
OA artifact: art_0mx2lann72749e83ce37b3267
pages: 3 / artboards: 12 / snapshots: 3
visual-qa contrast:
  light body 16.29:1, secondary 8.21:1
  dark body 14.95:1, secondary 10.22:1
DOM finding: numeric input body 26px under a 56px non-clickable container
fix: input body 54px, no second snapshot
```

交付规则很硬：`check` 通过后，每页只取一次 snapshot，只检查裁切、首屏空白和颜色丢失，不陷入无限验证。视觉 QA 再补数字：亮色正文 16.29:1、次级 8.21:1；深色正文 14.95:1、次级 10.22:1；控件边界按 ≥3:1 算。

DOM 量测发现数值输入框本体只有 26px，虽然外层容器有 56px，但容器不可点击。这类问题截图不一定看得出来。修法很克制：把输入框本体改成 54px，不再重取快照。

## 用 plan-weave 管理长任务

需求批准后，不要直接开写。用 `plan-weave` 把工作拆成有依赖的任务图：

**实战提示词：**

```text
按 plan-weave 建计划：
- T1 工程骨架与身份契约
- T2 纯 Kotlin 领域层
- T3 Xposed 运行时与设置同步
- T4 Compose M3 UI
- T5 AVD 与验收证据
- T6 过程日志与博客
- 每步先 RED，再 GREEN，最后跑完整门禁
- 实现块与审查块分开，review 不修代码
```

计划落在 `.alma/plan/`，共 6 个任务、12 个块。认领一个块，做完提交报告，review 通过才进入下一块。这样即使中途被截断，也不会丢掉“做到哪、为什么这么做”。

**实际输出摘录：**

```text
Plan: SportEditor M3 rebuild
blocks: 12 / owners: developer + evaluator
T1 scaffold: passed, 12 tests
T2 domain: passed after 2 rework cycles, 78 tests
T3 runtime: passed after 1 rework cycle, 116 tests
T4 UI: passed after 1 rework cycle, 147 tests at gate
T5 evidence: passed after 2 ledger-only rework cycles, final 148 tests
T6 record/blog: passed after 1 record-only rework cycle
```

## 真实返工：领域层两轮都没一次过

**实战提示词：**

```text
按 TDD 审查领域层：
- 用用户给的验收条件先写 RED 测试
- 覆盖 legacy fixed value、AUTO 序号、NaN/Inf、禁用态、重复归一化
- 只做让测试变绿的最小改动
- review agent 只读，返回 needs_changes 和证据，不直接改代码
- 修复后重跑完整门禁，报告测试数量变化
```

T2 是最容易被“测试看起来绿了”骗过去的阶段。第一轮审查直接指出五个问题：

- 微信旧固定配置迁移时丢掉原数值。
- AUTO 对重复 raw 回调没有推进序号。
- NaN 被当作合法 0，后续会重复计步。
- 禁用态仍改写 raw，重新启用会倒退。
- schema 迁移后 AUTO 序号从 0 重新开始。

修完后第二轮又抓到两个更隐蔽的问题：非零 `autoCount` 迁移后仍被重置；微信迁移值在持久化重载后又被裁回 10000。最后用可序列化的 `legacyFixedValue` marker 解决，并让显式用户编辑清除这个例外。领域测试从 60 个增加到 78 个。

**实际输出摘录：**

```text
T2 review 1: needs_changes
- WeChat fixed value lost after migration
- AUTO repeated raw did not advance index
- NaN treated as valid raw and double-counted
- disabled state still rewrote raw and rewind after re-enable
- schema migration reset AUTO index to 0

T2 review 2: needs_changes
- non-zero autoCount reset after migration
- WeChat legacy value reclamped after reload

T2 final: passed, 78 tests, legacyFixedValue marker persisted
```

这个阶段的经验很简单：**升级兼容不能只测新逻辑，必须和历史行为对照**。尤其是“持久化 → 重载 → 再归一化”这种链路，单次调用测试很容易漏。

## 真实返工：框架死亡竞态

**实战提示词：**

```text
审查 runtime 的 bind/died 竞态：
- 找到 generation 检查与 snapshot 发布之间的窗口
- 注入 died / stale remote / stale failure
- 断言 stale callback 不能重新发布 connected
- 校验与发布必须在同一锁临界区
- 修复后补充确定性测试，而不是增加等待时间
```

T3 的运行时审查用确定性注入复现了一个并发问题：框架 `died()` 如果插在 generation 检查之后、snapshot 发布之前，旧 Binder 结果会把已经断开的连接重新发布成 connected，stale remote 也就复活了。

修法是把 identity 读取、generation 校验、成功/失败发布放进和 `bind/died` 相同的锁临界区，并加两条测试：一条注入 stale remote，一条注入 stale failure。到这里运行时测试达到 116 个。

**实际输出摘录：**

```text
T3 review 1: needs_changes
- died() injected after generation check revived stale remote
- failure callback could publish connected after generation changed

Fix: shared monitor for generation + identity + snapshot publication
Tests: stale remote blocked, stale failure blocked
T3 final: passed, 116 tests
```

这类 bug 靠 happy-path 测试基本抓不到，必须把“事件插在中间”做成可重复的测试。

## 设计落地与 UI 审查

**实战提示词：**

```text
按 design-to-code 落地 OA v2：
- 源是真源：批准的 M3 映射 + OA v2，不用历史 Live Circuit
- 文件按职责拆开：theme / navigation / home / settings / diagnostics
- 每个界面补齐状态、语义与测试 tag
- 48dp 触控、窄屏、IME、空日志、减少动画都要有测试
- review 只给结论和证据，不直接改代码
```

`design-to-code` 的门要求先确认源：批准过的 OA v2 和 M3 映射，而不是仓库里那份已经标成历史的 Live Circuit 规格。

实现阶段留下：

- `Color/Type/Shapes/Theme`：标准 M3 role，亮暗独立，动态色 API 31+。
- 首页四目标列表、就地编辑、连接面板、设置、诊断。
- Compact NavigationBar，600dp+ NavigationRail，840dp+ list-detail。
- 微信隐藏固定模式，非法值回滚，单目标重置确认。
- 日志搜索、筛选、空态、无匹配、复制/分享、清空确认。
- 减少动画时直接走安装状态刷新，不进入“检测中”瞬态。

UI 审查也不是一次过。先抓到减少动画的瞬态问题，又要求补 411dp/1.3x、IME action、空日志禁用态证据。补完后 T4 门禁是 147 个测试全绿；T5 又补了 retry 常驻回归，最终总数到 148。

**实际输出摘录：**

```text
T4 review: needs_changes
- reduced motion still showed checking transient
- missing 411dp/1.3x and IME evidence
- empty-log copy/share buttons lacked disabled-state proof

Fix: direct install-state refresh under reduced motion
Test tags added: connection_done, connection_retry
T4 gate: 18 suites / 147 tests / 0 failures
Final rebuild gate: 18 suites / 148 tests / 0 failures
```

真正有意思的是后面的 AVD 阶段。

## AVD 发现 Robolectric 没发现的问题

**实战提示词：**

```text
用 AVD 做实现验收：
- 启动 API 34 arm64-v8a 模拟器，记录 px / density / fontScale
- 安装 debug APK，启动首页、设置、诊断并截图
- 用 uiautomator dump 断言关键文案存在
- 检查 logcat 中 app 相关 FATAL / ANR / crash
- 只把模拟器能证明的内容写成结论，Hook 行为另列 notVerified
```

单测里有一个 320dp、2x 字号的可达性测试，它通过得很稳。但 AVD 设成 320×640 像素、density 320、font_scale 1.3 后，首页变成：标题竖排，连接条长文案被挤出，目标计数换行。

也就是说，语义可达不等于视觉成立。

修法是给窄窗+大字号做专门的紧凑表达：

- 首页标题用短文案“运动”，并限制单行。
- 连接条用“未连接 / 本机暂存”两行短文案。
- 目标计数用“0/4”。
- 顶栏冗余操作在极大字号下隐藏，设置仍可从底部导航进入。

复拍后截图才进入 verify。这个过程被完整写进验收台账：不是“我测了 320dp”，而是说明 AVD 实际配置和截图来源。

验收命令是：

```bash
./gradlew :spotlessApply :spotlessCheck :app:lintDebug \
  :app:testDebugUnitTest :app:assembleDebug :app:assembleRelease \
  --no-daemon --console=plain
```

结果：`BUILD SUCCESSFUL in 34s`，18 个套件、148 个测试、0 failures / 0 errors / 0 skipped。debug 和 release APK 都生成，并把 sha256 写进台账。

**实际输出摘录：**

```text
AVD: 320x640 px, density 320, fontScale 1.3
Robolectric: 320dp/2x passed
AVD finding: vertical title, wrapped connection strip, wrapped target count
Fix: short title / short connection strip / compact target count
Recapture: narrow-screen screenshot added to verify c7

Gradle gate: BUILD SUCCESSFUL in 34s
suites=18 tests=148 failures=0 errors=0 skipped=0
APK sha256 recorded for debug and release
```

## verify 台账：证据不是形容词

**实战提示词：**

```text
按 verify 类型建立验收台账：
- 前提：已有 build / test / 截图，不提前建空台账
- approved 与 actual 图分开，每主题各一张，写 source + sha256
- claim 的 output 必须是逐字 stdout，派生统计放到 observed
- result 由 agent 写，verdict / reviewer / verdictAt 留空
- 无法验证的内容写进 notVerified 并给具体原因
- 评审只针对被驳回的 claim 修，不改 id、hash 和 verdict
```

`verify` 类型最适合“实现已经出来了，需要人判定”的阶段。它不适合在编码前空建一堆 claim——类型自己的说明就写了：没有 built result 时不要用。

这次台账里有 6 张图：批准的浅色/深色、实现的浅色/深色、窄屏、诊断日志。每张都写清 source 和真实 sha256。9 条 claim 的 `command` 是实际命令，`output` 是逐字输出，`result` 由 agent 按证据写，`verdict` 全部留空等人判定。

证据类别也不混：

- OA design snapshot 是设计稿证据。
- AVD screenshot 是实现验收证据，不冒充设计稿。
- contrast.py 和 DOM 量测只是数字补充。
- 没有真实 Hook 的部分进 `notVerified`，写清原因。

台账自己也被审了两轮。第一轮抓到测试计数来自 XML 派生、却写在 Gradle stdout 里；第二轮抓到 320px 被写成 320dp、`output` 混入人工叙述、`oa` 简写在本机不可执行。这些都是证据链问题，不是代码问题。最后一轮只改 `content.json`，没有动图片、hash、claim id、result 或 verdict。

**实际输出摘录：**

```text
verify artifact: art_0mx2vdrccd53621a6ffbc4735
types check verify: 0 errors / 0 warnings
views: 6 / claims: 9 / notVerified: 6
all verdict / verdictNote / verdictAt / reviewer: empty

review 1: derived test count placed in Gradle stdout output
review 2: 320px written as 320dp, output mixed with narrative, undefined oa alias
final: content.json corrected only; images, hashes, claim ids, results, verdicts untouched
```

## 从 rebuild 回到 main：实战中的第二次决策

rebuild 跑通后，不能把整个 worktree 直接覆盖 main。原因很实际：main 有更新检查、英文界面、真实启动器图标、诊断抓取等级、日志节流、`revalidateService()`，还有发布工作流和 Xposed 元数据。rebuild 是验证场，不是发布分支。

**实战提示词：**

```text
对比 SportEditor-rebuild 与 origin/main：
- 只读对比，不切分支、不 commit
- 按领域/运行时/UI 工程分两条并行审查
- 列出 rebuild 优点、main 必须保留项、不可照搬项
- 从最新 origin/main 新建 integration worktree
- 按逻辑移植，不整包替换，不删 main 既有能力
- 每个模块补回归测试，统一跑 format/lint/test/assemble
- 完成后只开 PR，不 merge
```

**实际输出摘录：**

```text
origin/main: b013f94
integration branch: integrate/rebuild-advantages
worktree: ../SportEditor-integrate

absorbed:
- strict DailyState validation and failure-closed decoding
- StepTransformer regressions for NaN, disabled, duplicate raw and AUTO index
- legacy fixed-value marker and reliable settings writes
- framework generation + identity guard and hook installation reports

preserved:
- UpdateChecker / AppLanguage / launcher assets
- Diagnostics capture level and full report
- StepLogSampler and revalidateService
- release workflow, proguard rules, Xposed metadata

gate: 19 suites / 143 tests / 0 failures / 0 errors / 0 skipped
AVD: home / settings / diagnostics captured, no app crash
PR: #47, base main, OPEN, not merged
```

这次的关键结论是：**rebuild 的完整重写适合证明方向，回 main 时只搬经过验证的优点**。全量替换会把已经上线的能力一起冲掉。

## worktree 在后续项目里怎么处理

`worktree` 不是“新开一个 repo”，而是同一个 repo 的多个工作目录。后面遇到 rebuild、迁移实验、并行验证，我建议固定这样处理：

```bash
git fetch origin --prune
git -C <repo> worktree add -b <branch> ../<worktree-name> origin/main

# 证明它属于同一个 repo
git -C <worktree-name> worktree list --porcelain
git -C <worktree-name> rev-parse --git-common-dir
```

具体规则：

- rebuild worktree 只做验证，保留失败和 diff，不直接发版。
- 要回主分支时，从**最新** `origin/main` 再开 integration worktree，不在旧 rebuild 基线上滚。
- 多 agent 并行时按路径划分所有权，Gradle 串行跑，review agent 只读。
- 过程数据写进文章或主仓库 docs，不能只留在可丢弃 worktree。
- 未授权不 commit / push / merge；这次 PR #47 是用户明确要求后才开的。

## 这套流程的改进点

真实跑完一遍后，我认为原流程有九处值得调整：

1. **verify 后移**。需求阶段用普通文档记验收项，OA verify 在第一个可运行版本之后建。
2. **迁移测试要对历史**。legacy 状态、重载、重复归一化要做成对照测试。
3. **并发要注入事件**。generation 竞态要把回调插入临界点。
4. **单测不能替代 AVD 视觉**。至少保留一张真实渲染的窄屏截图。
5. **实现文档要写真实边界**。只去掉循环指示器，就不要写“所有动效终态化”。
6. **证据文本四类分离**。`command` 可执行，`output` 逐字 stdout，`observed` 放派生统计，`note` 放人工判断。
7. **亮暗裁图要独立 hash**。同一 page snapshot 可以裁出亮暗 approved 图，但要写 `OA snapshot crop` 并对裁图算 hash。
8. **worktree 拓扑是一等元数据**。repo、worktree path、branch、base commit、`--git-common-dir` 都要写，避免把 worktree 说成新 repo。
9. **大 UI 实现要拆块**。theme/navigation、home/connection、settings/diagnostics、adaptive/tests 分开，review 只读。

这些改进后来同步到了 personal skills 和 OA `verify` type，并推送到 [alma-open-artifact-skills](https://github.com/gythialy/alma-open-artifact-skills)。外部 skill 没改；流程问题先写进过程日志，涉及 skill 的改动另外批准。

## 这次没有验证什么

诚实边界比“全绿”更重要：

- 没有 root/LSPosed 框架，模块识别和 Hook 安装未验证。
- 模拟器没有真实计步传感器，真实步数改写和跨天行为未验证。
- 没有真机两天测试、微信/支付宝账号内效果、设备重启持久化。
- 没有生产签名一致性、TalkBack、真实 IME 遮挡、动态取色壁纸种子、折叠屏铰链。
- GitHub Actions、CodeQL、Pages 未远程触发，本地跑了等价的构建命令。
- integration PR 的 AVD 同样没有 LSPosed，未验证 Hook 安装、目标进程行为和真实计步改写。

这些都在 verify 的 `notVerified` 里逐条写了原因。

## 小结

这套流水线的重点不是 skill 数量，而是每次交接都留下能被别人复核的东西：需求有 F-ID，设计有 OA snapshot，架构有 plan，实现有测试和 diff，验收有原始命令输出和真实图片，失败也有记录。

SportEditor 这次最有意思的收获，恰恰不是“一次跑通”，而是两轮领域返工、一次并发竞态、一次 AVD 视觉问题、两轮证据链纠正，以及把 rebuild 的优点保守吸回 main。把它们写下来，下次才不会靠聊天记录回忆。

## 附录 A：完整 F-ID 验收契约

正文只列出了 F-ID 名称。这里保留 `docs/product/feature-breakdown.md` 的验收契约，避免 worktree 清掉后只剩标题。

| F-ID                   | 输入 / 触发                                   | 行为与输出                                                              | 验收条件                                                                                            | 非 happy path                                     |
| ---------------------- | --------------------------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| F1 模块激活与框架连接  | 安装 APK、启用模块、选择 scope、启动目标进程  | 检测 libxposed 服务与 API，支持时安装 Hook，输出可诊断的连接状态        | API 101/102 + 正确 scope 时启动目标进程可安装；服务不可用时本地配置仍可编辑且 UI 解释原因           | 缺框架、API 不兼容、空 scope、Hook 安装失败       |
| F2 四目标独立配置      | 微信/支付宝/QQ/微博的启用、模式、数值、上限   | 独立校验、持久化、恢复；微信无固定模式并迁移 legacy 值                  | 编辑一个目标只影响该目标；非法值 clamp；reset 只作用当前目标                                        | 未安装、空输入、越界、legacy schema、微信旧固定值 |
| F3 四种步数转换模式    | raw counter/detector 事件 + 当前模式          | multiply / add / auto / fixed；微信禁用 fixed；输出连续 reported 与摘要 | AUTO 按 `0/N/2N…`；ADD 偏移每天只加一次；边界输入符合契约                                           | 传感器回退、计数溢出、重复事件、非法模式          |
| F4 每日预算与跨天      | 本地日期、基准上限、真实 step delta           | 稳定 0–100 抖动、限制日增长、跨午夜延续绝对计数并重置日增长             | 同日多次计算抖动稳定；跨天后 reported 连续；降低上限不回退                                          | 午夜、时区跳变、降低上限、接近溢出                |
| F5 持久化与重启恢复    | 目标私有 daily state、重启标记、legacy schema | 持久化 baseline/budget/progress；进程或设备重启后恢复；迁移旧状态       | 已有 progress 时重启不出现整日跳跃；legacy 首次使用迁移                                             | 存储损坏、目标数据被清、传感器 baseline 重置      |
| F6 实时配置同步        | 管理端编辑 + LSPosed Remote Preferences       | 在线实时同步；离线保留本地副本；重连只同步 dirty targets                | 在线编辑无需重启目标进程即生效；离线编辑不覆盖未改动的远端值                                        | 重连竞态、远端不可写、外部配置变更                |
| F7 首页配置体验        | 连接状态 + 四目标配置                         | 目标列表、模式/数值/上限编辑、预设、单目标重置                          | 320dp/411dp + 1.3x 字号不裁切；触控 ≥48dp；非法值回滚                                               | 未连接、未安装、空配置、长数值、IME 遮挡          |
| F8 主题与基础设置      | 系统/亮/暗主题选择                            | 标准 M3 语义主题；动态色；减少动画                                      | 亮暗和动态色开关下状态可读；颜色角色不反相；减少动画去掉循环效果                                    | Android <12、高对比系统设置、大字号               |
| F9 最小诊断            | 环境、目标状态、raw→reported、错误日志        | 展示计算摘要、复制/分享报告、校验跨进程 log token                       | 摘要与 Hook 结果一致；非法 token 被拒绝；空日志和长日志可用                                         | 无日志、未连接、超长消息、截断分享                |
| F10 可访问与自适应呈现 | 不同窗口、字体缩放、动画设置                  | 单一左边缘、分组单分隔线、非颜色状态、键盘可达                          | 320/411dp、亮暗、1.3x 字号下主操作和状态可用；正文 ≥4.5:1，控件边界 ≥3:1                            | 极窄窗口、横向输入、系统最大字号                  |
| F11 升级身份兼容       | 既有 `applicationId`、稳定 key、legacy state  | 保持模块身份与 key，迁移旧数据，提高 versionCode                        | 覆盖安装后设置保留；默认关闭语义不变                                                                | legacy schema、签名不一致、目标私有状态迁移       |
| F12 验收与过程留痕     | 需求、设计、代码、命令、原始输出              | 建 OA verify claim；记录判定、失败与返工；写实战文章                    | 结论有 command/output；agent 不写 verdict；设备未验证项进 `notVerified`；文章追踪 F-ID 到实现与证据 | 工具失败、AVD 限制、缺设备、缺截图                |

UI 交接视图覆盖首页、连接面板、设置、诊断四类屏幕；代码交接视图覆盖 scaffold/metadata、配置模型、步数引擎、daily state、Xposed runtime、Compose UI、证据与文档七类模块。P1 明确排除英文、更新检查、微信分身 #37、隐藏图标 #42、平板双栏和完整品牌动效。

## 附录 B：M3 实现规格

设计真源是 `open-artifact://artifact/art_0mx2lann72749e83ce37b3267`，本附录保留 Compose 实现态规格。

**方向**

- 标准 Material 3，无 Expressive、Live Circuit、发光、渐变、morph 或循环动效。
- 浅色优先，亮暗独立静态角色；Android 12+ 可在设置中启用系统动态取色。
- 首页只保留一个决策轴：目标列表 → 当前规则 → 就地编辑。
- 界面固定简体中文，不提供更新检查。

**颜色 token**

| Role                                  | Light                             | Dark                              |
| ------------------------------------- | --------------------------------- | --------------------------------- |
| primary / onPrimary                   | `#006C4C` / `#FFFFFF`             | `#7EDCB2` / `#00382A`             |
| primaryContainer / onPrimaryContainer | `#CFF2E1` / `#00382A`             | `#244C3A` / `#A9F0CC`             |
| secondary / secondaryContainer        | `#4D6357` / `#D0E8D9`             | `#B3CCBC` / `#364B40`             |
| surface                               | `#F7FAF7`                         | `#101512`                         |
| surfaceContainerLowest / Low          | `#FFFFFF` / `#F1F5F2`             | `#0B100D` / `#1A211D`             |
| surfaceContainer / High / Highest     | `#EAF0EC` / `#E4EBE6` / `#DEE6E0` | `#222B25` / `#2C362F` / `#374139` |
| onSurface / onSurfaceVariant          | `#1A1C1B` / `#414F47`             | `#E2E9E4` / `#B7C4BB`             |
| outline / outlineVariant              | `#6F7D74` / `#C5D0C9`             | `#84938A` / `#3D4941`             |
| error / onError                       | `#BA1A1A` / `#FFFFFF`             | `#FFB4AB` / `#690005`             |
| errorContainer / onErrorContainer     | `#FFDAD6` / `#410002`             | `#93000A` / `#FFDAD6`             |

动态取色只替换主题输入，不改变组件语义。API 30 及以下隐藏动态取色开关。

**类型、形状与 IA**

- 屏幕标题 Headline Small；分区/目标 Title Medium；正文 Body Large；控件/元数据 Label Large；诊断读数用系统等宽字体。
- 列表/卡片 12dp、字段 4dp、筛选标签 8dp、按钮/分段 20dp、sheet/dialog 28dp；页面水平内边距 16dp，组间距 24dp，组内 8/12/16dp。
- `MainActivity` + `SportEditorAppScreen` 持有首页、诊断、设置三个目的地。
- <600dp 用 `NavigationBar`，≥600dp 用 `NavigationRail`，不同时显示；首页与诊断在 ≥840dp 用 list-detail。
- 首页平铺目标列表，不把每个目标做成独立卡片；启用开关与展开/选择分开。
- 连接详情用 `ModalBottomSheet`；模式选择用 `SingleChoiceSegmentedButtonRow`；重置与清空用 `AlertDialog` 确认。

**状态与边界**

- 四目标顺序固定：微信、支付宝、QQ、微博，默认关闭。切换目的地、窗口尺寸变化、Activity 重建保留当前目标与草稿。
- 微信只显示倍率/增加/自动；其他目标另有固定。倍率 1–10,000，其他模式 1–9,999,999；非法值保留输入、显示错误、保留上次有效配置。
- 连接面板展示真实框架名、版本、API、scope、安装状态与错误，并解释首次启用/更新后需强停重开目标应用。
- 设置说明与父标签共用左边缘；相邻分组只在下一组顶部画一条 divider。
- 减少动画时隐藏显式循环检测指示器，其余交互沿用标准 M3 组件与系统 `ANIMATOR_DURATION_SCALE`。
- 字阶例外：Compact 且 fontScale >1.2 时，首页标题改短文案并降为 `labelLarge`，连接条与目标计数用短文案与 `labelMedium`；其他窗口仅在 >1.5 时降到 `titleMedium`。
- 例外数：0。验证边界：Robolectric 固定 `@Config(sdk = [34])`，但 TalkBack、动态取色、折屏铰链、真实 IME 和最终 2x 视觉仍需 AVD/真机。

## 附录 C：过程日志补充

Baseline：`rebuild/mvp` 从 `origin/main` 的 `8da3f34` 建立，原工作区不动。批准的范围是完整模块核心 MVP、标准 M3、自动测试 + AVD、保留应用身份与稳定 key。

| 阶段           | Owner                                 | 实际输入                                 | Gate                             |
| -------------- | ------------------------------------- | ---------------------------------------- | -------------------------------- |
| 范围决策       | 主 agent + 用户                       | 范围、设计方向、验证深度、身份约束回答   | 写文件前确认                     |
| 需求分解       | `feature-breakdown`                   | 用户描述 + README/user guide/design spec | 拆解先展示                       |
| UI 路由 / 映射 | `design-router` → `m3-platform-adapt` | UI 交接视图、OA v2、`m3.css`             | 映射批准                         |
| 设计画布       | `open-artifact-design-quality`        | 五格简报、映射表、旧画布                 | 每页一次快照                     |
| 视觉验证       | `visual-qa`                           | OA snapshot、`m3.css`、DOM 量测          | 只读报告                         |
| 架构           | `plan-weave`                          | 代码交接视图、F-ID 验收                  | 实现前注册计划                   |
| T1–T4 实现     | `developer` agent                     | 工作包与上游报告                         | RED → GREEN → 完整门禁 → review  |
| T1–T6 审查     | `evaluator` agent                     | 报告、diff、命令输出                     | passed / needs_changes，不改代码 |
| T5 证据        | 主 agent + `verify`                   | 最终构建、AVD 截图、OA approved 图       | 真实 hash、逐字输出、空 verdict  |
| T6 记录        | 主 agent                              | plan 报告、OA artifact、git 状态         | journal + article review         |

六项关键返工：

1. T2 迁移语义：微信固定值丢失、AUTO 重复 raw 不前进、NaN 双计、禁用后回卷、schema 迁移重置 AUTO；二轮又抓到非零 `autoCount` 重置与重载后再 clamp。用可序列化 `legacyFixedValue` 修复，78 tests。
2. T3 框架竞态：`died()` 插在 generation 检查与发布之间会复活 stale remote；改为同锁校验发布，116 tests。
3. T4 执行上限：两轮实现 agent 撞到 step limit；沿已有 diff 续做，不重开。T4 gate 147 tests，T5 retry regression 后 148。
4. T4 减少动画：review 发现检测瞬态；改为直接刷新安装状态，并留永久回归测试。
5. T5 AVD 视觉：Robolectric 过 320dp/2x，但 AVD 320×640 px / density 320 / fontScale 1.3 下标题竖排；用短文案和紧凑 role 修复后重拍。
6. T5 证据链：两轮 reject 非逐字输出、叙述混入 `output`、320px/320dp 混写、不可执行的 `oa` 简写；只改 `content.json`，不动图片、hash、claim id、result、verdict。

最终构建与产物：

```text
./gradlew :spotlessApply :spotlessCheck :app:lintDebug \
  :app:testDebugUnitTest :app:assembleDebug :app:assembleRelease \
  --no-daemon --console=plain

BUILD SUCCESSFUL in 34s
suites=18 tests=148 failures=0 errors=0 skipped=0

debug apk sha256:   1802cfdd75725a4db5387abd807709fcd98fdd8acebc60d0bdcdb95761c66e26
release apk sha256: 20ce7e42250ab6b9f72a5754d27e7778cc54b0ed0eacd6cf02d750f5716f17e3
OA verify:          6 views / 9 claims / 6 notVerified / 0 verdicts
```

未验证边界：LSPosed/Vector 识别与 Hook 安装、真实计步改写、跨天与两天真机运行、目标账号视图、TalkBack、真实 IME、动态取色壁纸种子、折叠铰链、生产签名一致性、远程 CI。

## 可复用提示词模板

下面这些模板按这次实战抽象，替换项目名、平台、基线和验收项就能复用。不要一次塞进所有阶段，按顺序逐门执行。

### 模板 A：需求分解

```text
按 feature-breakdown 分解 <项目>：
- 目标：<一句话说明要交付什么>
- 范围：MVP 包含 <能力列表>；不包含 <明确排除项>
- 约束：保持 <身份 / 兼容 / 平台> 不变
- 验收：<可独立演示的行为列表>
- 输出：原子功能 F-ID、given/when/then、UI 交接视图、代码交接视图、追踪矩阵
- 门禁：先展示拆解，我批准后再写 docs/product/feature-breakdown.md
```

### 模板 B：设计与平台映射

```text
按 design-router → m3-platform-adapt：
- 平台：<Android Compose / web / MyGo / MkDocs>
- 基线：Material Design 3；如不用 M3，说明原因
- 参考：<已批准参考或反参考>，不要继承旧视觉语言
- 输出：role → token → 平台表达 → 验证方法
- 亮暗：分别映射，不反相；记录例外与原因
- 门禁：先给映射表，我批准后再做 OA 画布
```

### 模板 C：OA 画布与视觉验证

```text
按 open-artifact-design-quality 创建 OA design：
- 画板：<页面清单与状态>
- 亮暗：关键屏成对交付
- 来源：批准的映射表；借用的结构/比例写清来源
- 快照：check 通过后每页一次，只修一轮
- 视觉验证：visual-qa 给数字与证据类别，DOM/contrast 只作补充
```

### 模板 D：计划与并行实现

```text
按 plan-weave 建计划：
- 任务：<按可独立验收的切片列出>
- 每块：RED → GREEN → 完整门禁 → review
- owner：实现 agent 与 review agent 分开
- review：只读，返回 decision + evidence，不写 plan verdict
- 并行：多 agent 按路径划分所有权，Gradle 串行执行
```

### 模板 E：返工与竞态测试

```text
针对 <失败项> 做最小修复：
- 给出问题证据和复现命令
- 补 RED 测试：legacy / invalid / disabled / interleaving 中适用的项
- 修复只覆盖被驳回的 claim 或 review finding
- 重跑完整门禁，报告测试数量变化
- 不改 id、hash、verdict，不扩大改动范围
```

### 模板 F：验收台账

```text
按 verify 建立验收台账：
- 前提：已有 build / test / 截图
- views：approved 与 actual 分开，每主题各一张，写 source + sha256
- claims：command 可执行，output 逐字 stdout，observed 放派生统计
- result：agent 写；verdict / reviewer / verdictAt / verdictNote 留空
- notVerified：写具体原因，不把未验证项伪装成 pass
- 收到 review 后：只修被驳回的 claim，重新取受影响截图与 hash
```

### 模板 G：worktree 实验与回主分支

```text
基于 <repo> 的 git worktree：
- 先 fetch，从最新 origin/<default-branch> 建 worktree
- rebuild 分支只验证，不直接发版
- 记录 repo / worktree path / branch / base / --git-common-dir
- 回主分支时另起 integration 分支，只移植通过验证的优点
- 保留主线已有能力，不整包替换
- 完成后开 PR；未授权不 merge / tag / release
```

最后一件事：模板只是入口，真正的价值还是输出——F-ID、映射表、snapshot、plan 状态、原始 stdout、截图 hash、返工原因和 PR。没有这些，提示词再漂亮也只是聊天记录。
