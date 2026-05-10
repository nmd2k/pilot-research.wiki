# Skill Flow: pilot-literature

Use this skill when the researcher wants literature discovery, ingestion, and wiki updates.

## Flow

```mermaid
flowchart TD
    A[Start] --> B[Read handoff and latest plan]
    B --> C[Clarify scope<br/>topics, source, range, count]
    C --> D{Mode}
    D -->|Search + ingest| E[Search papers]
    D -->|Ingest only| G[Read provided papers]
    E --> F[Researcher selects papers]
    F --> G
    G --> H[Summarize papers]
    H --> I[Extract entities and concepts]
    I --> J[Link with wikilinks]
    J --> K[Save pages in .research]
    K --> L[Report additions and updates]
    L --> M[Optional handoff]
```

## Primary outputs

- `.research/papers/*.md`
- `.research/entities/*.md`
- `.research/concepts/*.md`
- `.research/queries/*.md` (when answering literature questions)
