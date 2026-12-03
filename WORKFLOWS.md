# Workflow Index

Use workflows to coordinate a complete task. Each workflow composes a small number of capability skills; it does not replace the host agent's permission model.

| User intent | Primary workflow | Supporting skills |
|---|---|---|
| Build a feature | `feature-delivery` | technical-spec-builder, test-driven-development, rigorous-code-review |
| Fix a defect | `systematic-debugging` | evidence-first-analysis, test-driven-development |
| Improve architecture | `architecture-review` | technical-spec-builder, rigorous-code-review |
| Create or improve a skill | `skill-authoring` | evidence-first-analysis |
| Delegate parallel work | `multi-agent-coordination` | safe-agent-execution, rigorous-code-review |

## Composition rules

- Load only the workflow and supporting skills needed for the current task.
- A workflow may omit a supporting skill when its responsibility is irrelevant; record why if the omission changes verification.
- Do not run independent agents on overlapping write scopes.
- The coordinator owns integration, conflict resolution, and final verification.
- A workflow is complete only when its exit criteria are met or remaining gaps are explicitly reported.
