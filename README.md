# Engineering Knowledge Vault — Architecture & Methodology Showcase

> **Status:** Personal Build (Dec 2026) — active personal engineering memory system. Vault note contents and private repository source code are kept private; this repository documents the vault topology, agent recall/writeback protocol, and deterministic Python graph/URL verification engine.

## Overview

A cross-project **Obsidian Knowledge Base** indexing **8 software repositories** into a single connected, machine-verified engineering graph. Instead of duplicating source code into wiki pages that quickly go stale, the vault stores concise **usage contracts**, **verified bug postmortems**, **Architecture Decision Records (ADRs)**, and **shared technology hubs** anchored to exact, line-bounded `file://` source pointers.

A pure-stdlib Python linter (`scripts/verify_vault.py --strict`) enforces graph connectivity, frontmatter validity, line caps, and external source-pointer accuracy on every writeback, while a `context-mode` MCP recall protocol lets AI coding agents query past patterns and lessons without flooding their context window.

## Verified Vault Metrics

Captured directly from `python3 scripts/verify_vault.py --strict` and `pytest`:

| Metric | Verified Value |
| :--- | :---: |
| Indexed software repositories | 8 |
| Total structured Markdown notes | 171 |
| `00-Index/` (Master MOC) | 1 |
| `01-Projects/` (Project MOCs & subsystem deep dives) | 21 |
| `02-Reusable-Patterns/` (Usage-contract pattern notes) | 43 |
| `03-Mistakes-And-Lessons/` (Bug postmortems & prevention rules) | 43 |
| `04-Decisions-ADRs/` (Architecture Decision Records) | 24 |
| `05-Tech-And-Concepts/` (Shared technology bridge hubs) | 39 |
| Obsidian `.base` database views | 5 (4 core index views + 1 scratch view) |
| Spatial architecture canvas | `00-Index/Ecosystem-Map.canvas` |
| Undirected wikilink edges | 1,145 |
| Connected graph components | 1 (all 171 notes reachable from `Master-MOC.md`) |
| Orphan notes / Unresolved wikilinks | 0 / 0 |
| Verified external `file://#Lstart-Lend` pointers | 2,019 |
| Linter errors (`verify_vault.py --strict`) | 0 |
| Automated verifier test suite (`pytest`) | 3 / 3 passing |

## High-Level Architecture

```mermaid
flowchart LR
    REPOS["8 Local Repositories\n(Python, TypeScript, Node, Rust/Kotlin)"]
    EXT["Isolated Extractor Subagents\n(_Meta/Extractions/*.json)"]
    SYNTH["Graph Synthesizer\n(Atomic Notes + Bidirectional Links)"]
    VAULT[("Obsidian Vault\n(171 Notes, .base Views, .canvas)")]
    LINT["verify_vault.py --strict\n(Graph, Schema & 2,019 URL Checks)"]
    MCP["context-mode MCP\n(ctx_index / ctx_search)"]
    AGENTS["AI Coding Sessions\n(Pre-Flight Recall & Writeback)"]

    REPOS -->|"Read-only crawl"| EXT
    EXT -->|"Compact JSON manifests"| SYNTH
    SYNTH --> VAULT
    VAULT --> LINT
    LINT -->|"0 errors gate"| MCP
    MCP <-->|"Bounded search & writeback"| AGENTS
    AGENTS -.->|"Verified new patterns/lessons"| VAULT
```

## Indexed Repository Portfolio (Anonymized)

The vault unifies engineering knowledge across 8 distinct codebases spanning computer vision, enterprise desktop/web apps, AI pipelines, and full-stack SaaS:

| Domain | Primary Stack |
| :--- | :--- |
| Bus conductor computer-vision monitoring | Python, FastAPI, YOLOv8, OSNet, PyTorch, React |
| Enterprise canteen management system (core platform) | Node.js, Express, Prisma, Electron, Kotlin, PowerShell |
| Enterprise canteen system (biometric deployment) | Node.js, Express, Prisma, SQLite WAL, React, Electron |
| Automated job-application & scoring pipeline | Python, FastAPI, SQLite WAL/FTS5, React, Gemini API |
| Multi-tenant outreach CRM | Next.js 16, TypeScript, Supabase RLS, Tailwind, Cloudflare Workers |
| Study helper MCP agent & knowledge engine | Python, FastAPI, SQLite FTS5, SymPy, PyMuPDF, Typst, MCP, Next.js |
| Vehicle & license plate classification pipeline | Python, FastAPI, PyTorch, YOLOS, TrOCR, CLIP, Next.js |
| Enterprise visitor management system | Next.js 14, TypeScript, Prisma, SQLite, Tailwind, Zod, Vitest |

## Core Design Principles

- **Usage Contracts Over Code Dumps:** Reusable pattern notes document problem context, inputs/outputs/invariants, brief signatures, adaptation notes, and verified `file:///...#Lstart-Lend` pointers — never full-file copy-pastes.
- **Context-Isolated Ingestion:** External repositories are crawled by isolated extractor subagents that emit compact `_Meta/Extractions/<slug>.json` manifests. Graph synthesis operates strictly inside the vault workspace so raw code never bloats the coordinator context.
- **Strict Graph Hygiene:** Every note is capped strictly under `300` lines, requires valid YAML frontmatter (`title`, `type`, `tags`, `verified_at`), forbids `TODO`/`TBD` placeholders, and must remain reachable from `00-Index/Master-MOC.md` in a single connected component.
- **Percent-Encoded Source Pointers:** Spaces (`%20`) and parentheses (`%28`, `%29`) are strictly percent-encoded in all `file://` URLs so Markdown and Obsidian parsers never truncate links on closing parentheses.

## My Role

**Abdur Rahman** — Designed the 6-folder vault taxonomy, context-isolated extraction workflow, `context-mode` MCP recall/writeback protocol (`vault-second-brain`), and graph invariants; directed the AI-assisted ingestion across 8 repositories; and authored/debugged the Python `verify_vault.py` / `vault_url_checks.py` validation suite and regression tests.

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — Vault taxonomy, graph invariants, `.base`/`.canvas` schemas, and Python linter internals.
- [docs/WALKTHROUGH.md](docs/WALKTHROUGH.md) — Ingestion pipeline, pre-flight agent recall, post-task writeback, and verification workflow.
