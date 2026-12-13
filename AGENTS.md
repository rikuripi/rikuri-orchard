# Rikuri Orchard — Agent Rules

Orchard is part of Rikuri Pi: its software-project domain experience ([integration direction](docs/RIKURI_INTEGRATION.md), owner, 2026-10-14). **Rikuri Pi's [AGENTS.md](https://github.com/rikuripi/Rikuri-PI/blob/main/AGENTS.md) governs every agent in this repository** (owner, 2026-11-29). Read it first, from a Rikuri-PI checkout beside this one (`../Rikuri-PI/AGENTS.md`) or on GitHub. It is the single source: change the rules there, not here, so the two cannot drift.

This file only maps Rikuri Pi's references onto this repository and keeps Orchard's own product rules. A mapping changes only what it names; everything else applies as written, including the hard limits, the Task Contract, the stopping rules and §6 "Owner approval and agent authority".

## Mapping

| Rikuri Pi's AGENTS.md says | In Orchard |
| --- | --- |
| `scripts/quality/full-gate.sh`, and `Full gate (Ubuntu)` green | `python3 -m unittest discover -s tests -v` on the pull request's head commit, with its result line pasted into the PR. There is no CI here yet, so for merge authority this recorded run takes the place of the observed CI check. |
| Build Records (Engineering Templates, Template A) | `docs/build-records/YYYY-MM-DD-<slug>.md`, starting with the same five-entry Task Contract |
| Risk tiers | Rikuri Pi's tiers. In Orchard, high-risk includes the worker sandbox and preflight, worker network and file access, review/apply and recovery, secret detection and anything that writes outside a disposable workspace |
| The approved plan, the current stage | The current milestone in [ROADMAP.md](docs/ROADMAP.md) and [ROADMAP_AND_GATES.md](docs/ROADMAP_AND_GATES.md) |
| PRD and architecture | [PRODUCT_CHARTER.md](docs/PRODUCT_CHARTER.md) and [RIKURI_INTEGRATION.md](docs/RIKURI_INTEGRATION.md); for shared services, Rikuri Pi's PRD and Architecture |
| The Claude guard, the `verifier` subagent | Neither exists in this repository; their rules bind by instruction. For the independent check, use Rikuri Pi's `.claude/agents/verifier.md` instructions against this repository |
| `REVIEW.md` | Rikuri Pi's `REVIEW.md` |
| The live node | Unchanged: Orchard never touches it |

## Orchard's product rules

- Never fabricate completion, agent activity or sandbox guarantees. Orchard's statuses report what really ran.
- Project names, cute visual language and animations do not replace truthful operational statuses or technical traceability.
- In the O0 starter only, manual seed status is not a real execution state. Do not imply it represents verified work by agents.
- Permission limits for Orchard's own workers must be enforced by tools and sandboxes, not by instructions alone ([ORCHESTRATION_POLICY.md](docs/ORCHESTRATION_POLICY.md)).

## Repository housekeeping

- Keep only source, reusable tests/fixtures, reviewed tooling and necessary documentation in Git. Do not commit OS metadata, credentials, databases, task workspaces, caches, generated reports, backups or one-off debug scripts.
- Put temporary verification scripts and outputs in an ignored work/ or scratch/ directory. After use, remove agent-created disposable files that have no repeat purpose. Prefer TemporaryDirectory and cleanup in finally blocks for test fixtures and processes.
- Retain meaningful regression tests in tests/: these prevent repeat failures and are part of the deliverable. Do not delete reusable tests merely because they passed. Promote genuinely reusable tooling only with a documented purpose.
- Ignoring files does not remove tracked files or delete local junk. Before committing, inspect staged paths/content and Git status; ensure any newly generated artifacts are excluded, and remove obsolete owned scratch files.
- Follow Rikuri Pi's `AGENTS.md` **Task artifact lifecycle** rule at task closeout: remove this task's disposable test files/scripts and generated outputs, remove superseded code within the approved scope after checking callers, and safely retire this task's worktree when no longer needed. Keep reusable regression tests and evidence. The shared rule is the source of deletion authority; this paragraph only maps it to Orchard.
- Do not run blanket git clean or delete owner credentials, databases, task evidence, recovery backups or unrelated files. Disposable development scratch and retained product evidence have different purposes. Product run cleanup needs an explicit retention/recovery policy.
