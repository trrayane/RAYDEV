<p align="center">
  <img src="./docs/banner.png" alt="RAYDEV — native WSL 2 development environment for Windows 11" width="1000" />
</p>

<p align="center">
  <a href="https://github.com/trrayane/RAYDEV/releases/latest"><img src="https://img.shields.io/github/v/release/trrayane/RAYDEV?style=flat-square&label=release&color=22C55E" alt="release" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2011%20x64-0078d4?style=flat-square&logo=windows11" alt="platform" />
  <img src="https://img.shields.io/badge/Tauri-2-24c8db?style=flat-square&logo=tauri&logoColor=white" alt="tauri" />
  <img src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=black" alt="react" />
  <img src="https://img.shields.io/badge/Rust-MSVC-dea584?style=flat-square&logo=rust" alt="rust" />
  <img src="https://img.shields.io/badge/tests-85%20passed-22C55E?style=flat-square" alt="tests" />
  <a href="https://github.com/trrayane/RAYDEV/stargazers"><img src="https://img.shields.io/github/stars/trrayane/RAYDEV?style=flat-square" alt="stars" /></a>
</p>

---

## Linux, Native on Windows

**RAYDEV** turns WSL 2 into a first-class desktop workspace. Every session is a **real ConPTY pseudo-terminal** driving `wsl.exe` directly — the same plumbing used by WezTerm and Windows Terminal — wrapped in a fast, focused app with a project explorer and live environment diagnostics.

Stop treating WSL as a black box. **Open it like a real IDE.**

### Why Developers Choose RAYDEV

- **A Real Interactive Terminal**: tabs, live resize, Unicode, ANSI colors, tab-completion, history, `Ctrl+C`/`Ctrl+D`, exit codes and backpressure — all verified against a real distribution.
- **Zero Configuration**: finds your installed distributions, skips managed ones (`docker-desktop`) and follows the WSL default.
- **Both Worlds, One Explorer**: browse Linux and Windows paths side by side; `/mnt/c/...` resolves to the real `C:\...` drive.
- **Instant Diagnostics**: toolchain presence (Python, git, gcc, make…), host CPU and memory, and subsystem health at a glance.
- **Learn by Seeing**: step through `fork()`, `wait()`, `sleep()` and zombie states with a live PID tree.
- **Keyboard First**: persisted settings, a `Ctrl+K` command palette and a custom chrome-less title bar.

## Quick Start

### 1. Download

Grab [`RAYDEV_0.1.0_x64-setup.exe`](https://github.com/trrayane/RAYDEV/releases/latest) from the latest release.

### 2. Install

Run it — per-user install, **no admin rights needed**.

### 3. Launch

Open **RAYDEV** from the Start Menu or Desktop. Your default WSL distribution is detected automatically.

> Requirements: Windows 11 x64 and WSL 2 with at least one usable distribution.

### Build from source

```powershell
git clone https://github.com/trrayane/RAYDEV.git
cd RAYDEV
npm install
npm run tauri dev      # development
npm run tauri build    # NSIS installer + standalone exe
```

Building needs Node 20+ and Rust (MSVC toolchain).

## The RAYDEV Advantage

1. **Native, Not Emulated**: a real PTY pipeline — UI ⇆ Tauri IPC ⇆ ConPTY ⇆ `wsl.exe` ⇆ bash — with flow control, so a noisy process never floods memory.
2. **Light by Design**: a Rust core and a React UI in a single Tauri app, not a bundled browser.
3. **Tested for Real**: 67 unit tests plus 18 integration tests that drive **live shells** on your own distribution.

<details>
<summary><b>Testing</b></summary>

```powershell
cd src-tauri
cargo test
```

| Suite | Count | What it covers |
|---|---|---|
| Unit | 67 | path model, WSL parsing, settings, flow control, fsops |
| Integration | 18 | **live PTY sessions** against your real distribution |

The integration suite drives real shells over ConPTY — readiness, Unicode, ANSI pass-through, tab completion, history, `Ctrl+C`/`Ctrl+D`, resize, session isolation, exit status and backpressure.

- `RAYDEV_SKIP_WSL_TESTS=1` — skip integration tests
- `RAYDEV_TEST_DISTRO=<name>` — target a specific distribution

</details>

<details>
<summary><b>Architecture</b></summary>

```
RAYDEV
├── src/                          React frontend
│   ├── components/
│   │   ├── layout/               Title bar, activity bar, dashboard
│   │   ├── terminal/             xterm.js panes, tabs, split view
│   │   ├── explorer/             File tree, folder picker
│   │   ├── environment/          Toolchain & host diagnostics
│   │   └── processes/            C process simulator + PID tree
│   ├── lib/                      IPC layer, terminal theme
│   └── store/                    Zustand stores
└── src-tauri/                    Rust backend
    ├── pty.rs                    ConPTY session manager
    │                             (reader / writer / waiter threads)
    ├── wsl.rs                    Detection, exec, session markers
    ├── location.rs               Linux + Windows path model
    ├── fsops.rs                  Root-confined filesystem ops
    └── commands.rs               Tauri command surface
```

**Terminal pipeline:** UI ⇆ Tauri IPC ⇆ `SessionManager` ⇆ ConPTY ⇆ `wsl.exe` ⇆ bash. Flow control pauses reading when the UI lags, so the Linux side is back-pressured by the kernel instead of flooding memory.

</details>

<details>
<summary><b>Tech stack</b></summary>

| Layer | Choice |
|---|---|
| Shell | Tauri 2 (Rust) |
| UI | React 19 + TypeScript + Tailwind CSS v4 |
| Terminal | `@xterm/xterm` on native ConPTY (`portable-pty`) |
| State | Zustand |
| Metrics | `sysinfo` |

</details>

---

<p align="center">
  Built with passion by <a href="https://github.com/trrayane">trrayane</a> · All rights reserved
</p>
