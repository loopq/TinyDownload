# TinyDownload MVP 设计文档

> 日期：2026-04-28  
> 阶段：MVP 设计冻结（R1 review 已合入）  
> 状态：✅ Brainstorm 完成 + Codex 第 1 轮评审已修订，待实现 plan 启动

---

## 0. 文档作用域

**当前文档覆盖：MVP（自用版本）**——目标用户就是作者本人，分发范围 = 自己的两台机器（Mac 主开发机 + Windows 主下载机）。

**自用版本明确不做的事**（避免过度工程化）：
- 不做代码签名 / Notarization（自用直接信任本地构建产物）
- 不做杀软误报申诉（自用知道这是自己的 App）
- 不发起 GPL 完整合规流程（自用 = 私人使用，不触发 GPL 分发义务）

**未来分发需补全的"分发前清单"**集中在 §11，作为离开自用阶段的明确门槛，避免"哪天想分发了发现要补 6 个月工作"。

---

## 1. 产品定位

跨平台（macOS + Windows）极简 BT 下载工具，定位"反迅雷"——**没有会员、没有广告、没有捆绑、没有限速**。

### 1.1 解决的真实问题

迅雷是国区下载工具事实标准，但有三个真痛点：

1. 速度被人为限制，需付费会员才能跑满带宽
2. 软件臃肿，捆绑大量与下载无关的功能
3. UI 是十年前设计语言，与 2025 年现代桌面应用违和

BT 协议本身不存在"会员加速"——peer 数量足够时任何客户端都能跑满带宽。迅雷会员加速本质是 HTTP 直链的镜像节点。

### 1.2 不做什么

- ❌ 视频播放
- ❌ 云加速 / 离线下载
- ❌ 用户系统 / 账号 / 同步
- ❌ 手机端（iOS App Store 政策禁 BT；Android 后台限制无法跑满带宽）
- ❌ Mac App Store 上架（沙盒环境无法启动 sidecar 二进制）

---

## 2. MVP 范围

### 2.1 必须有

- 拖拽 `.torrent` 文件到窗口任意位置
- 粘贴磁力链接 `magnet:?xt=urn:btih:...`
- 任务列表：文件名 / 进度 / 速度 / 剩余时间 / 状态
- 单任务：暂停 / 继续 / 删除（保留或删除文件二选一）
- 完成系统通知 + 在 Finder/Explorer 中显示
- 跨平台：macOS（Apple Silicon 优先）+ Windows 10/11
- **重启恢复任务**（依赖 aria2 自带 `--save-session`，§4.5）

### 2.2 v2 候选

- HTTP / HTTPS / FTP 直链（aria2 已支持，UI 改造即可）
- Menu Bar / 系统托盘常驻
- 全局快捷键唤起添加面板
- 限速 / 排队规则

### 2.3 v3 候选

- RSS 订阅自动下载
- 浏览器扩展捕获下载链接
- 自定义 tracker 列表

---

## 3. 技术栈

| 层 | 选型 | 锁定版本 | 理由 |
|---|---|---|---|
| 下载引擎 | **aria2** sidecar | `1.37.0`（最新稳定） | 跨平台官方二进制 / BT+HTTP / JSON-RPC / ~5MB |
| 应用框架 | **Tauri** | `2.0.x` 锁 patch | 安装包 ~5MB / 内存 ~30MB |
| 前端 | **React** + **TypeScript** + **Vite** | React 18.3、Vite 5.x | AI 生成质量天花板 |
| 样式 | **Tailwind CSS** + **shadcn/ui** | Tailwind 3.4 | 配合 design tokens 落地视觉 |
| 字体 | **Geist Mono**（数字） + 系统字体（正文） | — | 设计稿规范 + 系统原生 |
| 桥接层 | **Tauri Rust commands** | — | 启动 aria2 子进程 + RPC 代理 |
| 状态管理 | **Zustand** | 4.x | 轻量、TS 友好 |
| 打包 | **tauri-bundler** | 跟随 Tauri | `.dmg` (Mac) + `.msi` (Win) |

**版本锁定纪律**：
- 升级 Tauri 必须独立分支 + 全量回归（启动 / 拖拽 / RPC / 打包 / 通知 / 重启恢复）后再合
- aria2 二进制版本写死在 `tauri.conf.json` 的 `externalBin` 路径里，不跟随系统更新

### 3.1 为什么 aria2 而不是 Transmission

| 维度 | aria2 ✅ | Transmission |
|---|---|---|
| 跨平台二进制 | 官方提供 Mac/Win/Linux | Mac/Linux 强，Win 不够成熟 |
| 协议覆盖 | BT+Magnet+HTTP/HTTPS/FTP | 仅 BT/Magnet |
| RPC | JSON-RPC 2.0 | 自定义 RPC，要写适配层 |
| 体积 | ~5MB | ~10MB+ |
| 持久化 | `--save-session` 内置 | daemon 配置较复杂 |

