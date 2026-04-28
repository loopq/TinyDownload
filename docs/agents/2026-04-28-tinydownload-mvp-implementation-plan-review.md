# Plan Review: TinyDownload MVP 实现计划
**Plan File**: docs/agents/2026-04-28-tinydownload-mvp-implementation-plan.md
**Reviewer**: Codex

---
## Round 1 — 2026-04-28
### Overall Assessment
这份 plan 的覆盖面很全，但当前版本在“可执行性”上有硬伤：多个关键步骤给出的代码会直接编译失败，且部分实现偏离了设计文档的硬约束。更严重的是，TDD 叙述与实际步骤不一致，很多“先写失败测试”其实是“实现和测试一起贴上去”，无法形成真实 fail→implement→pass 闭环。
**Rating**: 3.7/10

### Issues
#### Issue 1 (Critical): Cargo 版本约束写法不可用，按计划执行会直接卡死
**Location**: Task 1 Step 1.2
`serde = "=1.0.x"`、`tokio = "=1.x"` 不是 Cargo 可接受的精确版本语法，执行即报错，后续任务无法启动。
**Suggestion**: 改成可解析且符合设计 §3 的策略，例如 `tauri = "=2.0.0"`，`serde = "=1.0.217"`，`tokio = "=1.48.0"`，或明确“锁 patch”并给出 `Cargo.lock` 验证命令。

#### Issue 2 (Critical): sidecar 二进制路径假设错误，启动路径与 Tauri sidecar 机制不一致
**Location**: Task 2 Step 2D.4
`current_exe().parent().join("aria2c")` 与前文 `externalBin` 的 target-triple 命名规则不一致，dev/build 下都可能找不到实际 sidecar。
**Suggestion**: 统一走 Tauri 提供的 sidecar 解析方式（按 target-triple 解析真实路径），并在 plan 里补“dev/build 两种路径验证”步骤。

#### Issue 3 (Critical): 全局 state 类型不可共享，命令层状态注入会编译失败
**Location**: Task 2 Step 2D.3, Task 2 Step 2D.4, Task 3 Step 3B.1
`SidecarHandle` 内含 `std::process::Child`，直接 `app.manage(handle)` 后再 `State<'_, SidecarHandle>` 使用，通常不满足跨线程共享要求（至少缺少同步封装）。
**Suggestion**: 在 plan 中显式改为 `Arc<Mutex<SidecarState>>`（或等价结构），`Child` 与可变字段放进互斥体，命令内按最小临界区访问。

#### Issue 4 (Critical): Windows 安全约束被计划文本主动放弃，和设计 §4.2 冲突
**Location**: Task 12 Step 12.2
设计要求“Windows ACL 仅当前用户可读”，但 plan 写成“依赖 %APPDATA% 默认 ACL 可接受”。这是硬约束降级。
**Suggestion**: 把 Step 12.2 改成明确 ACL 实施任务（设置 DACL），并补验证命令（验证非当前用户不可读）。

#### Issue 5 (High): TDD 流程是伪闭环，先实现后“预期失败”不成立
**Location**: Task 2 Step 2A.1~2A.2, Task 2 Step 2B.1~2B.2, Task 8 Step 8A.1~8A.2
这些步骤在“写失败测试”里已给完整实现，再去跑“预期 FAIL”，逻辑自相矛盾；有些情况下会是“0 tests passed”而非失败。
**Suggestion**: 强制拆成 3 步：只写测试（且能被测试框架发现）→ 执行失败并记录失败点 → 最小实现到通过。

#### Issue 6 (High): 设计要求“第二实例激活已打开窗口”未落地
**Location**: Task 2 Sub-task 2A（整体缺失）
设计 §4.3 明确要求“已被锁住 → 发激活窗口信号后退出”。当前 plan 只有文件锁，缺少实例间唤醒机制。
**Suggestion**: 新增 Step 2A.x：定义激活信号通道（Tauri 单实例插件或本地 IPC），并补双实例手测脚本。

