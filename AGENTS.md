# Project Instructions

This directory is a reusable orchestration template. Add the target project's
normal engineering conventions below this section, and fill in the
verification table before first use — both `swarm` and `swarm-worker` defer
to it directly.

## Coordination

- The orchestrator owns architecture and decomposition but does not edit.
- The worker receives explicit, non-overlapping path ownership.
- The worker must not expand scope to satisfy an undocumented dependency.
- Existing unrelated worktree changes must be preserved.
- Architecture decisions belong in project design documents, not chat history.

## Quality Gate

Work is complete only when the requested behavior is implemented, relevant
tests pass, repository-wide checks pass, and unresolved risks are reported.

## Verification Requirements

<!-- Fill this in for your project. swarm's FINALIZE instruction and
     swarm-worker's own checks both point here — an empty table means the
     worker has nothing to run before reporting done. -->

| Change scope | Required verification |
|---|---|
| Documentation or configuration only | <!-- e.g. lint/parse checks, no build --> |
| _(add a row per scope your project distinguishes)_ | |

Example, from a compiled project (delete once you've written your own):

| Change scope | Required verification |
|---|---|
| Documentation, diagrams, or config only | No build; run applicable format or parse checks |
| One module or component | Build that target and its test target; run focused tests |
| Shared code, public interfaces, or cross-component behavior | Build every affected target; run relevant test suites |
| Release validation or broad toolchain change | Build everything; run the full test suite |

If a change generates code (a code generator, a schema compiler, an ORM), name
the regeneration step here too — both `swarm` and `swarm-worker` expect one.
