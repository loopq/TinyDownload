# TinyDownload MVP 实现计划

> **致 Claude：** 必须使用 `superpowers:executing-plans` 子技能逐任务执行本计划。

**目标：** 通过执行 14 个有序任务，构建跨平台（Mac + Windows）极简 BT 下载工具的 MVP 自用版本。

**架构：** Tauri 外壳承载 React + TypeScript 单页应用。Rust 后端管理 `aria2c` sidecar（单实例、动态端口、token 走 0600 配置文件）。前端按自适应间隔轮询聚合状态。错误经显式 `errorCode → category` 映射表分类。Mac 是 reference platform，Windows 是 Task 12 的移植阶段。

**技术栈：** Tauri 2.0.x · Rust · React 18 · TypeScript · Vite 5 · Tailwind 3.4 · shadcn/ui · Zustand 4 · aria2 1.37.0（sidecar）

**事实之源：** `docs/agents/2026-04-28-tinydownload-mvp-design.md`。本计划与设计文档冲突时，以设计文档为准——更新本计划。

---

## 如何使用本计划

1. 按编号顺序执行任务。每个任务列出前置依赖，不得跳跃。
2. **Mac 优先**：Task 1–11 仅在 macOS 上进行。**不要**在 Task 12 之前碰 Windows。
3. 每个任务以 commit 收尾。最少每 Task 一个 commit；高风险变更（Task 2、3、8）按 sub-step 提交。
4. 引用设计文档章节（如 "见 §4.2"），不要复制详情。
5. UI 任务（6、7、10）使用 **Pencil MCP** 拉设计稿截图后再写代码。
6. 每个任务结束后，除自动测试外还要跑 `npm run dev`（或 `cargo tauri dev`）手动验证新行为。

## 文案策略（修订 R1 Issue #13）

MVP 自用版本**全部 UI 文案使用简体中文**——包括按钮、提示、错误消息、通知标题/正文、菜单项、空状态文案、占位符。

- 不实现 i18n 切换（YAGNI；自用一个用户）
- 数字单位保留英文缩写（`MB/s`、`KB`、`GB`），避免"兆字节每秒"这种生硬翻译
- 时间格式用中文："5 秒后重试"、"剩余 3 分钟"
- 文件类型识别后的图标 tooltip 也用中文
- 调试日志（`eprintln!` / `console.log`）允许英文（这些不暴露给用户）

如果未来要分发，再考虑 i18n（v2 候选）。

---

## Task 1：Tauri 脚手架 + Sidecar 准备

**实现：** §9 Step 1、§3（技术栈）、§6（sidecar 供应链）

**目标：** 引导 Tauri 2 + Vite + React 项目；创建可复现的 aria2 二进制准备脚本，含 SHA256 校验。

**前置依赖：** 无（全新项目）

**文件：**
- 创建：`package.json`、`vite.config.ts`、`tsconfig.json`、`index.html`、`src/main.tsx`、`src/App.tsx`
- 创建：`src-tauri/Cargo.toml`、`src-tauri/tauri.conf.json`、`src-tauri/src/main.rs`、`src-tauri/build.rs`
- 创建：`sidecar/checksums.txt`
- 创建：`scripts/prepare-sidecar.sh`
- 修改：`.gitignore`（确认覆盖 `src-tauri/binaries/`）

### Step 1.1：用官方脚手架初始化 Tauri 项目

执行：
```bash
cd /Users/loopq/dev/git/loopq/tinydownload
npm create tauri-app@latest -- --tauri-version 2 --template react-ts --yes tinydownload-tmp
# 把生成的文件移动到项目根目录
rsync -av tinydownload-tmp/ ./
rm -rf tinydownload-tmp
```

预期：项目根目录存在 `package.json` + `src-tauri/` 目录。

### Step 1.2：锁定依赖版本

修改 `package.json`：将 `@tauri-apps/api` 与 `@tauri-apps/cli` 锁到 `^2.0.0`（不要 `~` 放宽）。

修改 `src-tauri/Cargo.toml`：所有依赖锁到具体 patch 版本（Cargo 不接受 `=1.0.x` 通配，必须写完整 semver）：
```toml
tauri = "=2.0.0"
serde = { version = "=1.0.217", features = ["derive"] }
tokio = { version = "=1.42.0", features = ["full"] }
```
然后执行 `cargo update --workspace`。

验证：
```bash
cargo tree -p tauri | head -1   # 预期：tauri v2.0.0
cargo tree -p serde | head -1   # 预期：serde v1.0.217
cargo tree -p tokio | head -1   # 预期：tokio v1.42.0
```

**注**：版本号示例为 2026-04-28 的最新稳定 patch，实际执行时用当前的 latest patch（不写宽松 caret）。Cargo.lock 入库以确保可复现。

### Step 1.3：在 Tauri 中配置 externalBin 指向 aria2

修改 `src-tauri/tauri.conf.json`，在 `bundle` 下：
```json
"externalBin": ["binaries/aria2c"]
```

Tauri 会查找 `binaries/aria2c-<target-triple>`（例如 `aria2c-aarch64-apple-darwin`）。

### Step 1.4：写 `sidecar/checksums.txt`

在主机上执行（仅 Mac arm64；其他目标在 Task 12 加）：
```bash
mkdir -p sidecar
curl -L -o /tmp/aria2-1.37.0.tar.bz2 https://github.com/aria2/aria2/releases/download/release-1.37.0/aria2-1.37.0-aarch64-apple-darwin-osx.tar.bz2
shasum -a 256 /tmp/aria2-1.37.0.tar.bz2
```
把 sha256 写入 `sidecar/checksums.txt`：
```
<sha256>  aria2-1.37.0-aarch64-apple-darwin.tar.bz2
```

### Step 1.5：写 `scripts/prepare-sidecar.sh`

Bash 脚本完成：
1. 用 `uname` 检测当前平台 → 映射到 target triple
2. 从 GitHub 下载该平台的 aria2 release（命中 `sidecar/.cache/` 则跳过）
3. 对 `checksums.txt` 校验 sha256 → 不匹配则 exit 1
4. 解压二进制
5. 拷贝到 `src-tauri/binaries/aria2c-<target-triple>`
6. `chmod +x`

脚本要幂等（缓存命中跳过下载）。

### Step 1.6：把 `prepare-sidecar.sh` 接进构建

修改 `package.json` scripts：
```json
"scripts": {
  "prepare-sidecar": "bash scripts/prepare-sidecar.sh",
  "tauri": "tauri",
  "dev": "vite",
  "build": "tsc && vite build",
  "predev": "npm run prepare-sidecar",
  "prebuild": "npm run prepare-sidecar"
}
```

### Step 1.7：验证脚手架

执行：
```bash
npm install
npm run prepare-sidecar
ls src-tauri/binaries/  # 预期：aria2c-aarch64-apple-darwin
npm run tauri dev
```
预期：Tauri 窗口打开，显示 React 默认模板。

### Step 1.8：提交

```bash
git add .gitignore package.json package-lock.json vite.config.ts tsconfig.json index.html \
        src/ src-tauri/Cargo.toml src-tauri/Cargo.lock src-tauri/tauri.conf.json src-tauri/build.rs src-tauri/src/main.rs src-tauri/icons/ \
        sidecar/checksums.txt scripts/prepare-sidecar.sh
git commit -m "chore: 搭建 Tauri 2 + React 脚手架与 sidecar 准备脚本"
```

**验证清单：**
- [ ] `npm run tauri dev` 成功打开窗口
- [ ] `ls src-tauri/binaries/aria2c-*` 存在
- [ ] aria2 sha256 与 `checksums.txt` 一致（`prepare-sidecar.sh` exit 0）
- [ ] `cargo tree -p tauri` 显示锁定的 2.0.0

---

## Task 2：Sidecar 生命周期（锁 + 启动 + 端口 + Token）

**实现：** §4.2 安全契约、§4.3 单实例 + 端口发现

**目标：** Rust 启动时创建文件锁、生成 token、预分配端口、写入 0600 conf 文件、启动 aria2、用 `getVersion` 验证。硬约束：token 永不走 argv、永不进日志、永不暴露给前端。

**前置依赖：** Task 1

**文件：**
- 创建：`src-tauri/src/sidecar/mod.rs`
- 创建：`src-tauri/src/sidecar/lock.rs`
- 创建：`src-tauri/src/sidecar/conf.rs`
- 创建：`src-tauri/src/sidecar/spawn.rs`
- 创建：`src-tauri/src/sidecar/state.rs`
- 修改：`src-tauri/src/main.rs`（调用 sidecar 启动）
- 修改：`src-tauri/Cargo.toml`（添加依赖：`fs2`、`rand`、`reqwest`、`serde_json`、`tokio`、`directories`）
- 测试：`src-tauri/src/sidecar/lock.rs`（内联 `#[cfg(test)]`）
- 测试：`src-tauri/src/sidecar/conf.rs`（内联 `#[cfg(test)]`）

### Sub-task 2A：单实例锁 + 激活信号

#### Step 2A.1a：先建模块壳 + 仅写测试（不写实现）

创建 `src-tauri/src/sidecar/mod.rs`（占位，子模块下面陆续填）：
```rust
pub mod lock;
pub mod conf;
pub mod spawn;
pub mod state;
```
修改 `src-tauri/src/main.rs` 加 `mod sidecar;`。

创建 `src-tauri/src/sidecar/lock.rs`，**只写测试 + 函数签名**（实现先 `unimplemented!()`）：
```rust
use std::path::PathBuf;
use std::io;

pub struct InstanceLock { /* 占位 */ }

impl InstanceLock {
    pub fn try_acquire(_lock_path: &PathBuf) -> io::Result<Self> {
        unimplemented!("Step 2A.1c 实现")
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use tempfile::TempDir;

    #[test]
    fn test_acquire_releases_on_drop() {
        let tmp = TempDir::new().unwrap();
        let path = tmp.path().join("test.lock");
        {
            let _lock = InstanceLock::try_acquire(&path).expect("first acquire");
        }
        let _lock2 = InstanceLock::try_acquire(&path).expect("second acquire after drop");
    }

    #[test]
    fn test_second_acquire_fails_while_held() {
        let tmp = TempDir::new().unwrap();
        let path = tmp.path().join("test.lock");
        let _lock = InstanceLock::try_acquire(&path).unwrap();
        let result = InstanceLock::try_acquire(&path);
        assert!(result.is_err(), "expected WouldBlock");
    }
}
```

往 `Cargo.toml` 加：dev-dependencies `tempfile = "3"`、dependencies `fs2 = "0.4"`。
（其他 sub-module 文件先 `touch` 创建空 `pub fn _placeholder() {}` 让 mod 通过编译。）

#### Step 2A.1b：跑测试确认**真正**失败

```bash
cd src-tauri && cargo test sidecar::lock 2>&1 | tee /tmp/2a1b.log
```
预期：2 个测试**panic**（unimplemented!），日志含 `test result: FAILED. 0 passed; 2 failed`。

如果输出是 `0 passed; 0 failed`（说明测试根本没被框架发现），停下来 debug 模块路径。

#### Step 2A.1c：写最小实现让测试通过

替换 `src-tauri/src/sidecar/lock.rs` 的 `InstanceLock` 实现：
```rust
use std::path::PathBuf;
use fs2::FileExt;
use std::fs::OpenOptions;
use std::io;

pub struct InstanceLock {
    file: std::fs::File,
}

impl InstanceLock {
    pub fn try_acquire(lock_path: &PathBuf) -> io::Result<Self> {
        let file = OpenOptions::new().create(true).write(true).open(lock_path)?;
        file.try_lock_exclusive().map_err(|e| io::Error::new(io::ErrorKind::WouldBlock, e))?;
        Ok(Self { file })
    }
}

impl Drop for InstanceLock {
    fn drop(&mut self) {
        let _ = self.file.unlock();
    }
}
```

#### Step 2A.1d：跑测试确认通过

```bash
cargo test sidecar::lock
```
预期：2 passed。

#### Step 2A.1e：提交

```bash
git add src-tauri/src/sidecar/lock.rs src-tauri/src/sidecar/mod.rs src-tauri/src/main.rs src-tauri/Cargo.toml src-tauri/Cargo.lock
git commit -m "feat(sidecar): 单实例文件锁（TDD）"
```

#### Step 2A.2：单实例激活信号（设计 §4.3 要求）

> R1 评审 Issue #6 修订：仅有锁不够，被锁住时必须激活已运行实例的窗口。

用 Tauri 官方 `tauri-plugin-single-instance`（已被 Tauri 维护，跨平台）：

```bash
cd src-tauri && cargo add tauri-plugin-single-instance
```

修改 `src-tauri/src/main.rs`：
```rust
fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_single_instance::init(|app, _argv, _cwd| {
            // 第二实例启动时回调：聚焦已存在窗口
            if let Some(win) = app.get_webview_window("main") {
                let _ = win.unminimize();
                let _ = win.set_focus();
            }
        }))
        // ... 其余 setup
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

**注**：`tauri-plugin-single-instance` 内部已实现跨平台单实例锁（基于命名互斥/socket）。我们的 `InstanceLock` 仍保留作为更细粒度的 sidecar 资源锁。

#### Step 2A.3：双实例手动验证

1. `npm run tauri dev` → 第一个实例打开
2. 另开一个终端再 `npm run tauri dev` → 应**复用**第一个窗口（聚焦/前置），不会启动第二个
3. 关闭第一个 → 锁与回调清理
4. 再启动 → 正常打开

把 1-4 写成 `tests/single-instance.md` 检查清单。

#### Step 2A.4：提交

```bash
git add src-tauri/src/main.rs src-tauri/Cargo.toml src-tauri/Cargo.lock tests/single-instance.md
git commit -m "feat(sidecar): 单实例激活信号 + 手动验证脚本"
```

### Sub-task 2B：Token 生成 + Conf 文件

#### Step 2B.1a：先建函数签名 + 仅写测试

`src-tauri/src/sidecar/conf.rs`，仅签名 + 测试，实现 `unimplemented!()`：
```rust
use std::path::PathBuf;
use std::io;

pub fn generate_token() -> String { unimplemented!("Step 2B.1c") }

pub fn write_conf(_conf_path: &PathBuf, _token: &str, _port: u16, _session_path: &PathBuf, _download_dir: &PathBuf) -> io::Result<()> {
    unimplemented!("Step 2B.1c")
}

pub fn cleanup_conf(_conf_path: &PathBuf) { unimplemented!("Step 2B.1c") }

#[cfg(test)]
mod tests {
    use super::*;
    use std::fs;
    use tempfile::TempDir;

