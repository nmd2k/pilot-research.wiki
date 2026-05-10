# Skill Flow: pilot-execute

Use this skill to execute backlog tasks and experiments using a leader/worker model.

## Flow

```mermaid
flowchart TD
    A[Start] --> B[Read plan, backlog, handoff]
    B --> C[Select ready tasks<br/>dependencies satisfied]
    C --> D[Propose execution plan]
    D --> E{Researcher approves?}
    E -->|No| D
    E -->|Yes| F[Spawn worker agents]
    F --> G[Workers run scoped tasks]
    G --> H[Collect and validate outputs]
    H --> I{Quality sufficient?}
    I -->|No| F
    I -->|Yes| J[Update backlog and plan]
    J --> K[Write handoff]
```

## Leader responsibilities

- Choose tasks and order
- Assign worker scopes
- Validate outcomes
- Update backlog status
- Record decisions and handoff

## Primary outputs

- `.research/experiments/*.md`
- updated `.research/plans/v<N>-backlog.md`
- `.research/handoff/YY-MM-DD-execute-<agent-name>.md`
