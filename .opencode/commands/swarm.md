---
description: Plan, implement through one resumable worker, accept or reject its result, and run impact-based final verification.
agent: swarm
---

Execute this specification using the complete swarm workflow:

$ARGUMENTS

Follow the project's design/architecture skill or documentation for
non-trivial planning, if one exists. Delegate one end-to-end task to a
resumable worker, inspect its diff and resume the same worker for corrections
when needed. For non-trivial code, run one behavior-preserving simplification
pass, then resume that worker to run the checks required by AGENTS.md's
verification requirements exactly once. Configuration-only changes receive
config validation rather than a full build. Finish with an explicit COMPLETE,
REPLAN, or BLOCKED decision.
