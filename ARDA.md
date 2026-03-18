# ARDA

Current-state architecture reference for `Onyx Gambit`.

Last updated: 2026-03-18

For this repository, `ARDA` means `Architecture, Risks, Decisions, Assumptions`. The goal is to keep one concise, living document in the project root that explains how the app works today, what constraints are intentional, and what must be preserved as the code evolves.

## 1. System Intent

Onyx Gambit is a desktop Electron chess application with a premium 3D board, direct Three.js rendering, `chess.js` for rules, and a bundled Stockfish engine for AI play and analysis.

The app is intentionally built as a single primary runtime path:

- Electron main process for desktop integration, protocol serving, IPC, storage, and engine lifecycle.
- Electron preload for the minimal safe bridge into the renderer.
- Renderer-side gameplay control in `src/game-controller.js`.
- Renderer-side DOM/bootstrap in `src/main.js`.
- Renderer-side 3D board and animation in `src/scene.js`.

The architecture explicitly avoids alternate UI/runtime stacks such as React, scene wrappers, or a second chess rules engine.

## 2. Architecture Overview

```mermaid
flowchart LR
  U["User Input"] --> S["Three.js Scene\nsrc/scene.js"]
  S --> M["Renderer Bootstrap\nsrc/main.js"]
  M --> C["Game Controller\nsrc/game-controller.js"]
  C --> R["chess.js Rules Engine"]
  C --> P["Persistence Helpers\nsrc/persistence.js"]
  C --> B["window.chessBridge"]
  B --> E["Electron Main\nIPC / Storage / Stockfish"]
  E --> SF["Stockfish Child Process"]
  C --> M
  M --> S
```

## 3. Canonical Module Responsibilities

### 3.1 Electron Main

`electron/main.js` is the desktop control plane.

It owns:

- `BrowserWindow` creation and hardening.
- registration of the privileged `app://onyx-gambit/...` protocol.
- IPC handler registration.
- native file dialogs and clipboard access.
- autosave file persistence.
- Stockfish service lifecycle and engine-status forwarding.

`electron/security.js` and `src/security-policy.js` are the security and validation choke points. They define trusted renderer origins, dev-server restrictions, payload shape checks, file-size limits, dialog limits, and FEN/PGN normalization.

### 3.2 Preload Bridge

`electron/preload.js` intentionally exposes a narrow surface:

- `window.chessBridge.engine`
- `window.chessBridge.storage`

This bridge is part of the architecture, not convenience glue. Expanding it increases renderer authority and should be treated as a deliberate design decision.

### 3.3 Game Controller

`src/game-controller.js` is the authoritative application model.

It owns:

- active chess position and move history.
- game mode and player configuration.
- AI turn scheduling and cancellation.
- clocks.
- replay state and replay autoplay.
- live analysis and post-game review.
- save/load/autosave orchestration.
- PGN export/import and FEN copy/load.
- renderer event emission and snapshot generation.

Gameplay truth lives here. The renderer and scene consume snapshots and events; they do not implement rules independently.

### 3.4 Renderer Bootstrap

`src/main.js` is the renderer orchestrator.

It owns:

- DOM wiring.
- form-to-setup translation.
- sidebar and HUD rendering from controller snapshots.
- serializing board work through `queueBoard(...)`.
- maintaining the test/debug surface on `window.__chessDebug`.

`src/main.js` should stay thin. It should coordinate view state, not become a second gameplay controller.

### 3.5 Three.js Scene

`src/scene.js` is the visual system.

It owns:

- board, pieces, materials, lighting, and camera.
- picking and square hit-testing.
- move/capture animation.
- highlight rendering.
- board-idle resolution through `waitForIdle()`.

It does not own chess rules, AI decisions, persistence rules, or mode logic.

### 3.6 Shared Domain Helpers

Shared single-source-of-truth modules:

- `src/game-types.js`: modes, player types, engine phases, AI presets, clock presets, default setup builders.
- `src/persistence.js`: save/load schema, replay frame derivation, PGN/FEN parsing.
- `src/review.js`: review scoring and move classification.
- `src/clock.js`: clock state machine.

## 4. Primary Runtime Flows

### 4.1 Human Move Flow

1. The scene resolves a clicked square.
2. The controller validates or applies the move through `chess.js`.
3. The controller emits a `move` event and marks `pendingBoardSettle = true`.
4. The renderer queues scene animation.
5. The scene animates and resolves idle.
6. The renderer calls `controller.notifyBoardSettled()`.
7. The controller may request an AI reply, then runs live analysis.

### 4.2 Board Sync Flow

Used for new game, restart, load, import, replay jumps, FEN load, and autosave restore.

1. The controller emits `board-sync` with a target display FEN.
2. The renderer updates form state.
3. The renderer queues `syncBoardToFen(...)`.
4. The scene renders the requested board state.
5. The renderer waits for scene idle.
6. The controller resumes post-sync logic only after the visible board is settled.

### 4.3 AI Flow

The controller is solely responsible for AI turns.

- It snapshots the current FEN.
- It marks the active AI side as thinking.
- It requests a move through the preload bridge.
- The Electron main process delegates to the single shared Stockfish service.
- The controller validates the returned UCI move against legal moves before committing it.

### 4.4 Analysis Flow

When analysis is enabled and the board is stable:

- the controller requests live analysis for the current display FEN.
- completed games can trigger full post-game review across replay frames.
- review annotations are cached so replay scrubbing stays fast after analysis completes.

## 5. Architectural Invariants

These are current-state invariants and should be treated as contracts:

- `chess.js` remains the single rules authority for legal moves, castling, en passant, checkmate, draw detection, FEN, PGN, and move history.
- `src/game-controller.js` is the only authoritative gameplay state owner.
- `src/main.js` must wait for `scene.waitForIdle()` before calling `controller.notifyBoardSettled()`.
- `window.__chessDebug` must remain available because the Electron regression suite depends on it.
- replay state is derived from move history or PGN, not maintained by a separate chess model.
- a single shared Stockfish process is used for both gameplay and analysis; cancellation correctness is more important than parallel engine throughput.
- autosave restore must finish before the renderer is considered ready for desktop tests.

## 6. Trust Boundaries and Security Model

The main trust boundary is the Electron main process.

Current model:

- renderer origins are restricted to the validated loopback dev server or the packaged `app://onyx-gambit/...` origin.
- IPC requests are rejected unless they come from the trusted main renderer frame.
- preload exposes only a minimal engine/storage surface.
- file, clipboard, autosave, and engine payloads are validated in the main process.
- the BrowserWindow runs with `contextIsolation: true`, `sandbox: true`, and `nodeIntegration: false`.
- external navigation and runtime permissions are denied by default.

Security policy should continue to stay centralized in `electron/security.js` and `src/security-policy.js`.

## 7. Persistence and Packaging Contracts

### 7.1 Save / Load

The save format is a full controller snapshot, not just board position.

It currently preserves:

- `fen`
- `pgn`
- result
- mode and players
- clock config and clock state
- replay state
- analysis state and review annotations

Current restore invariant:

- saved `FEN` must exactly match the position reached by replaying the saved `PGN`.

If schema changes are introduced later, backward compatibility must preserve this invariant and keep replay/analysis normalization tolerant of older payloads.

### 7.2 Replay

Replay is derived state built from move history or PGN. That should remain true. Do not create a second persisted replay model that can drift from the underlying game record.

### 7.3 Stockfish Packaging

The project currently bundles macOS Stockfish binaries for:

- `darwin-arm64`
- `darwin-x64`

Development resolves binaries from `resources/stockfish/<platform>-<arch>/stockfish`.

Packaged builds resolve binaries from `process.resourcesPath/stockfish/<platform>-<arch>/stockfish`.

Current packaging is macOS-focused. Windows or Linux support would require explicit engine asset expansion, not just builder config changes.

## 8. Verification Surface

The test suite encodes important architectural behavior.

### 8.1 Unit / Integration

`npm run test:unit` covers:

- controller async behavior and race handling.
- persistence and clock behavior.
- Electron security validation.
- Stockfish parsing and binary validation.
- fetch/preparation logic for bundled engine assets.

### 8.2 Electron End-to-End

`npm run test:e2e` covers:

- startup layout and viewport fit.
- legal move flow.
- castling.
- en passant.
- checkmate.
- analysis mode.
- play against AI.
- AI play pause/resume.
- replay controls.
- FEN load.
- undo and flip-board behavior.

These tests depend on `window.__chessDebug`, stable board-settle timing, and a visible, unclipped desktop layout.

### 8.3 Packaged Smoke

`npm run test:packaged-smoke` validates that a packaged macOS app can launch and receive a bundled Stockfish reply.

Important current gap:

- `npm run check` does not include `test:packaged-smoke`.

## 9. Current Risks and Maintenance Hotspots

Highest-risk areas for future change:

- `src/game-controller.js`: most gameplay complexity and async invalidation live here.
- `src/main.js` <-> `src/scene.js`: the board-settle handshake is timing-sensitive.
- `electron/main.js`: protocol, window hardening, and all IPC registration are centralized here.
- `electron/security.js`: policy changes here affect the entire trust model.
- `electron/stockfish-service.js`: shared engine cancellation and state transitions are sensitive.
- `src/persistence.js`: save-schema changes can easily break FEN/PGN consistency or replay reconstruction.
- `tests/electron.spec.mjs`: startup readiness and viewport-fit assumptions make visual/layout regressions visible quickly.

## 10. Decisions In Force

Current architectural decisions that should be assumed true unless intentionally changed:

- Keep one canonical gameplay implementation.
- Keep direct integration between Electron main, preload, renderer, raw Three.js, and `chess.js`.
- Do not introduce React, scene wrappers, chess UI libraries, or duplicate runtime paths.
- Keep Stockfish launch and UCI orchestration in the Electron main process.
- Keep renderer access to native capabilities behind preload IPC only.
- Keep gameplay rules in `chess.js` and controller-owned state flow, not in scene or DOM code.
- Keep debug/test hooks as first-class architecture because regression coverage depends on them.

## 11. Assumptions

These assumptions are true in the repository as of the date above:

- the application is primarily targeting macOS packaging today.
- the existing Electron + Vite + raw Three.js stack remains the intended platform.
- a single-user local desktop runtime is the current deployment model.
- high visual quality and stable desktop UX are product requirements, not cosmetic nice-to-haves.
- future changes should preserve a single source of truth per policy area instead of layering alternate paths.

## 12. Update Protocol

When architecture changes, update this file in the same change set.

At minimum, update:

- section 2 if the runtime topology changes.
- section 3 if module ownership changes.
- section 5 if an invariant changes.
- section 7 if persistence or packaging contracts change.
- section 8 if the verification surface changes.
- section 9 or 10 if a risk or design decision changes materially.

If a change breaks an assumption recorded here, either:

- update the assumption and explain the new state, or
- add a new decision that makes the change explicit.

This file is intended to replace ad hoc architecture drift with one maintained current-state reference.