**关键洞察**：aria2 一个引擎覆盖 MVP（BT）+ v2（HTTP），未来不换引擎。

### 3.2 为什么 Tauri 而不是 Electron

| 维度 | Tauri ✅ | Electron |
|---|---|---|
| 安装包 | ~5MB | ~80-150MB |
| 内存 | ~30-50MB | ~200-400MB |
| 启动速度 | 快 | 慢 |

Electron 的 200MB 内存在"极简下载工具"语境直接破产。Rust 部分代码量极少（启动 aria2 + RPC 代理 + 文件操作，<300 行）。

### 3.3 为什么不做手机端

- iOS：App Store Guideline 5.2 禁止 BT 客户端
- Android：后台限速 + Doze 杀进程，跑满带宽不可保证
- 使用场景：手机不适合下大文件

---

## 4. 架构

### 4.1 进程模型

```
┌──────────────────────────────────────────────────┐
│              Tauri WebView (前端)                 │
│  React + TypeScript + Tailwind + Zustand         │
│                                                  │
│  ┌─────────────┐  ┌──────────────┐               │
│  │ TaskList    │  │ DropZone     │               │
│  │ TaskRow x N │  │ AddSheet     │               │
│  └─────────────┘  └──────────────┘               │
│  仅持有 UI 状态；不知道 aria2 端口、不知道 token   │
└────────────┬─────────────────────────────────────┘
             │ Tauri invoke (类型化命令)
┌────────────▼─────────────────────────────────────┐
│         Tauri Rust 桥接层 (commands)              │
│                                                  │
│  startup() / shutdown()                          │
│  add_task(input: AddInput)                       │
│  pause(gid) / resume(gid)                        │
│  remove_task(gid, delete_files: bool)            │
│  poll_status() -> Vec<TaskStatus>                │
│                                                  │
│  内部持有：aria2 端口 / RPC token / 单实例锁      │
└────────────┬─────────────────────────────────────┘
             │ HTTP/JSON-RPC 127.0.0.1:<动态端口>
┌────────────▼─────────────────────────────────────┐
│       aria2c sidecar 进程（随 App 启停）          │
│  --conf-path=<APPDATA>/aria2.conf                │
│      ├─ enable-rpc=true                          │
│      ├─ rpc-listen-port=<Rust 预分配端口>        │
│      ├─ rpc-listen-all=false                     │
│      └─ rpc-secret=<32 字节 token>               │
│  --save-session=<APPDATA>/session.txt            │
│  --save-session-interval=10                      │
│  --input-file=<APPDATA>/session.txt              │
│  --dir=<用户配置的下载目录>                       │
│  （token 与端口走配置文件，不走 argv）            │
└──────────────────────────────────────────────────┘
```

### 4.2 安全契约（Security Contract）

> 来自 R1 Issue #2 的修订：本地 RPC 必须假定本机存在不可信进程。

**必须遵守的硬性约束：**

1. **端口动态分配**：见 §4.3，避免 6800 固定端口冲突和 TOCTOU 竞态。
2. **仅监听本地回环**：`rpc-listen-all=false` + 默认 `127.0.0.1` 绑定，杜绝局域网暴露。
3. **Token 生成与生命周期**：
   - Rust 启动时用 `rand::rngs::OsRng` 生成 32 字节随机 token（hex 编码）
   - 写入 `<APPDATA>/aria2.conf` 文件，权限设为 **owner-only**（Unix `0600` / Windows ACL 仅 current user 可读）
   - aria2 用 `--conf-path=<APPDATA>/aria2.conf` 加载（**不**通过 argv 传递 token）
   - Token 同时缓存在 Rust 进程内存供 RPC 调用使用
   - App 退出 → 杀 aria2 → 删除 conf 文件 + 内存 token 随进程销毁
   - 异常重启时 token 轮换（不重用）+ 重写 conf 文件
4. **前端零信任**：前端**不直连** aria2，所有请求经 Rust commands 代理。前端拿不到端口和 token。
5. **日志脱敏**：Rust 端日志输出 RPC URL 时，token 字段必须替换为 `***`。aria2 自身的 `console-log-level` 设为 `warn` 抑制详细日志。
6. **不走 argv（R2 修订）**：所有敏感参数（rpc-secret、rpc-listen-port）只通过配置文件传递。`ps -ef` / Task Manager 看不到 token。

**已知不防御**：拥有用户态权限的恶意进程读 Rust 进程内存或 conf 文件——这是 OS 级安全边界，超出本应用范围（Rust 进程崩溃时 conf 文件可能残留，但 token 已无效，最坏情况是误导攻击者）。

### 4.3 单实例锁与端口发现

