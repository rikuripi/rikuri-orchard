# Build Record — Task artifact lifecycle mapping

| Field | Value |
|---|---|
| Change | Point Orchard housekeeping at shared task-artifact lifecycle rule |
| Date | 2026-12-13 |
| Author / agent session | Hermes, owner request in chat |
| Branch | `docs/lifecycle-scrap-sweep` |
| Status | IN PROGRESS |

## Task Contract
1. **Outcome:** Orchard agents clean task-owned temporary files, scripts, generated outputs and superseded code safely, using Rikuri-PI's shared rule.
2. **Scope:** High-risk agent-rule change to `AGENTS.md` and this record only; no existing file/worktree deletion or product code.
3. **Done when:** Orchard points to the shared lifecycle rule without copying it; local docs checks and the repository's required test suite pass, and the owner reviews the PR.
4. **Authority:** Owner's 2026-12-13 chat request authorizes rule edit, branch, commit and PR; owner merges this control change.
5. **Limits:** One task; two repair cycles and two review rounds at most; no configured resource budget.

## Plan / Build
- Preserve Rikuri-PI as the single source; add Orchard-specific examples and reference under Repository housekeeping. Do not weaken the existing no-blanket-clean rule or remove other tasks' data.
- No executable code changes.

## Verify / Close Out
- `git diff --check` passed; the added policy text has no new links or anchors. `python3 -m unittest discover -s tests -v` passed 60 tests. Re-run/check on the PR head and have the owner review the control change. No runtime behavior or historical worktree cleanup in scope.

## Skipped / Deferred
- Code-specific tests and runtime probes: N/A for text-only instruction change; local suite still required.
- Removing old files and worktrees: outside this instruction-change task.

## Evidence log
- PR #4 first head `4433202`: exact-head Tests (Ubuntu) passed and independent review round 1 NOT YET PROVEN until Rikuri-PI PR #79 is merged; no Important defect. Do not merge Orchard first.