    #[test]
    fn token_is_64_hex_chars() {
        let t = generate_token();
        assert_eq!(t.len(), 64);
        assert!(t.chars().all(|c| c.is_ascii_hexdigit()));
    }

    #[test]
    fn write_conf_sets_0600_on_unix() {
        let tmp = TempDir::new().unwrap();
        let conf = tmp.path().join("aria2.conf");
        let session = tmp.path().join("session.txt");
        let dir = tmp.path().join("dl");
        write_conf(&conf, "deadbeef", 12345, &session, &dir).unwrap();
        #[cfg(unix)]
        {
            use std::os::unix::fs::PermissionsExt;
            let mode = fs::metadata(&conf).unwrap().permissions().mode();
            assert_eq!(mode & 0o777, 0o600, "expected 0600");
        }
    }

    #[test]
    fn write_conf_includes_port_and_token() {
        let tmp = TempDir::new().unwrap();
        let conf = tmp.path().join("aria2.conf");
        write_conf(&conf, "tk", 9999, &tmp.path().join("s"), &tmp.path().join("d")).unwrap();
        let body = fs::read_to_string(&conf).unwrap();
        assert!(body.contains("rpc-listen-port=9999"));
        assert!(body.contains("rpc-secret=tk"));
    }

    #[test]
    fn cleanup_conf_removes_file() {
        let tmp = TempDir::new().unwrap();
        let conf = tmp.path().join("aria2.conf");
        fs::write(&conf, "x").unwrap();
        cleanup_conf(&conf);
        assert!(!conf.exists());
    }
}
```
往 `Cargo.toml` 加：`rand = "0.8"`、`hex = "0.4"`。

#### Step 2B.1b：跑测试确认失败

```bash
cargo test sidecar::conf 2>&1 | tee /tmp/2b1b.log
```
预期：4 个测试 panic（unimplemented!），日志含 `0 passed; 4 failed`。

#### Step 2B.1c：写实现

替换 `src-tauri/src/sidecar/conf.rs`：
```rust
use std::path::PathBuf;
use std::fs;
use std::io::Write;
use rand::RngCore;
use rand::rngs::OsRng;

pub struct Aria2Conf {
    pub conf_path: PathBuf,
    pub token: String,
    pub port: u16,
}

pub fn generate_token() -> String {
    let mut bytes = [0u8; 32];
    OsRng.fill_bytes(&mut bytes);
    hex::encode(bytes)
}

pub fn write_conf(conf_path: &PathBuf, token: &str, port: u16, session_path: &PathBuf, download_dir: &PathBuf) -> std::io::Result<()> {
    let body = format!(
        "enable-rpc=true\n\
         rpc-listen-port={port}\n\
         rpc-listen-all=false\n\
         rpc-secret={token}\n\
         save-session={session}\n\
         save-session-interval=10\n\
         input-file={session}\n\
         dir={dir}\n\
         console-log-level=warn\n",
        port = port,
        token = token,
        session = session_path.display(),
        dir = download_dir.display()
    );
    let mut f = fs::OpenOptions::new()
        .create(true).write(true).truncate(true)
        .open(conf_path)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        f.set_permissions(fs::Permissions::from_mode(0o600))?;
    }
    f.write_all(body.as_bytes())?;
    Ok(())
}

pub fn cleanup_conf(conf_path: &PathBuf) {
    let _ = fs::remove_file(conf_path);
}
```
（测试块保留）

#### Step 2B.1d：跑测试确认通过

```bash
cargo test sidecar::conf
```
预期：4 passed。

#### Step 2B.1e：提交

```bash
git add src-tauri/src/sidecar/conf.rs src-tauri/Cargo.toml src-tauri/Cargo.lock
git commit -m "feat(sidecar): token 生成 + 0600 conf 写入（TDD）"
```

### Sub-task 2C：端口预分配 + 启动

#### Step 2C.1：写 spawn 模块

创建 `src-tauri/src/sidecar/spawn.rs`：
```rust
use std::net::TcpListener;
use std::process::{Child, Command, Stdio};
use std::path::PathBuf;
use std::io;

pub fn allocate_port() -> io::Result<u16> {
    let listener = TcpListener::bind("127.0.0.1:0")?;
    let port = listener.local_addr()?.port();
    drop(listener);
    Ok(port)
}

pub fn spawn_aria2(binary_path: &PathBuf, conf_path: &PathBuf) -> io::Result<Child> {
    Command::new(binary_path)
        .args(["--conf-path", conf_path.to_str().unwrap()])
        .stdout(Stdio::null())  // 不要捕获 stdout（我们不解析它）
        .stderr(Stdio::piped())
        .spawn()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn allocate_port_returns_nonzero() {
        let p = allocate_port().unwrap();
        assert!(p > 1024, "expected high port, got {}", p);
    }

    #[test]
    fn allocate_port_returns_distinct_each_call() {
        // 不严格要求不同（OS 可能复用），仅断言有效
        let a = allocate_port().unwrap();
        let b = allocate_port().unwrap();
        assert!(a > 1024 && b > 1024);
    }
}
```

#### Step 2C.2：跑测试

```bash
cargo test sidecar::spawn
```
预期：2 passed。

#### Step 2C.3：提交

```bash
git add src-tauri/src/sidecar/spawn.rs
git commit -m "feat(sidecar): 端口预分配 + 启动辅助函数"
```

### Sub-task 2D：健康检查（用 getVersion 实现 rpc.ping）

#### Step 2D.1：往 Cargo.toml 加 reqwest + tokio + serde_json

```toml
reqwest = { version = "0.11", features = ["json"] }
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

#### Step 2D.2：写健康检查函数

`src-tauri/src/sidecar/state.rs`：
```rust
use std::time::Duration;
use serde_json::json;

pub async fn wait_aria2_ready(port: u16, token: &str, timeout: Duration) -> Result<String, String> {
    let url = format!("http://127.0.0.1:{}/jsonrpc", port);
    let secret = format!("token:{}", token);
    let body = json!({
        "jsonrpc": "2.0",
        "id": "ping",
        "method": "aria2.getVersion",
        "params": [secret]
    });
    let client = reqwest::Client::new();
    let deadline = std::time::Instant::now() + timeout;
    let mut backoff_ms = 50u64;
    loop {
        let resp = client.post(&url).json(&body).send().await;
        if let Ok(r) = resp {
            if r.status().is_success() {
                let v: serde_json::Value = r.json().await.map_err(|e| e.to_string())?;
                if let Some(version) = v["result"]["version"].as_str() {
                    return Ok(version.to_string());
                }
            }
        }
        if std::time::Instant::now() > deadline {
            return Err("aria2 did not respond within timeout".into());
        }
        tokio::time::sleep(Duration::from_millis(backoff_ms)).await;
        backoff_ms = (backoff_ms * 2).min(500);
    }
}
```

#### Step 2D.3a：定义可共享的 SidecarState（修订 R1 Issue #3）

> `std::process::Child` 不实现 `Sync`，不能直接放进 Tauri `State`。必须用 `Arc<Mutex<...>>` 包起来。

在 `src-tauri/src/sidecar/mod.rs` 追加：
```rust
use std::sync::{Arc, Mutex};
use std::path::PathBuf;

/// 仅暴露给 RPC 层的"只读视图"——port 和 token 启动后不变
#[derive(Clone)]
pub struct SidecarRpcInfo {
    pub port: u16,
    pub token: String,
}

/// 可变状态只在 mutex 内部访问，跨线程安全
pub struct SidecarState {
    rpc: SidecarRpcInfo,
    child: std::process::Child,
    conf_path: PathBuf,
    _lock: lock::InstanceLock,
}

/// Tauri State 注入用此类型；commands 只读 rpc，不需要时不锁 mutex
pub struct SidecarHandle {
    pub rpc: SidecarRpcInfo,                      // 启动后不变，无锁读取
    inner: Arc<Mutex<SidecarState>>,              // 进程管理（Drop 时清理）
}

impl SidecarHandle {
    pub(crate) fn new(state: SidecarState) -> Self {
        let rpc = state.rpc.clone();
        Self { rpc, inner: Arc::new(Mutex::new(state)) }
    }
    pub fn shutdown(&self) {
        if let Ok(mut s) = self.inner.lock() {
            let _ = s.child.kill();
            let _ = s.child.wait();
            conf::cleanup_conf(&s.conf_path);
        }
    }
}

// 修订 R2 Issue #1：必须 impl Drop，否则 app 退出时不会杀 aria2、不会清理 conf
impl Drop for SidecarHandle {
    fn drop(&mut self) {
        // 仅最后一个 Arc 引用消失时（即 Tauri State 被销毁时）真正生效
        if Arc::strong_count(&self.inner) == 1 {
            self.shutdown();
        }
    }
}

// 修订 R2 Issue #3：不写 unsafe impl Send/Sync。
// Arc<Mutex<T>> 在 T: Send 时天然 Send + Sync。
// SidecarState 所有字段（Child、PathBuf、String、u16、InstanceLock 内的 File）均 Send + Sync，
// 故 SidecarHandle 自动满足 Send + Sync，不需要 unsafe。
// 若未来加入非 Send 字段，编译器会立即报错，避免被 unsafe 静默掩盖。
```

#### Step 2D.3b：写 start() 编排函数

继续追加到 `src-tauri/src/sidecar/mod.rs`：
```rust
pub async fn start(app_data_dir: &std::path::Path, binary_path: &std::path::Path, download_dir: &std::path::Path) -> Result<SidecarHandle, String> {
    let lock_path = app_data_dir.join(".tinydownload.lock");
    let lock = lock::InstanceLock::try_acquire(&lock_path.to_path_buf())
        .map_err(|e| format!("Another instance is running: {}", e))?;

    let conf_path = app_data_dir.join("aria2.conf");
    let session_path = app_data_dir.join("session.txt");
    let token = conf::generate_token();

    // 端口竞态时最多重试 3 次
    for attempt in 1..=3 {
        let port = spawn::allocate_port().map_err(|e| e.to_string())?;
        conf::write_conf(&conf_path, &token, port, &session_path, &download_dir.to_path_buf())
            .map_err(|e| e.to_string())?;
        let mut child = spawn::spawn_aria2(&binary_path.to_path_buf(), &conf_path)
            .map_err(|e| e.to_string())?;
        match state::wait_aria2_ready(port, &token, std::time::Duration::from_secs(3)).await {
            Ok(version) => {
                eprintln!("aria2 ready: version={} port={}", version, port);
                let state = SidecarState {
                    rpc: SidecarRpcInfo { port, token: token.clone() },
                    child,
                    conf_path,
                    _lock: lock,
                };
                return Ok(SidecarHandle::new(state));
            }
            Err(e) => {
                eprintln!("aria2 startup attempt {} failed: {}", attempt, e);
                let _ = child.kill();
                let _ = child.wait();
            }
        }
    }
    Err("aria2 failed to start after 3 attempts".into())
}
```

`Drop` 已收敛到 `SidecarHandle::shutdown()`；不需要 `unsafe libc::kill`，跨平台用 `Child::kill()`。

#### Step 2D.3c：跑编译验证

```bash
cargo build
```
预期：编译通过，无 `Sync` / `Send` 错误。如有，先排查 `SidecarRpcInfo` 字段（必须全是 `Send + Sync`）。

#### Step 2D.4：把 sidecar 启动接到 Tauri main（修订 R1 Issue #2）

> 不能用 `current_exe().parent().join("aria2c")`——Tauri 的 sidecar 命名带 target-triple，且 dev/release 路径不同。必须用 Tauri 提供的 sidecar API。

Tauri 2 的 sidecar 通过 `tauri-plugin-shell` 启动；但我们要自己管 RPC 等逻辑，所以采用**方案 B**：用 Tauri 内置的 `app.path()` + 资源解析 API 拿到 sidecar 二进制路径，然后用 `std::process::Command` 自行 spawn（保持现有 `spawn::spawn_aria2` 不变）。

修改 `src-tauri/src/main.rs`：
```rust
mod sidecar;
mod rpc;       // Task 3 加
mod commands;  // Task 3 加

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_single_instance::init(|app, _argv, _cwd| {
            if let Some(win) = app.get_webview_window("main") {
                let _ = win.unminimize();
                let _ = win.set_focus();
            }
        }))
        .setup(|app| {
            let app_data = app.path().app_data_dir().expect("app_data_dir");
            std::fs::create_dir_all(&app_data)?;

            // 解析 sidecar 二进制路径（target-triple 命名）
            let binary = resolve_aria2_binary(app.handle())?;

            let download_dir = app.path().download_dir()
                .or_else(|_| dirs::download_dir().ok_or("no download dir".into()))
                .expect("download_dir");

            let handle = tauri::async_runtime::block_on(async {
                sidecar::start(&app_data, &binary, &download_dir).await
            }).expect("aria2 sidecar start failed");

            app.manage(handle);
            Ok(())
        })
        .invoke_handler(tauri::generate_handler![
            // Task 3 注册 commands 时填
        ])
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}

/// 解析 sidecar 二进制实际路径
/// dev 模式：`src-tauri/binaries/aria2c-<target-triple>` (相对项目根)
/// release 模式：通过 `app.path().resolve(...)` 在 bundle resource 内查找
fn resolve_aria2_binary(app: &tauri::AppHandle) -> Result<std::path::PathBuf, String> {
    let triple = current_target_triple();
    let bin_name = format!("aria2c-{}{}", triple, std::env::consts::EXE_SUFFIX);

    // 优先从 app resource 路径找（release 安装包内）
    if let Ok(p) = app.path().resolve(&format!("binaries/{}", bin_name), tauri::path::BaseDirectory::Resource) {
        if p.exists() { return Ok(p); }
    }
    // 回退：dev 模式下从 src-tauri/binaries/ 找
    let dev_path = std::env::current_dir()
        .map_err(|e| e.to_string())?
        .join("src-tauri/binaries")
        .join(&bin_name);
    if dev_path.exists() { return Ok(dev_path); }

    Err(format!("aria2c binary not found: tried resource & dev paths for {}", bin_name))
}

fn current_target_triple() -> &'static str {
    // Tauri 用的 triple 命名
    if cfg!(all(target_os = "macos", target_arch = "aarch64")) { "aarch64-apple-darwin" }
    else if cfg!(all(target_os = "macos", target_arch = "x86_64")) { "x86_64-apple-darwin" }
    else if cfg!(all(target_os = "windows", target_arch = "x86_64")) { "x86_64-pc-windows-msvc" }
    else { "unknown" }
}
```

往 `Cargo.toml` 加：`dirs = "5"`（替代 `directories`，更轻）、`tauri-plugin-single-instance = "2"`（已在 Step 2A.2 加）。

