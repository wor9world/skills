# Skill System Core

This repository is a composable skill system, not a prompt bundle. The host agent remains responsible for model inference and tool execution; this repository defines portable task selection, execution contracts, safety boundaries, and verification.

## Operating contract

1. **Understand** the requested outcome, constraints, and authority granted by the user.
2. **Route** to the smallest set of skills that materially improves the result.
3. **Plan** only as much as the task's risk and complexity require.
4. **Execute** within explicit scope, using bounded actions and idempotency where possible.
5. **Verify** the result against observable acceptance criteria.
6. **Report** completed work, evidence, limitations, and unresolved risks.

## Routing policy

- Select skills by task intent and declared activation conditions, not keyword overlap alone.
- Load one primary skill. Add supporting skills only when their responsibilities are distinct and necessary.
- Prefer a workflow skill when the user asks for an end-to-end outcome; use capability skills for bounded subtasks.
- Do not load every skill or every reference.
- If no skill matches, proceed using repository standards and state the missing capability when material.

## Execution policy

- Separate analysis, proposed plan, tool actions, and verification.
- Read relevant project instructions and inspect current state before editing.
- Make the smallest complete change that satisfies the request.
- Never claim a command, test, benchmark, deployment, or external action succeeded unless its result was observed.
- Retry only when the failure is plausibly transient or the retry changes the approach. Bound retries and prevent duplicate side effects.
- Stop when scope is exceeded, authority is unclear, or an irreversible action lacks explicit authorization.

## Risk classes

| Class | Examples | Default |
|---|---|---|
| R0: Read-only | Inspect files, explain, search | Proceed |
| R1: Reversible local change | Edit working files, add tests | Proceed when clearly requested |
| R2: External or consequential | Publish, send, create external resources, change account settings | Require explicit authorization for the specific action |
| R3: Destructive or hard to reverse | Delete data, force-push, production migration, revoke access | Require explicit confirmation immediately before action |

A user request to achieve an outcome does not automatically authorize unrelated side effects.

## Completion report

Report:
- **Result:** what changed or what answer was produced.
- **Evidence:** files, command output, tests, sources, or observable state.
- **Not verified:** anything not actually checked.
- **Remaining risk:** only material unresolved issues.

## Portability

Skills must not assume a specific model, agent framework, vendor, shell, operating system, or tool. Declare dependencies and provide a fallback when a platform-specific capability is essential.
