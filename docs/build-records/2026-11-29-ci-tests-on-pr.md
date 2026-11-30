# Build Record — Run the tests in CI and protect main

| Field | Value |
|---|---|
| Date | 2026-11-29 |
| Author / session | Hermes agent, owner's Hermes chat |
| Branch | `ci/tests-on-pr` |
| Status | COMPLETE (pending the owner's review and merge) |

## Task Contract

1. **Outcome.** GitHub, not an agent's report, enforces that Orchard's tests pass before anything reaches `main`.
2. **Scope.** High-risk (a control: CI). Files: `.github/workflows/ci.yml` and this record. Repository setting: a "Protect main" ruleset matching rikurinode's and Rikuri-PI's (no deletion, no force-push, changes by pull request only, `Tests (Ubuntu)` required and up to date). Not included: product code, and the AGENTS.md mapping (PR #2).
3. **Done when.** The `Tests (Ubuntu)` check runs and passes on this PR, and the ruleset is active on the default branch.
4. **Authority.** The owner, in the Hermes chat on 2026-11-29: "Yes, 1. add the check and 2. you can turn on the settings." The agent creates the ruleset. The owner merges this PR.
5. **Limits.** One task, at most two repair cycles and two review rounds.

## Design

- The job uses the runner's system Python (Ubuntu 24.04 ships 3.12; the README requires 3.10+ and only the standard library), so there is no extra action to pin. `actions/checkout` is pinned by commit SHA, as in Rikuri Pi.
- The ruleset copies rikurinode's "Protect main" rules, with `Tests (Ubuntu)` as the required check and no bypass actors.

## Evidence log

```
python3 -m unittest discover -s tests  -> Ran 60 tests, OK (this host)
CI and ruleset: see PR checks and `gh api repos/rikuripi/rikuri-orchard/rulesets`
```
