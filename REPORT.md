# CS 452 Final Project Report: Context

**Vin Howe, CS 452 (Fall 2026)**

> **About the pivot.** My pitch and initial design were for LifeLab, a habit-experiment tracker ([initial design](docs/initial-design-short.md)). I showcase Context instead because it is the project I actually spent the semester building, and it answers the same question LifeLab asked (how do I keep track of what I care about) with much more real data work behind it. The LifeLab history lives on the [`lifelab`](https://github.com/vinhowe/cs452-final-project/tree/lifelab) branch.
>
> This repository is a copy of [`vinhowe/context`](https://github.com/vinhowe/context) with this report, the [project log](PROJECT_LOG.md), and the LifeLab design docs added.

## Summary

Context is a local-first personal workspace: a docked desktop outliner for "threads" (ongoing things I care about), a sync hub that keeps my devices on one event log, and an infinite canvas (WebGPU on the web, Metal on the iPad) whose shared Rust core handles layout, sync, and search. AI is a first-class collaborator: agents read and write boards through a board-scoped MCP server, build sandboxed interactive widgets, and run as managed coding sessions inside the app.

## Demo

![Context demo: the threads outliner, writing Markdown and LaTeX on the canvas, live sync between two windows, an AI agent editing over MCP and being undone, a sandboxed widget, and search](docs/demo/context-demo.gif)

[MP4 version](docs/demo/context-demo.mp4) (70 s).

## Architecture

### System overview

```mermaid
flowchart LR
  subgraph Mac["Mac (Electron)"]
    SB["Context Sidebar<br/>Svelte 5 outliner<br/>LiveStore event log"]
    AG["Agent sessions<br/>(T3 Code adapter)"]
    CWE["Embedded canvas"]
  end
  subgraph iPad
    IPAD["Canvas iPad<br/>SwiftUI + Metal"]
  end
  subgraph Browser
    WEB["Canvas Web<br/>SvelteKit + WebGPU"]
  end
  CORE["Rust Sans-IO core<br/>canvas-engine / layout / sync<br/>(WASM + FFI)"]
  HUB["Hub (Node)<br/>SQLite WAL event log<br/>+ content-addressed assets"]
  CS["canvas-server (Rust, Axum)<br/>SQLite WAL + FTS5<br/>WebSocket sync + MCP"]
  SW["Share worker<br/>Cloudflare Workers + KV"]
  AI["AI agents<br/>(MCP clients)"]
  GUEST["Guest browser"]

  SB <-->|"WebSocket events"| HUB
  CWE --- CORE
  IPAD --- CORE
  WEB --- CORE
  CWE <-->|"Loro + LWW ops"| CS
  IPAD <-->|"Loro + LWW ops"| CS
  WEB <-->|"Loro + LWW ops"| CS
  AI <-->|"MCP, Bearer token"| CS
  GUEST -->|"Ed25519 share link"| SW
  SW -->|"Cloudflare Tunnel<br/>guest port"| CS
  CS -. "Litestream WAL replication" .-> BK[("Backup")]
```

### One choke point for every mutation (canvas)

Every change, whether a Pencil stroke, an undo, a remote peer's patch, or an AI agent's tool call, enters the Rust core as a typed `Command` and resolves to one atomic diff. There is no separate "AI path".

```mermaid
flowchart LR
  IN["Local input<br/>(Pencil, mouse, keys)"] --> CMD
  PEER["Remote peer ops"] --> CMD
  MCP["AI agent MCP call"] --> CMD
  CMD["Typed Command"] --> RES["resolve_command(doc, cmd)<br/>pure, bounded"]
  RES -->|"Ok(AtomicPatch)"| COMMIT["Commit: store + sync outbox + undo stack"]
  RES -->|"Err(Rejection)"| REJ["Rejected, nothing applied"]
  COMMIT --> OUT["GPU draw buffers<br/>+ Semantic Tree (a11y + AI)<br/>+ native UI state"]
```

### Data model (canvas-server, SQLite)

From [`apps/canvas-server/src/store/schema.rs`](apps/canvas-server/src/store/schema.rs). Each board keeps an append-only op log (`board_ops`, ordered by `server_seq`) plus a compacted snapshot on the board row (`nodes_json` for the scene graph, `text_snapshot` for the board's Loro text CRDT). `board_fts` is an FTS5 table indexing titles, tags, card text, widget text, and handwriting OCR. Blobs are content-addressed and garbage-collected once nothing references them.

```mermaid
erDiagram
  folders ||--o{ folders : "parent_folder_id"
  folders ||--o{ boards : "parent_folder_id"
  boards ||--o{ board_ops : "op log (board_id, server_seq)"
  boards ||--|| board_fts : "FTS5 row"
  boards ||--o{ board_blobs : references
  blobs ||--o{ board_blobs : "sha256"
  boards ||--o{ share_links : "guest capability (jti)"
  folders {
    text folder_id PK
    text name
    text parent_folder_id FK
    int sort_order
  }
  boards {
    text board_id PK
    text title
    text parent_folder_id FK
    text tags_json
    int archived
    int server_seq
    int snapshot_seq
    text nodes_json "scene graph snapshot"
    blob text_snapshot "Loro CRDT snapshot"
  }
  board_ops {
    text board_id PK
    int server_seq PK
    text op_json
  }
  board_fts {
    text board_id "UNINDEXED"
    text title
    text tags
    text content
  }
  blobs {
    text sha256 PK
    text mime
    int byte_len
    int unreferenced_since_ms "GC marker"
  }
  board_blobs {
    text board_id PK
    text sha256 PK
  }
  share_links {
    text jti PK
    text board_id
    text role
    int mcp
    int exp
    int revoked_at
  }
```

## Key learnings

1. **Put every change through one door.** On the canvas, a Pencil stroke, an undo, a remote peer's edit, and an AI agent's tool call all become the same typed `Command`, resolved by one pure function into one atomic patch. Because there is no special AI path, things that sound hard came almost for free: undoing an agent's whole turn in one click, syncing agent edits like anyone else's, and testing it all the same way.
2. **One order beats clever merging.** For the threads data, the tempting approach was timestamps and merging. What worked was one append-only event log where the hub's arrival order is the only order: offline devices replay their unconfirmed events after whatever they missed. For the canvas text, where people really do type into the same card at once, a CRDT (Loro) was worth the complexity; for everything else, last-writer-wins with server order was enough.
3. **With an AI writing the code, the job becomes specifying and checking.** The agent could produce code far faster than I could read it. What kept the project coherent was writing down principles and limits it had to follow (`AGENTS.md`, the architecture doc), hard lints (no panics, no I/O in the Rust core, file and function size limits), and tests that check invariants instead of examples: deterministic multi-client simulation, property tests, and model checking found real bugs that example tests missed.

## AI integration (in the product)

- **Board-scoped MCP server.** `canvas-server` exposes the canvas over MCP (`apps/canvas-server/src/mcp*.rs`). Agents can read the Semantic Tree (the same tree that drives VoiceOver and ARIA), render the viewport to a PNG with a headless pure-Rust rasterizer, create and edit cards, write handwriting OCR back into search, show a live presence cursor, and leave anchored spatial critiques. Owner tokens see everything; guest tokens are scoped to the one shared board.
- **Reversible agent turns.** Every agent write is tagged with an `agentTurnId`, so one click (or `POST /api/boards/{id}/undo-agent-turn`) undoes an entire agent turn.
- **Sandboxed AI widgets.** Agents can author interactive HTML/JS widgets. At rest they render as scriptless, CSP-locked (`default-src 'none'`) snapshots composited into the GPU scene; when activated, they run in a single pooled `sandbox="allow-scripts"` iframe (or `WKWebView` on iPad) with an opaque origin, talking to the board only through `postMessage`.
- **Agent sessions in the app.** `packages/agents` is a keyboard-driven client for coding-agent sessions (via the T3 Code server), embedded in the desktop sidebar, with approval and question cards so the agent asks before acting.

## How I used AI to build it

Gemini 4 Neon, running in Google's Antigravity agent harness, wrote this project in its entirety. My part was deciding what to build and how it should feel, working out the designs with it, reviewing, and using and testing it every day on my Mac and iPad. The repo is set up for that way of working: `AGENTS.md` gives the agent the house rules and design docs to read first, a shared issue tracker (`pnpm issue`) lets parallel agent sessions in separate git worktrees claim work without colliding, commit hooks run fast cached checks, and hard limits (function length, file size, panic-free and Sans-IO Rust lints) keep agent output from sprawling. AI-written UI text stays marked as a draft (with a dotted amber underline) until I approve the wording. The agent also wrote the heavier test tooling: deterministic simulation, property tests, and Kani/Stateright proofs, whose counterexamples it then fixed.

## Why this project

I wanted something that is almost, but not quite, a journal, a notes app, a to-do list, a calendar, and a time tracker, built from very few pieces. Its job is to give me emotional context when I need it: when I come back to something, I should get back both *what* I was doing and *why* I cared. The cost of an interruption is getting back in, so the whole system is built around cheap re-entry. The canvas grew from the same need on the iPad: a place to think with a pen, where an AI can see and work on the same board I do. It is also the tool I use every day, so every rough edge is one I feel.

## Systems concerns

### Concurrency

- **Canvas text:** one [Loro](https://loro.dev) CRDT document per board, so two people (or a person and an agent) editing the same card merge character by character, even while the native editor keeps its cursor and IME state.
- **Canvas scene graph:** Figma-style last-writer-wins on properties, with the server as the authority on order. Clients apply their own ops optimistically and rebase when the server's order arrives.
- **Threads:** one append-only event log. The hub's arrival order is the only order; a device's unconfirmed events replay after whatever it hears in between.
- **Proof, not hope:** a deterministic multi-client chaos harness (lossy, reordering network) asserts bit-for-bit convergence after every step, and a failing run prints one seed that reproduces it.

### Failover and durability

- **Offline is normal.** All clients queue writes locally and reconnect with backoff; nothing is lost while the server or network is down.
- **SQLite WAL** on both servers (`busy_timeout` 5s on canvas-server), with **Litestream** continuously replicating the production canvas database, plus backup verification.
- **Blast radius per node:** a malformed LaTeX formula, a crashing widget, or a missing image renders a fallback card instead of breaking the board; Rust core code is panic-free by lint, with `catch_unwind` at the FFI, WASM, and WebSocket edges.

### Scaling and performance

- The canvas targets 120 Hz on iPad ProMotion: Rust frame preparation has a 2 ms p99 budget out of the 8.3 ms frame.
- A dirty-tracked spatial tile index and zoom-adaptive ink LOD keep boards with 10,000+ strokes smooth; nothing draws at rest.
- Commit-over-commit performance telemetry (`GET /api/perf/summary`) and a release benchmark baseline catch regressions.
- FTS5 makes global `Cmd+K` search across every board, including handwriting, a single indexed query. Large blobs (images, PDFs) are content-addressed by sha256 and stored once.
- This is a personal, single-owner system; it scales to many devices and boards for one person rather than to many tenants.

### Authentication and authorization

- **Personal devices:** the servers sit on my Tailscale network; `tailscale serve` provides HTTPS and `WhoIs` identifies the device.
- **AI agents:** scoped Bearer tokens (owner vs. board-scoped guest trust tiers).
- **Guest share links:** fail-closed Ed25519 capability tokens verified at the edge by a Cloudflare Worker, which forwards through a Cloudflare Tunnel to a separate guest-only port. Revocations live in Cloudflare KV, so revoking a link takes effect everywhere at once. Guests can never reach owner endpoints such as preferences or token minting.
