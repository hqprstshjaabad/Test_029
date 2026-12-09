# SIMORGH Phase 44 — Preservation and Git Verification

## Baseline captured before changes

- Branch: `master`
- HEAD: unknown revision / unborn (this is a pre-commit working tree; no commits exist in the local repository). Baseline `git status --short` recorded below.
- Working tree state before Phase 44:
  - All `src/` source files, `package.json`, `package-lock.json`, configs, `public/`, `build/` were staged (index) with LF→CRLF working-copy warnings; no commits, no stash.
  - Untracked user-owned files present: docs reports, PHASE*_REPORT*.md, phase* artifacts, `test-output-unit.txt`, `test-output.log`, `vitest-output.txt`, `test_*.js`, `*.tsbuildinfo`, etc.

### Baseline `git status --short` (excerpt, first 30 lines)

```
A  .env.example
A  .gitignore
A  LICENSE
A  README.md
A  electron.vite.config.ts
A  eslint.config.js
AM package-lock.json
AM package.json
AM playwright.config.ts
...
?? _baseline_status.txt
?? _staged.txt
?? _staged2.txt
?? _status_check.txt
?? _unstaged.txt
?? check_abi.js
?? debug_claude.test.ts
...
?? test-output-unit.txt
?? test-run-output.txt
?? test_electron_db.js
?? test_sqlite3.js
?? test_versions.js
...
```

Note: no `HEAD` commit exists, so `git rev-parse HEAD` fails ("unknown revision"). This is the pre-existing Phase 43 repository state and was preserved as-is.

## Preservation rules observed

- Never ran Git cleanup/reset/checkout/stash operations.
- Never committed or pushed.
- Did not overwrite existing build outputs (`dist/`, `dist-electron/`, `build/`) — these are gitignored build outputs; Phase 44 produced output in a newly created unique staging directory only.
- Did not overwrite existing evidence/report files (`test-output-unit.txt`, `test-output.log`, `vitest-output.txt`, `phase42-*`, `docs/`, artifacts).
- Did not modify production database, key, or salt files.

## Production data preservation (verified)

Production user-data location (resolved from source via `app.getPath('userData')`, not inferred from product name):

- User-data root: `%APPDATA%\simorgh` = `C:\Users\OS_10.DESKTOP-Q9SH0OO\AppData\Roaming\simorgh`
- Application database dir: `%APPDATA%\simorgh\simorgh`
- Production database: `simorgh.db` = 462,848 bytes (unchanged)
- Production key: `.key` = 32 bytes (unchanged)
- Production salt: `.salt` = 32 bytes (unchanged)
- Production `development-workspaces/` and `logs/` present and untouched.

Verified after all Phase 44 activity (smoke tests, builds): production `simorgh.db` remains 462,848 bytes, `.key` 32 bytes, `.salt` 32 bytes. The isolated smoke test wrote to `I:\SIMORGH-test-builds\phase44-20261208-a\test-user-data\simorgh\` only.

## Git status after Phase 44 changes

Modified (live project source — Phase 44 implementation):

- `src/main/database/index.ts` — lazy DB path getters + `closeDatabase()`
- `src/main/security/index.ts` — lazy key/salt path getters, directory creation before key write
- `src/main/index.ts` — import user-data policy first, diagnostic logging, guarded `window.webContents` on close, `closeDatabase()` in shutdown
- `src/main/userDataDir.ts` — NEW: fail-closed data-directory resolution policy
- `src/renderer/pages/CommitmentsPage.tsx` — build fix: lucide `Task`→`List` (Task does not exist in lucide-react 0.424.0)

New test/build/report files (untracked, do not touch production):

- `src/test/isolation/setup.ts`
- `src/test/isolation/data-isolation.test.ts`
- `vitest.isolation.config.ts`
- `docs/reports/phase44/` (8 report files)
- `I:\SIMORGH-test-builds\phase44-20261208-a\` (isolated staging build output, outside the repo)

## Previous executable / Phase 43 output

- `I:\SIMORGH\dist\win-unpacked\SIMORGH.exe` (Phase 43 packaged executable): NOT touched.
- `I:\SIMORGH-test-builds\phase43-20261208-a\`: NOT touched.

## Existing evidence files not overwritten

- `test-output-unit.txt`, `test-output.log`, `test-run-output.txt`, `vitest-output.txt`, `vitest-run.log`, `vitest-full.log` — untouched.
- `docs/` — untouched; new reports added only under `docs/reports/phase44/`.

## No destructive Git operations

- No `git commit`, `git push`, `git reset`, `git checkout`, `git clean`, or `git stash` were executed.
- HEAD remains unborn (pre-existing Phase 43 state).

## Conclusion

All existing user changes, uncommitted modifications, untracked files, build outputs, evidence files, production database, key material, and salt files remain intact. Phase 44 changes are additive/modifications limited to the source files listed above plus new isolated test/build/report artifacts.
