# cDownloader — 360° Architecture & Implementation Plan

## Goal Description
Build **cDownloader**, a lightweight Windows x64 download manager engineered for **near-zero background resource usage** while supporting:
1. **Direct & Debrid links** (Seedr, Torbox, HTTP/HTTPS) and **BitTorrent / Magnets** via headless `aria2c.exe`.
2. **JDownloader-style LinkGrabber & Package Grouping** (resolving multi-part `fuckingfast.co` and `datanodes.to` batches from FitGirl and grouping parts into one package).
3. **Automatic Post-Download Extraction** via a one-shot hook (`cDownloader-hook.exe`) + `7z.exe` (bundled via Inno64 tickbox or system-installed 7-Zip/WinRAR—no `tar.exe` fallback).
4. **Single Windows Installer** built with **Inno Setup 6 (`x64`)** featuring a tickbox to optionally bundle `7z.exe` + `7z.dll` and a per-user vs. all-users install toggle.

---

## User Review Required

> [!NOTE]
> **Build Toolchain Verification (Step 0)**
> - **Found:** `Node.js v24.19.0`, **Inno Setup 6** (`C:\Users\Aivin Koshy\AppData\Local\Programs\Inno Setup 6\ISCC.exe`), and **portable `w64devkit` C++ toolchain** at `D:\projects\AuDuo\tools\w64devkit\bin` (`gcc.exe`, `g++.exe`, `windres.exe`, `dlltool.exe`, `ar.exe`).
> - **Step 0 Setup:** Prepend `D:\projects\AuDuo\tools\w64devkit\bin` to `PATH` and use Rust's **`stable-x86_64-pc-windows-gnu`** toolchain (no bloated Visual Studio Build Tools needed!). If `rustup`/`cargo` is not installed yet, install via `winget install Rustlang.Rustup` and run `rustup default stable-x86_64-pc-windows-gnu`.

> [!NOTE]
> **Architecture: 3-Way User-Selectable Lifecycle**
> - **Head Open:** `cDownloader.exe` (Tauri v2 + WebView2) connects to `aria2c.exe` via WebSocket JSON-RPC (`ws://127.0.0.1:<port>/jsonrpc`).
> - **Mode 1 — Headless Background (Default, ~10 MB total):** Closing the window exits `cDownloader.exe` completely (**0 MB** UI/Rust RAM). Only `aria2c.exe` stays running, and `cDownloader-hook.exe` wakes for ~20 ms on file completion to update SQLite and trigger `7z.exe`.
> - **Mode 2 — Tray Mode (~18 MB total):** Closing the window destroys the WebView2 UI (**0 MB** WebView) and keeps a lightweight Rust system tray icon (~8 MB) + `aria2c.exe` (~10 MB) for live speed tooltips and Pause/Resume/Open quick actions.
> - **Mode 3 — Strict Exit (`0 MB` total):** Closing the window sends `aria2.shutdown` (flushing `aria2.session`) and exits everything.

---

## Open Questions

