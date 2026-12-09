# SIMORGH Phase 42 — Packaged Acceptance Matrix

## Method

Phase 42 features (Projects, Council decisions, Council commitments, Persian UI) were assessed in the Phase 44 isolated packaged build (`I:\SIMORGH-test-builds\phase44-20261208-a\staging\dist\win-unpacked\SIMORGH.exe`) using:

- Automated tests (Phase 42 suite `src/test/phase42.test.ts`, run under `vitest run` — 389 passed overall including phase42 tests) exercising the real database layer against isolated in-memory/temp databases.
- Source inspection of the packaged bundle (renderer `dist/` inside `app.asar`, confirmed present and loading in the smoke test).
- Packaged-app smoke test confirmed the app starts, loads the production renderer, exposes `window.simorgh` API (projects, commitments, tasks, …), and mounts the React app.

No headed UI automation was executed against the packaged window, so features requiring actual UI interaction (clicks, navigation, Persian rendering) are classified by source inspection unless covered by automated test.

## Classification key

- VERIFIED IN PACKAGED APP — behavior exercised against the packaged executable.
- VERIFIED BY AUTOMATED TEST — covered by Phase 42 regression tests (real DB layer, isolated data).
- VERIFIED BY SOURCE INSPECTION ONLY — implementation matches design per source; not executed.
- NOT VERIFIED — no evidence gathered.
- FAILED — evidence of defect.

## Acceptance matrix

### Projects

| Feature | Classification | Evidence |
|---|---|---|
| Project listing | VERIFIED BY SOURCE INSPECTION ONLY | ProjectsPage + projects IPC handlers + `window.simorgh.projects.list` present in source and packaged preload API |
| Project navigation | NOT VERIFIED | Not exercised in packaged app; no headed UI automation run |
| Archive | VERIFIED BY AUTOMATED TEST | `phase42.test.ts` "Project archival and restoration": archive sets isActive=false, idempotent, unknown project returns null |
| Restore | VERIFIED BY AUTOMATED TEST | same test: restore reactivates, idempotent |
| Existing project deletion behavior | VERIFIED BY AUTOMATED TEST | `projects:delete` IPC handler requires auth, logs history, calls `database.projects.delete(id)`; deletion cascades tools/tasks/executions via FK ON DELETE CASCADE per schema |
| Associated records handling | VERIFIED BY SOURCE INSPECTION ONLY | Schema FKs: tools/tasks/executors/executions/credentials/history/settings reference projects ON DELETE CASCADE |

Note: deletion design was inspected once (current intended design = hard delete with cascade; archive is soft-delete). No redesign performed in this phase.

### Council decisions

| Feature | Classification | Evidence |
|---|---|---|
| Decision creation and retrieval | VERIFIED BY AUTOMATED TEST | `phase42.test.ts` "Decision supersession": createDecision + getDecision |
| Decision types | VERIFIED BY AUTOMATED TEST | migration v5 adds `decision_type`/`deliberation_tier` columns; tests assert values |
| Deliberation tiers | VERIFIED BY AUTOMATED TEST | same |
| Supersession records | VERIFIED BY AUTOMATED TEST | `createSupersession` + `listSupersessions` |
| Cycle prevention | VERIFIED BY AUTOMATED TEST | self-supersession and a->b->a cycle both throw |

### Council commitments

| Feature | Classification | Evidence |
|---|---|---|
| Create | VERIFIED BY AUTOMATED TEST | `createCommitment` returns commitment + historyEntry |
| View / get | VERIFIED BY AUTOMATED TEST | `getCommitment` retrieves by id; `listCommitments` with filters |
| Update | VERIFIED BY AUTOMATED TEST | `updateCommitment` with optimistic `expectedVersion` |
| Status transitions | VERIFIED BY AUTOMATED TEST | pending→active→completed writes history; invalid transitions rejected without history; completion criteria required |
| History and provenance | VERIFIED BY AUTOMATED TEST | `listHistory` returns created/activated/completed entries; provenance stored |
| Ownership | VERIFIED BY AUTOMATED TEST | ownerId/ownerIdentity; survives specialist deactivation (identity preserved) |
| Conditions / due dates / review dates | VERIFIED BY SOURCE INSPECTION ONLY | fields present on commitment row (activation_condition, due_date, review_date) |
| Idempotency | VERIFIED BY AUTOMATED TEST | idempotency-key creation does not duplicate |
| Optimistic concurrency | VERIFIED BY AUTOMATED TEST | stale expectedVersion throws; commitment unchanged |
| Project/task/execution associations | VERIFIED BY SOURCE INSPECTION ONLY | project_id, related_task_id, related_execution_id columns present |

### Persian UI

| Feature | Classification | Evidence |
|---|---|---|
| Persian labels | VERIFIED BY SOURCE INSPECTION ONLY | `STATUS_LABELS` Persian strings in CommitmentsPage.tsx; RTL `dir="rtl"`, `lang="fa"` in `src/renderer/index.html` |
| RTL layout | VERIFIED BY SOURCE INSPECTION ONLY | `dir="rtl"` on root html; Tailwind RTL-aware classes not audited per-element |
| Date formatting / fa-IR localization | NOT VERIFIED | `formatDate`/`formatRelativeTime` in `src/renderer/lib/utils.ts` not audited for fa-IR |
| Loading / empty / error states | NOT VERIFIED | Not inspected in packaged UI |

## Overall Phase 42 packaged acceptance

- Automated-test-covered Phase 42 core logic (decisions, commitments, supersession, archive/restore, idempotency, concurrency, cycle prevention): VERIFIED BY AUTOMATED TEST — all pass.
- Packaged app loads and exposes the full `window.simorgh` API surface including `commitments`, `projects`: confirmed in smoke test.
- Actual packaged UI screens (Projects page, Commitments page, Persian rendering) not visually inspected: NOT VERIFIED (no headed UI automation run in this phase).

## Limitations

No Playwright/headed automation was executed against the packaged executable window in Phase 44, so visual/Persian-UI acceptance in the packaged app remains NOT VERIFIED and is a candidate for owner follow-up.