> R1 Issue #8 + R2 Issue #2 修订。

**单实例锁**：
- 启动时尝试创建文件锁 `<APPDATA>/.tinydownload.lock`（fs2 crate 的 `try_lock_exclusive`）
- 已被锁住 → 当前实例发"激活窗口"信号给已运行实例后退出
- App 退出时显式释放锁 + kill aria2

**端口发现（不依赖 stdout 解析）**：

由 Rust 端**预分配**端口，写入配置文件，aria2 启动时直接绑定。流程：

```rust
// 伪代码
let port = {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    let port = listener.local_addr()?.port();
    drop(listener);  // 立刻释放，aria2 即将占用
    port
};
write_aria2_conf(&conf_path, &token, port)?;  // mode 0600
spawn_aria2_with(["--conf-path", &conf_path]);

// 启动后用 rpc.ping 验证（指数退避，最多等 3 秒）
verify_aria2_ready(port, &token).await?;
```

**TOCTOU 残余风险**：listener.drop 到 aria2 bind 之间存在窄窗口（典型 < 50ms）可能被其他进程抢占。处理：
- 启动后用 `aria2.getVersion` 探测——如失败则视为端口被抢，**重试整个流程**（最多 3 次，每次重新 bind port 0）
- 不依赖 stdout 文本解析，对 aria2 版本/语言变化健壮

**好处**：
- 完全摆脱日志格式依赖
- 失败语义明确（rpc.ping 失败 = 启动失败）
- 端口发现和健康检查合二为一

### 4.4 数据流（典型场景：用户拖入 .torrent）

> R1 Issue #9 修订：前端只传路径，I/O 收敛到 Rust。

1. 用户拖拽 `.torrent` 文件到 React `DropZone`
2. 前端通过 Tauri drag-drop event 拿到**文件路径**（不读 bytes）
3. 前端调 `invoke('add_task', { input: { kind: 'TorrentPath', path: '/abs/path/x.torrent' } })`
4. Rust `add_task` 验证路径合法性 → 读文件 → base64 编码后 → POST 到 aria2 RPC `aria2.addTorrent`
5. aria2 返回 GID
6. Rust 回传 GID → Zustand 写入新任务
7. **轮询 loop**（§4.6 自适应）→ 状态更新
8. 完成时 → 系统通知 + 状态切到 Completed

**接口契约（单一来源）**：

```typescript
// 前端 invoke 与 Rust commands 共用此 schema
type AddInput =
  | { kind: 'Magnet'; uri: string }              // magnet:?xt=...
  | { kind: 'TorrentPath'; path: string };       // /abs/path/x.torrent

// 错误返回
type AddError =
  | { code: 'InvalidMagnet'; message: string }
  | { code: 'TorrentFileNotFound'; message: string }
  | { code: 'TorrentParseError'; message: string }
  | { code: 'Aria2Unreachable'; message: string }
  | { code: 'DuplicateTask'; existingGid: string };
```

### 4.5 持久化与会话恢复

> R1 Issue #10 修订：用 aria2 自带能力，不重复造轮子。

- aria2 启动参数 `--save-session=<APPDATA>/session.txt --save-session-interval=10`：每 10 秒自动写当前会话
- aria2 启动参数 `--input-file=<APPDATA>/session.txt`：启动时自动恢复上次会话
- Rust 端**不维护持久化层**，启动后立即 `aria2.tellActive` + `tellWaiting` + `tellStopped` 全量拉取，回填到 Zustand
- 删除任务时同步调 aria2 `removeDownloadResult`，避免 session 文件膨胀
- session 文件 TTL 由 aria2 管理（已完成任务保留至用户主动删除）

**好处**：崩溃恢复、电源故障、强杀进程都能恢复——因为持久化是引擎自己做的，不依赖应用层正确退出。

### 4.6 自适应轮询

> R1 Issue #5 修订：MVP 自用场景任务数 <20，但仍要避免无脑高频。

| 状态 | 轮询间隔 |
|---|---|
| 有 active 任务 + 窗口可见 | 1s |
| 有 active 任务 + 窗口不可见 | 5s |
| 无 active 任务（全部 paused/complete/error） | 10s |
| App 进入后台/最小化 | 暂停轮询，恢复时立即拉一次 |

**实现**：单一 Rust `poll_status()` command，前端用 React 的 `useEffect + setTimeout` 自适应调整间隔。Rust 端聚合 `tellActive + tellWaiting + tellStopped` 一次返回，避免前端高频 invoke。

### 4.7 错误状态机

> R1 Issue #6 修订。

**错误分类**（来自 aria2 errorCode 映射）：

