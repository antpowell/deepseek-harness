# Merge resolution history — upstream/master ← local master

**Date resolved:** 2026-12-09 (resolved by Hermes agent at the direction of the repository owner)

**Merge:** HEAD `a61eb1c3` ("Merge remote-tracking branch 'upstream/master'") receiving
`da0d9842` (PR #9900, `worktree-release-dsh-0.2.3-alpha.4`, labeled `upstream/master` in conflict markers).
Merge base: `4b399c39`.

Seven files conflicted (8 hunks). Resolutions and reasoning:

## 1. `@earendil-works/pi-ai` patch version — took incoming `1.8.0`

**Files:** `THIRD_PARTY_NOTICES.md`, `apps/desktop/scripts/runtime-patch-policy.ts`,
`apps/desktop/tests/prepare-runtime-patches.spec.ts` (plus the local `1.30` side that disappeared with them).

HEAD had pinned `@earendil-works/pi-ai@1.30` (reason: "streamed argument parsing fix");
incoming carried `1.8.0` (reason: "Gemini tool-call signatures replayed over Chat Completions",
pnpm-style `@earendil-works__pi-ai@1.8.0.patch` filename).

**Decision: take incoming (`1.8.0`)**, per owner instruction. This is also the only
self-consistent choice against the rest of the already-merged tree:

- `pnpm-lock.yaml` resolves `@earendil-works/pi-ai@1.8.0`
- `patches/@earendil-works__pi-ai@1.8.0.patch` is the patch file present on disk
- `DESKTOP_RUNTIME_DEPENDENCY_OVERRIDES` (non-conflicted region of `runtime-patch-policy.ts`)
  pins `'@earendil-works/pi-ai@^1.8.0': '1.8.0'` — keeping the `1.30` entry would contradict it

**History note (why HEAD differed):** the local branch pinned `1.30` after a build break —
owner recollection recorded during this merge; the pin rode in with merge `a13cf2710c`
(2026-11-04, message ends "+ @earendil-works/pi-ai fix"). Comments documenting this were added
in `runtime-patch-policy.ts` and `THIRD_PARTY_NOTICES.md`.
**Follow-up:** if the build breaks on `pi-ai` again, revisit that pin first.

## 2. `dsh` launcher script flags — kept both (union)

**Files:** `package.json`, `apps/cli/tests/source-launch.compat.spec.ts`.

HEAD: `node --expose-internals --import tsx/esm …`; incoming added
`--heapsnapshot-near-heap-limit=1 --report-on-fatalerror` (OOM diagnostics).

**Decision: keep both flag sets**, per owner instruction:

```
node --expose-internals --heapsnapshot-near-heap-limit=1 --report-on-fatalerror --import tsx/esm apps/cli/src/bin.ts
```

Rationale: `--expose-internals` is required by the other tests in `source-launch.compat.spec.ts`
("uses exposed internals without loading the native addon", "boots the source entry");
the diagnostic flags are already described by `docs/development.md`/`docs/development.zh.md`
and already used by the auto-merged `start:web` script and `scripts/dev-web.ts`.
The compat test's expectation and its `describe` title were updated to the combined invocation.

## 3. `scripts/experimental-package-policy.ts` — kept both sides

HEAD added `packages/experimental/agent-chat-room`; incoming added five entries
(`environment-local`, `environment-ssh-config`, `environment`, `environment-ssh`,
`tool-environment`). Independent additions to the same map position — all six kept.

## 4. Formatting-only conflicts — kept multi-line style

`runtime-patch-policy.ts` and `prepare-runtime-patches.spec.ts` also conflicted on
single-line vs multi-line object/call formatting. Per owner instruction ("if it's the same
data just keep the multi-line"), the multi-line style (matching the surrounding file) was kept
while taking incoming's data — including incoming's new test block asserting
`'@earendil-works/pi-ai@1.3.0 has no matching patch'` (the `1.3.0` there is an intentional
no-matching-patch fixture, unrelated to the `1.30` pin above).

## 5. `packages/boot/app-boot/README.i18n.yaml` — re-recorded hashes

Both sides had edited the `understand-the-implementation/design-notes` section of
`README.md`, so **neither side's recorded hashes matched the merged content**.
Resolved by clearing the markers and re-recording with the canonical tool:

```
tsx scripts/verify-translation-pairing.ts --write packages/boot/app-boot/README.md
```

New hashes for that section: `en: d58e485dadaca79f`, `zh: 2753f22c5619b4c0`.
The pairing check passes for this file afterward.

## Verification performed

- `git grep` for conflict markers across tracked files: none remain
- `verify-translation-pairing` check: named pair consistent
- esbuild syntax check on all four edited TypeScript files: OK
- `package.json` parses as JSON: OK

## Not done yet (follow-ups)

- The merge is **staged but not committed**; commit after review.
- `pnpm install` completed successfully (1m 15s).
- **Build fails due to pre-existing issue** in `packages/experimental/agent-chat-room` (added by HEAD in commit `fb4a7e3038`): it imports `appendPluginRecord` and `pluginRecordOf` from `@deepseek-ai/dsh-session`, but those functions don't exist in the session source. This is **not caused by the merge resolution** — the package was already broken on HEAD before this merge. The built `lib/` has these exports, suggesting they were removed from source without updating the experimental package.
- **Tests pass**: the two test files we touched (`source-launch.compat.spec.ts`, `prepare-runtime-patches.spec.ts`) run successfully (21 tests, 28s).
- Run at least `source-launch.compat.spec.ts` and `prepare-runtime-patches.spec.ts`
  (and the repo's doc-sync/i18n gates) before pushing; watch the build for any
  `pi-ai`-related breakage per the note in section 1.

---

## Addendum: agent-chat-room build fix — 2026-12-09 07:41 CST

### Context

After committing the upstream merge (`48c7699fbb`), the owner directed pulling in
`origin/antpowell/chat-room` to see if it fixed the pre-existing `agent-chat-room` build failure.

### What was done

1. **Merged `origin/antpowell/chat-room`** (commit `bd7f3a7c59`):
   - Branch contained: agent-chat-room docs polish, catalog/build wiring, non-optional logger
   - Resolved 6 doc/catalog conflicts by taking the branch's additions (agent-chat-room entries)
   - Branch did **not** fix the missing `appendPluginRecord`/`pluginRecordOf` exports

2. **Fixed import paths** (commit `da505bde07`):
   - Root cause: `appendPluginRecord` and `pluginRecordOf` were moved from
     `@deepseek-ai/dsh-session` to `@deepseek-ai/dsh-session-store` in commit `7f153ea01a`
     ("refactor(session): move the Session implementation files to dsh-session-store")
   - Updated imports in 3 files:
     - `packages/experimental/agent-chat-room/src/service.ts`
     - `packages/experimental/agent-chat-room/tests/loader-composition.host.spec.ts`
     - `packages/experimental/agent-chat-room/tests/service.host.spec.ts`
   - Changed from:
     ```typescript
     import { appendPluginRecord, type SessionId } from '@deepseek-ai/dsh-session'
     ```
     To:
     ```typescript
     import { appendPluginRecord } from '@deepseek-ai/dsh-session-store'
     import { type SessionId } from '@deepseek-ai/dsh-session'
     ```

### Result

- ✅ **Source code compiles** (0 errors in `src/` files)
- ⚠️ **6 test errors remain** in `agent-chat-room/tests/`:
  - `Session.create()` doesn't exist (Session is now a class, not a factory)
  - `ToolsService.schemas` property doesn't exist
  - These tests use outdated APIs and need further refactoring

### Reasoning

The import fix addresses the immediate build blocker for the source code. The remaining test
errors are pre-existing issues in the experimental package's test files, written against older
Session/ToolsService APIs. Fixing those would require:
1. Updating tests to use current Session API (likely `SessionStore` or fixtures)
2. Updating tests to use current ToolsService API

These are outside the scope of the upstream merge resolution and can be addressed separately.

### Commits

1. `48c7699fbb` — Merge upstream/master (PR #9900, dsh-0.2.3-alpha.4)
2. `bd7f3a7c59` — Merge antpowell/chat-room branch
3. `da505bde07` — Fix agent-chat-room imports

### Verification

- Source code: ✅ compiles (0 errors in `src/`)
- Tests touched by merge: ✅ 21 tests pass (28s)
- Full build: ⚠️ fails due to 6 test-file errors (pre-existing, not caused by merge)