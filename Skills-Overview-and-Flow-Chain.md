# Skills Overview and Flow Chain

## Skill registry

| Skill | Purpose | Typical output |
|---|---|---|
| `pilot-brainstorm` | Define/refine research direction | Plan + backlog |
| `pilot-literature` | Discover and synthesize papers | Papers, entities, concepts |
| `pilot-execute` | Run backlog tasks and experiments | Experiment reports + handoff |
| `pilot-write-paper` | Draft paper from artifacts | Outline + draft |
| `pilot-peer-review` | QA and critique artifacts | Structured feedback |

## Suggested chain

```mermaid
flowchart LR
    B[pilot-brainstorm] --> L[pilot-literature]
    L --> E[pilot-execute]
    E --> W[pilot-write-paper]
    W --> P[pilot-peer-review]
    P --> B
```

Any skill can be used independently, but this chain is the default research loop.

## Global operating rules across skills

1. Write artifacts into `.research/`
2. Check latest handoff before starting
3. Write handoff before ending
4. Use `[[wikilinks]]` for references
5. Update existing pages before creating duplicates
