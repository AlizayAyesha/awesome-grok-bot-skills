---
name: "cicd-cdn-release-architecture"
description: "Design, build or review a CI/CD and release pipeline that takes code from git push through checks, packaging, code signing, immutable artifact upload and a CDN update feed to installed clients, including cache headers, channels, promotion and rollback. Use when setting up release automation for a desktop app, backend or plugin packages, or auditing how updates reach users."
---
# CI/CD, release and CDN delivery architecture

## Mental model
Code → **gates** (CI) → **build** → **sign** → **seal metadata from signed bytes** → **publish immutable files** → **flip the small pointer last** → clients read the pointer and verify the download.

Keep four jobs separate: *checking* (CI), *building*, *signing*, *publishing*. Each gets its own permissions and its own approval.

## 1. CI gates (every pull request and push)
- Trigger on path filters so unrelated changes don't run everything. Skip draft PRs. Cancel older runs of the same ref (`concurrency` + `cancel-in-progress`).
- Default `permissions: contents: read`. Give write scopes only to the one job that needs them.
- PR jobs use **no secrets**, so forks are safe. Use throwaway service containers (for example Postgres) and fake every outside service. Run the matrix of database versions you actually support.
- Steps: frozen lockfile install → typecheck → lint/format → tests (with coverage) → build → apply all migrations to an empty database and check for schema drift.
- Security job: dependency audit that fails on high/critical, secret scan. Static analysis (CodeQL) on pushes.
- Pin actions by commit SHA. Cache dependencies by lockfile. Upload test results as artifacts with a retention period.
- Real-service tests (live sandbox keys) run nightly or by hand, never on PRs. Slow reports (mutation testing) are reports, never gates.
- Pin downloaded tools (compilers, test apps) by version **and** SHA-256, and verify the hash even on a cache hit.

## 2. Release triggers and environments
- Push to the protected main branch: build, test, keep private staging evidence. **Publish nothing.**
- Push a protected version tag (`vMAJOR.MINOR.PATCH`): the signed release and publication.
- Manual dispatch: validation or staging only.
- Guard every release job on repository identity and a protected ref.
- Use two protected environments with required reviewers: one for **signing**, one for **publishing**. Publication needs an explicit opt-in variable.
- Serialize releases of the same channel (`cancel-in-progress: false`, queued) so two releases never race.

## 3. Build and package
- Build from a pinned toolchain (hash-checked runtime, frozen lockfile).
- Require a previously approved build artifact for the exact source revision (run id, artifact id, archive digest, manifest digest).
- Desktop (electron-builder): per-user installer; bundle helper programs outside the app archive; write a per-channel release config holding **public values only** and refuse secret keys.
- Give each channel its own feed folder (`<base>/<platform>/<channel>/`), so the pointer file in each folder is always `latest.yml`.
- Never bake a made-up feed URL. If the feed variables are missing, the build must fail.
- The build step does no network upload. It writes an **upload list** (order, object path, size, SHA-256, content type, cache header, overwrite rule) for a separate uploader. Write the list atomically (temp file, then rename), and delete any old list first so a failed run leaves nothing to upload.
- Keep server code, database clients and secrets out of the desktop payload (deny-list check).

## 4. Signing
- Sign with a cloud signing service through **OIDC** from the protected signing job (`id-token: write`). No stored certificate file or client secret.
- Order: sign inner binaries → assemble → build installer → sign installer → **reseal** `latest.yml` and the blockmap from the *signed* bytes (signing changes the bytes, so hashes made before signing are wrong).
- Verify publisher subject, certificate chain and timestamp after signing.
- Pass artifacts between jobs by immutable artifact id plus digest, and check the digest on download.
- Keep signing and publishing in different environments, so a signer cannot publish and a publisher cannot sign.

## 5. Publish to object storage / CDN
Upload order, strictly one at a time, each checked before the next:
1. Versioned installer: `Cache-Control: public, max-age=31536000, immutable`, **never overwritten**.
2. Its blockmap (for differential downloads): same immutable caching, never overwritten.
3. `latest.yml` **last**: `Cache-Control: no-cache, max-age=0` (or `no-store, must-revalidate`), may be replaced.

