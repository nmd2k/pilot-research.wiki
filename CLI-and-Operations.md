# CLI and Operations

## Core commands

| Command | Purpose |
|---|---|
| `pilot init [path]` | Initialize research wiki (default `./.research/`) |
| `pilot status` | Show wiki summary and stats |
| `pilot dashboard [--launch] [--port <port>]` | Start dashboard |
| `pilot --help` | Show help |

## Recommended operator workflow

```mermaid
flowchart LR
    A[pilot init] --> B[Use skills to build artifacts]
    B --> C[pilot status]
    C --> D[pilot dashboard]
    D --> E[Review graph/tasks/artifacts]
```

## Operational conventions

- Keep `.research/` under version control
- Use clear commit messages for wiki updates
- Preserve handoff continuity between sessions
- Maintain wikilink integrity as artifacts evolve