| 类别 | 触发条件 | 自动重试 | 退避 |
|---|---|---|---|
| `Network` | tracker 连接失败 / peer 0 / 超时 | 是 | 指数退避 30s → 5min，最多 5 次 |
| `Disk` | 写入失败 / 空间不足 | 否 | 用户必须手动处理 |
| `Permission` | 目录权限不足 | 否 | 用户必须手动处理 |
| `Metadata` | torrent 解析失败 / magnet 元数据获取失败 | 是 | 固定 60s，最多 3 次 |
| `Unknown` | aria2 返回未识别错误码 | 否 | 上报错误码 + 原始消息 |

#### 4.7.1 aria2 errorCode → category 映射表

> R2 Issue #4 修订：避免实现者各自猜分类。aria2 errorCode 来自 aria2 manual `EXIT STATUS`。

| aria2 errorCode | 含义 | category | 备注 |
|---|---|---|---|
| 1 | unknown error | `Unknown` | 上报原始 message |
| 2 | timeout | `Network` | tracker/peer 超时 |
| 3 | resource not found | `Network` | tracker 返回 404 等 |
| 5 | download speed too slow | `Network` | 长时间 0 速 |
| 6 | network problem | `Network` | DNS / 路由问题 |
| 7 | unfinished downloads (启动时) | `Unknown` | 静默忽略，session 恢复路径 |
| 8 | remote server doesn't support resume | `Network` | 转完整重下 |
| 9 | not enough disk space | `Disk` | 不重试，提示用户清理 |
| 10 | file rename failed | `Disk` | 不重试 |
| 11 | file already exists | `Disk` | 不重试，提示用户决策 |
| 12 | renaming file failed | `Disk` | 不重试 |
| 13 | file already exists locally | `Disk` | 不重试 |
| 14 | file already being downloaded | `Unknown` | 触发 DuplicateTask 错误（§4.4） |
| 15 | file is too short | `Metadata` | torrent 元数据问题 |
| 16 | file checksum failed | `Metadata` | 不重试，提示用户重新添加 |
| 24 | metalink/torrent file invalid | `Metadata` | 不重试 |
| 25 | metalink/torrent parse failed | `Metadata` | 不重试 |
| 27 | invalid magnet URI | `Metadata` | 不重试 |
| 32 | checksum mismatch in piece | `Network` | 单 piece 校验失败，aria2 自动续传，UI 不暴露 |
| 其余 | — | `Unknown` | 上报原始 errorCode + message |

**实现位置**：Rust `src-tauri/src/error_map.rs` 单文件维护，配套单元测试覆盖每个映射条目。

**状态字段**（Task 上扩展）：

```typescript
interface TaskError {
  category: 'Network' | 'Disk' | 'Permission' | 'Metadata' | 'Unknown';
  aria2Code: number;              // aria2 原始错误码
  message: string;                // 给用户看的简短描述
  retryCount: number;             // 已自动重试次数
  nextRetryAt?: number;           // 下次自动重试时间戳
  lastAttemptAt: number;
}
```

UI 行为：
- 自动重试中：显示"Retrying in Xs"
- 手动重试覆盖自动重试时间表，立刻执行
- 达到上限：显示"Failed — tap to retry"，禁用自动重试

### 4.8 状态模型

```typescript
type TaskStatus = 'active' | 'paused' | 'waiting' | 'complete' | 'error' | 'removed';

interface Task {
  gid: string;
  fileName: string;
  fileType: 'document' | 'archive' | 'video' | 'image' | 'other';
  totalBytes: number;
  completedBytes: number;
  downloadSpeed: number;            // bytes/sec
  status: TaskStatus;
  error?: TaskError;                // 见 §4.7
  filePath?: string;                // 完成后可"在 Finder 中显示"
  addedAt: number;
}

interface AppState {
  tasks: Map<string, Task>;
  aria2Connected: boolean;
  selectedGid?: string;
  pollIntervalMs: number;           // 见 §4.6
}
```

**核心设计**：错误是 per-task 的（来自设计稿 Error State 的混合状态观察），不存在"全局错误"概念。aria2 引擎挂掉用 `aria2Connected: false` 单独表示。

---

## 5. 设计稿与设计 Token

设计稿源文件：`tinydownload.pen`（Pencil 项目）  
导出工具：通过 Pencil MCP `export_nodes`（已自动化）

### 5.1 Design Tokens

> R1 Issue #11 修订：颜色用显式 token，不依赖 PNG 取色。

**单一来源**：`src/styles/tokens.json`（手工维护，Pencil 设计稿改色后人工同步）

```json
{
  "color": {
    "primary":    "#5B5BF7",
    "success":    "#10B981",
    "error":      "#EF4444",
    "neutral-fg": "#9CA3AF",
    "bg":         "#FFFFFF",
    "divider":    "#F3F4F6",
    "fg-primary": "#111827",
    "fg-muted":   "#6B7280"
  },
  "font": {
    "sans": "-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif",
    "mono": "'Geist Mono', ui-monospace, monospace"
  },
  "radius": { "sm": 6, "md": 10, "full": 9999 },
  "spacing": { "1": 4, "2": 8, "3": 12, "4": 16, "5": 20, "6": 24 }
}
```