#### Issue 7 (High): “删除并删除文件”核心能力未实现却进入 UI 菜单
**Location**: Task 3 Step 3B.1, Task 9 Step 9.4
`remove_task(delete_files=true)` 在后端是 `TODO`，但 Task 9 已暴露“移除并删除文件”菜单，实际行为与文案不一致。
**Suggestion**: 在 Task 3 或 Task 9 前补完后端删除逻辑（基于 gid 反查 path + 安全删除），并加回归测试覆盖两种删除语义。

#### Issue 8 (High): 自动重试驱动缺状态回写，可能触发重复风暴调用
**Location**: Task 8 Step 8C.2, Task 8 Step 8C.3
`retryCount`、`lastAttemptAt` 没有可靠更新路径；达到 due 后会周期性重复 `resume_task`，不符合“每次重试后进入下一退避档位”。
**Suggestion**: 增加统一 retry state 更新动作（成功/失败都更新），并在 store 加原子更新 API，防止重复触发。

#### Issue 9 (High): 轮询实现与设计 §4.6 不一致（后台应暂停）
**Location**: Task 5 Step 5.6
设计写的是“App 进入后台/最小化：暂停轮询，恢复时立即拉一次”；当前实现在不可见时仍 10s 轮询。
**Suggestion**: 把 hidden 分支改成真正 pause（不再 schedule 周期轮询），仅在 visibility 恢复时立即触发一次并重启调度。

#### Issue 10 (Medium): ESLint 禁裸色规则选择器不可落地，容易变成空规则
**Location**: Task 4 Step 4.5
给出的 `no-restricted-syntax` selector 不是针对 JSX className 字符串的可靠匹配路径，规则很可能不生效。
**Suggestion**: 改为可验证方案：`eslint-plugin-tailwindcss` + 自定义 className 扫描规则（或单独脚本扫描 `text-[#`/`bg-[#`），并在 plan 里给出“故意注入坏例子 -> lint fail”自动化验证。

#### Issue 11 (Medium): 设计 token 漂移检查被降级成“时间戳提示”，不满足 §5.1 的 drift intent
**Location**: Task 4 Step 4.7
设计要求基于 Pencil token 比对输出 drift；当前脚本只看 `lastSyncedAt` 年龄，不比较设计源与 `tokens.json`。
**Suggestion**: 明确分两层：本地快速检查（hash）+ MCP 对照检查（变量 diff）；至少要有“字段级差异输出”。

#### Issue 12 (Medium): Step 粒度明显超出“2-5 分钟一个 step”
**Location**: Task 2 Step 2D.3, Task 6 Step 6.5, Task 8 Step 8C.1~8C.4
单 step 同时引入多文件、多模块、多行为验证，执行者无法稳定 checkpoint，也不利于失败回滚。
**Suggestion**: 拆小到可验证原子步骤：每步只做一个行为闭环（改代码 + 单一验证命令 + 明确通过标准）。

#### Issue 13 (Low): 文案语言混用，缺少中文项目的文案策略
**Location**: Task 6 Step 6.2/6.5, Task 10 Step 10.2
同一产品里同时出现中文按钮与英文提示（如 `Drag torrent files...`、`sec left`），没有说明这是有意设计还是未本地化。
**Suggestion**: 在 plan 补“文案策略”小节：MVP 全中文或全英文，若双语则给切换机制与默认语言。

#### Issue 14 (Suggestion): release 打 tag 与空提交顺序颠倒，版本锚点不清晰
**Location**: Task 13 Step 13.5
先 `git tag v0.1.0` 再 `--allow-empty commit`，tag 不会指向 release 提交。
**Suggestion**: 先生成 release commit 再打 tag，或明确“tag 指向哪个 commit hash”。

### Positive Aspects
- Plan 对任务依赖顺序定义清楚，Mac-first 再 Windows 的主线与设计文档一致。
- Task 8 对 `errorCode -> category` 的覆盖意识是对的，已经接近可测试规范。
- 明确把 `token 不走 argv`、`前端不见 token/port` 写进目标，安全方向正确。

### Summary
Top 3 核心问题：
1. 关键步骤存在可预期编译/运行失败（版本约束、sidecar 路径、state 管理）。
2. 安全与架构契约有漂移（Windows ACL 降级、实例激活缺失、删除语义未闭环）。
3. TDD 与 step 粒度不达标，导致执行过程不可控、验收证据不可靠。

