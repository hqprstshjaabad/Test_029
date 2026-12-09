# SIMORGH Phase 44 — Data Isolation Design and Implementation

## Goal

A documented, testable, fail-closed application user-data directory resolution policy that supports deliberate isolated testing without risking production data, applied before any database path or Electron service is initialized.

## Production data location (from source, not inferred from product name)

Resolved at runtime via `app.getPath('userData')`:

- User-data root: `%APPDATA%\simorgh` (`C:\Users\OS_10.DESKTOP-Q9SH0OO\AppData\Roaming\simorgh`)
- Database dir: `<userData>/simorgh`
- Database file: `<userData>/simorgh/simorgh.db`
- Key: `<userData>/simorgh/.key`
- Salt: `<userData>/simorgh/.salt`

These are derived lazily (see source changes) so the first `app.getPath('userData')` call already reflects any override applied via `app.setPath('userData', ...)`.

## Normal operation

- Existing production data location and behavior preserved.
- No silent migration of the production database.
- No product rename, no change to default user-data directory.
- Encryption semantics unchanged; existing key/salt files not regenerated.
- `SIMORGH_USER_DATA_DIR` unset → isolated flag false, `app.setPath` never called, `productionUserDataDir` returned unchanged.

## Isolated test mode

Two supported override mechanisms, both applied before `app.whenReady()`:

1. Environment variable: `SIMORGH_USER_DATA_DIR=<path>`
2. Command-line flag: `--simorgh-user-data-dir=<path>` (takes precedence over env var)

### Why `app.setPath('userData', ...)` before `app.whenReady()`

The policy module `src/main/userDataDir.ts` is imported first by `src/main/index.ts`, at main-process module-evaluation time. That is before `app.whenReady()` and before any module calls `app.getPath('userData')`. Electron's own `--user-data-dir` flag is deliberately not relied upon for this application's database path (it controls Electron's profile, not the app's `simorgh/` subdirectory); the override is applied explicitly through `app.setPath('userData', ...)` so every dependent service (database, key/salt files, logs, workspaces) resolves to the selected directory.

### Fail-closed validation

Validation function `validateUserDataDirOverride(requested)`:

1. Rejects `null`/empty/whitespace override.
2. Resolves via `path.resolve` (absolute, collapses `.`/`..`).
3. Best-effort `realpathSync` resolution of existing junctions/symlinks so an alias pointing back at production cannot bypass equality checks; no files created/deleted during validation.
4. Case-insensitive (Windows) comparison rejects:
   - path equal to production user-data dir
   - path equal to production database dir
   - path equal under different casing (e.g. `SIMORGH`, `SIMORGH\SIMORGH`)
   - dangerous containment (isolated dir inside production, or production inside isolated dir)
5. Never falls back silently to production when an explicit override is invalid — throws a clear diagnostic and startup is blocked.
6. Diagnostics never expose keys, database contents, or secrets.

## Source changes

### New: `src/main/userDataDir.ts`

- Exports `SIMORGH_USER_DATA_DIR_ENV` (= `SIMORGH_USER_DATA_DIR`) and `SIMORGH_USER_DATA_DIR_ARG` (= `--simorgh-user-data-dir`).
- `parseCliOverride(argv)` parses `--simorgh-user-data-dir=<path>` or `--simorgh-user-data-dir <path>`.
- `validateUserDataDirOverride(requested)` returns `{ok, resolved}` or `{ok, reason}`.
- `applyOverride()` applies env/argv override via `app.setPath('userData', ...)`, or returns default production dir.
- Exports `userDataDir`, `isolatedTestMode`, `overrideSource`, `productionUserDataDir`, `productionDatabaseDir`, `databaseDir`, `databasePath`, `keyFilePath`, `saltFilePath`.
- Logs resolution at module load.

### Modified: `src/main/index.ts`

- Imports `./userDataDir.js` first.
- Logs `userDataDir`, `isolatedTestMode`, `overrideSource`, `databasePath` at initialization.
- Shutdown now calls `closeDatabase()` and ends the log write stream.
- Fixed shutdown-reliability defect: `window.on('closed')` guards `window.webContents` (throws "Object has been destroyed" after window destruction) so session cleanup never fails shutdown.

### Modified: `src/main/database/index.ts`

- Replaced top-level `DB_DIR`/`DB_PATH` (computed at module load with silent tmpdir fallback) with lazy `getDatabaseDir()` / `getDatabasePath()` derived from `app.getPath('userData')` at call time.
- `initializeDatabase()` logs `getDatabasePath()`.
- New `closeDatabase()`: checkpoints WAL (`wal_checkpoint(TRUNCATE)`) then closes the handle; safe when never opened.

### Modified: `src/main/security/index.ts`

- Removed module-level `KEY_FILE`/`SALT_FILE` constants computed with `app.getPath('userData')`.
- New lazy `getKeyFilePath()` / `getSaltFilePath()`.
- `ensureKeyExists()` creates the key directory (`mkdirSync(recursive)`) before writing key/salt, so isolated directories work; writes key/salt to the resolved (isolated in test mode) location.

### Modified: `src/main/services/development.ts` — inspected

- `WORKSPACES_DIR` uses `app.getPath('userData')`; resolves to isolated dir automatically under the override. No change needed.

### Modified: `src/main/ipc/index.ts` — inspected

- All `app.getPath('userData')` usages (logs, workspaces) resolve to the selected directory automatically. No change needed.

### Build fix (unrelated to isolation, required for reproducible package)

- `src/renderer/pages/CommitmentsPage.tsx`: lucide-react 0.424.0 does not export `Task`; replaced with `List` (icon used as a 12x12 list indicator). This was a pre-existing production build break.

## Verification

16/16 data-isolation regression tests pass (see `src/test/isolation/data-isolation.test.ts`, run with `vitest.isolation.config.ts`):

1. Default production-path resolution unchanged.
2. Valid env override selects requested directory.
2b. Command-line override works and takes precedence over env.
3. Override applied before database initialization (`getDatabasePath()` reflects test dir).
4. Invalid/empty overrides fail safely (no `app.setPath` call).
5. Normalized path equal to production path rejected.
6. Windows case-insensitive path collisions rejected.
6b. Symlink/junction aliases resolved before collision checks (realpath).
7. Relative paths normalized deterministically.
8. Invalid override never falls back to production.
9. Fresh isolated DB initialized in test dir (schema version 5, all tables incl. council_*).
10. Test keys/salts isolated from production (fresh salt per dir → differing keys; never production location).
11. Migrations run against isolated DB only.
12. Init errors reported safely (no secrets in message).
13. Production-path resolution unchanged without override.
Plus explicit regression test: isolated launch cannot resolve to the configured production database path.

Packaged-app smoke test verified:
- `SIMORGH_USER_DATA_DIR` env override → `isolatedTestMode:true`, `databasePath` inside test-user-data, not production.
- Production `simorgh.db`/`.key`/`.salt` byte-identical after launch.
- App loads renderer, exposes `window.simorgh` API, mounts React app, shuts down cleanly (`Database closed`, `Shutdown complete`, no WAL/SHM leftover).

## Limitations

- `app.setPath('userData', ...)` is effective because this codebase reads `app.getPath('userData')` lazily at first use; code that captured `userData` at module load before the policy runs would not see the override. Audited: all `app.getPath('userData')` calls occur inside functions called after initialization.
- `--simorgh-user-data-dir` is parsed from `process.argv`; packaged Electron is launched with the override as an env var (or CLI flag) by the tester.
- Electron's `--user-data-dir` flag remains available but is not the mechanism used here.
