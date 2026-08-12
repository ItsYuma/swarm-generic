# generic-swarm

A project-neutral swarm orchestrator template for OpenCode and GitHub Copilot
Cloud Agent: one planner that never edits, one **resumable** worker that
carries context from implementation through a final verification pass, an
explicit accept/reject gate on the worker's report, and one optional
behavior-preserving simplification pass.

Extracted from a working orchestrator built for a C++ project, with every
project-specific dependency (build system, skills, CLIs) removed.

## What's in here

```
.opencode/agents/     swarm.md  swarm-worker.md  swarm-code-simplifier.md
.opencode/commands/   swarm.md
.github/agents/       swarm.agent.md  swarm-worker.agent.md  swarm-code-simplifier.agent.md
AGENTS.md             template — fill in the verification table before first use
```

## How the workflow runs

1. `swarm` reads `AGENTS.md`, inspects the repo itself, resolves any
   cross-cutting design decisions, and delegates **one** task to `swarm-worker`
   with explicit owned/forbidden paths and acceptance criteria.
2. `swarm-worker` implements production code, tests, and docs end-to-end in one
   session, then reports back. The same session gets **resumed**, not
   replaced, for corrections and for the final FINALIZE pass — so it never
   re-derives context it already has.
3. `swarm` **accepts or rejects** the report: `git status` + `git diff --stat`,
   then reads only the files carrying the decisions it made. This is a
   conformance check against the brief, not a line-by-line code review — that
   distinction is deliberate, see below.
4. For non-trivial changes, `swarm` runs `swarm-code-simplifier` once —
   behavior-preserving cleanup only; it reports rather than guesses when
   preservation is uncertain.
5. `swarm` resumes the worker with **FINALIZE** to run the checks named in
   `AGENTS.md`'s verification table, once, against the complete state.
6. `swarm` ends with exactly one of **COMPLETE / REPLAN / BLOCKED**. Two
   REPLAN cycles without measurable progress force BLOCKED instead of a third
   attempt.

## Verify resolution before trusting it — global agents can silently override this template

If your OpenCode user config (`~/.config/opencode/agents/`) already defines
agents named `swarm`, `swarm-worker`, or `swarm-code-simplifier` — for example
from an older version of this same template, or from
`opencode-swarm-orchestrator-config`'s multi-worker/reviewer/integrator
topology — those global definitions can silently win over this template's for
some fields. Observed while building this template: dropping these files into
a project with no project-level `opencode.json` and running
`opencode debug config` there resolved `swarm-worker`'s **model** to whatever
the global same-named agent declared, not `github-copilot/gpt-5.6-luna` from
this file — with no warning. Adding a minimal `opencode.json` did not fix it.
The exact precedence rule wasn't fully pinned down; what's confirmed is that
the collision is real and silent.

**Before relying on this template in any repo, run
`opencode debug config` from that repo and check the resolved `model`,
`variant`, and `permission` for `swarm`, `swarm-worker`, and
`swarm-code-simplifier` actually match what's in these files.** If they don't,
you have a same-named global agent shadowing this template — rename this
template's agents (and the references to them in `agents:`/`task:` blocks) to
something that can't collide, e.g. a project-specific prefix.

## Adopt it

1. Copy `.opencode/`, `.github/`, and `AGENTS.md` into your repo (or merge if
   you already have agent definitions there).
2. **Fill in `AGENTS.md`'s verification table.** This is the one required
   edit — both `swarm`'s FINALIZE instruction and `swarm-worker`'s own checks
   point at it. An empty table means the worker has nothing to run before
   claiming done.
3. If your project has a design/architecture skill, a structural-search tool
   (a codebase graph, an index CLI), or a code generator, the agents already
   have hooks for them ("the project's design/architecture skill or
   documentation, if one exists", "the project's structural-search tool if it
   has one", "regenerate any generated artifacts"). No file names are
   hardcoded — nothing to rename.
4. Decide whether you want the `git commit*`/`git push*` → `ask` permission on
   `swarm-worker` (OpenCode side only — the `.github` Copilot format has no
   permission block, so that repo relies on the prose rule alone there).

## Model pins — kept, not abstracted

```
swarm.md                  no model: line -> inherits the host session's model
swarm-worker.md           model: github-copilot/gpt-5.6-luna, variant: xhigh
swarm-code-simplifier.md  model: github-copilot/gpt-5.6-terra,
                          reasoningEffort: high, textVerbosity: low
```

These are left as literal values rather than turned into placeholders, on the
theory that a template you can run unmodified is more useful than one that
fails until edited. Swap them for your own provider/models:

- **`swarm` (orchestrator)** — leave unpinned, or pin a strong reasoning model.
  It never writes code; its job is judgment, decomposition, and the
  accept/reject decision.
- **`swarm-worker` (implementer)** — pin a strong coding model. It's the only
  role that runs at high volume (initial implementation + every correction +
  FINALIZE), so cost/speed here dominates the workflow's cost.
- **`swarm-code-simplifier`** — a careful mid-tier model is enough; its scope
  is narrow (already-changed paths only) and it's explicitly forbidden from
  redesigning anything.

Two things confirmed while building this template, in case you hit the same
questions:

- `variant` is a first-class agent field, distinct from `options` — it survives
  config resolution as `variant: xhigh` even though a naive check of `options`
  alone would show `{}` and look unset.
- Model capability varies: at time of writing, `gpt-5.6-luna` reports
  `temperature: false` (does not support temperature), so a `temperature: 0.1`
  line under that model is a harmless no-op, not a real setting. Check your
  own model's capabilities before assuming every frontmatter field takes
  effect.

The `.github` agent format uses Copilot's display-name syntax
(`model: GPT-5.6 Luna (copilot)`) rather than the `provider/id` form OpenCode
uses (`model: github-copilot/gpt-5.6-luna`) — both name the same model, adjust
each surface in its own syntax.

## What's deliberately not included

- **A reviewer or integrator role.** This template assumes one worker per
  task. If you need to fan out to several independent workers in parallel plus
  a review/integration pass, that's a different, older topology — see
  `opencode-configs-exemple/opencode-swarm-orchestrator-config` for that shape
  instead.
- **A `swarm-executor` single-context alternative.** Some setups this was
  extracted from also offer a single-context executor (no separate
  orchestrator/worker split, for well-specified work that fits one context).
  Not included here to keep this template to one clear path; add it yourself
  if you want both topologies.

## What to keep verbatim if you customize further

These are the parts that make this generation of the template different from
an ad hoc orchestrator, and are easy to accidentally weaken while editing:

- The accept/reject paragraph, including its explicit "not a line-by-line code
  review" qualifier — without that line, orchestrators drift into re-reviewing
  everything the worker already checked.
- The resumable-worker contract (same session for corrections and FINALIZE).
- The two-cycle REPLAN bound — without it, "activity" can substitute for
  "progress" indefinitely.
- The simplifier's "report rather than apply when uncertain" instruction.