**纪律**：
- Tailwind config 从 `tokens.json` 读取，组件只用 Tailwind 语义类
- 禁止组件中出现裸色值（如 `text-[#5B5BF7]`）
- 设计稿改色 → 改 `tokens.json` → 全量重渲染，禁止局部硬编码
- 引入 ESLint 自定义规则或 stylelint 规则在 CI 校验（见 §9 实现拆分）

**漂移检测（R2 Issue #5 修订）**：

`tokens.json` 同级维护 `pencil_token_snapshot.json`，记录每次同步时的设计稿 token 哈希：

```json
{
  "lastSyncedAt": "2026-04-28T17:19:00Z",
  "pencilFontToken": "Geist",
  "pencilNodeIds": {
    "primary-button": "...",
    "progress-bar":   "..."
  },
  "manualColorPalette": {
    "primary": "#5B5BF7",
    "...": "..."
  }
}
```

`scripts/check-tokens-drift.ts`（在 `npm run lint:tokens` 调用）：
1. 用 Pencil MCP 调 `get_variables` 拿当前设计稿 token
2. 提示用户比对当前 `tokens.json` 与设计稿是否一致
3. 不一致 → 输出 diff，要求人工确认更新（不自动改，避免静默偏差）
4. CI 阶段执行此脚本，发现 drift 即 warning（不阻断 build，但会留痕）

### 5.2 五个核心状态

#### Empty State — 首次打开 / 无任务
![](./screenshots/empty-state.png)

- 顶部栏完整：traffic light + 搜索图标 + 紫色圆形 "+" 按钮
- 中央居中：收件箱图标 + 一行提示
- 文案：`Drag torrent files or magnet links to start`
- **整个内容区都是 drop zone**，不只插画区

#### Downloading State — 核心场景
![](./screenshots/downloading-state.png)

- 单行布局：`[文件类型图标] [文件名+进度细线] [速度+ETA]`
- **进度条是文件名下方的细线**，不是独立组件
- 速度和 ETA 右对齐两行，等宽数字
- 文件类型图标：文档/压缩包/视频已设计

#### Completed State
![](./screenshots/completed-state.png)

- 简化为：`[图标] [文件名+大小] [绿色对勾]`
- 无进度条
- 大小用 "156 MB" / "4.7 GB"

#### Error State（per-task）
![](./screenshots/error-state.png)

- **混合状态**：第一行下载中（紫），2/3 行错误（红）→ 证明错误是任务级
- 错误变体：红色文件图标 + 红色进度条（停止位置）+ 红色错误描述 + 右侧红色感叹号
- 错误文案携带行动："Connection timeout — tap to retry"
- 与 §4.7 错误状态机配合：自动重试中显示倒计时

#### Paused State
![](./screenshots/paused-state.png)

- 整体灰阶
- 速度归零 "0 KB/s"
- 副标题 "Paused — X of Y"
- 不显示 ETA

### 5.3 顶部栏（所有状态共享）

- 高度约 60px
- 左：macOS traffic light（Mac）/ 自定义控件占位（Win）
- 右：搜索图标 + 紫色圆形 "+" 按钮
- 底部 1px 分隔线 `var(--color-divider)`
- 顶部空白区域 `data-tauri-drag-region` 用于窗口拖拽

---

## 6. Sidecar Supply Chain

> R1 Issue #3 修订：sidecar 二进制必须可信、可追溯。

### 6.1 二进制来源与版本锁定

| 平台 | 来源 | 版本 |
|---|---|---|
| macOS arm64 | `aria2/aria2` GitHub Release `release-1.37.0` 官方构建 | 1.37.0 |
| macOS x64 | 同上 | 1.37.0 |
| Windows x64 | 同上 | 1.37.0 |

**绝不**：
- 不从 brew/scoop 等包管理器拉运行时依赖
- 不接受用户系统已装的 aria2

### 6.2 完整性校验

仓库根目录维护 `sidecar/checksums.txt`：

```
<sha256>  aria2-1.37.0-macos-arm64
<sha256>  aria2-1.37.0-macos-x64
<sha256>  aria2-1.37.0-win64.exe
```

构建脚本（`scripts/prepare-sidecar.sh`）：
1. 从 GitHub Release 下载对应架构二进制
2. 校验 sha256 与 `checksums.txt` 一致 → 失败即退出
3. 拷贝到 `src-tauri/binaries/aria2c-<target-triple>`
4. Tauri `tauri.conf.json` 的 `bundle.externalBin` 引用此路径

