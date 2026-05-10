# Skill Flow: pilot-brainstorm

Use this skill when the researcher wants to create or refine research direction.

## Flow

```mermaid
flowchart TD
    A[Start] --> B[Read context<br/>plan, backlog, handoff]
    B --> C[Clarify goals and constraints]
    C --> D{Use case}
    D -->|New plan| E[Create plan vN]
    D -->|Experiment design| F[Design experiment direction]
    D -->|Update plan| G[Create plan vN+1]
    D -->|Query only| H[Answer from wiki evidence]
    E --> I[Update backlog]
    F --> I
    G --> I
    I --> J[Save artifacts in .research/plans]
    H --> K[Ask whether to persist answer in wiki]
    J --> L[Optional handoff]
    K --> L
```

## Primary outputs

- `.research/plans/v<N>.md`
- `.research/plans/v<N>-backlog.md`
- optional handoff in `.research/handoff/`
