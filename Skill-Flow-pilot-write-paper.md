# Skill Flow: pilot-write-paper

Use this skill to produce paper outline and draft from wiki artifacts.

## Flow

```mermaid
flowchart TD
    A[Start] --> B[Read plan, papers, experiments, concepts]
    B --> C[Clarify venue, audience, and format]
    C --> D[Create outline]
    D --> E{Outline approved?}
    E -->|No| D
    E -->|Yes| F[Draft sections from wiki evidence]
    F --> G[Collect researcher feedback]
    G --> H[Revise]
    H --> I[Save draft and references]
    I --> J[Write handoff]
```

## Primary outputs

- paper outline (based on `paper-outline-template.md`)
- paper draft (wiki or project root, per researcher request)
- handoff artifact for continuation
