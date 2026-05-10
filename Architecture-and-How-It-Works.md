# Architecture and How It Works

Pilot Research combines skills, a markdown wiki, a CLI, and a local dashboard.

## System layers

```mermaid
flowchart TB
    S[Skills layer<br/>pilot-* SKILL.md files] --> W[Research Wiki<br/>.research markdown graph]
    A[Platform adapters<br/>Cursor / Claude / OpenCode / Codex] --> S
    C[CLI layer<br/>pilot init/status/dashboard] --> W
    C --> D[Dashboard UI]
    D --> API[Local API<br/>/api/pages /api/graph /api/search /api/stats]
    API --> W
```

## Key components

- **Skills**: self-contained workflow prompts and templates under `skills/`
- **Research wiki**: markdown knowledge graph with frontmatter and `[[wikilinks]]`
- **CLI**: operational entrypoint for initializing and operating the system
- **Dashboard**: local UI to inspect and edit research artifacts
- **Hooks/adapters**: inject skill registry and make skills discoverable per platform

## Why this design works for MVP

- No external DB or cloud dependency
- Portable, git-friendly artifacts
- Explicit workflow stages with clear handoff points
- Fast onboarding through one installer and one CLI
