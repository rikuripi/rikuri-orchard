# Build Record — Adopt Rikuri Pi's agent rules

| Field | Value |
|---|---|
| Date | 2026-11-29 |
| Author / session | Hermes agent, owner's Hermes chat |
| Branch | `owner/agent-authority` (PR #2) |
| Status | COMPLETE (pending the owner's review and merge) |

## Task Contract

1. **Outcome.** Orchard's agents follow the same rules as Rikuri Pi's, including the owner's 2026-11-29 approval and authority rules, so the owner answers only design and plan questions here too.
2. **Scope.** High-risk (the agent rules). Files: `AGENTS.md` and this record. Not included: CI, branch protection, and Orchard's product code.
3. **Done when.** `AGENTS.md` names Rikuri Pi's AGENTS.md as the governing source, maps its references onto this repository, keeps Orchard's product rules and housekeeping, local links resolve, `git diff --check` passes, and the test suite passes.
4. **Authority.** The owner, in the Hermes chat on 2026-11-29: "For rikuri orchard, the same AGENT.md should apply. It is a subset of the Rikuri-PI project." Edit, commit, push to PR #2. The owner merges.
5. **Limits.** One task, at most two repair cycles and two review rounds.

## Design

- Orchard links to Rikuri Pi's file instead of carrying a copy, because a copy would drift and would cite files (`full-gate.sh`, the Engineering Standard, the guard) that do not exist here. A short mapping table translates those references.
- Rejected: copying the file verbatim, because its references would break and the two copies would drift.

## Evidence log

```
python3 -m unittest discover -s tests  -> Ran 60 tests, OK (main df3944f, this host)
```