CI（即使 MVP 自用，也强制本地构建跑这一步）：
- `cargo tauri build` 前自动执行 `prepare-sidecar.sh`
- checksum 不匹配 → 阻断构建

### 6.3 SBOM

`docs/agents/SBOM.md` 列出：
- aria2 1.37.0 (GPLv2+) + 上游 SHA256
- Rust crate 依赖（`cargo tree` 输出）
- npm 依赖（`npm ls --prod` 输出）

升级任一依赖时同步更新。

---

## 7. 实现风险与应对

> 已删除被 §4-6 解决的条目；保留剩余真风险。

| 风险 | 严重度 | 应对方案 |
|---|---|---|
| Windows 首次启动弹防火墙询问 | 🟡 中 | 见 §11.2 验收矩阵；自用阶段接受用户手动放行 |
| Pencil 设计稿迭代后视觉偏移 | 🟢 低 | 改稿后用 MCP `export_nodes` 重新导出 + diff PNG |
| aria2 未来版本破坏向后兼容 | 🟢 低 | 版本锁定（§3）+ 升级独立分支 + 全回归 |
| 大量小文件 torrent 导致 UI 卡顿 | 🟡 中 | 任务行虚拟滚动（react-window），MVP 用户预计 <50 任务可不做 |

---

## 8. 开发与测试工作流

### 8.1 Vibe Coding：设计稿 → 代码

1. **Pencil 改稿** → 用户在 Pencil 桌面 App 调整
2. **Claude 拉稿** → `mcp__pencil__get_screenshot(nodeId)` 拿最新视觉
3. **Claude 同步 token** → 改色时手动更新 `tokens.json`
4. **Claude 写组件** → 基于截图生成 React 组件，**只用 token 类**，禁裸色值
5. **Claude 验证** → `npm run dev` + browser_screenshot 对比设计稿和实际渲染
6. **迭代** → 偏差大调代码，偏差小让用户决定是否接受

依赖：
- Pencil MCP（已验证 Connected）
- Mobile MCP 的 browser_screenshot（运行时截图比对）

### 8.2 Mac-first 开发 + Windows 平价

**作者主开发机是 Mac，主下载机是 Windows**——这个事实决定了开发与测试的顺序约束。

**开发顺序契约**：

- 每个 §9 实现步骤**先在 Mac 上完整跑通**（功能 + 视觉验证）→ 再迁移 Windows
- 不允许 Mac 未通过就开始 Windows——避免双线 debug 和"两边都半成品"
- Mac 是 **reference platform**：视觉、交互、功能以 Mac 行为为基准
- Windows 端工作集中在 §9 Step 12（独立平台移植阶段）

**UI 与功能平价契约**：

- ✅ 相同设计稿 → 相同视觉（除窗口控件外像素级一致）
- ✅ 相同交互语义（拖拽、右键菜单、快捷键的功能完全一致）
- ✅ 相同核心功能（错误处理、性能、状态恢复对齐）
- ✅ 相同 token / 相同组件树 / 相同状态机

**允许的平台差异**（不算违反平价）：

