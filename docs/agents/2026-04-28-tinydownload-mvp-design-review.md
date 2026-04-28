# Plan Review: TinyDownload MVP 设计文档
**Plan File**: docs/agents/2026-04-28-tinydownload-mvp-design.md
**Reviewer**: Codex

---
## Round 1 — 2026-04-28
### Overall Assessment
这份文档把产品边界和 UI 目标讲清楚了，但工程落地层面缺了几个会直接阻断发布的硬问题：许可证合规、sidecar 安全边界、Windows 分发可行性。当前版本更像方向性草案，不是可执行的“设计冻结”文档。若按现状开工，后期返工成本会很高。
**Rating**: 4.5/10

### Issues
#### Issue 1 (Critical): aria2 许可证与商业分发合规未闭环
**Location**: `3. 技术栈`（“下载引擎 aria2”）、`10. 待办`（仅写“准备 aria2 各平台二进制下载链接”）
文档把 aria2 当成可直接打包的技术组件，但没有任何 GPL 合规策略（源码提供、许可证文本随包、修改说明、分发义务边界）。这不是“后续再补”的小事，而是上线阻断项。
**Suggestion**: 在设计文档新增“License & Distribution”章节，明确：1) 目标分发模式（闭源/开源）；2) aria2 分发义务清单；3) 安装包内 NOTICE/COPYING 放置方案；4) CI 校验（缺许可证文件则构建失败）；5) 若无法满足义务则切换引擎或调整产品分发策略。

#### Issue 2 (Critical): RPC token 安全模型过于粗糙，存在本地提权/滥用窗口
**Location**: `4. 架构概览`（`--rpc-secret=<random-token>` + `localhost:6800`）
只写“random-token”不等于安全设计。缺少 token 生成、存储、生命周期、日志脱敏、进程间暴露控制、端口绑定策略等细节。任何本机恶意进程若拿到 token，即可接管下载任务。
**Suggestion**: 明确安全契约：1) token 启动时内存生成且仅存在 Rust 进程内；2) aria2 强制 `--rpc-listen-all=false`；3) 禁止在前端与日志中暴露 token；4) RPC 请求统一走 Rust 代理，前端不可直连 aria2；5) 应用退出后清理会话 token，并在异常重启时轮换。

#### Issue 3 (High): sidecar 打包策略只写“externalBin”，缺可复现和完整性校验
**Location**: `6. 实现风险与应对`（“dev/prod 路径不一致 -> externalBin”）
路径一致性只是最浅层问题。真正风险是“你打进去的二进制是否可信、是否可追溯、是否与平台架构匹配”。当前没有 checksum、签名校验、版本锁定、来源镜像策略。
**Suggestion**: 增加 Sidecar Supply Chain 小节：1) 固定 aria2 版本与下载来源；2) 二进制 SHA256 校验入库；3) 构建时校验架构（mac arm64/x64、win x64）；4) 失败即阻断打包；5) 记录 SBOM 或最小依赖清单。

#### Issue 4 (High): Tauri 版本未锁定，`2.x` 会把稳定性赌给上游
**Location**: `3. 技术栈`（“Tauri 2.x”）
“2.x”是一个漂移目标，任何次版本变化都可能影响 sidecar、权限模型、打包行为。MVP 阶段追求可控，不该把基线交给 semver 浮动。
**Suggestion**: 在文档明确“锁到具体 minor/patch”（例如 `2.0.x` 的固定 patch），并写升级策略：仅在独立分支升级，跑全量回归（启动、拖拽、RPC、打包、通知）后再合并。

#### Issue 5 (High): 前端 1 秒轮询架构在任务数上升时会造成 CPU/电耗放大
**Location**: `4.1 数据流` 第 6 步（前端每 1s `poll_status`）
“每秒三次 RPC 聚合 + 前端 diff”在 50+ 任务时会放大序列化和渲染压力，笔记本场景下会直接转化为风扇和续航问题。文档没有任何退避或节流策略。
**Suggestion**: 改成“事件优先 + 退避轮询”：1) 下载活跃时 1s，空闲/后台 3-10s；2) 窗口不可见时降频；3) 只拉增量字段；4) Rust 端聚合后一次返回，避免前端高频 invoke。

#### Issue 6 (High): 错误重试只在 UI 文案出现，缺状态机与退避规则
**Location**: `5.2 Error State`（“tap to retry”）、`8. MVP 实现拆分`（“错误处理/重试逻辑”）
你定义了“可点击重试”，但没定义“重试什么、何时停止、如何避免重试风暴”。这会导致实现时出现大量 if/else 补丁，后期难维护。
**Suggestion**: 在文档补“错误状态机”：错误分类（网络/磁盘/权限/元数据）、自动重试上限、指数退避、手动重试覆盖规则、最终失败提示与可观测字段（错误码+最后重试时间）。

