# Pilot Research Wiki

Pilot Research is a skill-based research workflow system for AI coding agents.  
This wiki documents the MVP: architecture, end-to-end flow, each skill flow, and dashboard.

## MVP at a glance

- Skill-based workflow: brainstorm -> literature -> execute -> write -> peer review
- Markdown-native research knowledge base in `.research/`
- Platform-agnostic skills with lightweight platform adapters
- Local dashboard for search, kanban, graph, and artifact browsing
- CLI-first operations through `pilot`

## End-to-end flow

```mermaid
flowchart LR
    A[Research idea] --> B[pilot-brainstorm]
    B --> C[Plan and backlog in .research/plans]
    C --> D[pilot-literature]
    D --> E[Papers, concepts, entities in wiki]
    E --> F[pilot-execute]
    F --> G[Experiments and handoff reports]
    G --> H[pilot-write-paper]
    H --> I[Draft paper]
    I --> J[pilot-peer-review]
    J --> K[Revisions or next cycle]
    K --> B
```

## Core principles

1. All research artifacts live in `.research/`
2. Agents always check latest handoff before starting
3. Agents always write a handoff before stopping
4. Every reference should use `[[wikilinks]]`
5. Existing pages are updated before creating new ones

## Pages

- [[Architecture-and-How-It-Works]]
- [[Skills/Overview-and-Flow-Chain]]
- [[Skill/Flow-pilot-brainstorm]]
- [[Skill/Flow-pilot-literature]]
- [[Skill/Flow-pilot-execute]]
- [[Skill/Flow-pilot-write-paper]]
- [[Skill/Flow-pilot-peer-review]]
- [[Dashboard-Guide]]
- [[CLI-and-Operations]]
- [[GitHub-Wiki-Publishing-Guide]]
