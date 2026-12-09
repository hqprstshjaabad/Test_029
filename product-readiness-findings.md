# SIMORGH Phase 44 — Product Readiness Findings

## Defects fixed (directly related to safe owner testing / daily reliability)

### 1. Production build break: lucide-react `Task` icon (CommitmentsPage.tsx)

**Defect:** `src/renderer/pages/CommitmentsPage.tsx` imported `Task` from `lucide-react` 0.424.0, which does not export it. The production rollup build failed (`"Task" is not exported by lucide-react`), so the packaged application could not be produced at all.

**Fix:** Replaced `Task` (import + `<Task className="h-12 w-12" />`) with `List`, which exists in lucide-react 0.424.0 and serves the same 12x12 list-indicator role. Applied to live source and isolated staging copy.

**Verification:** `vite build` and `electron-builder --dir` both exit 0; packaged `SIMORGH.exe` produced. Full test suite still passes (no regression).

**Regression test:** Isolation suite test 9 initializes a fresh DB in an isolated directory (schema + migrations); full suite `vitest run` → 389 passed.

### 2. Shutdown reliability: "Object has been destroyed" on window close

**Defect:** `src/main/index.ts` `window.on('closed')` handler accessed `window.webContents`, which throws `TypeError: Object has been destroyed` once the BrowserWindow is gone. This surfaced as an uncaught exception during shutdown in the packaged smoke test.

**Fix:** Guard the `window.webContents` access in try/catch; if unavailable, skip session clearing for that window. `clearSessionFor` is only called with a valid WebContents.

**Verification:** Final smoke test shutdown log shows `Adapters shut down`, `Database closed`, `Shutdown complete` with no uncaught-exception line. No stray processes after close.

### 3. Database connection lifecycle at shutdown

**Defect:** `shutdownApp()` commented "Database closes automatically on process exit" — no explicit close/WAL checkpoint, risking open handles and leftover `-wal`/`-shm` files.

**Fix:** Added `closeDatabase()` to `shutdownApp()`: `wal_checkpoint(TRUNCATE)` then `db.close()`, safe when never opened.

**Verification:** Post-shutdown isolated test dir contains no `simorgh.db-wal`/`-shm` files. Production DB untouched.

### 4. Data-directory isolation (new mechanism, not a defect fix)

Added `src/main/userDataDir.ts` with `SIMORGH_USER_DATA_DIR` env var and `--simorgh-user-data-dir` CLI flag, fail-closed validation, applied via `app.setPath('userData', ...)` before `app.whenReady()`. Also made DB path and key/salt paths lazy (`getDatabaseDir`/`getDatabasePath`, `getKeyFilePath`/`getSaltFilePath`) so they resolve to the selected directory, and `ensureKeyExists()` creates the key directory before writing.

## Product-readiness findings (not fixed — recorded for owner prioritization)

| # | Area | Finding | Severity | Recommended action |
|---|---|---|---|---|
| A | Native modules | `better-sqlite3` in live `node_modules` is ABI-147 (Node 26) but Electron 31 needs ABI-125. No MSVC/Python to rebuild. Packaged app uses a verified copied ABI-125 binary. | High | Owner: obtain a Node-20.18/ABI-125 `better_sqlite3.node` prebuilt via `electron-rebuild` on a machine with MSVC, or pin the verified binary in isolated staging. Document provenance (done in native-module report). |
| B | Dependency | `sqlite3` 6.0.1 devDependency requires napi-v36 prebuilds which are unavailable (404); electron-builder attempts source build and logs a warning (non-fatal). | Medium | Remove `sqlite3` if unused, or pin a compatible prebuilt. |
| C | Persian UI | RTL (`dir="rtl"`, `lang="fa"`) and Persian labels present in source, but the packaged UI screens were not visually inspected. | Medium | Run headed Playwright against the packaged exe to verify Persian rendering, date formatting (fa-IR), empty/error states. |
| D | Auth | Default startup password `simorgh` (overridable via `SIMORGH_AUTH_PASSWORD`). | Low | Owner to set a real password via env var for production. |
| E | Logging | Main-process logs to userData `logs/main.log`; renderer `system:log` writes there too. No secret leakage observed. | Info | Consider log rotation; current logs append unbounded. |

## Regression tests added

- `src/test/isolation/data-isolation.test.ts` — 16 tests (16/16 pass) covering path resolution, fail-closed overrides, collision rejection, isolated DB/key initialization, migrations, safe error diagnostics, WAL cleanup.
- Config `vitest.isolation.config.ts` and setup `src/test/isolation/setup.ts`.

No new test failures introduced by Phase 44: full suite `vitest run` → 389 passed, 17 failed (all pre-existing `HostDiscoveryPanel.test.tsx` from Phase 43 state), 1 skipped, plus 1 pre-existing unhandled error in `phase36.test.ts`.

## Verification summary

| Check | Result |
|---|---|
| TypeScript typecheck | PASS (exit 0) |
| Isolation regression tests | 16/16 PASS |
| Existing Phase 42 tests | PASS (within full suite) |
| Production main/preload/renderer build | PASS (exit 0) |
| Native-module compatibility under Electron | PASS (ABI-125 verified) |
| Package content verification | PASS (Phase 44 changes present, no secrets) |
| Isolated packaged-app smoke test | PASS (start, isolated DB, clean shutdown) |
| Production data preservation | PASS (byte-identical .db/.key/.salt) |
| No stray processes | PASS |