#### Issue 7 (High): Windows 杀软与防火墙应对策略过于理想化，执行不可验证
**Location**: `6. 实现风险与应对` 前两行（“申请代码签名证书/README 白名单”、“netsh 添加规则”）
这两个建议都不够工程化。签名不等于不误报，`netsh` 触发权限/UAC 与企业策略冲突，README 让用户手工放行几乎等于放弃转化率。
**Suggestion**: 新增“Windows 发布验收矩阵”：Defender + 常见三方杀软 smoke test、首次启动行为录屏、误报申诉流程、无管理员权限兜底路径（不依赖 `netsh` 强改防火墙）。

#### Issue 8 (Medium): 固定 6800 端口 + 递增策略存在竞态和冲突放大
**Location**: `4. 架构概览`（`localhost:6800`）、`6. 风险表`（被占用则递增）
“probe 后递增”不是原子操作，存在 TOCTOU 竞态；并且多实例并发启动时会踩端口。计划没定义单实例锁和端口发现机制。
**Suggestion**: 改为 OS 分配随机可用端口（`0` 端口或预留端口池）+ 文件锁单实例；把实际端口仅保存于 Rust 内存态并通过内部命令访问，不向前端公开。

#### Issue 9 (Medium): `.torrent` 数据流有不必要复制，违背“简单且可扩展”
**Location**: `4.1 数据流` 第 2-3 步（前端读 bytes -> Rust base64 -> RPC）
这条链路至少两次拷贝和一次 base64 膨胀，文件越大越浪费内存。你在风险表里也承认了读取阻塞问题，但架构步骤仍是重拷贝方案。
**Suggestion**: 统一改成“前端仅传路径/URI，Rust 端读取并直接转 RPC”，把 I/O 所有权收敛到 Rust，前端只做输入验证和 UX。

#### Issue 10 (Medium): 状态模型缺“会话恢复/持久化”定义，易破坏用户预期
**Location**: `4.2 状态模型`（`tasks: Map<string, Task>` 仅内存态）
下载工具最基本预期是“重启后任务还能看到”。当前模型没有持久化策略，崩溃/重启后 UI 与 aria2 实际状态可能不一致，属于用户可感知破坏。
**Suggestion**: 增加最小持久化方案：启动时从 aria2 `tell*` 全量回填；本地仅缓存 UI 衍生字段；定义“removed/complete”的清理策略和 TTL。

#### Issue 11 (Medium): 颜色从 PNG 取样不具备设计精度和一致性保障
**Location**: `5. 设计稿`（“颜色采样：直接从 PNG 取色”）
PNG 取色会受导出色彩空间、抗锯齿和压缩影响，后续多次导出后会漂。你要的是可执行规范，不是“看起来差不多”。
**Suggestion**: 让设计稿输出明确 token 源（HEX/HSL/语义名），落到 `tokens.json`/CSS 变量，CI 校验组件只引用 token，不允许临时写死色值。

#### Issue 12 (Low): 命令接口定义前后不一致，增加实现歧义
**Location**: `4. 架构图`（`add_task(uri)`）vs `4.1` 第 2 步（`source: 'file', payload: bytes`）
接口签名前后打架，工程实现时必然有人按 A 写前端、按 B 写 Rust，最后靠补丁对齐。
**Suggestion**: 在文档固定单一接口契约（例如 `add_task(input: Magnet | TorrentPath)`），并给出字段级 schema 与错误返回码。

### Positive Aspects
- 产品边界控制做得清晰，`不做什么` 这节有效抑制范围蔓延。
- 把“错误是 per-task”明确写进状态模型，这是正确的数据结构方向。
- 实现拆分按依赖排序，主线顺序基本合理。

### Summary
Top 3 核心问题：
1. 合规阻断：aria2 GPL 分发义务未定义。
2. 安全阻断：sidecar RPC token 与本地攻击面未闭环。
3. 可行性阻断：Windows 分发（杀软/防火墙）策略不可验证。

**Consensus Status**: NEEDS_REVISION

---
## Round 2 — 2026-04-28
### Overall Assessment
相比 R1，文档质量有明显提升：安全契约、错误状态机、sidecar 供应链和分发前清单都从“口号”变成了可执行条目。现在的主要差距不再是方向错误，而是若干关键细节仍停留在“原则级”而不是“实现级”。如果你下一步直接开工，可以做，但还不够稳到“无坑落地”。
**Rating**: 7.3/10