**Consensus Status**: NEEDS_REVISION

---
## Round 2 — 2026-04-28
### Overall Assessment
相较 R1，这版 plan 进步明显：多数结构性问题都被正面响应，尤其是路径解析、单实例激活、裸色 lint 与文案策略。问题在于部分“修订”只解决了表层，关键执行路径里仍有会导致行为错误或资源泄漏的实现缺口。
**Rating**: 6.8/10

### Previous Round Tracking
| # | Issue | Status | Notes |
|---|-------|--------|-------|
| 1 | Cargo 版本语法非法 | ✅ Resolved | Task 1 Step 1.2 已改为完整 semver patch，去掉 `=1.0.x` 这类非法写法。 |
| 2 | sidecar 路径假设错误 | ✅ Resolved | Task 2 Step 2D.4 改为 resource + dev 双路径解析，并按 triple 组装文件名。 |
| 3 | Sidecar state 不可跨线程共享 | ⚠️ Partial | 引入 `Arc<Mutex<SidecarState>> + SidecarRpcInfo`，但又加了 `unsafe impl Send/Sync`，且清理路径未闭环（见 New Issues）。 |
| 4 | Windows ACL 降级 | ⚠️ Partial | Task 12 Step 12.2 已引入 `icacls`，但主体标识与参数可靠性不足（域用户/空格名/SYSTEM 权限未稳妥处理）。 |
| 5 | TDD 伪闭环 | ⚠️ Partial | 2A/2B/8A 已拆成 fail→implement→pass，但全局仍有不少 TDD 步骤未严格分层。 |
| 6 | 缺少第二实例激活信号 | ⚠️ Partial | 已加入 `tauri-plugin-single-instance`，但与自定义锁语义/验收文案存在冲突。 |
| 7 | delete_files=true 未实现 | ✅ Resolved | Task 3 Step 3B.1 已补 `tellStatus + trash::delete` 执行链路。 |
| 8 | retry 风暴调用 | ⚠️ Partial | 加了 `bumpRetry` 先写后调，但 8C.2 每轮重置 `lastAttemptAt` 引入新副作用。 |
| 9 | 后台轮询未暂停 | ⚠️ Partial | 5.6 代码改为 hidden 直接 return，但验证清单与常量说明仍是旧模型。 |
| 10 | 裸色 lint 规则不可用 | ✅ Resolved | 改为 `check-naked-colors.sh` 可执行扫描，且给了注入坏例验证步骤。 |
| 11 | token 漂移检测过弱 | ✅ Resolved | 4.7 已加字段级 diff，并保留 MCP 手工对照入口。 |
| 12 | Step 粒度过大 | ⚠️ Partial | 6.5 已按 variant 拆 commit，但 2D.3 / 8C 仍是大块多行为步骤。 |
| 13 | 中英混用 | ✅ Resolved | 新增文案策略并把用户可见文案收敛到中文。 |
| 14 | tag 顺序错误 | ✅ Resolved | 13.5 已改为先 commit 再 tag，并加入 `git show` 验证。 |

### New Issues
#### Issue 1 (Critical): Sidecar 清理逻辑没有真实挂到生命周期
**Location**: Task 2 Step 2D.3a
文本写了“Drop 已收敛到 `shutdown()`”，但示例代码没有 `impl Drop for SidecarHandle`。如果执行者按文档实现，app 退出时可能不触发 child kill / conf 清理，直接违背安全契约与资源回收目标。
**Suggestion**: 在 plan 中明确补 `impl Drop for SidecarHandle { fn drop(&mut self) { self.shutdown(); } }`，并新增“退出后 aria2 进程消失 + conf 文件删除”的自动/手动验证。

#### Issue 2 (High): `bumpRetry` 修复被 8C.2 的 `lastAttemptAt` 重置抵消
**Location**: Task 8 Step 8C.2, Step 8C.3
8C.2 在每次 `poll_status` 收到 error 都写 `lastAttemptAt: Date.now()`，会把 dueAt 不断向后推；结果是重试要么被无限延后，要么行为抖动，`bumpRetry` 的防风暴设计失效。
**Suggestion**: 仅在“首次进入 error”或“错误类别/错误码变化”时初始化 `lastAttemptAt`；后续轮询保持旧值，真正触发重试时只由 `bumpRetry` 更新。