**dev/build 双路径验证**：
- dev：`npm run tauri dev` → 日志应有 `aria2 ready: version=1.37.0`
- release：`npm run tauri build` 后从 .dmg/.app 启动 → 同样应能启动 aria2（这步在 Task 13 跑）

#### Step 2D.5：手动验证

```bash
npm run tauri dev
```
- 窗口打开
- 日志输出 `aria2 ready: version=1.37.0 port=<N>`
- `ps aux | grep aria2c` 显示 aria2c 在跑，参数是 `--conf-path`，**不是** `--rpc-secret`
- 文件 `~/Library/Application Support/com.tinydownload.app/aria2.conf` 存在，权限 `-rw-------`
- 关闭 app → aria2c 消失，conf 文件被删

shell 验证：
```bash
ls -la ~/Library/Application\ Support/com.tinydownload.app/aria2.conf
# 关闭 app 后该文件应不存在
```

#### Step 2D.6：提交

```bash
git add src-tauri/src/sidecar/ src-tauri/src/main.rs src-tauri/Cargo.toml src-tauri/Cargo.lock
git commit -m "feat(sidecar): 完整生命周期 — 锁、启动、端口预分配、健康检查、清理"
```

**验证清单：**
- [ ] sidecar 全部 8+ 个测试通过（`cargo test sidecar`）
- [ ] `ps -ef | grep aria2c` 不显示 token（仅 `--conf-path`）
- [ ] aria2.conf 权限为 0600，app 退出后被删（验证 R2 Issue #1 的 Drop 真生效）
- [ ] 第二个 app 实例启动 → **聚焦已运行实例的窗口** + 自身退出（修订 R2 Issue #5：以 tauri-plugin-single-instance 行为为准；`InstanceLock` 仅作 sidecar 资源锁的二级保险）
- [ ] 端口经 `aria2.getVersion` 验证而非解析 stdout

---

## Task 3：Aria2 RPC Client + Tauri Commands

**实现：** §4.4 数据流、§4.8 状态模型

**目标：** 类型安全的 Rust aria2 JSON-RPC client，封装为 Tauri commands。前端永远看不到端口和 token。

**前置依赖：** Task 2

**文件：**
- 创建：`src-tauri/src/rpc/mod.rs`
- 创建：`src-tauri/src/rpc/client.rs`
- 创建：`src-tauri/src/rpc/types.rs`
- 创建：`src-tauri/src/commands.rs`
- 修改：`src-tauri/src/main.rs`（注册 `invoke_handler`）

### Sub-task 3A：RPC 类型与 client

#### Step 3A.1：定义类型

`src-tauri/src/rpc/types.rs`：
```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize)]
pub struct RpcRequest<'a, P: Serialize> {
    pub jsonrpc: &'a str,
    pub id: &'a str,
    pub method: &'a str,
    pub params: P,
}

#[derive(Deserialize, Debug)]
pub struct RpcResponse<R> {
    pub result: Option<R>,
    pub error: Option<RpcError>,
}

#[derive(Deserialize, Debug)]
pub struct RpcError {
    pub code: i64,
    pub message: String,
}

#[derive(Deserialize, Debug, Clone, Serialize)]
pub struct Aria2Status {
    pub gid: String,
    pub status: String,                // "active" | "waiting" | "paused" | "complete" | "error" | "removed"
    #[serde(rename = "totalLength")]
    pub total_length: String,
    #[serde(rename = "completedLength")]
    pub completed_length: String,
    #[serde(rename = "downloadSpeed")]
    pub download_speed: String,
    #[serde(rename = "errorCode", default)]
    pub error_code: Option<String>,
    #[serde(rename = "errorMessage", default)]
    pub error_message: Option<String>,
    #[serde(default)]
    pub files: Vec<Aria2File>,
    #[serde(rename = "bittorrent", default)]
    pub bittorrent: Option<serde_json::Value>,
}

#[derive(Deserialize, Debug, Clone, Serialize)]
pub struct Aria2File {
    pub path: String,
    pub length: String,
}
```

#### Step 3A.2：写 client

`src-tauri/src/rpc/client.rs`：
```rust
use serde::{Serialize, de::DeserializeOwned};
use serde_json::json;
use super::types::{RpcRequest, RpcResponse, Aria2Status};

pub struct Aria2Client {
    pub base_url: String,
    pub secret: String,
    http: reqwest::Client,
}

impl Aria2Client {
    pub fn new(port: u16, token: &str) -> Self {
        Self {
            base_url: format!("http://127.0.0.1:{}/jsonrpc", port),
            secret: format!("token:{}", token),
            http: reqwest::Client::new(),
        }
    }

    async fn call<P: Serialize, R: DeserializeOwned>(&self, method: &str, mut params: Vec<serde_json::Value>) -> Result<R, String> {
        params.insert(0, serde_json::Value::String(self.secret.clone()));
        let req = RpcRequest { jsonrpc: "2.0", id: "1", method, params };
        let resp: RpcResponse<R> = self.http.post(&self.base_url).json(&req).send().await
            .map_err(|e| format!("transport: {}", e))?
            .json().await.map_err(|e| format!("decode: {}", e))?;
        if let Some(e) = resp.error {
            return Err(format!("aria2 error {}: {}", e.code, e.message));
        }
        resp.result.ok_or_else(|| "empty result".into())
    }

    pub async fn add_uri(&self, uris: Vec<String>) -> Result<String, String> {
        self.call("aria2.addUri", vec![json!(uris)]).await
    }

    pub async fn add_torrent(&self, torrent_b64: String) -> Result<String, String> {
        self.call("aria2.addTorrent", vec![json!(torrent_b64)]).await
    }

    pub async fn pause(&self, gid: &str) -> Result<String, String> {
        self.call("aria2.pause", vec![json!(gid)]).await
    }

    pub async fn unpause(&self, gid: &str) -> Result<String, String> {
        self.call("aria2.unpause", vec![json!(gid)]).await
    }

    pub async fn remove(&self, gid: &str) -> Result<String, String> {
        self.call("aria2.remove", vec![json!(gid)]).await
    }

    pub async fn remove_download_result(&self, gid: &str) -> Result<String, String> {
        self.call("aria2.removeDownloadResult", vec![json!(gid)]).await
    }

    pub async fn tell_active(&self) -> Result<Vec<Aria2Status>, String> {
        self.call("aria2.tellActive", vec![]).await
    }

    pub async fn tell_waiting(&self) -> Result<Vec<Aria2Status>, String> {
        self.call("aria2.tellWaiting", vec![json!(0), json!(1000)]).await
    }

    pub async fn tell_stopped(&self) -> Result<Vec<Aria2Status>, String> {
        self.call("aria2.tellStopped", vec![json!(0), json!(1000)]).await
    }
}
```

`src-tauri/src/rpc/mod.rs`：
```rust
pub mod client;
pub mod types;
pub use client::Aria2Client;
pub use types::Aria2Status;
```

#### Step 3A.3：smoke 测试（延后到 3C 手动验证）

集成测试需要先把项目改成 lib crate，MVP 阶段不做。改在 Sub-task 3C 用 DevTools 手动验证。

#### Step 3A.4：提交

```bash
git add src-tauri/src/rpc/
git commit -m "feat(rpc): aria2 JSON-RPC client + 类型定义"
```

### Sub-task 3B：Tauri Commands（add/pause/resume/remove）

#### Step 3B.1：定义匹配设计 §4.4 的 AddInput 类型

`src-tauri/src/commands.rs`：
```rust
use serde::{Deserialize, Serialize};
use base64::{Engine as _, engine::general_purpose::STANDARD as B64};
use crate::rpc::Aria2Client;
use crate::sidecar::SidecarHandle;
use tauri::State;

#[derive(Deserialize)]
#[serde(tag = "kind")]
pub enum AddInput {
    Magnet { uri: String },
    TorrentPath { path: String },
}

// 修订 R2 Issue #7：camelCase 序列化 + 显式映射 aria2 code 14 到 DuplicateTask
#[derive(Serialize, Debug)]
#[serde(tag = "code", content = "data", rename_all = "camelCase")]
pub enum AddError {
    InvalidMagnet(String),
    TorrentFileNotFound(String),
    TorrentParseError(String),
    Aria2Unreachable(String),
    #[serde(rename_all = "camelCase")]
    DuplicateTask { existing_gid: String },  // 序列化为 {"existingGid": "..."}
}

// aria2 RPC 错误中包含 "code 14" → 已下载/正在下载，应回 DuplicateTask 而非 Aria2Unreachable
fn map_aria2_add_error(err: String) -> AddError {
    if err.contains("aria2 error 14") || err.contains("already being downloaded") {
        // aria2 错误消息通常含 GID，简单提取（生产代码可加正则）
        let existing_gid = err.split("GID#").nth(1)
            .and_then(|s| s.split_whitespace().next())
            .unwrap_or("")
            .to_string();
        AddError::DuplicateTask { existing_gid }
    } else {
        AddError::Aria2Unreachable(err)
    }
}

fn client(handle: &SidecarHandle) -> Aria2Client {
    // SidecarHandle.rpc 是无锁可读的视图（启动后不变）
    Aria2Client::new(handle.rpc.port, &handle.rpc.token)
}

#[tauri::command]
pub async fn add_task(input: AddInput, sidecar: State<'_, SidecarHandle>) -> Result<String, AddError> {
    let c = client(&sidecar);
    match input {
        AddInput::Magnet { uri } => {
            if !uri.starts_with("magnet:?") {
                return Err(AddError::InvalidMagnet("must start with magnet:?".into()));
            }
            c.add_uri(vec![uri]).await.map_err(map_aria2_add_error)
        }
        AddInput::TorrentPath { path } => {
            let bytes = std::fs::read(&path).map_err(|e| AddError::TorrentFileNotFound(e.to_string()))?;
            // 简单校验：torrent 文件以 "d" 开头（bencode dict）
            if !bytes.starts_with(b"d") {
                return Err(AddError::TorrentParseError("not a bencode dict".into()));
            }
            let b64 = B64.encode(&bytes);
            c.add_torrent(b64).await.map_err(map_aria2_add_error)
        }
    }
}

#[tauri::command]
pub async fn pause_task(gid: String, sidecar: State<'_, SidecarHandle>) -> Result<(), String> {
    client(&sidecar).pause(&gid).await.map(|_| ())
}

#[tauri::command]
pub async fn resume_task(gid: String, sidecar: State<'_, SidecarHandle>) -> Result<(), String> {
    client(&sidecar).unpause(&gid).await.map(|_| ())
}

/// 移除任务（修订 R1 Issue #7：完整实现 delete_files=true）
#[tauri::command]
pub async fn remove_task(gid: String, delete_files: bool, sidecar: State<'_, SidecarHandle>) -> Result<(), String> {
    let c = client(&sidecar);

    // 1. 如需删文件，先查任务详情拿到 file paths
    let file_paths: Vec<String> = if delete_files {
        // tellStatus 同时适用于 active/paused/stopped 任务
        match c.tell_status(&gid).await {
            Ok(status) => status.files.iter().map(|f| f.path.clone()).filter(|p| !p.is_empty()).collect(),
            Err(_) => Vec::new(),
        }
    } else { Vec::new() };

    // 2. aria2 删任务记录
    let _ = c.remove(&gid).await;
    let _ = c.remove_download_result(&gid).await;

    // 3. 删磁盘文件（仅在 file_paths 非空时；走 trash crate 而非直接 unlink，可恢复）
    for p in file_paths {
        let path = std::path::PathBuf::from(&p);
        if path.exists() {
            // 用 trash::delete 移到回收站，比 fs::remove_file 更安全
            if let Err(e) = trash::delete(&path) {
                eprintln!("failed to trash {}: {}", p, e);
            }
        }
    }
    Ok(())
}
```

`Cargo.toml` 加：`trash = "5"`（跨平台回收站库）。
`Aria2Client` 需补一个 `tell_status` 方法（在 Sub-task 3A 末尾追加）：
```rust
pub async fn tell_status(&self, gid: &str) -> Result<Aria2Status, String> {
    self.call("aria2.tellStatus", vec![json!(gid)]).await
}
```

往 `Cargo.toml` 加 `base64 = "0.22"`。

#### Step 3B.2：在 main.rs 注册 commands

```rust
.invoke_handler(tauri::generate_handler![
    commands::add_task,
    commands::pause_task,
    commands::resume_task,
    commands::remove_task,
    commands::poll_status,  // 在 3C 加
])
```

#### Step 3B.3：提交

```bash
git add src-tauri/src/commands.rs src-tauri/src/main.rs src-tauri/Cargo.toml src-tauri/Cargo.lock
git commit -m "feat(commands): add/pause/resume/remove 任务命令"
```

### Sub-task 3C：poll_status 聚合器

#### Step 3C.1：实现聚合器

往 `src-tauri/src/commands.rs` 追加：
```rust
use crate::rpc::Aria2Status;

#[tauri::command]
pub async fn poll_status(sidecar: State<'_, SidecarHandle>) -> Result<Vec<Aria2Status>, String> {
    let c = client(&sidecar);
    let (a, w, s) = tokio::join!(
        c.tell_active(),
        c.tell_waiting(),
        c.tell_stopped(),
    );
    let mut all = Vec::new();
    all.extend(a?);
    all.extend(w?);
    all.extend(s?);
    Ok(all)
}
```

#### Step 3C.2：手动验证

在 Tauri dev 浏览器 DevTools 控制台：
```javascript
const { invoke } = window.__TAURI__.core;
await invoke('add_task', { input: { kind: 'Magnet', uri: 'magnet:?xt=urn:btih:08ada5a7a6183aae1e09d831df6748d566095a10' } });
// 返回 GID 字符串
await invoke('poll_status');
// 返回 Aria2Status 数组
```

（上面的 magnet 是著名的 Sintel demo 种子。）

#### Step 3C.3：提交

```bash
git add src-tauri/src/commands.rs
git commit -m "feat(commands): poll_status 聚合器（active+waiting+stopped）"
```

**验证清单：**
- [ ] Rust 全部测试通过（`cargo test`）
- [ ] 手动 `invoke('add_task', ...)` 返回 GID
- [ ] 手动 `invoke('poll_status')` 返回数组
- [ ] 前端代码搜索：永远不应出现 `port` 或 `token`

---

## Task 4：Design Tokens + Tailwind 配置 + 禁裸色 lint

**实现：** §5.1 Design Tokens

**目标：** 单一来源 `tokens.json` 驱动 Tailwind theme。ESLint 禁止 `text-[#...]` 这种内联色值。预留漂移检测脚本。

**前置依赖：** Task 1

