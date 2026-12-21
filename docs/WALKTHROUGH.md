# Walkthrough — Ingestion, Recall & Writeback Lifecycle

This walkthrough demonstrates how engineering knowledge flows from active software repositories into the vault, gets verified deterministically, and is recalled in future coding sessions.

## End-to-End Lifecycle

```mermaid
flowchart LR
    A["1. Repo Crawl\n(project-extractor subagent)"]
    B["2. Manifest Gate\n(verify_vault.py --check-extractions)"]
    C["3. Note Synthesis\n(Project MOC, Patterns, Lessons, ADRs, Tech Hubs)"]
    D["4. Strict Graph & URL Gate\n(verify_vault.py --strict)"]
    E["5. MCP Index Refresh\n(ctx_index -> obsidian-engineering-vault)"]
    F["6. Future Session Recall\n(Master-MOC + ctx_search)"]
    G["7. Post-Task Writeback\n(Atomic Note + Bidirectional Links)"]

    A --> B --> C --> D --> E --> F --> G --> D
```

## Phase 1: Context-Isolated Repository Ingestion

Crawling 8 repositories directly inside a single LLM session would quickly saturate the context window. Instead, ingestion splits into two isolated roles:

1. **Extraction (`project-extractor`):** An isolated subagent inspects one repository at a time, reads its architecture, key modules, bug fixes, and decisions, and writes a compact manifest to `_Meta/Extractions/<slug>.json`. Every cited source file uses a percent-encoded `file:///...#Lstart-Lend` pointer.
2. **Manifest Verification:** Before any Markdown notes are generated, the manifest is checked standalone:
   ```bash
   python3 scripts/verify_vault.py --check-extractions <slug>
   ```
   This verifies required schema keys, naming prefixes (`Pattern - `, `Lesson - `, `ADR - `), minimum item counts, and exact line-range bounds on disk.
3. **Graph Synthesis (`graph-synthesizer`):** A synthesis worker working strictly inside the vault workspace converts the verified JSON manifest into atomic Markdown notes:
   - Project MOC and subsystem deep-dive notes in `01-Projects/<slug>/`
   - Usage-contract notes in `02-Reusable-Patterns/`
   - Root-cause postmortems in `03-Mistakes-And-Lessons/`
   - Decision records in `04-Decisions-ADRs/`
   - Cross-project links onto shared hubs in `05-Tech-And-Concepts/` and `00-Index/Master-MOC.md`

## Phase 2: Deterministic Strict Verification

After synthesis or any manual/agent edit, the full strict verifier runs:

```bash
python3 scripts/verify_vault.py --strict
python3 -m pytest -v
```

Verified output from the live vault:

```json
{
  "summary": {
    "counts_by_dir": {
      "00-Index": 1,
      "01-Projects": 21,
      "02-Reusable-Patterns": 43,
      "03-Mistakes-And-Lessons": 43,
      "04-Decisions-ADRs": 24,
      "05-Tech-And-Concepts": 39
    },
    "total_md_notes": 171,
    "undirected_edges": 1145,
    "connected_components": 1,
    "orphans": 0,
    "verified_external_urls": 2019
  },
  "errors": []
}
```

And the regression suite confirms all 3 verifier unit tests pass (`3 passed in 0.22s`).

### Why Line-Bounded Source Pointers Matter
When a source repository refactors or deletes a file referenced by a pattern contract, `verify_vault.py --strict` immediately flags the exact note and broken line range (`line range Lstart-Lend out of bounds (1..N)`). This turns documentation rot into a deterministic CI-style failure rather than silent drift.

## Phase 3: Pre-Flight Agent Recall

At the start of a new feature or debugging session in any repository, the `vault-second-brain` protocol runs three lightweight steps:

1. **Orient:** Read `00-Index/Master-MOC.md` (`< 90` lines) to scan top cross-project patterns, critical pitfalls, and tech hubs.
2. **Query via MCP:** Issue targeted `ctx_search` queries against `obsidian-engineering-vault` (e.g., `"sqlite wal lock pitfall"`, `"fastapi sse streaming"`), returning concise excerpts without loading raw Markdown files into context.
3. **Inspect Canonical Source Only When Adapting:** If a `Pattern - *.md` contract matches the task, follow its verified `file:///...#Lstart-Lend` pointer directly to the canonical implementation in the source repo.

## Phase 4: Post-Task Writeback

Whenever a non-trivial bug is fixed, a reusable module is built, or an architectural choice is finalized:

1. Author a single atomic note (`< 300` lines) using the matching template in `_Meta/Templates/`.
2. Populate required YAML frontmatter (`title`, `type`, `projects`, `tech_stack`, `verified_at`, `tags`) with quoted `[[wikilinks]]`.
3. Add bidirectional `[[wikilinks]]` from the relevant `<Project> - MOC.md` and `Tech - *.md` hubs so the graph stays a single connected component.
4. Run `verify_vault.py --strict` (must exit `0` with `"errors": []`).
5. Refresh `ctx_index` so the next session immediately recalls the new lesson or pattern.

## Honest Scope & Trade-Offs

- **Local-path coupling:** External `file://` pointers validate against local checkouts of the 8 repositories; moving repositories requires updating pointers and re-running `verify_vault.py --strict`.
- **Private content boundary:** Because the vault indexes private client and personal codebases, the actual 171 Markdown notes and `_Meta/Extractions/*.json` manifests remain local and private; this repository shares only the verified architecture, schema, and methodology.
