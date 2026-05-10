# Dashboard Guide

The dashboard is the local web UI served by `pilot dashboard`.

## Quick start

```bash
pilot dashboard
pilot dashboard --launch
pilot dashboard --port 8080
```

Default URL: `http://localhost:4213`

## Main views

- **Papers**: card-based paper list with metadata and split editor
- **Tasks**: kanban board (`Open`, `Pending`, `Done`, `Archive`)
- **Graph**: wikilink graph of artifacts and relationships
- **Artifacts**: file-tree explorer for wiki files

## View flow

```mermaid
flowchart LR
    A[Dashboard sidebar] --> B[Papers view]
    A --> C[Tasks view]
    A --> D[Graph view]
    A --> E[Artifacts view]
    B --> F[Split editor]
    C --> F
    D --> F
    E --> F
```

## API served by dashboard backend

| Endpoint | Purpose |
|---|---|
| `GET /api/pages` | List pages with type, title, tags, and links |
| `GET /api/page/:path` | Full page content with parsed frontmatter |
| `GET /api/graph` | Graph nodes and edges from wikilinks |
| `GET /api/search?q=...` | Full-text search |
| `GET /api/stats` | Wiki stats, latest handoff, backlog summary |