### Previous Round Tracking
| # | Issue | Status | Notes |
|---|-------|--------|-------|
| 1 | aria2 GPL 合规 | ⚠️ Partial | 已在 `§11.1` 增加分发门槛与 CI 条目；但“分发模式（开源/闭源替代引擎）”仍未做最终决策，当前是待定分支。 |
| 2 | RPC token 安全 | ⚠️ Partial | `§4.2` 已补 token 生命周期、前端零信任、日志脱敏；但仍通过 `--rpc-secret` 传参，进程参数泄露面未处理。 |
| 3 | sidecar 可信与可追溯 | ⚠️ Partial | `§6.1/§6.2/§6.3` 已有版本锁定、SHA256、SBOM；但缺“上游签名验证/校验来源固定”机制。 |
| 4 | Tauri 版本锁定 | ⚠️ Partial | `§3` 已写“2.0.x 锁 patch + 升级回归纪律”；但仍未固定到明确 patch（如 `2.0.4`）。 |
| 5 | 1s 轮询性能/电耗 | ✅ Resolved | `§4.6` 已改成可见性与活跃状态驱动的自适应轮询，并在后台暂停。 |
| 6 | 错误重试状态机 | ⚠️ Partial | `§4.7` 已有分类、退避、上限、UI 行为；但未给出 aria2 errorCode→category 的确定映射表与冲突规则。 |
| 7 | Windows 杀软/防火墙可行性 | ⚠️ Partial | `§11.2` 新增验收矩阵，方向正确；但缺可量化通过标准（例如“误报率/拦截率阈值”）和失败退出策略。 |
| 8 | 固定端口竞态 | ✅ Resolved | `§4.2/§4.3` 采用 `port=0` + 单实例锁，基本消除 6800 固定端口竞态。 |
| 9 | .torrent 重拷贝链路 | ✅ Resolved | `§4.4` 改为前端仅传路径，I/O 收敛 Rust，去掉前端 bytes 中转。 |
| 10 | 会话恢复/持久化 | ✅ Resolved | `§2.1/§4.5` 明确 `--save-session` 与启动回填流程，恢复语义完整。 |
| 11 | PNG 取色精度 | ✅ Resolved | `§5.1` 切到 `tokens.json` 单一来源，并加“禁裸色 + lint 规则”。 |
| 12 | 接口契约不一致 | ✅ Resolved | `§4.4` 已统一 `AddInput` schema 与错误码，前后描述一致。 |

### New Issues (R2 发现的)
#### Issue 1 (Critical): `--rpc-secret` 命令行传参会泄露 token
**Location**: `§4.1`（`--rpc-secret=<启动时生成的 32 字节 token>`）、`§4.2`
修订后强调“token 不落盘不暴露前端”，但命令行参数本身可被同机进程通过进程列表读取，这与“本机存在不可信进程”的威胁模型冲突。
**Suggestion**: 改成不经 argv 暴露 secret 的方案：通过受限临时配置文件/pipe 注入，或最小化读取窗口（启动后立即轮换 token 并清理初始凭据），并把该点写入安全契约。

#### Issue 2 (High): 端口发现依赖解析 stdout 文本，鲁棒性不足
**Location**: `§4.3`（“等待 aria2 stdout 输出 `IPv4 RPC: listening on TCP port <N>` → 解析 N”）
这是脆弱协议：日志格式、本地化、启动参数变化都可能让解析失效，启动链路会随机炸。
**Suggestion**: 以“可机器验证”的方式发现端口：优先使用可控输出通道（结构化日志/状态文件）或启动后在受控范围内探测并 `rpc.ping` 校验，避免依赖人类可读日志模板。

#### Issue 3 (Medium): 分发前清单缺“硬门禁连接点”，仍可能被流程绕过
**Location**: `§11` 与 `§9`（实现拆分）
`§11` 写了 gate，但 `§9` 的实施步骤和验收标准没有把这些 gate 绑定为发布阻断条件。工程上很容易出现“功能都通了就发包”。
**Suggestion**: 在 `§9` 增加发布阶段任务（例如 Step 14: Distribution Gate Check），并明确“未完成 §11 全部勾选不得产出可分发包”。

#### Issue 4 (Medium): 错误状态机仍缺可执行映射表，落地时会再生分支补丁
**Location**: `§4.7`
目前只有分类原则，没有 `aria2 errorCode -> category -> retry policy` 的枚举清单。实现者会各自猜分类，最终造成行为不一致。
**Suggestion**: 增补“最小错误码映射表”（覆盖 MVP 高频错误），并定义默认兜底路径与测试用例编号，确保前后端行为一致。

#### Issue 5 (Low): `tokens.json` 人工同步机制缺防漂移校验
**Location**: `§5.1`、`§8` 第 3 步
文档写“手工维护 tokens.json”，这会引入长期漂移。尤其多人协作时，设计改了但 token 未同步会静默偏差。
**Suggestion**: 增加一个最小校验脚本（对比 design token 快照哈希/版本号），把“token 未同步”变成可检测失败，而不是靠肉眼发现。