**文件：**
- 创建：`src/styles/tokens.json`
- 创建：`src/styles/index.css`
- 创建：`tailwind.config.js`
- 创建：`postcss.config.js`
- 创建：`src/styles/pencil_token_snapshot.json`
- 创建：`scripts/check-tokens-drift.ts`
- 创建：`eslint.config.js`（或 `.eslintrc.cjs`）
- 修改：`src/main.tsx`（导入 index.css）
- 修改：`package.json`（添加 dev deps + scripts）

### Step 4.1：写 tokens.json

按设计 §5.1 原样复制：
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

### Step 4.2：装 Tailwind 3.4

```bash
npm install -D tailwindcss@3.4 postcss autoprefixer
npx tailwindcss init -p
```

### Step 4.3：写 `tailwind.config.js`

```js
const tokens = require('./src/styles/tokens.json');
module.exports = {
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: {
    colors: tokens.color,
    fontFamily: tokens.font,
    borderRadius: Object.fromEntries(
      Object.entries(tokens.radius).map(([k, v]) => [k, `${v}px`])
    ),
    spacing: Object.fromEntries(
      Object.entries(tokens.spacing).map(([k, v]) => [k, `${v}px`])
    ),
  },
  plugins: [],
};
```

### Step 4.4：写 `src/styles/index.css`

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

html, body, #root {
  height: 100%;
  margin: 0;
  font-family: theme('fontFamily.sans');
  background: theme('colors.bg');
  color: theme('colors.fg-primary');
}
```

修改 `src/main.tsx` 导入 `./styles/index.css`。

### Step 4.5：禁裸色 lint（修订 R1 Issue #10：用 grep 脚本，不靠 ESLint AST）

> ESLint 的 `no-restricted-syntax` 用 AST selector 匹配 JSX className 字符串字面量很脆弱（JSX 模板表达式、动态拼接、字符串字面量在 AST 中位置都不一样），容易变成空规则。用专门的 grep 扫描更可靠且可验证。

写 `scripts/check-naked-colors.sh`：
```bash
#!/bin/bash
set -e
# 扫描 src/ 下所有 .ts/.tsx，禁止 Tailwind arbitrary color value 写法
# 命中 text-[#xxx]/bg-[#xxx]/border-[#xxx]/fill-[#xxx]/stroke-[#xxx] 即报错
PATTERN='(text|bg|border|fill|stroke)-\[#[0-9a-fA-F]'

if grep -rEn "$PATTERN" src/ 2>/dev/null; then
  echo ""
  echo "❌ 检测到裸色值。请使用 tokens.json 派生的 Tailwind theme class（如 bg-primary、text-error）。"
  exit 1
fi
echo "✅ 无裸色值"
```

`chmod +x scripts/check-naked-colors.sh`。

加 npm script：
```json
"lint:colors": "bash scripts/check-naked-colors.sh",
"lint": "eslint src --max-warnings 0 && npm run lint:colors"
```

仍装基础 ESLint 工具（用于普通 TS lint）：
```bash
npm install -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-react
```

创建最小 `eslint.config.js`（不含裸色规则——交给 grep 脚本）：
```js
export default [
  { files: ['src/**/*.{ts,tsx}'] },
];
```

**自动化验证**（必须执行）：
1. 在 `src/App.tsx` 临时插入 `<div className="text-[#FF0000]" />`
2. `npm run lint:colors` → 必须 exit 1，输出含 "❌ 检测到裸色值"
3. 撤回临时改动
4. `npm run lint:colors` → exit 0，输出 "✅ 无裸色值"

### Step 4.6：写漂移 snapshot

`src/styles/pencil_token_snapshot.json`：
```json
{
  "lastSyncedAt": "2026-04-28T17:19:00Z",
  "pencilFontToken": "Geist",
  "manualColorPalette": {
    "primary":    "#5B5BF7",
    "success":    "#10B981",
    "error":      "#EF4444",
    "neutral-fg": "#9CA3AF",
    "bg":         "#FFFFFF",
    "divider":    "#F3F4F6",
    "fg-primary": "#111827",
    "fg-muted":   "#6B7280"
  }
}
```

### Step 4.7：写 `scripts/check-tokens-drift.ts`（修订 R1 Issue #11：本地 hash + 字段级 diff）

> 设计 §5.1 要求"基于 Pencil token 比对输出 drift"。仅看时间戳起不到内容防漂移作用。这里实现两层：
> 1. **本地快速检查**：tokens.json 与 snapshot.manualColorPalette 字段级 diff
> 2. **可选 MCP 对照**：脚本输出当前 tokens.json hash，由人工/CI 手动跑 `mcp__pencil__get_variables` 然后人工对比

```ts
import { readFileSync } from 'node:fs';
import { createHash } from 'node:crypto';

interface Snapshot {
  lastSyncedAt: string;
  pencilFontToken: string;
  manualColorPalette: Record<string, string>;
}

const tokensRaw = readFileSync('src/styles/tokens.json', 'utf8');
const tokens = JSON.parse(tokensRaw);
const snapshot: Snapshot = JSON.parse(
  readFileSync('src/styles/pencil_token_snapshot.json', 'utf8')
);
const tokensHash = createHash('sha256').update(tokensRaw).digest('hex').slice(0, 8);

console.log(`tokens.json hash: ${tokensHash}`);
console.log(`Last synced: ${snapshot.lastSyncedAt}`);

// 字段级 diff：snapshot.manualColorPalette vs tokens.color
const drifts: string[] = [];
const tokenColors = tokens.color as Record<string, string>;
for (const key of Object.keys(snapshot.manualColorPalette)) {
  const expected = snapshot.manualColorPalette[key];
  const actual = tokenColors[key];
  if (actual === undefined) {
    drifts.push(`  ❌ ${key}: snapshot 中存在但 tokens.json 已删除`);
  } else if (actual.toLowerCase() !== expected.toLowerCase()) {
    drifts.push(`  ⚠️ ${key}: snapshot=${expected}, current=${actual}`);
  }
}
for (const key of Object.keys(tokenColors)) {
  if (!(key in snapshot.manualColorPalette)) {
    drifts.push(`  ⚠️ ${key}: tokens.json 新增但 snapshot 未记录`);
  }
}

if (drifts.length > 0) {
  console.warn(`\n检测到 ${drifts.length} 处 token 漂移：`);
  drifts.forEach((d) => console.warn(d));
  console.warn(`\n→ 请重跑 mcp__pencil__get_variables 确认 Pencil 设计稿是否同步变更`);
  console.warn(`→ 确认后更新 src/styles/pencil_token_snapshot.json 的 lastSyncedAt 和 manualColorPalette`);
  // 仅警告，不阻断（CI 可见但不卡住开发）
  process.exit(0);
}

const ageMs = Date.now() - new Date(snapshot.lastSyncedAt).getTime();
const ageDays = Math.floor(ageMs / 86400000);
if (ageDays > 30) {
  console.warn(`⚠️ tokens snapshot 已 ${ageDays} 天未同步。建议从 Pencil MCP 重新同步。`);
}
console.log(`✅ tokens 与 snapshot 一致`);
```

**验证**：
1. 修改 `tokens.json` 把 `primary` 从 `#5B5BF7` 改成 `#0000FF`
2. `npm run lint:tokens` → 输出含 `⚠️ primary: snapshot=#5B5BF7, current=#0000FF`
3. 撤回改动 → 输出 `✅ tokens 与 snapshot 一致`

加 npm script：`"lint:tokens": "tsx scripts/check-tokens-drift.ts"`。

装 `tsx`：
```bash
npm install -D tsx
```

### Step 4.8：smoke 测试

```bash
npm run lint
npm run lint:tokens
```
两者都应 exit 0。

试着往 App.tsx 加 `<div className="text-[#FF0000]" />` → `npm run lint` 必须 FAIL。
回退。

### Step 4.9：提交

```bash
git add src/styles/ tailwind.config.js postcss.config.js eslint.config.js \
        scripts/check-tokens-drift.ts package.json package-lock.json src/main.tsx
git commit -m "feat(design): tokens.json 单一来源 + Tailwind + 禁裸色 lint"
```

**验证清单：**
- [ ] `npm run lint` 通过
- [ ] `npm run lint:tokens` 通过
- [ ] 裸色用法触发 lint 错误
- [ ] dev 模式下 `bg-primary` 等 Tailwind class 渲染正确颜色

---

## Task 5：Zustand Store + 自适应轮询

**实现：** §4.6 自适应轮询、§4.8 状态模型

**目标：** 前端 store 用 normalized task map 维护状态，提供派生 selector，自适应轮询驱动按窗口可见性和活跃任务数调整频率。

**前置依赖：** Task 3、Task 4

**文件：**
- 创建：`src/store/tasks.ts`
- 创建：`src/store/types.ts`
- 创建：`src/lib/aria2-mapping.ts`
- 创建：`src/hooks/usePolling.ts`
- 创建：`src/lib/__tests__/aria2-mapping.test.ts`
- 修改：`src/App.tsx`（挂载 usePolling）
- 修改：`package.json`（加 zustand + vitest）

### Step 5.1：装依赖

```bash
npm install zustand
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

`vite.config.ts` 配 vitest：
```ts
/// <reference types="vitest" />
export default defineConfig({
  plugins: [react()],
  test: { environment: 'jsdom', globals: true },
});
```

### Step 5.2：定义类型（匹配设计 §4.8）

`src/store/types.ts`：
```ts
export type TaskStatus = 'active' | 'paused' | 'waiting' | 'complete' | 'error' | 'removed';
export type FileType = 'document' | 'archive' | 'video' | 'image' | 'other';
export type ErrorCategory = 'Network' | 'Disk' | 'Permission' | 'Metadata' | 'Unknown';

export interface TaskError {
  category: ErrorCategory;
  aria2Code: number;
  message: string;
  retryCount: number;
  nextRetryAt?: number;
  lastAttemptAt: number;
}

export interface Task {
  gid: string;
  fileName: string;
  fileType: FileType;
  totalBytes: number;
  completedBytes: number;
  downloadSpeed: number;
  status: TaskStatus;
  error?: TaskError;
  filePath?: string;
  addedAt: number;
}

export interface AppState {
  tasks: Map<string, Task>;
  aria2Connected: boolean;
  selectedGid?: string;
  pollIntervalMs: number;
}
```

### Step 5.3：写 aria2 → Task 映射（TDD）

`src/lib/__tests__/aria2-mapping.test.ts`：
```ts
import { describe, it, expect } from 'vitest';
import { aria2StatusToTask, detectFileType } from '../aria2-mapping';

describe('detectFileType', () => {
  it.each([
    ['movie.mp4', 'video'],
    ['notes.pdf', 'document'],
    ['data.zip', 'archive'],
    ['photo.jpg', 'image'],
    ['unknown.xyz', 'other'],
  ])('%s 应被识别为 %s', (name, expected) => {
    expect(detectFileType(name)).toBe(expected);
  });
});

describe('aria2StatusToTask', () => {
  it('正确映射基础 active 状态', () => {
    const status = {
      gid: 'abc123',
      status: 'active',
      totalLength: '1000000',
      completedLength: '500000',
      downloadSpeed: '100000',
      files: [{ path: '/downloads/test.mp4', length: '1000000' }],
    };
    const t = aria2StatusToTask(status as any, Date.now());
    expect(t.gid).toBe('abc123');
    expect(t.status).toBe('active');
    expect(t.totalBytes).toBe(1000000);
    expect(t.completedBytes).toBe(500000);
    expect(t.downloadSpeed).toBe(100000);
    expect(t.fileName).toBe('test.mp4');
    expect(t.fileType).toBe('video');
  });
});
```

跑：`npm test -- --run` → 预期失败。

### Step 5.4：实现映射

`src/lib/aria2-mapping.ts`：
```ts
import type { Task, FileType, TaskStatus } from '../store/types';

const TYPE_MAP: Record<string, FileType> = {
  mp4: 'video', mkv: 'video', avi: 'video', mov: 'video', webm: 'video',
  pdf: 'document', doc: 'document', docx: 'document', txt: 'document',
  zip: 'archive', rar: 'archive', '7z': 'archive', 'tar': 'archive', 'gz': 'archive',
  jpg: 'image', jpeg: 'image', png: 'image', gif: 'image', webp: 'image',
};

export function detectFileType(fileName: string): FileType {
  const ext = fileName.split('.').pop()?.toLowerCase() ?? '';
  return TYPE_MAP[ext] ?? 'other';
}

export function aria2StatusToTask(s: any, addedAt: number): Task {
  const filePath = s.files?.[0]?.path ?? '';
  const fileName = filePath.split('/').pop() ?? s.gid;
  return {
    gid: s.gid,
    fileName,
    fileType: detectFileType(fileName),
    totalBytes: parseInt(s.totalLength, 10) || 0,
    completedBytes: parseInt(s.completedLength, 10) || 0,
    downloadSpeed: parseInt(s.downloadSpeed, 10) || 0,
    status: s.status as TaskStatus,
    filePath: filePath || undefined,
    addedAt,
    // error 与 retry 由 Task 8 逻辑填充
  };
}
```

跑：`npm test -- --run` → 预期 6 通过。

### Step 5.5：写 Zustand store

`src/store/tasks.ts`：
```ts
import { create } from 'zustand';
import type { AppState, Task } from './types';

interface Store extends AppState {
  upsertTasks: (tasks: Task[]) => void;
  setConnected: (connected: boolean) => void;
  setSelected: (gid?: string) => void;
  setPollInterval: (ms: number) => void;
  removeTask: (gid: string) => void;
}

export const useTasks = create<Store>((set) => ({
  tasks: new Map(),
  aria2Connected: false,
  selectedGid: undefined,
  pollIntervalMs: 1000,
  upsertTasks: (incoming) => set((s) => {
    const next = new Map(s.tasks);
    for (const t of incoming) {
      const prev = next.get(t.gid);
      next.set(t.gid, prev ? { ...prev, ...t } : t);
    }
    return { tasks: next };
  }),
  setConnected: (connected) => set({ aria2Connected: connected }),
  setSelected: (gid) => set({ selectedGid: gid }),
  setPollInterval: (ms) => set({ pollIntervalMs: ms }),
  removeTask: (gid) => set((s) => {
    const next = new Map(s.tasks);
    next.delete(gid);
    return { tasks: next };
  }),
}));
```

### Step 5.6：写 usePolling hook

`src/hooks/usePolling.ts`：
```ts
import { useEffect, useRef } from 'react';
import { invoke } from '@tauri-apps/api/core';
import { useTasks } from '../store/tasks';
import { aria2StatusToTask } from '../lib/aria2-mapping';