Rules:
- Validate a closed inventory first: exact keys, file names, content types, sizes and SHA-256 of local files. Disabled mode is a dry run with no network.
- Store the SHA-256 as object metadata and read it back after each upload (size, type, hash, cache header must match).
- Use conditional writes: `If-None-Match: *` for new immutable objects; `If-Match: <observed ETag>` when replacing the pointer. A concurrent release then fails instead of silently overwriting.
- If an immutable key already holds identical bytes, skip it (safe re-run). If it holds different bytes, stop: bump the version.
- Large files: multipart upload, and verify the bytes while streaming.
- Least-privilege storage token: object read/write on the release bucket only, no delete.
- After upload, check through the **public CDN hostname**: full download hash, signature, headers, HTTP range (206) support, and that the new pointer isn't served stale. A management-endpoint read doesn't prove what the CDN edge serves.
- Don't cache mutable pointers with "cache everything" rules. If a 404 was cached, purge narrowly.

## 6. Client update check
- The packaged app reads the feed from the file the packager shipped (`app-update.yml`), not from code.
- Updates are on only if: the build is packaged, the release config names the feed, the shipped feed matches it, and (for customer channels) the build is signed and names the expected publisher.
- Check once shortly after start and on demand. Download automatically, but install only when the user chooses to restart.
- Verify the downloaded installer's hash and publisher signature before installing. Fall back to a full download if differential download or range requests aren't available.
- The website download page should read the same pointer file, so the page and the updater always agree. If the feed can't be read, show "unavailable" rather than a stale link.

## 7. Channels and promotion
- Channels: `dev` (unsigned, local or test feed allowed over loopback http), `beta`, `stable` (https only, signed only).
- Promote by moving a pointer or catalogue record, not by rebuilding. Promote beta to stable with no new upload.
- Keep a release catalogue in the backend with states: pending verification → published → stale (superseded) → blocked. Only the newest published release of a track is downloadable.
- Refuse to publish a version that isn't strictly newer than the current one, so a rebuilt old tag can't roll users back.

## 8. Plugin / connector packages
- CI asks the backend for a short-lived presigned upload link for one key the backend builds itself. CI holds no storage key.
- Upload, then register. Registration is the only step that makes a release visible: the backend reads the stored object back and hashes it itself, verifies the manifest signature (for example Ed25519) against a currently valid key, then publishes in one transaction.
- Make registration idempotent: a repeat continues or answers "already published".
- Delete superseded packages only after a grace period, and never delete a package another live release still uses.

## 9. Backend, worker and web hosting
- Build container images from the repo root with pinned base images and frozen installs; order layers so dependency layers cache well. Run as a non-root user.
- Keep separate images and configs for API and worker, each with its own health/readiness endpoint.
- If the service keeps state in memory, run exactly one instance and set the trusted proxy hop count.
- For incompatible versions, roll out stop-before-start: stop the old worker and confirm it ended, start the new worker and check a healthy cycle, then start the matching API. Never replay an uncertain deploy blindly.
- Web: pinned install/build commands, preview and production kept as separate environments, `no-store` on private routes, and no secrets in public (`NEXT_PUBLIC_`) variables.
- Apply migrations as a separate, deliberate step.

## 10. Rollback
- Keep old versioned installers. Never delete the previous working installer or pointer evidence.
- Roll back by pointing `latest.yml` (or the catalogue record) back to a previous verified version, or by publishing a **new higher** version with the fix. Clients usually won't downgrade themselves.
- A failed upload before the pointer switch leaves the old pointer in place. After an unclear pointer write, read back before doing anything else.
- Installed rollback on a machine must be explicit, never automatic, and must keep user data.
- Database restores don't undo outside effects (payments, emails). Reconcile those separately.

## Review checklist
- [ ] PR CI has no secrets; actions pinned by SHA; lockfiles frozen
- [ ] Main builds and stages; only a protected tag publishes
- [ ] Signing and publishing are separate protected environments; signing uses OIDC
- [ ] Metadata resealed from signed bytes
- [ ] Immutable versioned files, short-cache pointer, pointer uploaded last
- [ ] Conditional writes and read-back verification
- [ ] Public-hostname verification after publish
- [ ] Client checks hash and publisher; unsigned customer builds don't update
- [ ] Download page reads the same feed
- [ ] Old artifacts kept for rollback