#### Issue 3 (High): `unsafe impl Send/Sync` 是不必要且高风险的兜底
**Location**: Task 2 Step 2D.3a
既然已经用 `Arc<Mutex<...>>`，应让编译器自动推导 `Send/Sync`。手写 `unsafe impl` 会掩盖未来字段变化引入的线程安全问题。
**Suggestion**: 删除 `unsafe impl Send/Sync`，若编译失败就修正真实不安全字段；不要用 `unsafe` 绕过类型系统。

#### Issue 4 (High): Windows `icacls` 方案在真实用户名场景不稳
**Location**: Task 12 Step 12.2
`USERNAME` 可能不带域前缀，用户名含空格/特殊字符时 `"user:F"` 解析风险高；同时完全不保留 `SYSTEM`/管理员条目会引入维护风险。当前 plan 只演示“理想机器”路径。
**Suggestion**: 改为 SID 级授权（优先），或至少显式处理 `DOMAIN\\USER` 与带空格名；补充失败回滚与验证矩阵（本地用户、域用户、含空格用户名）。

#### Issue 5 (Medium): 单实例行为验收标准前后冲突
**Location**: Task 2 Step 2A.3, Task 2 Step 2D 验证清单
2A.3 说第二实例应“复用/聚焦第一个窗口”，2D 验证清单又写“第二个 app 实例快速失败（锁被持有）”。这会导致执行者不知道“聚焦成功后退出”是否算通过。
**Suggestion**: 统一验收语义：第二实例应触发已运行实例聚焦，然后自身退出；不要再用“快速失败”描述业务结果。

#### Issue 6 (Medium): `usePolling` 的实现与验收文本仍不一致
**Location**: Task 5 Step 5.6, Task 5 验证清单
代码已经改成后台 pause，但验证清单仍写“最小化窗口 → 轮询降到 5s”，且段落里仍保留 `INTERVAL_ACTIVE_HIDDEN` 的历史说明。
**Suggestion**: 把验证清单改成“后台无调度、恢复可见立即拉一次”，并删除 5s 相关遗留描述，避免测试按旧标准通过。

#### Issue 7 (Medium): AddError 契约仍与设计 §4.4 有漂移
**Location**: Task 3 Step 3B.1
设计契约包含 `DuplicateTask { existingGid }` 语义；当前 plan 里是 `existing_gid`，且 `add_task` 没有把 aria2 code=14 映射到该错误分支，前后端契约仍不闭环。
**Suggestion**: 明确 JSON schema（字段命名统一 camelCase），在 `add_task` 中对“已下载中”错误做显式映射并加测试。

### Positive Aspects
- R1 的核心结构问题大部分都被正面修订，计划可执行度明显提升。
- 风险点有了更多“必须执行”的验证步骤，而不是停留在描述层。
- 文案策略、tag 顺序、裸色 lint、token 漂移这几项已经形成可操作规范。

### Summary
这版已经接近可执行，但还不能直接开跑：`SidecarHandle` 生命周期清理、retry 时间戳更新逻辑、Windows ACL 命令鲁棒性是当前三大阻塞。先把这三处修正并统一单实例与轮询验收口径，再进入实现会更稳。

**Consensus Status**: NEEDS_REVISION

---
## Round 3 — 2026-04-28
### Overall Assessment
相比 R2，这版 plan 已经进入“可落地实现”的区间：你要求重点核对的 Drop 生命周期、`lastAttemptAt` 不变量、`unsafe impl` 删除、单实例验收口径都已实质修复。剩余问题主要是文档一致性与少量执行细节，不再是架构级阻塞。
**Rating**: 8.2/10

