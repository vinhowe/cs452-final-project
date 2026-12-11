# Context

> **CS 452 final project:** read the [project report](REPORT.md) and [project log](PROJECT_LOG.md). This repo is a copy of [vinhowe/context](https://github.com/vinhowe/context).

A local-first workspace combining two systems in one monorepo:

- **Threads & Agents** (`apps/sidebar/`, `hub/`, `packages/agents/`, `packages/context/`, `packages/editor/`): an Electron desktop app, sync hub, Chrome off-ramp/pre-flight extension, and multi-agent session manager built with Svelte 5, LiveStore, and vim-first keyboard navigation.
- **Infinite Canvas** (`crates/*`, `apps/canvas-{web,ipad,server,share-worker}/`, `packages/ui-theme/`, `packages/dev-review/`): a 120Hz WebGPU + iPad Metal infinite canvas backed by a headless, Sans-IO Rust core (`canvas-engine`, `canvas-layout`, `canvas-sync`) with Markdown/LaTeX layout, Loro CRDT sync, sandboxed AI widgets, and board-scoped MCP sharing.

## Repository Layout

| Area | Path | Stack |
| :--- | :--- | :--- |
| Desktop shell & outliner | `apps/sidebar/` | Electron, Svelte 5, LiveStore, Tailwind v4 |
| Threads & issues hub | `hub/` | Node HTTP/WebSocket sync hub |
| Agent sessions & terminal | `packages/agents/` | Svelte 5, Effect, T3 adapter |
| Chrome extension | `packages/context/` | Manifest V3, Vite, WebGPU |
| Headless Canvas core | `crates/canvas-{math,schema,sync,layout,engine,wasm,ffi}/` | Rust (panic-free, Sans-IO core) |
| Canvas web client | `apps/canvas-web/` | SvelteKit, WebGPU, WASM |
| Canvas iPad client | `apps/canvas-ipad/` | Swift 6, SwiftUI, Metal, XcodeGen |
| Canvas sync & MCP server | `apps/canvas-server/` | Rust (Axum, SQLite WAL + FTS5) |
| Edge share worker | `apps/canvas-share-worker/` | Cloudflare Workers, KV |
| Shared UI & copy review | `packages/ui/`, `packages/ui-theme/`, `packages/dev-review/`, `copy/` | Svelte 5, OKLCH tokens |

## Design Docs

- **Infinite Canvas architecture:** [docs/canvas-architecture.md](docs/canvas-architecture.md)
- **Sidebar & Threads design:** [apps/sidebar/DESIGN.md](apps/sidebar/DESIGN.md)
- **Agents client & adapter:** [packages/agents/README.md](packages/agents/README.md)

## Quick Start

### Prerequisites

- **Node.js** `>= 26` and **pnpm** (`corepack enable`)
- **Rust** stable toolchain (`rustfmt`, `clippy`, `wasm32-unknown-unknown` target + `wasm-bindgen-cli` for WASM builds)
- **just** (optional command runner)
- **Xcode + XcodeGen** on macOS (only for `apps/canvas-ipad/`)

### Local Configuration

All machine-specific hosts, domains, and account IDs stay out of Git in local untracked files:

1. **Root environment:** copy `.env.example` to `.env` and adjust any local URLs or SSH aliases.
2. **iPad signing & endpoints (optional):** copy `apps/canvas-ipad/Configs/Local.xcconfig.example` to `apps/canvas-ipad/Configs/Local.xcconfig`.
3. **Cloudflare Share Worker deploys (optional):** copy `apps/canvas-share-worker/wrangler.jsonc` to `apps/canvas-share-worker/wrangler.local.jsonc` and deploy with `wrangler deploy -c wrangler.local.jsonc`.
4. **Chrome extension overrides (optional):** copy `packages/context/local.config.example.json` to `packages/context/local.config.json`.

### Install & Verify

```bash
pnpm install

# Fast changed-scoped TS/Svelte/knip/size/design/invariant/unit-test check
pnpm check

# Full monorepo check (all workspaces)
pnpm check --all

# Rust formatting, panic-free clippy, and unit/simulation tests
just check-rust
```

### Run Canvas Locally

```bash
# 1. Build the Rust -> WebAssembly engine bundle
just build-wasm

# 2. Start the authoritative Rust sync + MCP server (127.0.0.1:4511)
just dev-canvas-server

# 3. Start the WebGPU canvas web client
just dev-canvas-web
```
