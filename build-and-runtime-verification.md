# SIMORGH Phase 44 — Build and Runtime Verification

## Build output location (newly created, unique, outside existing builds)

- Staging: `I:\SIMORGH-test-builds\phase44-20261208-a\staging\`
- Packaged executable: `I:\SIMORGH-test-builds\phase44-20261208-a\staging\dist\win-unpacked\SIMORGH.exe`
- Isolated test-data directory: `I:\SIMORGH-test-builds\phase44-20261208-a\test-user-data\`
- Logs: `I:\SIMORGH-test-builds\phase44-20261208-a\logs\` (`vite-build-2.log`, `electron-builder-2.log`, plus earlier `vite-build.log`)

Suffix `20261208-a` confirmed not to collide with existing `phase43-20261208-a` directory before creation.

## Build procedure (repeatable, isolated staging)

1. Copy `src/`, `scripts/`, `public/`, `build/`, `node_modules/`, `package.json`, `package-lock.json`, `vite.config.ts`, `electron.vite.config.ts`, `tsconfig.json`, `tsconfig.node.json` into fresh staging dir (robocopy, no junction following).
2. Replace `node_modules/better-sqlite3` in staging with the verified ABI-125 binary (from existing packaged app) — do not rebuild; do not modify live `node_modules`.
3. `vite build --config ./vite.config.ts` — builds main, preload, renderer from current source using current lockfile/dependencies; output to `dist-electron/`.
4. `electron-builder --dir` — packages Electron 31 runtime + compatible native deps into `dist/win-unpacked/` (directory output, no installer).
5. Verify packaged app contains Phase 44 changes (grep bundle) and better-sqlite3 ABI compatibility under Electron.

## Build results

| Step | Log file | Exit code | Result |
|---|---|---|---|
| `vite build` | `logs/vite-build-2.log` | 0 | PASS — main, preload, renderer built |
| `electron-builder --dir` | `logs/electron-builder-2.log` | 0 | PASS — `dist/win-unpacked\SIMORGH.exe` produced |

The earlier first build (`logs/vite-build.log`, `logs/electron-builder.log`) also exited 0; the second incorporated the `CommitmentsPage.tsx` build fix and the `window.webContents` shutdown fix.

## Build output contents verified

- `SIMORGH.exe` (180,835,328 bytes) + Electron runtime files (`chrome_*.pak`, `icudtl.dat`, `vulkan-1.dll`, `ffmpeg.dll`, `d3dcompiler_47.dll`, `libEGL.dll`, `libGLESv2.dll`, `v8_context_snapshot.bin`, `snapshot_blob.bin`, `vk_swiftshader.dll`, `locales/`, `resources.pak`, LICENSE files).
- `resources/app.asar` + `resources/app.asar.unpacked/node_modules/better-sqlite3/` (ABI-125 verified binary).
- Production database/key/salt/secrets NOT copied into package (package contains no `.db`, `.key`, `.salt`).

## Build fix applied (required for reproducible package)

- `src/renderer/pages/CommitmentsPage.tsx`: lucide-react 0.424.0 does not export icon `Task`, which broke the production rollup build (`"Task" is not exported by lucide-react`). Replaced with `List` (used as a 12x12 list indicator). Minimal, directly related defect fix. Applied to live source and staging copy.

## Typecheck

```
node_modules\.bin\tsc --noEmit -p tsconfig.json
-> TSC EXIT: 0 (no errors)
```

## Runtime smoke test (isolated, controlled)

Launch command:
```
set SIMORGH_USER_DATA_DIR=I:\SIMORGH-test-builds\phase44-20261208-a\test-user-data
SIMORGH.exe --no-sandbox
```

Pre-launch checks (all passed):
- Resolved database path = `I:\SIMORGH-test-builds\phase44-20261208-a\test-user-data\simorgh\simorgh.db`
- Cannot equal production database path (`%APPDATA%\simorgh\simorgh\simorgh.db`) — policy rejects equality; logged `isolatedTestMode:true`.
- Test directory contained no copied production data/secrets before launch (fresh empty dir).
- Native module architecture/ABI: better-sqlite3 ABI 125 under Electron 31.7.7 (verified via native-check under real Electron runtime).
- Packaged app contains Phase 44 changes (bundle grep confirmed).
- Expected isolated database path is the one used by startup code (log confirms).

Smoke test results (final run, `logs` + `test-user-data\simorgh\logs\main.log`):
- App started, resolved user-data dir to the isolated test directory (`isolatedTestMode: true, overrideSource: env`).
- Database initialized in isolated dir (`Database initialized`).
- Security initialized in isolated dir (fresh `.key`/`.salt` 32 bytes each).
- Renderer loaded production `dist/index.html`, `window.simorgh` API available (projects, commitments, tasks, … keys present), React app mounted.
- Shutdown clean: `Adapters shut down`, `Database closed`, `Shutdown complete`.
- No "Object has been destroyed" shutdown error (fixed via guarded `window.webContents`).
- No stray processes after close (verified `Get-Process electron` / `SIMORGH` = none).
- Production `simorgh.db`/`.key`/`.salt` byte-identical (462,848 / 32 / 32) after launch; isolated `simorgh.db` 675,848 bytes with no `-wal`/`-shm` leftover.

## Native-module compatibility result

Packaged better-sqlite3 (ABI 125) verified loadable under Electron 31 (ABI 125), harmless query against isolated synthetic database: PASS. Documented as not reproducible from source in this environment (no MSVC/Python); see `native-module-compatibility-and-packaging.md`.

## Regression test results

- Isolation suite: `vitest run --config vitest.isolation.config.ts` → 16/16 passed, exit 0.
- Full suite: `vitest run` → 389 passed, 17 failed (all pre-existing `HostDiscoveryPanel.test.tsx` failures from Phase 43 state), 1 skipped; 1 pre-existing unhandled error in `phase36.test.ts`. No new failures introduced.

## Does not

- No installer created.
- Nothing committed or pushed.
- No existing build output or report overwritten.
- Production data untouched.