### Previous Round Tracking
**R2 新增 Issue:**
| # | Issue | Status | Notes |
|---|-------|--------|-------|
| 1 | SidecarHandle 无 Drop 清理 | ✅ Resolved | Task 2 Step 2D.3a 已补 `impl Drop for SidecarHandle` 并调用 `shutdown()`。 |
| 2 | `lastAttemptAt` 被轮询重置 | ✅ Resolved | Task 8 Step 8C.2 已改为仅首次错误/错误码变化时更新，且明确了不变量。 |
| 3 | `unsafe impl Send/Sync` 风险 | ✅ Resolved | 已删除 `unsafe impl`，改为依赖编译器自动推导。 |
| 4 | `icacls` 用户名方案不稳 | ⚠️ Partial | 已切到 SID（`whoami /user` + `*SID:F`）并补 SYSTEM，但验证示例文本仍与实现不完全一致。 |
| 5 | 单实例验收语义冲突 | ✅ Resolved | 验收清单已统一为“聚焦已运行实例 + 第二实例退出”。 |
| 6 | usePolling 验收文本陈旧 | ✅ Resolved | Task 5 验收已改成“后台完全暂停 + 切回立即拉一次”。 |
| 7 | AddError 契约漂移 | ✅ Resolved | 增加了 `map_aria2_add_error` 显式映射 code 14，并补 camelCase 序列化说明。 |

**R1 遗留 Partial:**
| # | R1 Issue | R2 状态 | R3 状态 | Notes |
|---|----------|---------|---------|-------|
| 3 | Sidecar state 跨线程共享 | ⚠️ Partial | ✅ Resolved | `Arc<Mutex<...>>` + 删除 `unsafe impl` + Drop 清理闭环，执行路径已完整。 |
| 4 | Windows ACL 降级 | ⚠️ Partial | ⚠️ Partial | 已有 SID 授权实现，但验收样例/输出说明仍需与最终 ACL 目标严格对齐。 |
| 5 | TDD 伪闭环 | ⚠️ Partial | ⚠️ Partial | 关键高风险段已 fail→pass，但全局仍有部分“TDD”步骤未完全拆成严格三段。 |
| 6 | 缺少第二实例激活信号 | ⚠️ Partial | ✅ Resolved | 单实例插件 + 验收口径一致，达到设计 §4.3 要求。 |
| 8 | retry 风暴调用 | ⚠️ Partial | ✅ Resolved | `bumpRetry` 与 `lastAttemptAt` 不变量已协同，逻辑闭环成立。 |
| 9 | 后台轮询未暂停 | ⚠️ Partial | ✅ Resolved | `tick` hidden 直接暂停且恢复可见立即拉取，验收文本同步完成。 |
| 12 | Step 粒度过大 | ⚠️ Partial | ⚠️ Partial | 有改善（如 6.5 分段提交），但 2D/8C 仍存在多行为大 step。 |

### New Issues
#### Issue 1 (Medium): Windows ACL 验收示例与实现目标仍有轻微错位
**Location**: Task 12 Step 12.2（“预期输出仅有”示例）
实现已经显式追加 `SYSTEM (S-1-5-18)`，但示例输出仍以 `DOMAIN\\<USER>:(F)` 为主，容易让执行者误判“出现 SYSTEM 条目是否异常”。
**Suggestion**: 把验收标准改为“必须包含当前用户 SID 与 SYSTEM，且不包含 Everyone/BUILTIN Users 读权限”，不要依赖单一字符串样例。

#### Issue 2 (Low): `usePolling` 示例残留未使用常量，降低文档作为实现入口的一致性
**Location**: Task 5 Step 5.6
代码块顶部仍声明 `INTERVAL_ACTIVE_HIDDEN`，但后文注释又说“不再需要该常量”。
**Suggestion**: 直接从示例代码删除该常量，避免工程师复制后产生噪音或误解。

### Positive Aspects
- R2 的关键阻塞（Drop、retry 时间戳、不安全并发标记）都已实质修复，不是“只改描述”。
- 单实例、轮询、错误映射三条主线现在有清晰的行为定义和验收动作，工程师可按文档独立推进。
- 评审历史与正文修订已经形成闭环，追踪性明显增强。

### Summary
文档现在基本可以作为 MVP 实现入口使用，主流程可执行度已达标。进入实现前建议再做一轮小修：统一 ACL 验收表述、清理少量示例遗留常量、继续压缩少数超大 step。完成这些后可视为高置信度执行文档。

**Consensus Status**: MOSTLY_GOOD