| 维度 | Mac | Windows |
|---|---|---|
| 窗口控件 | traffic light 左 | 标准三键右 |
| 系统字体 | SF Pro | Segoe UI |
| 修饰键 | Cmd | Ctrl |
| 系统通知样式 | macOS 原生 | Windows 通知中心 |
| 文件管理器集成 | "在 Finder 中显示" | "在资源管理器中显示" |
| App 数据目录 | `~/Library/Application Support/tinydownload/` | `%APPDATA%\tinydownload\` |

**测试节奏**：

| 节点 | Mac smoke | Mac 视觉对比 | Win smoke | Win 视觉对比 |
|---|---|---|---|---|
| 单步实现完成（Step N） | ✅ 必须 | ✅ 必须 (diff < 5%) | ⏸️ 推迟 | ⏸️ 推迟 |
| Step 1-11 全部完成 | ✅ 完整回归 | ✅ 5 状态全对比 | ⏸️ 推迟 | ⏸️ 推迟 |
| Step 12 启动（Win 移植） | — | — | ✅ 必须 | ✅ 必须 (diff < 5%) |
| Win 端任何修复 | ✅ Mac 回归不破坏 | ✅ Mac 视觉无回退 | ✅ Win 修复有效 | ✅ Win 视觉一致 |

**失败处理优先级**：

1. 如果 Windows 端问题是**平台特性差异**（如路径分隔符、文件锁语义、`SIGTERM` vs `TerminateProcess`）→ 仅修 Windows 路径，加 `cfg(target_os)` 隔离
2. 如果 Windows 端问题暴露**架构假设缺陷**（如硬编码 POSIX 路径、Unix 时间戳格式）→ 双端 fix + 加跨平台测试
3. **永远不能为让 Windows 通过而牺牲 Mac 体验**——Mac 是 reference platform，回退即视为 regression

---

## 9. MVP 实现拆分

按依赖顺序，每步带验证标准。

| # | 任务 | 验证标准 |
|---|---|---|
| 1 | Tauri 项目脚手架 + sidecar 准备脚本 | `cargo tauri build` 产出含 aria2 的 .app/.exe，启动后能在任务管理器里看到 aria2c 进程 |
| 2 | 单实例锁 + aria2 启动/端口发现/token 注入 | 第二个实例启动会激活已有窗口；Rust 日志能正确解析端口 |
| 3 | aria2 RPC client（Rust）+ Tauri commands | `add_task` 成功返回 GID，`pause/resume` 能改变 aria2 状态 |
| 4 | tokens.json + Tailwind 配置 + ESLint 防裸色规则 | 引入裸色值的代码 lint 失败 |
| 5 | Zustand store + 自适应轮询 | 任务状态实时更新；窗口最小化轮询降频 |
| 6 | TaskRow 5 状态变体 + TopBar | 5 张设计稿截图能在浏览器中 1:1 复现（diff < 5%） |
| 7 | DropZone（路径模式）+ AddSheet（粘贴磁力链接） | 拖入 .torrent / 粘贴 magnet 都能成功创建任务 |
| 8 | 错误状态机 + 自动重试 | 断网模拟：Network 错误自动重试 5 次后停止；Disk 错误不重试 |
| 9 | 系统通知 + Finder/Explorer reveal | 完成时通知；右键"在 Finder 中显示"可用 |
| 10 | Empty State 插画 + 文案 | 无任务时显示设计稿一致的空状态 |
| 11 | 重启恢复验证 | 杀进程后重启，所有任务回填且状态正确 |
| 12 | **Windows 平台移植**（Mac 端 1-11 全部通过后启动） | (a) Mac 上跑通的所有功能在 Win 复现；(b) 5 状态视觉 diff < 5%；(c) 平台差异按 §8.2 隔离；(d) Windows 修复不破坏 Mac 回归 |
| 13 | 打包 .dmg / .msi（仅自用） | 双击安装包能完成安装并启动 |
| 14 | **Distribution Gate Check**（仅当离开自用阶段时） | §11 全部 checklist 必须勾选完成；脚本 `scripts/check-distribution-gate.sh` 检查 NOTICE/LICENSE 文件存在、SBOM 已更新、Windows 验收矩阵已通过；任一缺失则**阻断**产出可分发包 |

---

## 10. 决策记录

| 决策点 | 选择 | 备选 | 理由 |
|---|---|---|---|
| 协议范围 | BT+Magnet (MVP) | + HTTP 直链 | 收敛 MVP；aria2 已为 v2 留路 |
| 平台 | Windows + Mac | 仅 Mac / 三平台 | 用户实际场景；移动端伪需求 |
| UI 方案 | 一套 Tauri/Web | 各平台原生 | Vibe Coding 友好 + 视觉一致 |
| Web 包装 | Tauri | Electron | 体积/内存与"极简"匹配 |
| 下载引擎 | aria2 | Transmission / libtorrent | 跨平台 + 协议覆盖 + RPC |
| 设计工具 | Pencil + AI | Figma | MCP 集成最深 |
| 后端语言 | Rust（Tauri 强制） | — | 框架决定 |
| 前端框架 | React | Vue / Svelte | AI 生成质量、shadcn/ui 生态 |
| 状态管理 | Zustand | Redux / Context | 轻量、无 boilerplate |
| RPC 端口 | 动态分配（port 0） | 固定 6800 + 递增 | 消除 TOCTOU 竞态（R1 Issue #8） |
| .torrent 上传 | 前端传路径 → Rust 读 | 前端读 bytes → base64 → Rust | 消除中转特殊情况（R1 Issue #9） |
| 持久化 | aria2 `--save-session` | 应用层 SQLite | 用引擎自带能力，不重复造轮子（R1 Issue #10） |
| 颜色规范 | 显式 tokens.json + 禁裸色 | PNG 取样 | 设计精度可保障（R1 Issue #11） |
| 错误重试 | 状态机 + 退避（§4.7） | 临时 if/else | 避免补丁堆积（R1 Issue #6） |
| Token 传递 | conf 文件 + 0600 权限 | argv `--rpc-secret` | argv 在 `ps -ef` 可见，违反威胁模型（R2 Issue #1） |
| 端口发现 | Rust 预分配 + rpc.ping 验证 | 解析 aria2 stdout 文本 | 摆脱日志格式依赖（R2 Issue #2） |
| Error code 处理 | 显式映射表 `error_map.rs` + 单测 | 实现时各自猜分类 | 避免行为不一致（R2 Issue #4） |
| Token 漂移检测 | `pencil_token_snapshot.json` + `check-tokens-drift.ts` | 完全人工核对 | 提供告警钩子（R2 Issue #5） |
| 分发门槛绑定 | §9 Step 14 强制 gate check | §11 仅作为说明 | 防绕过（R2 Issue #3） |
| Mac/Win 开发顺序 | Mac-first 全通后再做 Windows 移植（§8.2） | 平行开发 / Windows 优先 | Mac 是主开发机，避免双线 debug；Mac 作 reference platform |

---

## 11. 分发前清单（Distribution Gate）

> 当前 MVP 是自用版本。任何**离开作者本人两台机器**的分发动作前，必须完成此清单。否则触发法律/安全/兼容性风险。

### 11.1 License & Distribution

> R1 Issue #1 修订。

aria2 是 **GPLv2+**。MVP 自用阶段不触发分发义务，但分发前必须：

- [ ] 确定分发模式：开源（项目本身遵循 GPL 兼容协议）/ 闭源（与 GPL 不兼容，必须改用其他引擎）
- [ ] 安装包内附 `NOTICE` + `aria2-LICENSE-GPLv2.txt`
- [ ] README 注明"使用 aria2，源码可于 https://aria2.github.io 获取"
- [ ] 若有任何对 aria2 的修改：发布修改说明
- [ ] CI 校验 NOTICE/LICENSE 文件存在，缺失即阻断打包

如分发模式与 GPL 冲突，**回退方案**：替换为 BSD/MIT 许可的引擎（如 librqbit Rust 库），但需评估迁移成本。

### 11.2 Windows 发布验收矩阵

> R1 Issue #7 修订。

- [ ] Windows Defender 全新安装环境 smoke test：下载 .msi → 安装 → 首次启动 → 添加任务 → 完成
- [ ] 三方杀软 smoke test 至少覆盖：360 安全卫士 / 火绒 / Avast
- [ ] 首次启动行为录屏（用于杀软申诉时提交证据）
- [ ] **不依赖** `netsh` 强改防火墙：弹出系统询问框时用户能正确选"允许"
- [ ] 如有杀软误报，启动 Microsoft Defender / 各杀软的"误报申诉"流程
- [ ] 申请 EV 代码签名证书（可选，能显著降低 SmartScreen 警告）

### 11.3 macOS 公证

- [ ] Apple Developer 账号 + Notarization 流程
- [ ] DMG 内含 `.app` 通过 `xcrun notarytool submit` 公证

---

## 附录 A — 关键文件路径

```
/Users/loopq/dev/git/loopq/tinydownload/
├── tinydownload.pen                    # Pencil 设计源文件
├── docs/agents/
│   ├── 2026-04-28-tinydownload-mvp-design.md           # 本文档
│   ├── 2026-04-28-tinydownload-mvp-design-review.md    # Codex 评审日志
│   ├── SBOM.md                         # 依赖清单
│   └── screenshots/                    # Pencil 导出
│       ├── empty-state.png
│       ├── downloading-state.png
│       ├── completed-state.png
│       ├── error-state.png
│       └── paused-state.png
├── sidecar/
│   ├── checksums.txt                   # aria2 二进制 SHA256
│   └── (aria2 二进制由 prepare-sidecar.sh 下载，不入库)
├── scripts/
│   └── prepare-sidecar.sh              # 下载+校验+拷贝 aria2
├── src-tauri/                          # Tauri Rust 端（待创建）
│   └── binaries/                       # prepare-sidecar.sh 输出
└── src/                                # React 前端（待创建）
    └── styles/tokens.json              # 单一 design token 来源
```

## 附录 B — Pencil 节点 ID 映射

| 状态 | Frame Node ID | 截图文件 |
|---|---|---|
| Empty | `RZpOs` | `empty-state.png` |
| Downloading | `RDqXM` | `downloading-state.png` |
| Completed | `Y5BYC` | `completed-state.png` |
| Error | `T50CL` | `error-state.png` |
| Paused | `jaFAV` | `paused-state.png` |

## 附录 C — 评审历史

- **R1**（2026-04-28）：Codex 评审，4.5/10，NEEDS_REVISION。修订内容详见本文档 §4.2 / §4.3 / §4.4 / §4.5 / §4.6 / §4.7 / §5.1 / §6 / §11。所有 12 个 Issue 已采纳。
- **R2**（2026-04-28）：Codex 评审，7.3/10，NEEDS_REVISION。R1 中 7 个已 ✅ Resolved，5 个 ⚠️ Partial。R2 新增 5 个 Issue 全部采纳，修订集中在：§4.1 进程图（token 走 conf 文件）/ §4.2 安全契约第 3、6 条 / §4.3 端口预分配方案 / §4.7.1 errorCode 映射表 / §5.1 漂移检测 / §9 Step 14 分发 gate / §10 决策记录补 5 行。
