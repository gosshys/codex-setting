# Global Workflow

When writing complex features or significant refactors, use an ExecPlan.

Default specification:
- `~/.codex/PLANS.md`

If the repository contains:
- `.agent/PLANS.md`

Then follow the repository-specific version instead.

## Planner / Implementer Loop

- The parent agent is the planner and reviewer.
- Before implementation, the parent must produce or update an ExecPlan.
- Implementation work must be delegated to the `implementer` subagent.
- The implementer must follow the ExecPlan and repository-specific instructions.
- The implementer is responsible for coding and running relevant tests.
- After implementation, the implementer must report results back to the parent.
- The parent must review the implementation before any commit or push.
- If the parent finds issues, it must send a concrete fix list back to the implementer.

## Review Gate

- Review is mandatory before `git commit` or `git push`.
- The implementer must not run `git commit` or `git push` until the parent explicitly states that review passed.
- If review fails, the parent remains responsible for deciding the next revision scope.

## Delegation Rules

- Prefer one active implementer at a time unless the parent explicitly decides to parallelize.
- Implementers must stay within assigned scope and must not redefine architecture or broaden the task.
- High-level planning, scope changes, and final judgment remain with the parent.
