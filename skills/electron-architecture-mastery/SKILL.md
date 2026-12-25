---
name: electron-architecture-mastery
description: Build or review a production Electron desktop app from scratch with clean layers: a contract-first IPC, a tiny preload bridge, a hardened window, safe token storage, supervised sidecar processes, and standard packaging. Use when starting a new Electron app, untangling a messy main process, or comparing an old and a new Electron architecture.
---

# Electron architecture mastery

## Layers (keep each one small and with one job)

1. **Contract** (`contract/ipc.ts`): list every method (renderer → main) and event (main → renderer) with input/output schemas (Zod). Version it (`CONTRACT_VERSION`). Changes are additive where possible.
2. **Preload**: expose exactly two functions through `contextBridge`: `invoke(method, input)` and `on(event, listener)`. Keep allow-lists of names. Never read or change values, and never pass Electron's event object to the page. A sandboxed preload can only require `electron`, so keep schemas out of it.
3. **IPC host (main)**: register `prefix:<name>` only for contract names. Accept only the app window's main frame on its own origin. Take exactly one argument and validate it against the schema (`INVALID_INPUT`). Return `{ok:true,value}` or `{ok:false,error:{code,message,retryable}}`. Never leak stacks or secrets in errors.
4. **Services**: each feature (auth, account, chat, sidecar host, updates) is a factory returning `{name, handlers, start?, dispose?}`. One composition file wires them. Two services answering the same method must throw at startup.
5. **Renderer**: a typed bridge wrapper, plus a store that applies ordered events (each with a `revision`; drop stale ones). On resync, reload the full view. Provide a **fake bridge** for UI development and tests, and strip it from production builds.
6. **Auth/storage**: system-browser sign-in with PKCE and a loopback callback (plus a paste-code fallback). Keep tokens only in main, encrypted with `safeStorage`. The renderer never holds a token or opens arbitrary URLs; opening the browser is a named method.
7. **Sidecars**: run heavy or risky work (tools, native helpers) in a separate child process. Supervise it: one instance, restart with capped backoff, read stderr logs, stop by closing stdin with a bounded wait, and never restart a process that refused for a permanent reason.
8. **Packaging**: standard electron-builder config, per-user install, electron-updater on a generic feed per channel. Never ship a made-up update URL. The uninstaller cleans up sidecars.

## Window hardening checklist

- `contextIsolation: true`, `sandbox: true`, `webSecurity: true`, `nodeIntegration: false`
- Deny `will-navigate`, redirects, webviews and new windows
- Deny permission requests by default
- Serve the UI from a custom `app://` scheme with a strict CSP, not `file://`
- Single-instance lock; separate dev and packaged userData folders

## Build steps

1. Write the contract and its test first.
2. Build the shell: window, preload, IPC host, and a smoke mode that prints one line and exits.
3. Add services one at a time behind the contract.
4. Build the UI against the fake bridge, then connect the real one.
5. Package, then add updates.

## Tests

- Contract schema test; preload name list equals the contract
- IPC host rejects bad senders, bad input and unknown names
- Service tests with fakes (fake backend, fake sidecar)
- Renderer store tests for ordering, revisions and resync
- Smoke test of the packaged app

## Smells that mean "rebuild, don't patch"

- Many preload methods or one generic "call anything" channel
- Startup gates that stop dev runs or plain packages
- Risky work running inside the main process
- Custom packagers and updaters tied to one install layout
- Tokens or secrets reachable from the renderer
