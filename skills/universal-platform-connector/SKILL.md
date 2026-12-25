---
name: universal-platform-connector
description: Connect a desktop app or AI agent to external platforms (CAD like Rhino and Blender, Revit, design tools, office apps, CLIs) through a universal host + adapter + tool-spec architecture with safe transport, approvals, receipts and recovery. Use when adding support for a new external application or designing a plugin/bridge layer.
---

# Universal platform connector

## Architecture

```
UI / agent ── control API (child stdio, JSON-RPC) ──> Connector Host ── private pipe/socket, MCP ──> Adapter inside target app
                                                     │
                                                     └── outbound HTTPS/SSE ──> backend (tool calls, results, catalogue)
```

- **Host**: a separate process. It owns discovery, install, policy, journal and execution. The UI never runs tools, so a stuck tool cannot freeze the app.
- **Adapter (plug-in)**: runs inside the target app, using the app's own scripting (Python, C#, JS…). It connects *out* to the host.
- **No listening network ports.** Use inherited stdio, per-user named pipes or Unix sockets.

## Transport choices

| Link | Default | Why |
| --- | --- | --- |
| App ↔ host process | child stdin/stdout, JSON-RPC 2.0, one JSON per line, size limit | Inherited handles; no other process can attach |
| Host ↔ adapter | named pipe (Windows) / Unix socket, ACL limited to the user, remote clients refused | Private, local |
| Host ↔ cloud | outbound HTTPS + SSE | Works behind firewalls; revocable token |

## Handshake and trust

1. Host writes a per-connector "meeting file" naming the pipe and a secret file (never the secret itself).
2. Adapter reads it and connects. Three frames: hello → challenge (HMAC proof) → proof (HMAC proof).
3. Host checks the process identity (alive, same start time) and the adapter's tool list hash against the attested hash. A mismatch is refused.

## Command schema: one spec per tool (single source of truth)

```ts
spec = {
  name, purpose, description,
  effectClass: "read" | "write" | "capture",
  timeoutClass: "short" | "medium" | "long",
  inputSchema,            // JSON Schema
  receiptSchema,          // required for writes
  alwaysAsk?, executesCode?,
  documentChange: "undo_step" | "none",
  eligibility: [...args naming objects],
  conformance: { setup, args, shows? }
}
```

A generator produces the adapter argument types, the host/backend catalogue and the pinned tool hash. Never hand-edit generated files.

## Shared bridge SDK vs adapter

- **SDK (app-neutral)**: transport, framing, handshake, schema validation, operation journal, main-thread queue, result paging.
- **Adapter (per app)**: the only code that imports the app API. It maps each tool to app calls, runs changes on the app's main thread as one undo step, and reads back results.

## State sync and safety

- The user binds the target document or session; the agent never picks it. Every call carries the target id, and the adapter refuses another target.
- Writes carry the state the agent last read. If the target changed, refuse with `STATE_CHANGED`.
- Writes need approval tied to a hash of {tool, args, target}.
- Outcomes: `succeeded` (with a valid receipt), `not_applied` (refused before any change), `failed`, `unknown`. Never retry `unknown`; reconcile by reading the real state.
- Journal the intent before executing. The same operation id + same request returns the stored receipt (idempotent).
- Gate any "run code" tool: off by default, explicit opt-in, safety copy first, full code shown on approval.

## Discovery, install, health

- Detect installed apps through their own locations or package managers. Install adapters with the app's own mechanism, per user, never elevated.
- Verify every package: size, hash, signature, and each file. Quarantine an adapter whose files changed.
- Health: poll a targets/status call (don't rely on events that may not exist). Track connector state: available → downloading → verifying → installed → active, plus failed, quarantined, rolled_back.

## Error recovery

- Host crash: the supervisor restarts it with backoff. Bindings kept in memory are restored only to the same window and document, otherwise marked gone for the user to pick again.
- Adapter busy: answer `BUSY`; retry reads, and end writes as failed at the deadline.
- Stream reconnect: replay the journal and fetch missed calls.

## Adding a new platform

1. List the actions users need; write one spec per action, grounded in the vendor's docs.
2. Pick the SDK for the app's language (or port the SDK).
3. Write the adapter and handlers; scaffold tests from the spec.
4. Run the conformance kit against the real app.
5. Package with the app's own installer format; register it in the catalogue.
6. Build UI against a mock host first.

## Testing

- Conformance tests generated from specs: bad args refused, reads change nothing, writes return true receipts, dry run changes nothing, replay returns the same receipt, stale state refused, unoffered objects refused.
- Mock host for UI; real-app tests on the target OS.