const INTERVAL_ACTIVE_VISIBLE = 1000;
const INTERVAL_IDLE = 10000;
// 修订 R3 Issue #2：删除 INTERVAL_ACTIVE_HIDDEN——后台直接 pause，无需该常量

// 修订 R1 Issue #9：后台时真正暂停（不调度），可见时立即拉一次
export function usePolling() {
  const { upsertTasks, setConnected, pollIntervalMs, setPollInterval } = useTasks();
  const timeoutRef = useRef<number | null>(null);
  const visibleRef = useRef(typeof document !== 'undefined' ? !document.hidden : true);
  const pausedRef = useRef(false);

  useEffect(() => {
    const onVisChange = () => {
      const nowVisible = !document.hidden;
      visibleRef.current = nowVisible;
      if (nowVisible && pausedRef.current) {
        pausedRef.current = false;
        if (timeoutRef.current) clearTimeout(timeoutRef.current);
        tick();
      }
    };
    document.addEventListener('visibilitychange', onVisChange);
    return () => document.removeEventListener('visibilitychange', onVisChange);
  }, []);

  function pickInterval(activeCount: number): number {
    if (activeCount === 0) return INTERVAL_IDLE;
    return INTERVAL_ACTIVE_VISIBLE;
  }

  async function tick() {
    if (!visibleRef.current) {
      // 完全暂停——不再调度。等 visibilitychange 唤醒。
      pausedRef.current = true;
      return;
    }
    try {
      const statuses = await invoke<any[]>('poll_status');
      setConnected(true);
      const now = Date.now();
      upsertTasks(statuses.map((s) => aria2StatusToTask(s, now)));
      const activeCount = statuses.filter((s) => s.status === 'active').length;
      const next = pickInterval(activeCount);
      if (next !== pollIntervalMs) setPollInterval(next);
      timeoutRef.current = window.setTimeout(tick, next);
    } catch (e) {
      setConnected(false);
      // RPC 失败不算"后台"，按短退避重试（除非用户切走窗口）
      timeoutRef.current = window.setTimeout(tick, 3000);
    }
  }

  useEffect(() => {
    tick();
    return () => { if (timeoutRef.current) clearTimeout(timeoutRef.current); };
  }, []);
}

```

### Step 5.7：在 App.tsx 挂载

```tsx
import { usePolling } from './hooks/usePolling';
function App() {
  usePolling();
  return <div>...</div>; // Task 6 填充 UI
}
```

### Step 5.8：手动验证

`npm run tauri dev` → DevTools 里 `invoke('add_task', ...)` 加任务 → 观察控制台：`useTasks` state 在 active 期间 ~1s 更新。

### Step 5.9：提交

```bash
git add src/store/ src/lib/ src/hooks/ src/App.tsx package.json package-lock.json vite.config.ts
git commit -m "feat(state): Zustand store + 自适应轮询驱动"
```

**验证清单（修订 R2 Issue #6：与 §5.6 后台 pause 实现保持一致）：**
- [ ] `npm test` 6+ 通过（mapping 测试）
- [ ] 手动加任务后 UI 收到更新
- [ ] 最小化窗口/切到其他 app → **轮询完全暂停**（DevTools Network 面板看不到 poll_status 请求）
- [ ] 切回窗口 → **立即触发一次 poll_status**（不等下个间隔）
- [ ] 无活跃任务（仅 paused/complete/error）→ 轮询降到 10s

---

## Task 6：TaskRow + TopBar 组件（5 个视觉状态）

**实现：** §5.2 五个核心状态、§5.3 顶部栏

**目标：** 像素级还原顶部栏与任务行 React 组件，覆盖 5 个状态。用 Pencil MCP 截图作为视觉基准。

**前置依赖：** Task 4、Task 5

**文件：**
- 创建：`src/components/TopBar.tsx`
- 创建：`src/components/TaskRow.tsx`
- 创建：`src/components/TaskRow/StatusActiveRow.tsx`
- 创建：`src/components/TaskRow/StatusCompleteRow.tsx`
- 创建：`src/components/TaskRow/StatusErrorRow.tsx`
- 创建：`src/components/TaskRow/StatusPausedRow.tsx`
- 创建：`src/components/icons/FileIcon.tsx`（document/archive/video/image）
- 创建：`src/lib/format.ts`（bytes/speed/eta 格式化）
- 创建：`src/lib/__tests__/format.test.ts`
- 修改：`src/App.tsx`（渲染 TopBar + 任务列表）

### Step 6.1：用 Pencil MCP 拉设计稿截图

（已存在 `docs/agents/screenshots/`。如果 Pencil .pen 最近改过，重新导出。）

### Step 6.2：format 工具（TDD）

测试（`src/lib/__tests__/format.test.ts`）：
```ts
import { describe, it, expect } from 'vitest';
import { formatBytes, formatSpeed, formatEta } from '../format';

describe('formatBytes', () => {
  it.each([
    [0, '0 B'],
    [1023, '1023 B'],
    [1024, '1.0 KB'],
    [1500000, '1.4 MB'],
    [1610612736, '1.5 GB'],
  ])('%i → %s', (b, s) => expect(formatBytes(b)).toBe(s));
});

describe('formatSpeed', () => {
  it.each([
    [0, '0 KB/s'],
    [12400000, '12.4 MB/s'],
    [8700000, '8.7 MB/s'],
  ])('%i → %s', (b, s) => expect(formatSpeed(b)).toBe(s));
});

