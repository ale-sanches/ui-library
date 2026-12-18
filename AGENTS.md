# AGENTS.md

## Project Context Management (mandatory)

The project development context lives in [`CLAUDE.md`](CLAUDE.md). Apply these
rules to every task:

- Read `CLAUDE.md` before starting any task.
- Do not repeat research or reconsider decisions already documented unless new
  evidence contradicts them; if it does, report the conflict and resolve it
  explicitly.
- Update `CLAUDE.md` after every successfully completed task, and only within the
  scope of the task actually completed.
- Record implemented features, changed architecture, actually executed checks,
  known issues and remaining work.
- Never mark unverified functionality as implemented.
- Never invent project state or claim that checks passed without executing them.
- Keep the context document concise, structured and up to date.
- If the context document conflicts with the actual code, report the discrepancy
  and resolve it explicitly; code and configuration take priority.
- Do not remove important historical decisions without a reason.

`CLAUDE.md` is the canonical context file: the task that introduced it mentioned
`PROJECT_CONTEXT.md`, but the project owner specified `CLAUDE.md` instead.
