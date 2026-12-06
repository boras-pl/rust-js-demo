# demo — Tauri 2 + Svelte 5 desktop app

A small demo application showing the project's architecture in action:

- **Backend / core** — Rust (Tauri 2). Business logic lives in the core process behind
  `#[tauri::command]` functions (`src-tauri/src/lib.rs`).
- **Frontend / UI** — TypeScript with **Svelte 5** on **SvelteKit in SPA mode**
  (`@sveltejs/adapter-static`, `ssr = false` — no server, no SSR), bundled by Vite.
- **Styling / UI kit** — **Tailwind CSS 4** + **shadcn-svelte** (CLI v1.x, `nova` preset)
  on top of **bits-ui** primitives.

What the demo shows: a **menu bar** (File / Help), a **text input field**, and a **button** that
calls the Rust `greet` command over Tauri IPC (`invoke("greet", { name })`) and renders the
response — the full frontend ↔ core round-trip.

Related docs (one level up):

- [`../ARCHITECTURE.md`](../ARCHITECTURE.md) — components, IPC boundary, platform differences
- [`../ENVIRONMENT.md`](../ENVIRONMENT.md) — tooling status checklist
- [`../SETUP.md`](../SETUP.md) — provisioning guide for a clean Kubuntu/Ubuntu 26.04

---

## Prerequisites

### Common (build host: Linux)

- **Rust** via rustup (stable toolchain)
- **Node.js** + npm
- Linux webview/build libraries:
  `libwebkit2gtk-4.1-dev`, `libxdo-dev`, `libssl-dev`, `libayatana-appindicator3-dev`,
  `librsvg2-dev`, `build-essential`, `pkg-config`

Full install commands: [`../SETUP.md`](../SETUP.md).

### Extra, only for building Windows on Linux

- Rust target: `rustup target add x86_64-pc-windows-msvc`
- `cargo install cargo-xwin`
- `sudo apt install nsis` (provides `makensis`)
- **`llvm-rc` on `$PATH`.** Tauri embeds the icon/version info into the Windows `.exe` via
  `tauri-winres` → the `embed-resource` crate, which for `*-pc-windows-msvc` looks for a resource
  compiler named `llvm-rc`. Ubuntu's `llvm-21` package ships it as `llvm-rc-21` only, so link it:

  ```bash
  sudo ln -s /usr/bin/llvm-rc-21 /usr/local/bin/llvm-rc
  # or without root:
  ln -s /usr/bin/llvm-rc-21 ~/.local/bin/llvm-rc
  ```

  (`llvm-rc` preprocessing also needs `clang` in `$PATH`.)

---

## Development

```bash
npm install
npm run tauri dev        # or: cargo tauri dev
```

This starts the Vite dev server (port **1420**, `strictPort`) and the Rust app with hot reload.
Closing the app window exits dev mode.

---

## Build for Linux

```bash
npm run tauri build      # or: cargo tauri build
```

Artifacts (with the default `bundle.targets: "all"` — all three formats):

| Artifact | Path | Extra tooling needed |
|---|---|---|
| Raw binary | `src-tauri/target/release/demo` | — |
| `.deb` | `src-tauri/target/release/bundle/deb/` | `dpkg-deb` (base system) |
| `.rpm` | `src-tauri/target/release/bundle/rpm/` | **none** — the bundler builds RPMs in pure Rust (the `rpm` crate); `rpmbuild` is *not* invoked |
| `.AppImage` | `src-tauri/target/release/bundle/appimage/` | **none to install** — the bundler downloads `linuxdeploy` on the first build (pinned commit, cached afterwards) and runs it with `--appimage-extract-and-run`, so **no FUSE** is required; the only requirement is network on the first build |
| pacman/AUR bundle (`.tar.gz` + `PKGBUILD` + `.SRCINFO`) | `src-tauri/target/release/bundle/pacman/` | **none** — generated in pure Rust |

So the *full* Linux bundle set (`.deb` + `.rpm` + `.AppImage` + pacman archive) needs **no
additional system packages** beyond the prerequisites above.

Verified on the reference machine (Ubuntu 26.04): `demo` 6.2 MB · `.deb` 2.75 MiB ·
`.rpm` 2.76 MiB · `.AppImage` 82.6 MiB · pacman `.tar.gz` 2.75 MiB.

To build only selected bundle types:

```bash
cargo tauri build --bundles deb
cargo tauri build --bundles deb,appimage
```

---

## Build for Windows (from Linux)

Tauri officially supports **only the MSVC Windows target**. The `x86_64-pc-windows-gnu` (MinGW)
target is not supported; `cargo-xwin` supplies the missing Windows SDK so the MSVC target links
fine on Linux:

```bash
cargo tauri build --runner cargo-xwin --target x86_64-pc-windows-msvc --bundles nsis
```

Artifacts:

| Artifact | Path |
|---|---|
| Raw `.exe` (PE32+, x86-64) | `src-tauri/target/x86_64-pc-windows-msvc/release/demo.exe` |
| NSIS installer (`-setup.exe`) | `src-tauri/target/x86_64-pc-windows-msvc/release/bundle/nsis/demo_0.1.0_x64-setup.exe` |

Notes:

- **No `.msi` from Linux** — MSI bundling uses WiX, which only runs on Windows. Ship the NSIS
  installer, or build `.msi` on a Windows machine / in CI.
- The installer built from Linux is **unsigned** (signing needs a Windows host or a custom
  `bundler > windows > sign_command`), so Windows SmartScreen will warn on first run.
- Linker warnings like `LNK4099 ... libcmt.amd64.pdb: No such file or directory` come from the
  MSVC CRT in the cargo-xwin SDK — debug-info references only, **harmless**.
- If the build fails with `NotAttempted("llvm-rc")`, see the `llvm-rc` prerequisite above.

---

## Project layout (short)

```
demo/
├─ src/                  # Svelte 5 + TS frontend (SvelteKit, SPA mode)
│  ├─ routes/            # +layout.svelte / +layout.ts (ssr=false) / +page.svelte
│  ├─ lib/components/ui/ # shadcn-svelte components (copied source)
│  ├─ lib/utils.ts       # `cn` helper
│  ├─ app.css            # Tailwind 4 entry + theme variables
│  └─ app.html
├─ src-tauri/            # Rust core
│  ├─ src/lib.rs         # tauri::Builder + #[tauri::command] handlers
│  ├─ capabilities/      # permission allowlists
│  └─ tauri.conf.json    # window, bundle, identifier config
├─ svelte.config.js      # adapter-static (SPA fallback)
├─ vite.config.js        # SvelteKit + @tailwindcss/vite
└─ components.json       # shadcn-svelte configuration
```

---

## Troubleshooting

- **`NotAttempted("llvm-rc")`** during a Windows build → link `llvm-rc` as shown in the
  prerequisites (or point the `RC` env var at the compiler).
- **Port 1420 already in use** → a stale Vite from a previous dev session; kill it
  (`pkill -f "vite dev"`) and re-run. Vite runs with `strictPort: true`.
- **`pkg-config --exists xdo` says no** → expected: `libxdo` ships no `.pc` file; Tauri links it
  directly via `-lxdo`. Not a problem.

## Recommended IDE setup

[VS Code](https://code.visualstudio.com/) + [Svelte](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode)
+ [Tauri](https://marketplace.visualstudio.com/items?itemName=tauri-apps.tauri-vscode) +
[rust-analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer).