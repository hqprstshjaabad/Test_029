# SIMORGH Phase 44 — Native Module Compatibility and Packaging

## Environment rechecked (do not assume Phase 43 observations unchanged)

- Host Node: v26.12.1, ABI 147 (`process.versions.modules` = 147)
- Electron: 31.7.7, ABI 125 (verified under real Electron runtime: `modules: 125`, `electron: 31.7.7`, `node: 20.18.0`)
- `better-sqlite3`: 12.11.1 (engines: node 20.x–26.x; ships prebuilt for node 26 / ABI 147)
- `sqlite3`: 6.0.1 (devDependency, not used at runtime for the app database; better-sqlite3 is used)
- No local MSVC compiler (`cl.exe` not found), no Python, no `vswhere`.
- `electron-rebuild`: NOT installed.
- `prebuild-install`: available (transitive dependency of better-sqlite3).
- No clean install; lockfile untouched; no dependency upgrades.

## Native binary situation

Two different `better_sqlite3.node` binaries exist in the environment:

| Location | ABI | Loads under Node 26 (ABI 147) | Loads under Electron 31 (ABI 125) | Notes |
|---|---|---|---|---|
| `I:\SIMORGH\node_modules\better-sqlite3\build\Release\better_sqlite3.node` | 147 | YES | NO (NODE_MODULE_VERSION 147, requires 125) | Live project install; ABI-147 binary built for host Node |
| `I:\SIMORGH\dist\win-unpacked\...\better_sqlite3.node` (Phase 43 packaged) | 125 | N/A | YES | Existing packaged app's copied binary (ABI-125) |

The live `node_modules` binary is incompatible with Electron 31 — confirming the Phase 43 finding. No compiler is available to rebuild from source.

## Decision

Do not rebuild native modules in the live project installation (rule). Do not make an existing copied binary the permanent solution without documenting provenance (rule). Do not upgrade Electron or SQLite (rule).

The existing packaged `better_sqlite3.node` (ABI 125) was verified to load under Electron 31 and successfully open/query a database:

```
NATIVE_CHECK_OK {"dbPath":"...check.db","query":{"ok":1},"markerExists":true}
```

This verified binary was copied into an isolated staging copy (`I:\SIMORGH-test-builds\phase44-20261208-a\staging\node_modules\better-sqlite3\`) and the resulting package was verified under Electron:

```
NATIVE_CHECK_OK {"dbPath":"...check.db","query":{"ok":1},"markerExists":true}
```

## Provenance / reproducibility limitations (documented per requirement)

- The compatible binary originates from an existing packaged application's `app.asar.unpacked\node_modules\better-sqlite3\build\Release\better_sqlite3.node` (built against Electron 31 / Node 20.18 / ABI 125), NOT from a fresh `npm rebuild` or `electron-rebuild` run in this environment.
- SHA256 of the verified packaged binary: `755C918CFFD19DA2689E1DF717216A92BD95B8D26089F503FF72AAF1724AB421` (1,913,344 bytes).
- This is not reproducible from source in this environment (no MSVC/Python). Future remediation: obtain a Node 20.18 / ABI 125 prebuilt for `win32 x64` via `prebuild-install` or an official `electron-rebuild` run on a machine with the matching toolchain, then pin it in the isolated staging copy.
- The packaged build step (`electron-builder --dir`) logs "rebuilding native dependencies" but, in this isolated staging run, preserved the already-compatible ABI-125 `better_sqlite3.node` (hash unchanged after packaging) rather than replacing it with the ABI-147 host binary.

## Packaging tooling used (repository-supported)

- `vite build` (via `vite.config.ts` + `electron.vite.config.ts`) → main, preload, renderer into `dist-electron/`.
- `electron-builder --dir` → directory output (no installer), `win x64`, `nsis` config present but `--dir` avoids creating an installer.
- `asarUnpack: ["node_modules/better-sqlite3/**/*"]` keeps the native module unpacked in the asar so it can be required at runtime.

## Commands (isolated staging, unique output directory)

1. `vite build --config ./vite.config.ts` → `logs/vite-build-2.log`, exit 0.
2. `electron-builder --dir` → `logs/electron-builder-2.log`, exit 0; output `dist/win-unpacked/`.

Output located outside existing builds at a newly created unique directory:
`I:\SIMORGH-test-builds\phase44-20261208-a\staging\dist\win-unpacked\`

## Verification results

- Packaged better-sqlite3 loads under Electron 31 (ABI 125) and performs a harmless query against an isolated synthetic database: PASS.
- Packaged bundle contains Phase 44 changes (`SIMORGH_USER_DATA_DIR`, `closeDatabase`, `validateUserDataDirOverride`) confirmed by scanning `dist-electron/main/index-DEwIB9Pa.js`.
- Electron runtime versions in package: node 20.18.0, electron 31.7.7, ABI 125 (confirmed in smoke-test log).
- Packaged executable: `SIMORGH.exe`, 180,835,328 bytes.
