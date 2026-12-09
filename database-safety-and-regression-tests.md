# SIMORGH Phase 44 — Database Safety and Regression Tests

## Scope

Database path resolution, initialization, migrations, key/salt handling, WAL settings, and shutdown under both normal and isolated test mode. Tests use the real better-sqlite3 native module (unmocked) against temporary directories only; the production database is never touched.

## Test file

- `src/test/isolation/data-isolation.test.ts` (16 tests)
- Setup: `src/test/isolation/setup.ts` — mocks Electron `app.getPath('userData')`/`app.setPath('userData')` with a controllable production dir (`/tmp/simorgh-production`); better-sqlite3 NOT mocked.
- Config: `vitest.isolation.config.ts` (isolated vitest project "isolation", node environment, single thread).

## Test results — 16 passed

| # | Coverage | Result |
|---|----------|--------|
| 1 | Default production-path resolution compatible with existing behavior | PASS |
| 2 | Valid isolated override selects requested test directory | PASS |
| 2b | CLI override takes precedence over env var | PASS |
| 3 | Override applied before database initialization | PASS |
| 4 | Invalid/empty overrides fail safely | PASS |
| 5 | Normalized path equal to production path rejected | PASS |
| 6 | Windows case-insensitive path collisions rejected | PASS |
| 6b | Symlink/junction aliases resolved before collision checks | PASS |
| 7 | Relative paths normalized deterministically | PASS |
| 8 | Invalid override never falls back to production data | PASS |
| 9 | Fresh isolated database initialized in test directory | PASS |
| 10 | Test keys/salts isolated from production keys/salts | PASS |
| 11 | Migrations run against isolated database only | PASS |
| 12 | Database initialization errors reported safely (no secrets) | PASS |
| 13 | Existing production-path resolution unchanged without override | PASS |
| E | Explicit: isolated launch cannot resolve to configured production database path | PASS |

## Database safety details verified

- One consistent path implementation: `getDatabaseDir()`/`getDatabasePath()` derive from `app.getPath('userData')` (which reflects the override applied before `app.whenReady()`).
- Test-mode DB initialization cannot read production key material or open the production database (tests assert key file path starts with test dir, not production).
- Isolated environment creates fresh synthetic key/salt material (fresh salt per directory → derived keys differ; never production location).
- Existing production data and encryption material untouched (production `simorgh.db` 462,848 bytes, `.key` 32 bytes, `.salt` 32 bytes, verified byte-identical after smoke tests).
- Failures during directory creation/database opening produce actionable diagnostics without leaking secrets (test 12 asserts message contains no "key"/"salt").
- Shutdown closes database handles correctly: `closeDatabase()` checkpoints WAL (`wal_checkpoint(TRUNCATE)`) then closes; no `-wal`/`-shm` files left behind after shutdown (verified on disk post-smoke-test).

## Existing tests compatibility

Full project suite run: `vitest run` → 389 passed, 17 failed (all pre-existing `HostDiscoveryPanel.test.tsx` failures from Phase 43 state), 1 skipped, plus 1 pre-existing unhandled error in `phase36.test.ts` (`processLifecycle` `removeAllListeners`). None of these are caused by Phase 44 changes. Phase 42 tests (`phase42.test.ts`) pass as part of the suite.

## Commands and results

```
node_modules\.bin\vitest run --config vitest.isolation.config.ts
  -> Test Files 1 passed | Tests 16 passed (16)
node_modules\.bin\vitest run
  -> Test Files 24 passed | Tests 389 passed | 17 failed (pre-existing) | 1 skipped (407)
```

Exit code of isolation suite: 0. Exit code of full suite: 1 (solely due to pre-existing failures).