describe('formatEta', () => {
  it('计算剩余时间（秒）', () => {
    const eta = formatEta(1000000, 500000, 100000);  // 5 秒
    expect(eta).toBe('剩余 5 秒');
  });
  it('格式化为分钟', () => {
    expect(formatEta(1000000, 0, 10000)).toBe('剩余 2 分钟');  // 100 秒向上取整 2 分钟
  });
});
```

实现（`src/lib/format.ts`）：
```ts
export function formatBytes(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`;
  const units = ['KB', 'MB', 'GB', 'TB'];
  let v = bytes / 1024, i = 0;
  while (v >= 1024 && i < units.length - 1) { v /= 1024; i++; }
  return `${v.toFixed(1)} ${units[i]}`;
}

export function formatSpeed(bytesPerSec: number): string {
  if (bytesPerSec < 1024) return `0 KB/s`;
  if (bytesPerSec < 1024 * 1024) return `${(bytesPerSec / 1024).toFixed(1)} KB/s`;
  return `${(bytesPerSec / 1024 / 1024).toFixed(1)} MB/s`;
}

export function formatEta(totalBytes: number, completedBytes: number, speedBps: number): string {
  if (speedBps === 0) return '—';
  const remainingBytes = totalBytes - completedBytes;
  const seconds = Math.ceil(remainingBytes / speedBps);
  if (seconds < 60) return `剩余 ${seconds} 秒`;
  if (seconds < 3600) return `剩余 ${Math.ceil(seconds / 60)} 分钟`;
  return `剩余 ${Math.ceil(seconds / 3600)} 小时`;
}
```

跑 `npm test -- --run` → 全部通过。

提交：
```bash
git add src/lib/format.ts src/lib/__tests__/format.test.ts
git commit -m "feat(format): bytes/speed/eta 格式化函数 + 测试"
```

### Step 6.3：FileIcon 组件

`src/components/icons/FileIcon.tsx`——用 SVG 包装匹配 Pencil 设计的图标（document、archive、video、image、other）。形状接近的用 lucide-react，否则从 Pencil 抽 SVG path。

```bash
npm install lucide-react
```

```tsx
import { FileText, Archive, Video, Image, File } from 'lucide-react';
import type { FileType } from '../../store/types';

const ICON_MAP = {
  document: FileText,
  archive: Archive,
  video: Video,
  image: Image,
  other: File,
};

export function FileIcon({ type, className }: { type: FileType; className?: string }) {
  const Icon = ICON_MAP[type];
  return <Icon className={className ?? 'w-6 h-6 text-primary'} strokeWidth={1.5} />;
}
```

### Step 6.4：TopBar

`src/components/TopBar.tsx`：
```tsx
import { Search, Plus } from 'lucide-react';

export function TopBar({ onAdd }: { onAdd: () => void }) {
  return (
    <header
      data-tauri-drag-region
      className="h-[60px] flex items-center justify-between px-4 border-b border-divider bg-bg"
    >
      {/* mac 上 traffic-light 占位 */}
      <div className="w-[80px]" />
      <div className="flex items-center gap-3">
        <button className="p-2 text-fg-muted hover:text-fg-primary" aria-label="搜索">
          <Search className="w-5 h-5" />
        </button>
        <button
          onClick={onAdd}
          className="w-10 h-10 rounded-full bg-primary text-bg flex items-center justify-center hover:opacity-90"
          aria-label="添加任务"
        >
          <Plus className="w-5 h-5" />
        </button>
      </div>
    </header>
  );
}
```

### Step 6.5：TaskRow 状态变体（修订 R1 Issue #12：按 row variant 分别 commit）

> 4 个 row variant 实现独立。**每完成一个 variant 立即提交**：
> - `feat(ui): TaskRow Active 变体`
> - `feat(ui): TaskRow Complete 变体`
> - `feat(ui): TaskRow Error 变体`
> - `feat(ui): TaskRow Paused 变体`
>
> 不要等四个全写完再一起 commit——出问题难二分。

`src/components/TaskRow.tsx`（dispatcher，第一个 commit 包含）：
```tsx
import type { Task } from '../store/types';
import { StatusActiveRow } from './TaskRow/StatusActiveRow';
import { StatusCompleteRow } from './TaskRow/StatusCompleteRow';
import { StatusErrorRow } from './TaskRow/StatusErrorRow';
import { StatusPausedRow } from './TaskRow/StatusPausedRow';

export function TaskRow({ task }: { task: Task }) {
  switch (task.status) {
    case 'complete': return <StatusCompleteRow task={task} />;
    case 'error':    return <StatusErrorRow task={task} />;
    case 'paused':   return <StatusPausedRow task={task} />;
    default:         return <StatusActiveRow task={task} />;
  }
}
```

`StatusActiveRow.tsx`：
```tsx
import type { Task } from '../../store/types';
import { FileIcon } from '../icons/FileIcon';
import { formatSpeed, formatEta } from '../../lib/format';

export function StatusActiveRow({ task }: { task: Task }) {
  const pct = task.totalBytes > 0 ? task.completedBytes / task.totalBytes : 0;
  return (
    <div className="flex items-center gap-3 px-4 py-3 border-b border-divider">
      <FileIcon type={task.fileType} />
      <div className="flex-1 min-w-0">
        <div className="text-fg-primary truncate">{task.fileName}</div>
        <div className="h-[2px] bg-divider mt-1 relative">
          <div
            className="absolute inset-y-0 left-0 bg-primary"
            style={{ width: `${pct * 100}%` }}
          />
        </div>
      </div>
      <div className="text-right font-mono text-sm shrink-0">
        <div className="text-fg-primary">{formatSpeed(task.downloadSpeed)}</div>
        <div className="text-fg-muted text-xs">~{formatEta(task.totalBytes, task.completedBytes, task.downloadSpeed)}</div>
      </div>
    </div>
  );
}
```

`StatusCompleteRow.tsx`：
```tsx
import { Check } from 'lucide-react';
import type { Task } from '../../store/types';
import { FileIcon } from '../icons/FileIcon';
import { formatBytes } from '../../lib/format';

export function StatusCompleteRow({ task }: { task: Task }) {
  return (
    <div className="flex items-center gap-3 px-4 py-3 border-b border-divider">
      <FileIcon type={task.fileType} />
      <div className="flex-1 min-w-0">
        <div className="text-fg-primary truncate">{task.fileName}</div>
        <div className="text-fg-muted text-sm">{formatBytes(task.totalBytes)}</div>
      </div>
      <div className="w-7 h-7 rounded-full border-2 border-success flex items-center justify-center shrink-0">
        <Check className="w-4 h-4 text-success" strokeWidth={3} />
      </div>
    </div>
  );
}
```

`StatusErrorRow.tsx`：
```tsx
import { AlertCircle } from 'lucide-react';
import type { Task } from '../../store/types';
import { FileIcon } from '../icons/FileIcon';

export function StatusErrorRow({ task }: { task: Task }) {
  const pct = task.totalBytes > 0 ? task.completedBytes / task.totalBytes : 0;
  return (
    <div className="flex items-center gap-3 px-4 py-3 border-b border-divider">
      <FileIcon type={task.fileType} className="w-6 h-6 text-error" />
      <div className="flex-1 min-w-0">
        <div className="text-fg-primary truncate">{task.fileName}</div>
        <div className="h-[2px] bg-divider mt-1 relative">
          <div className="absolute inset-y-0 left-0 bg-error" style={{ width: `${pct * 100}%` }} />
        </div>
        <div className="text-error text-sm mt-1">{task.error?.message ?? '出错'}</div>
      </div>
      <AlertCircle className="w-6 h-6 text-error shrink-0" />
    </div>
  );
}
```

`StatusPausedRow.tsx`：
```tsx
import type { Task } from '../../store/types';
import { FileIcon } from '../icons/FileIcon';
import { formatBytes } from '../../lib/format';

export function StatusPausedRow({ task }: { task: Task }) {
  const pct = task.totalBytes > 0 ? task.completedBytes / task.totalBytes : 0;
  return (
    <div className="flex items-center gap-3 px-4 py-3 border-b border-divider opacity-60">
      <FileIcon type={task.fileType} className="w-6 h-6 text-neutral-fg" />
      <div className="flex-1 min-w-0">
        <div className="text-fg-muted truncate">{task.fileName}</div>
        <div className="h-[2px] bg-divider mt-1 relative">
          <div className="absolute inset-y-0 left-0 bg-neutral-fg" style={{ width: `${pct * 100}%` }} />
        </div>
        <div className="text-fg-muted text-sm">已暂停 — {formatBytes(task.completedBytes)} / {formatBytes(task.totalBytes)}</div>
      </div>
      <div className="text-right font-mono text-sm shrink-0">
        <div className="text-fg-muted">0 KB/s</div>
      </div>
    </div>
  );
}
```

### Step 6.6：接入 App

`src/App.tsx`：
```tsx
import { usePolling } from './hooks/usePolling';
import { useTasks } from './store/tasks';
import { TopBar } from './components/TopBar';
import { TaskRow } from './components/TaskRow';

function App() {
  usePolling();
  const tasks = Array.from(useTasks((s) => s.tasks).values());
  return (
    <div className="h-screen flex flex-col">
      <TopBar onAdd={() => {/* Task 7 实现 */}} />
      <main className="flex-1 overflow-auto">
        {tasks.map((t) => <TaskRow key={t.gid} task={t} />)}
      </main>
    </div>
  );
}
export default App;
```

### Step 6.7：对照设计稿做视觉验证

每个状态人工造一个 fixture task，对照 PNG：
1. 加任务 → 等到 `active` → dev 窗口截图 → 对照 `docs/agents/screenshots/downloading-state.png`（肉眼 ≤5%）
2. 暂停 → 对照 `paused-state.png`
3. 让它完成（用小文件）→ 对照 `completed-state.png`
4. 错的 magnet → 检查 Error 变体

需要重拉时用 Pencil MCP：
```
mcp__pencil__get_screenshot(filePath: "/Users/loopq/dev/git/loopq/tinydownload/tinydownload.pen", nodeId: "RDqXM")
```

### Step 6.8：提交

```bash
git add src/components/ src/lib/format.ts src/lib/__tests__/format.test.ts src/App.tsx package.json package-lock.json
git commit -m "feat(ui): TaskRow 5 状态变体 + TopBar"
```

**验证清单：**
- [ ] 4 个 row 变体都能渲染无控制台错误
- [ ] 与设计截图视觉 diff ≤5%
- [ ] `npm run lint` 仍通过（无裸色）

---

## Task 7：DropZone（路径模式）+ AddSheet

**实现：** §4.4 数据流（前端只传路径）、§5.2 Empty State 拖拽区

**目标：** 整个窗口都是拖拽目标。拖入 `.torrent` → invoke `add_task` 传路径。AddSheet 弹窗用于粘贴磁力链接。

**前置依赖：** Task 6

**文件：**
- 创建：`src/components/DropZone.tsx`
- 创建：`src/components/AddSheet.tsx`
- 修改：`src/App.tsx`
- 修改：`src-tauri/tauri.conf.json`（开启 `windows.dragDropEnabled`）

### Step 7.1：开启 Tauri 拖拽

`src-tauri/tauri.conf.json` 的 `app.windows[0]` 下：
```json
"dragDropEnabled": true
```

### Step 7.2：写 DropZone

`src/components/DropZone.tsx`：
```tsx
import { useEffect, useState } from 'react';
import { listen } from '@tauri-apps/api/event';
import { invoke } from '@tauri-apps/api/core';

export function DropZone({ children }: { children: React.ReactNode }) {
  const [isDragging, setIsDragging] = useState(false);

  useEffect(() => {
    const unlistenP = Promise.all([
      listen('tauri://drag-enter', () => setIsDragging(true)),
      listen('tauri://drag-leave', () => setIsDragging(false)),
      listen<{ paths: string[] }>('tauri://drag-drop', async (e) => {
        setIsDragging(false);
        for (const path of e.payload.paths) {
          if (path.toLowerCase().endsWith('.torrent')) {
            try {
              await invoke('add_task', { input: { kind: 'TorrentPath', path } });
            } catch (err) {
              console.error('add_task failed', err);
            }
          }
        }
      }),
    ]);
    return () => { unlistenP.then((fns) => fns.forEach((fn) => fn())); };
  }, []);

  return (
    <div className={`relative h-full ${isDragging ? 'ring-2 ring-primary ring-inset' : ''}`}>
      {children}
    </div>
  );
}
```

### Step 7.3：AddSheet 用于粘贴 magnet

`src/components/AddSheet.tsx`：
```tsx
import { useState } from 'react';
import { invoke } from '@tauri-apps/api/core';

export function AddSheet({ open, onClose }: { open: boolean; onClose: () => void }) {
  const [uri, setUri] = useState('');
  const [error, setError] = useState<string | null>(null);

  if (!open) return null;

  async function submit() {
    setError(null);
    try {
      await invoke('add_task', { input: { kind: 'Magnet', uri } });
      setUri('');
      onClose();
    } catch (e: any) {
      setError(typeof e === 'string' ? e : e.message ?? 'Failed');
    }
  }

  return (
    <div className="fixed inset-0 bg-fg-primary/30 flex items-start justify-center pt-32" onClick={onClose}>
      <div className="bg-bg rounded-md p-4 w-[480px] shadow-lg" onClick={(e) => e.stopPropagation()}>
        <h2 className="font-medium mb-2">添加磁力链接</h2>
        <input
          className="w-full px-3 py-2 border border-divider rounded-sm font-mono text-sm"
          placeholder="magnet:?xt=urn:btih:..."
          value={uri}
          onChange={(e) => setUri(e.target.value)}
          autoFocus
        />
        {error && <div className="text-error text-sm mt-2">{error}</div>}
        <div className="flex justify-end gap-2 mt-3">
          <button className="px-3 py-1 text-fg-muted" onClick={onClose}>取消</button>
          <button
            className="px-3 py-1 bg-primary text-bg rounded-sm disabled:opacity-50"
            disabled={!uri.startsWith('magnet:?')}
            onClick={submit}
          >添加</button>
        </div>
      </div>
    </div>
  );
}
```

### Step 7.4：接入 App

```tsx
function App() {
  usePolling();
  const tasks = Array.from(useTasks((s) => s.tasks).values());
  const [sheetOpen, setSheetOpen] = useState(false);
  return (
    <DropZone>
      <div className="h-screen flex flex-col">
        <TopBar onAdd={() => setSheetOpen(true)} />
        <main className="flex-1 overflow-auto">
          {tasks.map((t) => <TaskRow key={t.gid} task={t} />)}
        </main>
        <AddSheet open={sheetOpen} onClose={() => setSheetOpen(false)} />
      </div>
    </DropZone>
  );
}
```

### Step 7.5：手动验证

- 拖一个 `.torrent` 到窗口 → 任务出现
- 点 `+` → 粘贴 magnet → 点添加 → 任务出现
- 拖非 `.torrent` → 忽略（无错误弹出）

### Step 7.6：提交

```bash
git add src/components/DropZone.tsx src/components/AddSheet.tsx src/App.tsx src-tauri/tauri.conf.json
git commit -m "feat(ui): DropZone（路径模式）+ AddSheet 粘贴 magnet"
```

**验证清单：**
- [ ] Mac 上拖 .torrent 生效
- [ ] magnet 粘贴生效
- [ ] 拖拽时窗口边缘高亮
- [ ] IPC 不传 bytes（仅路径）

---

## Task 8：错误状态机 + 自动重试

**实现：** §4.7 错误状态机、§4.7.1 errorCode 映射表

**目标：** Rust 端 errorCode → category 映射（完整表 + 测试）。指数退避自动重试调度器。UI 显示重试倒计时。

**前置依赖：** Task 5、Task 6

**文件：**
- 创建：`src-tauri/src/error_map.rs`
- 创建：`src-tauri/src/retry.rs`
- 修改：`src-tauri/src/commands.rs`（poll_status 富化错误信息）
- 修改：`src/store/types.ts`（已有 TaskError；确认 shape 匹配）
- 修改：`src/components/TaskRow/StatusErrorRow.tsx`（显示重试倒计时）

### Sub-task 8A：errorCode → category 映射（TDD）

#### Step 8A.1a：先写测试和函数签名（实现 unimplemented!()）

`src-tauri/src/error_map.rs`：
```rust
#[derive(Debug, PartialEq, Clone, serde::Serialize)]
pub enum ErrorCategory { Network, Disk, Permission, Metadata, Unknown }

#[derive(Debug, PartialEq, Clone, serde::Serialize)]
pub struct ClassifiedError {
    pub category: ErrorCategory,
    pub aria2_code: i64,
    pub auto_retry: bool,
    pub message_hint: &'static str,
}

pub fn classify(_aria2_code: i64) -> ClassifiedError {
    unimplemented!("Step 8A.1c")
}

#[cfg(test)]
mod tests {
    use super::*;

    macro_rules! case { ($code:expr, $cat:ident, $retry:expr) => {
        let c = classify($code);
        assert_eq!(c.category, ErrorCategory::$cat, "code {}: cat", $code);
        assert_eq!(c.auto_retry, $retry, "code {}: retry", $code);
    } }

    #[test] fn network_codes() {
        case!(2, Network, true); case!(3, Network, true); case!(5, Network, true);
        case!(6, Network, true); case!(8, Network, true); case!(32, Network, true);
    }
    #[test] fn disk_codes_no_retry() {
        for c in [9, 10, 11, 12, 13] { case!(c, Disk, false); }
    }
    #[test] fn metadata_codes() {
        case!(15, Metadata, true); case!(16, Metadata, false);
        case!(24, Metadata, false); case!(25, Metadata, false); case!(27, Metadata, false);
    }
    #[test] fn unknown_codes() {
        case!(1, Unknown, false); case!(7, Unknown, false);
        case!(14, Unknown, false); case!(99, Unknown, false); case!(0, Unknown, false);
    }
}
```

注册到 `src-tauri/src/main.rs`：`mod error_map;`。

#### Step 8A.1b：跑测试确认失败

```bash
cargo test error_map 2>&1 | tee /tmp/8a1b.log
```
预期：4 个 panic（unimplemented!），日志 `0 passed; 4 failed`。

#### Step 8A.1c：写实现

替换 `classify` 函数体（types 与测试块从 8A.1a 已定义，仅替换 `classify` 实现）：
```rust
pub fn classify(aria2_code: i64) -> ClassifiedError {
    match aria2_code {
        1  => ClassifiedError { category: ErrorCategory::Unknown,    aria2_code, auto_retry: false, message_hint: "Unknown error" },
        2  => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Connection timeout" },
        3  => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Resource not found" },
        5  => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Speed too slow" },
        6  => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Network problem" },
        7  => ClassifiedError { category: ErrorCategory::Unknown,    aria2_code, auto_retry: false, message_hint: "Unfinished download (recovered from session)" },
        8  => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Server doesn't support resume" },
        9  => ClassifiedError { category: ErrorCategory::Disk,       aria2_code, auto_retry: false, message_hint: "Insufficient disk space" },
        10 => ClassifiedError { category: ErrorCategory::Disk,       aria2_code, auto_retry: false, message_hint: "File rename failed" },
        11 => ClassifiedError { category: ErrorCategory::Disk,       aria2_code, auto_retry: false, message_hint: "File already exists" },
        12 => ClassifiedError { category: ErrorCategory::Disk,       aria2_code, auto_retry: false, message_hint: "File rename failed" },
        13 => ClassifiedError { category: ErrorCategory::Disk,       aria2_code, auto_retry: false, message_hint: "File already exists locally" },
        14 => ClassifiedError { category: ErrorCategory::Unknown,    aria2_code, auto_retry: false, message_hint: "File already being downloaded" },
        15 => ClassifiedError { category: ErrorCategory::Metadata,   aria2_code, auto_retry: true,  message_hint: "File too short" },
        16 => ClassifiedError { category: ErrorCategory::Metadata,   aria2_code, auto_retry: false, message_hint: "Checksum failed" },
        24 => ClassifiedError { category: ErrorCategory::Metadata,   aria2_code, auto_retry: false, message_hint: "Invalid torrent file" },
        25 => ClassifiedError { category: ErrorCategory::Metadata,   aria2_code, auto_retry: false, message_hint: "Torrent parse failed" },
        27 => ClassifiedError { category: ErrorCategory::Metadata,   aria2_code, auto_retry: false, message_hint: "Invalid magnet URI" },
        32 => ClassifiedError { category: ErrorCategory::Network,    aria2_code, auto_retry: true,  message_hint: "Piece checksum mismatch" },
        _  => ClassifiedError { category: ErrorCategory::Unknown,    aria2_code, auto_retry: false, message_hint: "Unknown error" },
    }
}
```

#### Step 8A.1d：跑测试确认通过

```bash
cargo test error_map
```
预期：4 个测试 19 条断言全部通过。

#### Step 8A.1e：提交

```bash
git add src-tauri/src/error_map.rs src-tauri/src/main.rs
git commit -m "feat(error): aria2 errorCode → category 映射（TDD，设计 §4.7.1）"
```

### Sub-task 8B：重试调度器

#### Step 8B.1：实现 retry 策略

`src-tauri/src/retry.rs`：
```rust
use std::time::{Duration, Instant};
use crate::error_map::{ErrorCategory, classify};

pub struct RetryPolicy {
    pub category: ErrorCategory,
    pub max_attempts: u32,
}

impl RetryPolicy {
    pub fn for_category(cat: &ErrorCategory) -> Self {
        match cat {
            ErrorCategory::Network  => Self { category: cat.clone(), max_attempts: 5 },
            ErrorCategory::Metadata => Self { category: cat.clone(), max_attempts: 3 },
            _ => Self { category: cat.clone(), max_attempts: 0 },
        }
    }

    pub fn next_delay(&self, attempt: u32) -> Option<Duration> {
        if attempt >= self.max_attempts { return None; }
        Some(match self.category {
            ErrorCategory::Network  => {
                // 30s, 60s, 120s, 240s, 300s（封顶）
                let base = 30u64 * (1 << attempt.min(4));
                Duration::from_secs(base.min(300))
            }
            ErrorCategory::Metadata => Duration::from_secs(60),
            _ => return None,
        })
    }
}

#[derive(Debug, Clone, serde::Serialize)]
pub struct RetryState {
    pub attempt: u32,
    pub next_at: Option<Instant>,
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn network_retries_5_with_capped_backoff() {
        let p = RetryPolicy::for_category(&ErrorCategory::Network);
        assert_eq!(p.next_delay(0), Some(Duration::from_secs(30)));
        assert_eq!(p.next_delay(1), Some(Duration::from_secs(60)));
        assert_eq!(p.next_delay(2), Some(Duration::from_secs(120)));
        assert_eq!(p.next_delay(3), Some(Duration::from_secs(240)));
        assert_eq!(p.next_delay(4), Some(Duration::from_secs(300)));
        assert_eq!(p.next_delay(5), None);
    }

    #[test]
    fn disk_no_retry() {
        let p = RetryPolicy::for_category(&ErrorCategory::Disk);
        assert_eq!(p.next_delay(0), None);
    }

    #[test]
    fn metadata_3_attempts_fixed() {
        let p = RetryPolicy::for_category(&ErrorCategory::Metadata);
        assert_eq!(p.next_delay(0), Some(Duration::from_secs(60)));
        assert_eq!(p.next_delay(2), Some(Duration::from_secs(60)));
        assert_eq!(p.next_delay(3), None);
    }
}
```

#### Step 8B.2：跑 + 提交

```bash
cargo test retry
git add src-tauri/src/retry.rs
git commit -m "feat(retry): 按 category 的重试策略 + 退避"
```

### Sub-task 8C：poll_status 富化错误 + UI 集成

#### Step 8C.1：富化 poll_status 输出

修改 `src-tauri/src/commands.rs` 的 `poll_status`：对每个 `status == "error"` 的 `Aria2Status` 解析 `errorCode`，调 `classify(...)`，附加到返回值的新字段。

定义富化输出类型并更新返回签名：

```rust
#[derive(Serialize)]
pub struct EnrichedStatus {
    #[serde(flatten)]
    pub raw: Aria2Status,
    pub error_classification: Option<crate::error_map::ClassifiedError>,
}

#[tauri::command]
pub async fn poll_status(sidecar: State<'_, SidecarHandle>) -> Result<Vec<EnrichedStatus>, String> {
    let c = client(&sidecar);
    let (a, w, s) = tokio::join!(c.tell_active(), c.tell_waiting(), c.tell_stopped());
    let mut all: Vec<Aria2Status> = Vec::new();
    all.extend(a?); all.extend(w?); all.extend(s?);
    Ok(all.into_iter().map(|raw| {
        let code = raw.error_code.as_ref().and_then(|s| s.parse::<i64>().ok());
        let error_classification = code.map(crate::error_map::classify);
        EnrichedStatus { raw, error_classification }
    }).collect())
}
```

#### Step 8C.2：更新前端映射

`src/lib/aria2-mapping.ts`：处理 `error_classification` 字段，写入 `Task.error`。

```ts
export function aria2StatusToTask(s: any, addedAt: number, prev?: Task): Task {
  // ... 原有字段 ...
  let error = prev?.error;
  if (s.status === 'error' && s.error_classification) {
    const newCode = s.error_classification.aria2_code;
    const codeChanged = !prev?.error || prev.error.aria2Code !== newCode;
    error = {
      category: s.error_classification.category,
      aria2Code: newCode,
      message: s.error_classification.message_hint + (s.errorMessage ? `: ${s.errorMessage}` : ''),
      // 修订 R2 Issue #2：仅"首次进入 error"或"错误码变化"时初始化重试计数与时间戳
      // 否则保留 prev 值——后续 lastAttemptAt 只由 bumpRetry 在真正触发重试时更新
      retryCount: codeChanged ? 0 : (prev?.error?.retryCount ?? 0),
      lastAttemptAt: codeChanged ? Date.now() : (prev?.error?.lastAttemptAt ?? Date.now()),
    };
  } else if (s.status !== 'error') {
    error = undefined;
  }
  return { /* ... */, error };
}
```

**关键不变量**：`lastAttemptAt` 仅在两种情况下更新：(1) 错误首次出现或错误码变化（在此函数）；(2) 重试真正发起（在 `bumpRetry`，见 §8C.3）。轮询循环不会重置它，因此 `dueAt = lastAttemptAt + backoff` 是稳定的，不会被推后。

#### Step 8C.3：自动重试驱动（前端）

**修订 R1 Issue #8**：触发重试后必须立即回写 `retryCount + lastAttemptAt`，否则下个 tick 还会触发同一档位重试，造成风暴调用。

先在 `src/store/tasks.ts` 加重试状态更新 action：
```ts
interface Store extends AppState {
  // ... existing ...
  bumpRetry: (gid: string) => void;
}

bumpRetry: (gid) => set((s) => {
  const next = new Map(s.tasks);
  const t = next.get(gid);
  if (!t || !t.error) return s;
  next.set(gid, {
    ...t,
    error: {
      ...t.error,
      retryCount: t.error.retryCount + 1,
      lastAttemptAt: Date.now(),
    },
  });
  return { tasks: next };
}),
```

`src/hooks/useRetryDriver.ts`：
```ts
import { useEffect } from 'react';
import { invoke } from '@tauri-apps/api/core';
import { useTasks } from '../store/tasks';

const BACKOFF_S: Record<string, number[]> = {
  Network:  [30, 60, 120, 240, 300],
  Metadata: [60, 60, 60],
};

export function useRetryDriver() {
  const tasks = useTasks((s) => s.tasks);
  const bumpRetry = useTasks((s) => s.bumpRetry);

  useEffect(() => {
    const interval = setInterval(() => {
      const now = Date.now();
      tasks.forEach((t) => {
        if (t.status !== 'error' || !t.error) return;
        const sched = BACKOFF_S[t.error.category];
        if (!sched || t.error.retryCount >= sched.length) return;
        const dueAt = t.error.lastAttemptAt + sched[t.error.retryCount] * 1000;
        if (now < dueAt) return;
        // 关键：先 bump（占位）再 invoke，避免下个 tick 看到同样的 dueAt
        bumpRetry(t.gid);
        invoke('resume_task', { gid: t.gid }).catch((err) => {
          // resume 失败不回滚 retryCount——避免立刻重试
          console.warn('retry resume failed for', t.gid, err);
        });
      });
    }, 5000);
    return () => clearInterval(interval);
  }, [tasks, bumpRetry]);
}
```

**关键设计**：`bumpRetry` 在 `invoke` 之前调用——这样即使 invoke 异步未完成或失败，下个 tick 看到的 `retryCount + 1` + 新的 `lastAttemptAt` 已经把下次 dueAt 推到下一档退避，杜绝风暴。aria2 自身会在 resume 后重新尝试连接，状态会经下一个 `poll_status` 更新到 active 或继续 error。

在 `App.tsx` 挂载：`useRetryDriver();`，与 `usePolling()` 并列。

#### Step 8C.4：StatusErrorRow 显示倒计时

```tsx
// StatusErrorRow 内部
{task.error && task.error.category === 'Network' && task.error.retryCount < 5 && (
  <RetryCountdown task={task} />
)}
```

`RetryCountdown.tsx`（用 setInterval + state 的小组件）：
```tsx
function RetryCountdown({ task }: { task: Task }) {
  const sched = [30, 60, 120, 240, 300];
  const [now, setNow] = useState(Date.now());
  useEffect(() => {
    const id = setInterval(() => setNow(Date.now()), 1000);
    return () => clearInterval(id);
  }, []);
  const due = task.error!.lastAttemptAt + sched[task.error!.retryCount] * 1000;
  const remain = Math.max(0, Math.ceil((due - now) / 1000));
  return <span className="text-fg-muted text-xs"> {remain} 秒后重试</span>;
}
```

#### Step 8C.5：手动验证

加一个无效 magnet → 进入 error 状态 → UI 显示 "Invalid magnet URI"，无重试倒计时（Metadata 类别重试 3 次后停止）。

模拟网络错误：下载中拔 WiFi → 预期 Network 类别 + 倒计时可见。

#### Step 8C.6：提交

```bash
git add src-tauri/src/commands.rs src/lib/aria2-mapping.ts src/hooks/useRetryDriver.ts src/components/TaskRow/StatusErrorRow.tsx src/App.tsx
git commit -m "feat(error): poll_status 富化分类 + 自动重试驱动 + UI 倒计时"
```

**验证清单：**
- [ ] `cargo test error_map retry` 7+ 通过
- [ ] Network 错误重试 5 次后停止
- [ ] Disk 错误永不重试
- [ ] UI 显示按类别的提示文案 + 适用时显示倒计时

---

## Task 9：系统通知 + 在 Finder 中显示

**实现：** §2.1（必须有）、§9 Step 9

**目标：** 完成 → 原生通知。右键菜单提供"在 Finder 中显示" + 移除 + 暂停/继续。

**前置依赖：** Task 6、Task 8

**文件：**
- 创建：`src/hooks/useCompletionNotifier.ts`
- 创建：`src/components/TaskContextMenu.tsx`
- 修改：`src-tauri/src/commands.rs`（加 `reveal_in_folder`）
- 修改：`src-tauri/Cargo.toml`（添加 `opener` crate 或用 Tauri shell）
- 修改：`src-tauri/tauri.conf.json`（通知权限）

### Step 9.1：加 Tauri 通知插件

```bash
cd src-tauri && cargo add tauri-plugin-notification
cd .. && npm install @tauri-apps/plugin-notification
```

在 `src-tauri/src/main.rs` 注册：
```rust
.plugin(tauri_plugin_notification::init())
```

### Step 9.2：useCompletionNotifier hook

监听任务进入 `complete`，发送通知：
```ts
import { useEffect, useRef } from 'react';
import { useTasks } from '../store/tasks';
import { sendNotification, isPermissionGranted, requestPermission } from '@tauri-apps/plugin-notification';

export function useCompletionNotifier() {
  const tasks = useTasks((s) => s.tasks);
  const seen = useRef(new Set<string>());

  useEffect(() => {
    (async () => {
      let granted = await isPermissionGranted();
      if (!granted) granted = (await requestPermission()) === 'granted';
      if (!granted) return;
      tasks.forEach((t) => {
        if (t.status === 'complete' && !seen.current.has(t.gid)) {
          seen.current.add(t.gid);
          sendNotification({ title: '下载完成', body: t.fileName });  // 已是中文（设计 §文案策略）
        }
      });
    })();
  }, [tasks]);
}
```

在 App 挂载。

### Step 9.3：reveal_in_folder 命令

```rust
#[tauri::command]
pub fn reveal_in_folder(path: String) -> Result<(), String> {
    #[cfg(target_os = "macos")]
    {
        std::process::Command::new("open").args(["-R", &path]).status().map_err(|e| e.to_string())?;
    }
    #[cfg(target_os = "windows")]
    {
        std::process::Command::new("explorer").args(["/select,", &path]).status().map_err(|e| e.to_string())?;
    }
    Ok(())
}
```

在 invoke_handler 注册。

### Step 9.4：右键菜单

用 shadcn/ui ContextMenu。右键 TaskRow → 菜单：
- 暂停 / 继续（视状态而定）
- 在 Finder 中显示（如果 filePath 存在）
- 移除（含删除文件子选项）

引入 shadcn（一次性）：
```bash
npx shadcn@latest init
npx shadcn@latest add context-menu
```

`src/components/TaskContextMenu.tsx`：
```tsx
import { ContextMenu, ContextMenuTrigger, ContextMenuContent, ContextMenuItem } from './ui/context-menu';
import { invoke } from '@tauri-apps/api/core';
import type { Task } from '../store/types';

export function TaskContextMenu({ task, children }: { task: Task; children: React.ReactNode }) {
  return (
    <ContextMenu>
      <ContextMenuTrigger asChild>{children}</ContextMenuTrigger>
      <ContextMenuContent>
        {task.status === 'active' && (
          <ContextMenuItem onSelect={() => invoke('pause_task', { gid: task.gid })}>暂停</ContextMenuItem>
        )}
        {task.status === 'paused' && (
          <ContextMenuItem onSelect={() => invoke('resume_task', { gid: task.gid })}>继续</ContextMenuItem>
        )}
        {task.filePath && (
          <ContextMenuItem onSelect={() => invoke('reveal_in_folder', { path: task.filePath })}>在 Finder 中显示</ContextMenuItem>
        )}
        <ContextMenuItem onSelect={() => invoke('remove_task', { gid: task.gid, deleteFiles: false })}>从列表移除</ContextMenuItem>
        <ContextMenuItem className="text-error" onSelect={() => invoke('remove_task', { gid: task.gid, deleteFiles: true })}>移除并删除文件</ContextMenuItem>
      </ContextMenuContent>
    </ContextMenu>
  );
}
```

把 `TaskRow` 的渲染包在 `TaskContextMenu` 里。

### Step 9.5：手动测试

- 完成一个小下载 → 通知出现
- 右键 → 所有菜单项可用
- "显示"打开 Finder 并高亮文件

### Step 9.6：提交

```bash
git add src/hooks/useCompletionNotifier.ts src/components/TaskContextMenu.tsx src/components/ui/ \
        src-tauri/src/commands.rs src-tauri/src/main.rs src-tauri/Cargo.toml src-tauri/Cargo.lock \
        src-tauri/tauri.conf.json package.json package-lock.json
git commit -m "feat(integrate): 系统通知 + 在 Finder 中显示 + 右键菜单"
```

**验证清单：**
- [ ] 完成时弹出通知
- [ ] 显示打开 Finder/资源管理器
- [ ] 右键暂停/继续生效
- [ ] 移除（含/不含删除文件）都生效

---

## Task 10：Empty State 组件

**实现：** §5.2 Empty State

**目标：** `tasks` 为空时渲染居中收件箱图标 + 提示。整片区域仍是 drop target。

**前置依赖：** Task 7

**文件：**
- 创建：`src/components/EmptyState.tsx`
- 修改：`src/App.tsx`

### Step 10.1：Pencil 参考

```
mcp__pencil__get_screenshot(filePath: "/Users/loopq/dev/git/loopq/tinydownload/tinydownload.pen", nodeId: "RZpOs")
```

### Step 10.2：实现

```tsx
import { Inbox } from 'lucide-react';

export function EmptyState() {
  return (
    <div className="h-full flex flex-col items-center justify-center text-fg-muted">
      <Inbox className="w-16 h-16 mb-4" strokeWidth={1.5} />
      <p>拖入种子文件或磁力链接开始下载</p>
    </div>
  );
}
```

### Step 10.3：接入

```tsx
<main className="flex-1 overflow-auto">
  {tasks.length === 0 ? <EmptyState /> : tasks.map((t) => <TaskRow key={t.gid} task={t} />)}
</main>
```

### Step 10.4：与 `empty-state.png` 视觉对比

肉眼 ≤5%。

### Step 10.5：提交

```bash
git add src/components/EmptyState.tsx src/App.tsx
git commit -m "feat(ui): empty state 组件"
```

**验证清单：**
- [ ] 无任务时显示 empty state
- [ ] 在 empty 区域拖拽仍能创建任务
- [ ] 与设计 diff ≤5%

---

## Task 11：重启恢复验证

**实现：** §4.5 持久化

**目标：** 验证 aria2 `--save-session` 端到端循环正常。加一个集成测试。

**前置依赖：** Task 3

**文件：**
- 创建：`tests/restart-recovery.md`（手动测试脚本）

### Step 11.1：手动测试

1. 启动 app（`npm run tauri dev`）
2. 加 3 个 magnet，等每个都至少有 5% 进度
3. 强杀 app（Cmd+Q 或 `pkill -9 tinydownload`）
4. 验证 `~/Library/Application Support/com.tinydownload.app/session.txt` 存在且非空
5. 重启 app
6. 预期：3 个任务重新出现，进度保留（save 间隔 10s 内）
7. 每个任务继续下载

把这个写成 `tests/restart-recovery.md` 检查清单。

### Step 11.2：自动 smoke（可选）

如果太复杂跳过；上面手动测试即验收标准。

### Step 11.3：提交

```bash
git add tests/restart-recovery.md
git commit -m "docs(test): 重启恢复验收脚本"
```

**验证清单：**
- [ ] 手动测试通过
- [ ] session.txt 在下载中增长，仅在显式删除任务时清理

---

## Task 12：Windows 平台移植

**实现：** §8.2 Mac-first + Windows 平价

**前置依赖：** Task 1-11 全部已在 Mac 完成并验证

**目标：** 在 Windows 10/11 上实现相同功能，允许平台差异（窗口控件、路径、修饰键）。

**文件（可能修改）：**
- 修改：`scripts/prepare-sidecar.sh`（增加 Windows target 检测——或拆分 `prepare-sidecar.cmd`）
- 修改：`sidecar/checksums.txt`（加 Win SHA256）
- 修改：`src-tauri/src/sidecar/spawn.rs`（Windows 进程 kill 语义）
- 修改：`src-tauri/src/sidecar/conf.rs`（Windows ACL 替代 `0o600`）
- 修改：`src-tauri/src/commands.rs`（`reveal_in_folder` 已 cfg 隔离）

### Step 12.1：加 Windows aria2 二进制 + checksum

从官方 release 下载 `aria2-1.37.0-win-64bit-build1.zip`。计算 SHA256 追加到 `checksums.txt`。

更新 `prepare-sidecar.sh` 检测 Windows（或写并行的 `.cmd` 脚本）。

### Step 12.2：Windows owner-only ACL（修订 R1 Issue #4：不降级设计 §4.2 第 3 条）

> 设计 §4.2 明确要求"Windows ACL 仅 current user 可读"。不允许降级到"靠 %APPDATA% 默认 ACL"——后者依赖 Windows 默认配置，且不同管理员策略下行为不同。

往 `src-tauri/Cargo.toml` 加：
```toml
[target.'cfg(windows)'.dependencies]
windows-sys = { version = "0.59", features = ["Win32_Security", "Win32_Security_Authorization", "Win32_Storage_FileSystem", "Win32_Foundation"] }
```

`src-tauri/src/sidecar/conf.rs`：
```rust
#[cfg(unix)]
fn set_owner_only_perms(file: &fs::File, _path: &Path) -> io::Result<()> {
    use std::os::unix::fs::PermissionsExt;
    file.set_permissions(fs::Permissions::from_mode(0o600))
}

#[cfg(windows)]
fn set_owner_only_perms(_file: &fs::File, path: &Path) -> io::Result<()> {
    // 修订 R2 Issue #4：用 SID 而非用户名授权，避免域用户/空格名/本地化用户名问题。
    // 步骤：
    //   1. whoami /user /fo csv → 解析得到当前用户 SID（如 S-1-5-21-...）
    //   2. icacls <path> /inheritance:r → 切断继承
    //   3. icacls <path> /grant:r *<SID>:F → 仅当前用户 SID 完全控制
    //   4. 保留 SYSTEM (S-1-5-18) 完全控制，便于系统恢复/备份
    let path_str = path.to_str().ok_or_else(|| io::Error::new(io::ErrorKind::InvalidInput, "non-utf8 path"))?;

    let sid = current_user_sid()?;

    let r1 = std::process::Command::new("icacls").args([path_str, "/inheritance:r"]).status()?;
    if !r1.success() { return Err(io::Error::other("icacls inheritance:r failed")); }

    let r2 = std::process::Command::new("icacls")
        .args([path_str, "/grant:r", &format!("*{}:F", sid)])
        .status()?;
    if !r2.success() { return Err(io::Error::other("icacls grant current-user failed")); }

    let r3 = std::process::Command::new("icacls")
        .args([path_str, "/grant:r", "*S-1-5-18:F"])
        .status()?;
    if !r3.success() { return Err(io::Error::other("icacls grant SYSTEM failed")); }

    Ok(())
}

#[cfg(windows)]
fn current_user_sid() -> io::Result<String> {
    let out = std::process::Command::new("whoami").args(["/user", "/fo", "csv", "/nh"]).output()?;
    if !out.status.success() { return Err(io::Error::other("whoami failed")); }
    let s = String::from_utf8_lossy(&out.stdout);
    // 输出形如：`"DOMAIN\user","S-1-5-21-..."`
    let sid = s.split(',').nth(1)
        .map(|x| x.trim().trim_matches('"').to_string())
        .filter(|x| x.starts_with("S-1-"))
        .ok_or_else(|| io::Error::other("cannot parse SID from whoami output"))?;
    Ok(sid)
}
```

修改 `write_conf` 调用：把 `f.set_permissions(...)` 那段替换为 `set_owner_only_perms(&f, conf_path)?;`，统一走平台分支。

**验证清单（修订 R3 Issue #1：以 ACL 集合判断而非单一字符串样例）**：

Windows 端跑：
```cmd
icacls %APPDATA%\com.tinydownload.app\aria2.conf
```

**通过判定**（同时满足）：
- ✅ 必须包含：当前用户 SID（与 `whoami /user` 输出一致）的 `(F)` 完全控制条目
- ✅ 必须包含：`NT AUTHORITY\SYSTEM` 或 `*S-1-5-18` 的 `(F)` 条目（备份/恢复需要）
- ❌ **不得**包含：`BUILTIN\Users` / `Everyone` / `Authenticated Users` 的任何读权限条目
- ❌ **不得**包含：从父目录继承的 ACE（`I` 标志）

跨账户验证（如有第二个 Windows 用户账户）：
切到第二个账户尝试 `type %APPDATA%\com.tinydownload.app\aria2.conf` → 预期 "拒绝访问"。

### Step 12.3：进程 kill 语义

`SidecarHandle` 的 `Drop` 已经调 `child.kill()`——Windows 上能用。验证 aria2 不留僵尸进程。

### Step 12.4：在资源管理器中显示

已在 Step 9.3 用 `cfg(target_os = "windows")` 实现。

### Step 12.5：在 Windows 上跑

在 Windows 10/11 机器上：
```cmd
git clone <repo>
cd tinydownload
npm install
npm run prepare-sidecar
npm run tauri dev
```

走遍整个功能清单（Task 6、7、9、10、11）——每个行为必须与 Mac 一致。

### Step 12.6：每个状态在 Windows 上对照 `docs/agents/screenshots/*.png` 视觉 diff

肉眼 ≤5%（字体渲染会有差异，结构必须一致）。

### Step 12.7：提交

```bash
git add sidecar/checksums.txt scripts/prepare-sidecar.sh src-tauri/src/sidecar/conf.rs
git commit -m "feat(windows): 平台移植 — sidecar 权限、checksums、平价已验证"
```

**验证清单：**
- [ ] 前 11 个 task 的所有行为在 Windows 上工作
- [ ] 视觉 diff ≤5%
- [ ] Mac 回归：在 Mac 上重跑，无回退
- [ ] 没有裸的 `cfg(unix)` 散落在隔离平台模块之外

---

## Task 13：打包（自用 .dmg / .msi）

**实现：** §9 Step 13（自用）

**前置依赖：** Task 12

**目标：** 产出可安装的产物。跳过代码签名/Notarization（自用）。

**文件：** 无（用 Tauri bundler 默认）

### Step 13.1：Mac 构建

```bash
npm run tauri build
```
产物：`src-tauri/target/release/bundle/dmg/tinydownload_0.1.0_aarch64.dmg`

### Step 13.2：安装 + smoke 测试

把 .app 从 .dmg 拖到 `/Applications`。启动 → 走完 Task 7、9、10、11。

### Step 13.3：Windows 构建

在 Windows 机器上：
```cmd
npm run tauri build
```
产物：`src-tauri\target\release\bundle\msi\tinydownload_0.1.0_x64_en-US.msi`

### Step 13.4：安装 + smoke 测试

跑安装包 → 开始菜单快捷方式 → Task 7、9、10、11。

### Step 13.5：版本 tag（修订 R1 Issue #14：先 commit 再 tag）

```bash
# 1. 先做 release commit（空提交锚定版本）
git commit --allow-empty -m "release: v0.1.0 自用 MVP"
# 2. 再打 tag 指向这个 commit
git tag -a v0.1.0 -m "v0.1.0 自用 MVP"
# 3. 验证 tag 指向预期 commit
git show v0.1.0 --stat
```

**验证清单：**
- [ ] .dmg 在 Mac 上干净安装
- [ ] .msi 在 Windows 上干净安装
- [ ] 首次运行 aria2 sidecar 启动（活动监视器/任务管理器可见）

---

## Task 14：Distribution Gate Check（延后——分发阶段才做）

**状态：** **自用 MVP 阶段跳过。** 只在决定向自己两台机器以外分发时激活。

**实现：** §11 分发前清单

**前置依赖：** 已决定分发

**激活时执行：**

### Step 14.1：aria2 GPL 合规

- [ ] 决策：开源分发（项目用 GPL 兼容协议）OR 替换 aria2 为宽松协议引擎
- [ ] 若开源路径：
  - 安装包内附 `aria2-LICENSE-GPLv2.txt`
  - 安装包内附 `NOTICE` 引用 aria2 源码 URL
  - README 加 attribution
- [ ] 加 `scripts/check-distribution-gate.sh`：缺 NOTICE/LICENSE 文件则构建失败

### Step 14.2：macOS Notarization

- [ ] Apple Developer 账号
- [ ] `xcrun notarytool submit` 流程
- [ ] 嵌入 `tauri.conf.json` 构建钩子

### Step 14.3：Windows 验收矩阵

对以下环境跑 smoke 测试：
- [ ] Windows Defender 全新安装
- [ ] 360 安全卫士
- [ ] 火绒
- [ ] Avast
每个：安装、首次运行、加任务、完成下载。记录任何拦截/警告。提交误报申诉。

### Step 14.4：Sidecar SBOM

- [ ] 用当前 `cargo tree` + `npm ls --prod` 输出更新 `docs/agents/SBOM.md`
- [ ] 验证 aria2 上游二进制签名（如可用）

### Step 14.5：硬门禁

发布前最终命令：
```bash
bash scripts/check-distribution-gate.sh && npm run tauri build
```
脚本必须仅当上面所有清单项都验证后才 exit 0。

---

## 计划完成

已保存到 `docs/agents/2026-04-28-tinydownload-mvp-implementation-plan.md`。

**两种执行方式：**

**1. Subagent-Driven（当前会话）**——我每个 task 派发新 subagent，task 间做 code review，快速迭代。停在当前会话。

**2. Parallel Session（独立新会话）**——你开新 Claude Code 会话用 `superpowers:executing-plans`，批量执行带 checkpoint。适合超长执行。

**选哪个？**

---

## 评审历史

- **R1**（2026-04-28）：Codex 评审，3.7/10，NEEDS_REVISION。提出 14 个 issue（4 Critical / 5 High / 3 Medium / 1 Low / 1 Suggestion），全部采纳。
  - Critical 1：Cargo `=1.0.x` 语法不合法 → Step 1.2 改具体 patch 版本
  - Critical 2：sidecar 路径假设错 → Step 2D.4 重写用 Tauri resource API + target-triple 解析
  - Critical 3：`Child` 不 `Sync` → Step 2D.3 引入 `Arc<Mutex<SidecarState>>` + `SidecarRpcInfo` 视图
  - Critical 4：Windows ACL 降级与设计 §4.2 冲突 → Step 12.2 重写用 `icacls /inheritance:r + /grant:r`
  - High 5：TDD 伪闭环 → Step 2A.1 / 2B.1 / 8A.1 全部拆为 a/b/c/d/e（仅签名 → 失败 → 实现 → 通过 → commit）
  - High 6：缺单实例激活信号 → 加 Step 2A.2 用 `tauri-plugin-single-instance`
  - High 7：`delete_files=true` TODO 不能进 UI → Step 3B.1 用 `aria2.tellStatus + trash::delete` 完整实现
  - High 8：retry driver 风暴 → Step 8C.3 加 `bumpRetry` action 在 invoke 之前回写状态
  - High 9：后台轮询应 pause → Step 5.6 `tick` 不可见时直接 return（不再 schedule）
  - Medium 10：ESLint AST selector 不可靠 → Step 4.5 改 `scripts/check-naked-colors.sh` grep 脚本
  - Medium 11：token 漂移仅看时间戳 → Step 4.7 加字段级 diff
  - Medium 12：Step 6.5 颗粒度过大 → 拆按 row variant 分别 commit
  - Low 13：UI 文案中英混用 → 加文案策略章节 + 多处文案中文化
  - Suggestion 14：tag 在 commit 之后 → Step 13.5 调换顺序

- **R2**（2026-04-28）：Codex 评审，6.8/10，NEEDS_REVISION。R1 14 个 issue 中 7 ✅ Resolved + 7 ⚠️ Partial。R2 新增 7 个 issue，全部采纳：
  - Critical 1：`SidecarHandle` 无 `impl Drop` → Step 2D.3a 加 Drop 实现，Arc 引用计数 == 1 时调 shutdown
  - High 2：`bumpRetry` 被 mapping 重置抵消 → Step 8C.2 仅在错误码变化时重置 lastAttemptAt
  - High 3：`unsafe impl Send/Sync` 危险 → 删除，让编译器自动推导
  - High 4：Windows icacls 用户名不稳 → Step 12.2 用 `whoami /user` 解析 SID + `*S-1-5-...:F` 授权
  - Medium 5：单实例验收语义冲突 → Step 2D 验证清单改为"聚焦已运行实例 + 自身退出"
  - Medium 6：usePolling 验收清单陈旧 → Task 5 验证改为"完全暂停 + 切回立即拉一次"
  - Medium 7：AddError camelCase + DuplicateTask 未映射 → 加 `rename_all` + `map_aria2_add_error` 处理 code 14

- **R3**（2026-04-28）：Codex 评审，8.2/10，**MOSTLY_GOOD** ✅。R2 7 个 issue 中 6 ✅ Resolved + 1 ⚠️（ACL 验收文案）。R1 遗留 7 个 partial 中 4 个晋级 ✅，剩余 3 个仍 ⚠️ 但都属于"渐进改进项"非阻塞。R3 新发现仅 2 个，全部采纳：
  - Medium 1：Windows ACL 验收用单一字符串样例 → Step 12.2 改为"必须包含 / 不得包含"集合判定
  - Low 2：usePolling 残留常量 INTERVAL_ACTIVE_HIDDEN → 已删除

**剩余 ⚠️ Partial（不阻塞 MVP 启动，可在执行中持续优化）**：
- R1#5 TDD 严格度：仅高风险段 (2A/2B/8A) 强制三段式，其他保留紧凑写法
- R1#12 Step 颗粒度：6.5 已分段，2D/8C 仍为大块（合理：紧密耦合的 sub-step 不强拆）
- R2#4 Windows ACL：实现已用 SID + SYSTEM，验收文案在 R3 已修订；执行时若遇企业 AD 域差异再细化
