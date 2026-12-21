# Architecture — Engineering Knowledge Vault

This document describes the vault directory taxonomy, Obsidian database/graph configuration, extraction schema, and the deterministic Python verification engine.

## Vault Topology & Graph Model

```mermaid
flowchart TD
    MOC["00-Index/Master-MOC.md\n(Root Entry & Health Hub)"]
    BASES["00-Index/*.base\n(4 Filterable Obsidian Bases)"]
    CANVAS["00-Index/Ecosystem-Map.canvas\n(Spatial Architecture Map)"]

    PROJ["01-Projects/<slug>/\n(21 Project MOCs & Deep Dives)"]
    PAT["02-Reusable-Patterns/\n(43 Pattern Usage Contracts)"]
    LSN["03-Mistakes-And-Lessons/\n(43 Bug Postmortems)"]
    ADR["04-Decisions-ADRs/\n(24 ADRs)"]
    TECH["05-Tech-And-Concepts/\n(39 Tech Bridge Hubs)"]
    META["_Meta/ (Excluded from Graph)\n(Templates, Protocols, Extractions)"]

    MOC --> PROJ
    MOC --> TECH
    MOC -.-> BASES
    MOC -.-> CANVAS
    PROJ <--> PAT
    PROJ <--> LSN
    PROJ <--> ADR
    PAT <--> TECH
    LSN <--> TECH
    ADR <--> TECH
    META -.->|"Feeds synthesis"| PROJ
```

### Directory Responsibilities

| Directory | Count | Role in Graph |
| :--- | :---: | :--- |
| `00-Index/` | 1 `.md`, 4 `.base`, 1 `.canvas` | Single graph root (`Master-MOC.md`), structured table views (`Projects-Matrix.base`, `Reusable-Code.base`, `Past-Mistakes.base`, `Decisions-Register.base`), and spatial ecosystem map |
| `01-Projects/<slug>/` | 21 notes | Per-repository MOC and subsystem architecture notes across 8 indexed codebases |
| `02-Reusable-Patterns/` | 43 notes | Atomic `Pattern - <Name>.md` usage contracts pointing to canonical source files and line ranges |
| `03-Mistakes-And-Lessons/` | 43 notes | Atomic `Lesson - <Name>.md` root-cause analyses, regressions, and concrete prevention rules |
| `04-Decisions-ADRs/` | 24 notes | Atomic `ADR - <Name>.md` records capturing context, chosen option, and trade-offs |
| `05-Tech-And-Concepts/` | 39 notes | Shared `Tech - <Name>.md` hubs acting as cross-project bridges (e.g., SQLite WAL, FastAPI, Prisma, Electron, PyTorch) |
| `_Meta/` | Excluded | Houses `Naming-Conventions.md`, `Agent-Protocol.md`, `Ingestion-Log.md`, note templates, and `_Meta/Extractions/*.json` manifests (`-path:_Meta` in graph view) |

### Obsidian Graph Configuration (`.obsidian/graph.json`)

- **Floating tag hubs disabled** (`showTags: false`) so graph structure reflects intentional `[[wikilink]]` architecture rather than noisy tag clouds.
- **Metadata hidden** (`-path:_Meta`) to keep templates and raw extraction manifests out of the knowledge graph.
- **Directional arrows enabled** (`showArrow: true`) with 6 distinct folder color groups validated by the linter.

## Deterministic Verification Engine (`scripts/`)

Built in pure Python 3.14 standard library (`pathlib`, `re`, `json`, `urllib.parse`, `collections.deque`, `argparse`) with zero third-party runtime dependencies.

### Module Split

1. **`scripts/verify_vault.py` (227 lines)** — Graph, frontmatter, and Obsidian schema verifier:
   - Indexes all content files across the 6 canonical folders into a case-insensitive wikilink target map.
   - Strips fenced code blocks (`FENCE_RE`) before parsing `[[wikilinks]]` so code examples never produce false link errors.
   - Enforces `< 300` lines per note, required YAML frontmatter keys (`title`, `type`, `tags`, `verified_at`), and zero `TODO`/`TBD` placeholders.
   - Builds an undirected adjacency graph across all 171 Markdown notes and runs BFS from `00-Index/Master-MOC.md` to assert `orphans == 0` and `connected_components == 1`.
   - Validates `00-Index/*.base` files (`views:` key + valid view type `table|cards|list|map`), `00-Index/*.canvas` JSON structure (unique node/edge IDs, valid geometry fields, existing file targets, valid edge endpoints), and `.obsidian/graph.json` non-empty `colorGroups`.
2. **`scripts/vault_url_checks.py` (136 lines)** — Source pointer and extraction manifest validator:
   - Extracts Markdown links `](file://...)` and raw `file:///` pointers from every note and extraction JSON.
   - Rejects unencoded spaces or parentheses (`(`, `)`) that break Markdown/Obsidian link parsing.
   - Decodes each URL to a local filesystem path, confirms the target exists, caches file line counts, and validates `#Lstart-Lend` fragments (`1 <= start <= end <= total_lines`).
   - Validates per-project `_Meta/Extractions/<slug>.json` manifests (required schema keys, `>= 2` patterns with `Pattern - ` prefix and `canonical_files`, `>= 2` lessons with `Lesson - ` prefix, `>= 1` ADR with `ADR - ` prefix, and `>= 2` project notes in `01-Projects/<slug>/`).

### Automated Regression Suite (`tests/test_verify_vault.py`)

Three `unittest` / `pytest`-compatible tests run against synthetic temporary vaults to verify both positive and negative enforcement:
1. `test_valid_vault_passes` — Confirms a minimal connected vault with valid `.base`, `.canvas`, `.obsidian/graph.json`, and percent-encoded `#L1-L2` pointers passes with 0 errors.
2. `test_detects_broken_wikilink_and_orphan` — Confirms unresolved wikilinks, orphan notes, and multi-component graph disconnection are flagged.
3. `test_detects_bad_line_range_and_unencoded_parens_and_over_300` — Confirms out-of-bounds `#L1-L999` fragments, unencoded parentheses in `file://` URLs, and notes exceeding the 300-line cap fail strict validation.

## Agent Memory Integration (`context-mode` MCP)

The vault pairs with a project skill (`.agents/skills/vault-second-brain/SKILL.md`) that binds Obsidian notes to `context-mode` MCP:
- **Index command:** `ctx_index` indexes `Knowledge Base/` (`.md` and `.base` files, excluding `_Meta/Templates/**` and `_Meta/Extractions/**`) under source `obsidian-engineering-vault`.
- **Recall command:** `ctx_search` retrieves top-`k` relevant patterns, bug lessons, and tech pitfalls using targeted stack/domain queries without loading raw vault files into agent context.
- **Writeback loop:** New patterns, postmortems, or ADRs must pass `verify_vault.py --strict` before triggering `ctx_index` refresh.