> [!IMPORTANT]
> Just **one** quick preference to confirm before we start:
> 1. **Frontend stack inside Tauri:** **Vanilla TypeScript + Vite** (recommended—zero framework overhead, matches [ui-preview.html](file:///d:/projects/cDownloader/ui-preview.html) directly) vs. **Svelte / React**?
>
> *(Locked in from your feedback: 3-way lifecycle choice including Tray Mode, Inno64 per-user/all-users toggle, `fuckingfast.co` + `datanodes.to` in v1, and 7-Zip-only extraction without `tar.exe`.)*

---

## System Architecture

### Process & Lifecycle Topology

```mermaid
flowchart TD
    UI["cDownloader.exe (Tauri v2 Ephemeral Head)<br/>WebView2 + Rust IPC<br/>Closed = 0 MB RAM"]
    ARIA["aria2c.exe (Headless Daemon)<br/>--enable-rpc --save-session<br/>Idle = ~5-15 MB RAM"]
    HOOK["cDownloader-hook.exe (One-shot CLI)<br/>Spawned on download complete<br/>Exits immediately after check/extract"]
    DB["SQLite (WAL Mode)<br/>%LOCALAPPDATA%/cDownloader/state.db"]
    CFG["settings.json<br/>%LOCALAPPDATA%/cDownloader/settings.json"]
    EXT["Extractor Cascade<br/>1. Bundled 7z.exe<br/>2. System 7-Zip / UnRAR<br/>3. Prompt user if missing"]

    UI <-->|"JSON-RPC WebSocket (:6800)"| ARIA
    UI <-->|"Reads / Writes Packages & Logs"| DB
    UI <-->|"Reads / Writes Preferences"| CFG
    ARIA -->|"--on-download-complete<br/>--on-bt-download-complete"| HOOK
    HOOK <-->|"Named Mutex + BEGIN IMMEDIATE"| DB
    HOOK -->|"Spawns when last part finishes"| EXT
```

### Multi-Part Batch Flow (e.g., FuckingFast 24-Part Repack)

```mermaid
sequenceDiagram
    actor User
    participant Head as cDownloader.exe (Head)
    participant DB as SQLite (WAL)
    participant Aria as aria2c.exe
    participant Hook as cDownloader-hook.exe
    participant SevenZ as 7z.exe

    User->>Head: Paste 24 fuckingfast.co URLs
    Head->>Head: Resolve CDN URLs & headers via reqwest
    Head->>DB: INSERT package + 24 pending parts
    Head->>Aria: aria2.addUri (with Referer/UA + gid mapping)
    Head->>DB: UPDATE parts with assigned aria2 GIDs
    User->>Head: Close window (Detached Mode -> Head exits, 0 MB)
    loop For each part 1..24
        Aria-->>Hook: Spawn on completion (gid, num_files, path)
        Hook->>Hook: Acquire Windows Named Mutex
        Hook->>DB: Mark gid = complete; check remaining != complete
        alt Parts remaining > 0
            Hook-->>Aria: Exit 0 (~20 ms)
        else All 24/24 parts complete
            Hook->>DB: Atomically mark package = extracting
            Hook->>SevenZ: Spawn 7z x fg-01.part01.rar -o<dest> -y
            SevenZ-->>Hook: Exit 0
            Hook->>Hook: Delete .rar parts (if enabled)
            Hook->>DB: Mark package = extracted
        end
    end
```

---

## Proposed Changes

All source files, sidecar binaries, build outputs, and installer scripts will stay strictly inside `D:\projects\cDownloader\`.

### 0. Workspace & Project Knowledge

#### [NEW] [PROJECT_KNOWLEDGE.md](file:///d:/projects/cDownloader/PROJECT_KNOWLEDGE.md)
Document canonical ground truths:
- Runtime architecture (`aria2c` headless + ephemeral Tauri v2 head + one-shot `cDownloader-hook.exe`, zero resident Rust process).
- Storage paths (`%LOCALAPPDATA%\cDownloader\state.db`, `settings.json`, `aria2.session`, `aria2.log`).
- Extractor resolution order and Inno Setup 6 (`ISCC.exe`) packaging rules.

---

### 1. Rust Workspace & Shared Core (`cdownloader-core`)

Structuring Rust as a Cargo workspace lets both `cDownloader.exe` (Tauri head) and `cDownloader-hook.exe` (tiny ~1.5 MB CLI with **no** WebView/Tauri dependencies) share the exact same DB, settings, and extractor logic.

#### [NEW] Cargo.toml (workspace root inside `src-tauri/` or `crates/`)
```toml
[workspace]
members = [
  "crates/cdownloader-core",
  "crates/cdownloader-hook",
  "src-tauri",
]
resolver = "2"
```

#### [NEW] crates/cdownloader-core/src/db.rs
SQLite (`rusqlite` with `bundled` feature) configured for safe concurrency between the ephemeral UI and one-shot hook:
```sql
PRAGMA journal_mode = WAL;
PRAGMA synchronous = NORMAL;
PRAGMA busy_timeout = 5000;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS packages (
  id              TEXT PRIMARY KEY,
  name            TEXT NOT NULL,
  dest_dir        TEXT NOT NULL,
  hoster          TEXT NOT NULL,        -- 'fuckingfast' | 'direct' | 'torrent'
  status          TEXT NOT NULL,        -- 'queued' | 'downloading' | 'extracting' | 'extracted' | 'failed'
  auto_extract    INTEGER NOT NULL DEFAULT 1,
  delete_archives INTEGER NOT NULL DEFAULT 1,
  created_at      INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS downloads (
  gid             TEXT PRIMARY KEY,
  package_id      TEXT NOT NULL REFERENCES packages(id) ON DELETE CASCADE,
  source_url      TEXT NOT NULL,
  filename        TEXT NOT NULL,
  total_bytes     INTEGER NOT NULL DEFAULT 0,
  status          TEXT NOT NULL,        -- 'queued' | 'active' | 'complete' | 'error'
  file_path       TEXT,
  part_index      INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE IF NOT EXISTS logs (
  id              INTEGER PRIMARY KEY AUTOINCREMENT,
  package_id      TEXT,
  level           TEXT NOT NULL,        -- 'info' | 'warn' | 'error'
  source          TEXT NOT NULL,        -- 'aria2' | 'resolver' | 'hook' | '7z'
  message         TEXT NOT NULL,
  created_at      INTEGER NOT NULL
);
```

#### [NEW] crates/cdownloader-core/src/settings.rs
Reads/writes `%LOCALAPPDATA%\cDownloader\settings.json`:
- `rpc_port` (default `6800`) & `rpc_secret` (auto-generated random 24-char token on first launch)
- `download_dir` (default `%USERPROFILE%\Downloads\cDownloader` or `D:\Downloads` when configured)
- `close_behavior`: `"detach"` (keep `aria2c`, exit UI) | `"tray"` (unload WebView2, keep tiny Rust tray + `aria2c`) | `"strict_exit"` (shutdown `aria2c`, exit UI)
- `extractor_mode`: `"auto"` (`bundled 7z` → `system 7z / UnRAR`) | `"bundled"` | `"system"`
- `max_connections` (`-x 16 -s 16`), `max_concurrent_downloads` (`5`)

#### [NEW] crates/cdownloader-core/src/aria2.rs
- **Daemon Discovery & `daemon.json`:** Checks `%LOCALAPPDATA%\cDownloader\daemon.json` (`pid`, `port`, `rpc_secret`) and verifies `aria2.getVersion`. If not alive, picks `rpc_port` (falling back to an ephemeral free port if occupied), generates a fresh `rpc_secret`, writes `daemon.json` atomically, and spawns `aria2c.exe` with `CREATE_BREAKAWAY_FROM_JOB | DETACHED_PROCESS | CREATE_NO_WINDOW` and `Stdio::null()` (preventing Job Object termination on UI exit and pipe-buffer deadlocks).
  - `--enable-rpc=true --rpc-listen-all=false --rpc-listen-port=<port> --rpc-secret=<secret>`
  - `--input-file=<aria2.session> --save-session=<aria2.session> --save-session-interval=30`
  - `--on-download-complete=<exe_dir>\cDownloader-hook.exe`
  - `--on-bt-download-complete=<exe_dir>\cDownloader-hook.exe`
  - `--on-download-error=<exe_dir>\cDownloader-hook.exe` (for self-healing expired hoster URLs)
  - `--file-allocation=falloc` (fast NTFS pre-allocation) and `--continue=true`
- **Graceful Shutdown:** Calls `aria2.shutdown` + waits up to 2.5s (removing `daemon.json`) when `close_behavior == "strict_exit"` or `--quiesce` is invoked.

#### [NEW] crates/cdownloader-core/src/extractor.rs
- **Engine Cascade (No `tar.exe`):**
  1. `<exe_dir>\7z\7z.exe` (installed when Inno64 tickbox is checked)
  2. `C:\Program Files\7-Zip\7z.exe` (or `HKLM\SOFTWARE\7-Zip` Path) / `UnRAR.exe`
  3. If neither is present, marks package as `"awaiting_extractor"` with a clear UI prompt to point to `7z.exe` or install 7-Zip.
- **Archive Entry Selection:** Groups multi-part archives and picks only the first volume (`*.part01.rar`, `*.part1.rar`, `*.7z.001`, `*.zip.001`, or single `.rar`/`.7z`/`.zip`) so `7z.exe` isn't invoked 24 times.
- **Execution & Cleanup:** Runs with `CREATE_NO_WINDOW`, streams stdout/stderr to SQLite `logs`, and removes archive volumes only if exit code is `0` and `delete_archives == 1`.

#### [NEW] crates/cdownloader-core/src/resolvers/
- `mod.rs`: `HosterResolver` trait + URL router (`fuckingfast.co`, `datanodes.to`, magnet/torrent passthrough, direct HTTP/S).
- `fuckingfast.rs` & `datanodes.rs`: `reqwest` client with browser-like headers + HTML/form/script extraction of direct CDN download link + filename + required `Referer`. Surfaces a clear error if a hoster presents a CAPTCHA or anti-bot gate (never attempts bypasses).

---

### 2. One-Shot Completion & Self-Healing Hook (`cdownloader-hook`)

#### [NEW] crates/cdownloader-hook/src/main.rs
Sub-second, non-blocking CLI invoked by `aria2c` (or Inno64):
- **Completion (`<GID> <NUM_FILES> <FIRST_FILE_PATH>`):**
  1. Acquires Windows named mutex `Local\cDownloaderHookMutex`, opens `state.db` (`WAL` + `busy_timeout=5000`), updates `gid` to `'complete'`.
  2. Checks remaining incomplete parts in `BEGIN IMMEDIATE`. If `0` and `auto_extract == 1`, transitions package to `'extracting'`, **releases mutex**, and spawns `cDownloader-hook.exe --extract <package_id>` detached (`CREATE_BREAKAWAY_FROM_JOB | CREATE_NO_WINDOW`) so `aria2c`’s hook queue never stalls.
  3. For BitTorrent (`--on-bt-download-complete`), queries `aria2.tellStatus` via `daemon.json` to get the torrent root `dir` rather than relying on `firstFilePath`.
- **Self-Healing Expired URLs (`--on-download-error`):** On HTTP 403/410 from `fuckingfast.co` / `datanodes.to` after a pause/reboot, re-resolves the canonical `source_url` from SQLite and hot-swaps it in `aria2c` via `aria2.changeUri`.
- **Detached Extraction (`--extract <package_id>`):** Runs `7z.exe`, streams logs to SQLite, deletes archive parts if configured, and marks package `'extracted'` / `'failed'`.
- **Installer Quiesce (`--quiesce`):** Reads `daemon.json`, sends `aria2.shutdown`, and waits for `aria2c.exe` to exit cleanly.

---

### 3. Tauri v2 Ephemeral Head (`src-tauri/` + `src/`)

#### [NEW] src-tauri/src/main.rs & commands.rs
- On startup: loads `settings.json`, initializes SQLite WAL, ensures `aria2c.exe` is running (attaching to existing headless instance if already alive!), reconciles any `aria2.tellActive` / `tellWaiting` / `tellStopped` state with `packages` in SQLite (including catching any un-extracted completed packages if the user previously ran without auto-hook).
- **Tauri IPC Commands:**
  - `get_bootstrap_info` (returns `rpc_port`, `rpc_secret`, `settings`, initial package list)
  - `resolve_links(urls)` (runs `HosterResolver` concurrently via `tokio` with bounded concurrency, e.g., 4 at a time)
  - `queue_package(name, dest_dir, resolved_items, auto_extract, delete_archives)`
  - `control_package(package_id, action: pause | resume | remove | retry_extract)`
  - `get_logs(package_id)` / `open_folder(path)` / `save_settings(settings)`
- **Close Handler (`CloseRequested`):**
  - Checks `settings.close_behavior`; if `strict_exit`, shuts down `aria2c` cleanly before exiting; if `detach`, closes window and exits `cDownloader.exe` immediately leaving `aria2c.exe` untouched.

#### [NEW] src/ (Frontend — Dark Utilitarian TreeGrid UI)
Built closely matching the dark desktop aesthetic approved in [ui-preview.html](file:///d:/projects/cDownloader/ui-preview.html):
- `src/main.ts`, `src/rpc.ts` (direct WebSocket JSON-RPC client to `127.0.0.1:<port>` for real-time speed, progress, ETA, and `aria2.onDownload*` notifications without polling IPC), `src/store.ts`
- `src/components/Toolbar.ts`, `Sidebar.ts`, `PackageGrid.ts`, `LinkGrabber.ts`, `Inspector.ts`, `Dialogs.ts`
- Uses native `<dialog closedby="any">` + `closedBy` fallback and `color-scheme: dark` root styling.

---

### 4. Sidecar Staging & Inno Setup 6 Installer (`x64`)

#### [NEW] scripts/fetch-binaries.ps1
Dev/build helper script (run locally when assembling releases) to place verified `x64` binaries into `resources/bin/`:
- `aria2c.exe` (official `aria2` 1.37.0 `win-64bit` release)
- `7z\7z.exe` + `7z\7z.dll` (official 7-Zip `x64` CLI files for optional Inno64 component)

#### [NEW] installer/cDownloader.iss
Inno Setup 6 (`x64`) script compiled via `"C:\Users\Aivin Koshy\AppData\Local\Programs\Inno Setup 6\ISCC.exe"`:
- `ArchitecturesAllowed=x64compatible` & `ArchitecturesInstallIn64BitMode=x64compatible`
- **Per-user vs. All-users toggle:** `PrivilegesRequired=lowest` + `PrivilegesRequiredOverridesAllowed=dialog` (lets the user choose per-user `%LOCALAPPDATA%` or machine-wide `Program Files` in the installer).
- Installs `cDownloader.exe`, `cDownloader-hook.exe`, and `aria2c.exe`
- **`[Components]` tickbox:**
  ```ini
  [Components]
  Name: "core"; Description: "cDownloader & aria2c Engine (Required)"; Types: full compact custom; Flags: fixed
  Name: "sevenzip"; Description: "Bundled 7-Zip CLI (7z.exe) — Recommended for multi-part RAR/7z extraction"; Types: full custom
  ```
- Optional `[Tasks]` desktop shortcut.
- **`PrepareToInstall` Quiesce & Dual-Scope Guard:** Runs `cDownloader-hook.exe --quiesce` before overwriting binaries so headless `aria2c.exe` shuts down cleanly (Restart Manager won't close headless console apps), and checks `HKCU`/`HKLM` uninstall keys to prevent conflicting dual per-user + all-users installs.

---

## Verification Plan

### Automated Tests
1. **Rust Core & Concurrency Tests (`cargo test --workspace`):**
   - **Mutex & WAL Stress Test:** Spawn 12 concurrent threads invoking the package completion logic for a 12-part package simultaneously; assert `extracting` transition executes **exactly once** and zero `SQLITE_BUSY` failures occur.
   - **Hoster Resolver Unit Tests:** Test `fuckingfast.co` parser against saved HTML fixtures (valid link, missing filename fragment, error/rate-limit page).
   - **Archive Volume Detection Tests:** Verify `.part01.rar`..`.part24.rar`, `.part1.rar`, `.7z.001`..`.7z.004`, and standalone `.zip` select the correct single entry point for `7z.exe`.
2. **Frontend Typecheck & Build:**
   - `npm run build` (TypeScript + Vite production bundle, zero errors).
3. **Full Binary & Installer Build:**
   - `cargo build --release --workspace` + Tauri bundle build.
   - Compile Inno64 script: `& "$env:LOCALAPPDATA\Programs\Inno Setup 6\ISCC.exe" installer\cDownloader.iss` (must exit `0` and emit `cDownloader-setup.exe`).

### Manual Verification
1. **Installer Tickbox Test:** Run `cDownloader-setup.exe` with the `7-Zip CLI` tickbox checked and verify `7z\7z.exe` is installed; test fallback detection when unchecked.
2. **Ephemeral Resource Audit:**
   - Open `cDownloader.exe`, queue a download, close window in **Detached** mode → verify via `Get-Process` / Task Manager that `cDownloader.exe` and `msedgewebview2.exe` are **gone (0 MB)** while only `aria2c.exe` (~5–15 MB) remains.
   - Switch to **Strict Exit**, close window → verify **0** processes remain (`aria2.session` saved).
3. **End-to-End Download + Extract Tests:**
   - **Seedr / Torbox direct link:** Verify full multi-connection download speed (`-x 16 -s 16`) and auto-unzip if archive.
   - **Magnet / Torrent:** Verify `aria2c` peer download and `--on-bt-download-complete` hook firing.
   - **Multi-part FuckingFast batch:** Paste 3+ links → resolve → queue → close head → confirm `cDownloader-hook.exe` extracts all parts automatically via `7z.exe` and cleans up `.rar` parts → reopen head and verify `Extracted` status + logs.