### Positive Aspects
- `§4.2` 安全契约从口号变成了可执行规则，前端零信任边界清晰。
- `§4.7` 错误处理已经具备状态机骨架，明显优于 R1 的“仅文案重试”。
- `§6` sidecar 供应链加入 SHA256 与构建阻断，工程质量显著提升。
- `§11` 已明确区分“自用阶段”和“分发阶段”，边界比 R1 清楚很多。

### Summary
可以进入实现阶段，但前提是先补齐 R2 的关键细节，尤其是 token 暴露面和端口发现鲁棒性。这两项不收口，后面会在调试和安全上持续付息。
**Consensus Status**: NEEDS_REVISION

---
## Round 3 — 2026-04-28
### Overall Assessment
相比 R2，这版 plan 已从“可讨论”进入“可实施”：关键路径（token 传递、端口发现、错误码映射、分发 gate 绑定）都补到了可执行层。对 MVP 自用实现来说，文档已足够让一个工程师直接开工并逐步验收。剩余缺口主要集中在“未来分发”与“高威胁本机安全”边界，不是当前自用实现的主阻塞。
**Rating**: 8.4/10

### Previous Round Tracking
**R2 新增 Issue:**
| # | Issue | Status | Notes |
|---|-------|--------|-------|
| 1 | argv 暴露 token | ✅ Resolved | `§4.1/§4.2` 已改为 `--conf-path` + owner-only 权限，明确“不走 argv”，直接消除 `ps` 暴露面。 |
| 2 | 端口发现依赖 stdout 解析 | ✅ Resolved | `§4.3` 改为 Rust 预分配端口 + `rpc.ping/getVersion` 验证，不再依赖日志文本格式。 |
| 3 | 分发清单缺硬门禁连接点 | ✅ Resolved | `§9` 新增 Step 14 `Distribution Gate Check`，并要求 `scripts/check-distribution-gate.sh` 阻断可分发包。 |
| 4 | 错误状态机缺可执行映射表 | ✅ Resolved | `§4.7.1` 新增 `errorCode -> category` 显式映射，并指定 `error_map.rs` + 单测维护。 |
| 5 | tokens 手工同步缺防漂移 | ⚠️ Partial | `§5.1` 已加 `check-tokens-drift.ts` 与 snapshot，但 CI 仅 warning 不阻断，仍可能带漂移进入主线。 |

**R1 遗留 Partial Issue:**
| # | R1 Issue | R2 状态 | R3 状态 | Notes |
|---|----------|---------|---------|-------|
| 1 | aria2 GPL | ⚠️ | ⚠️ Partial | `§11.1` 清单已完整，但“开源分发 vs 闭源换引擎”仍是待决策分叉，未形成唯一执行路径。 |
| 2 | RPC token 安全 | ⚠️ | ⚠️ Partial | `argv` 泄露已修复，但 `§4.2` 仍明确“不防御同权限进程读取 conf/memory”；对“本机不可信进程”威胁模型来说仍是已知缺口。 |
| 3 | sidecar 可信与可追溯 | ⚠️ | ⚠️ Partial | `§6` 有版本锁和 checksum，但没有上游签名验证或不可篡改来源证明，供应链信任链仍不闭环。 |
| 4 | Tauri 版本锁定 | ⚠️ | ⚠️ Partial | 仍写 `2.0.x`，未固定到具体 patch；实现期可做，但复现实验与回归一致性仍受影响。 |
| 6 | 错误重试状态机 | ⚠️ | ✅ Resolved | `§4.7 + §4.7.1` 已有分类、退避、上限、映射与实现归属，落地歧义显著下降。 |
| 7 | Windows 杀软/防火墙可行性 | ⚠️ | ⚠️ Partial | `§11.2` 有验收矩阵，但仍缺明确通过阈值/失败退出标准；当前更像流程清单而非量化准入。 |

### New Issues
无新增阻断级问题。

### Positive Aspects
- R2 两个高风险点（token argv 暴露、stdout 端口解析）都被实质性修复。
- `§9` 与 `§11` 已建立“实现阶段 vs 分发阶段”的硬连接，流程绕过风险明显下降。
- `§4.7.1` 把错误处理从“描述性策略”提升到“可编码契约”，对实现一致性帮助很大。

### Summary
可以进入实现阶段。当前文档已经达到“单文档可启动 MVP 开发”的可执行度。剩余问题不阻塞自用 MVP 开发，但会阻塞未来外部分发：`GPL 分发路径决策`、`sidecar 信任链强化`、`Windows 验收量化阈值`。
**Consensus Status**: MOSTLY_GOOD
