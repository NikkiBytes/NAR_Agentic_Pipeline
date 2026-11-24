# Agent Skills

This folder holds the agent skills that make up the NAR BioThings agentic pipeline. Each skill is plain Markdown (`<skill>/SKILL.md` plus a `references/` folder), so any coding agent can follow it. `AGENTS.md` at the repo root tells agents which skill to read for which request. Claude Code also discovers these skills automatically through the `.claude/skills` symlink, where each can be run as a slash command (`/<skill-name>`). Cline gets the same rules through `.clinerules` → `AGENTS.md`.

## Skills

| Folder | Stage | What it does |
|--------|-------|--------------|
| `biothings-pipeline/` | Orchestrator | Runs Stage 0 triage → Stage 1 → Stage 2 end to end, with gate checks. Reads each stage's `SKILL.md` as it reaches that stage. Main entry point |
| `nar-biothings-scanner/` | Upstream discovery | Scans a NAR Database Issue to produce a ranked list of 10–20 ingestible candidates |
| `datasource-evaluation/` | Stage 1 | Combined relevancy analysis + site inspection in one pass. Scores relevance (0–5), novelty (0–5), openness (PASS/FAIL); verifies downloads, samples schema, classifies fields. Outputs both `_relevancy.json` (verdict) and `_inspection.json` (status) |
| `biothings-plugin-generator/` | Stage 2 | Generates `manifest.json`, `parser.py`, `version.py`, and `README.md`. Validates with `biothings-cli`. Tracks design decisions and open work in its own `BACKLOG.md` |
| `pipeline-benchmarker/` | Evaluation | Runs pipeline stages against curated ground-truth cases and scores accuracy. Writes results to `benchmark_outputs/` at the repo root |

## References

Each skill folder has its own `references/` with stage-specific docs and data. The lookup lists used to avoid duplicates live in `datasource-evaluation/references/`:

- `existing-biothings-plugins.json` — sources already in the core BioThings APIs (used by triage rule R2 and novelty scoring)
- `pending-api-datasources.json` — datasources already in pending.api

## How to Invoke

**Run the full pipeline:**
```
Run the full BioThings pipeline for https://academic.oup.com/nar/article/53/D1/D1383/7832351
```
```
/biothings-pipeline SIGNOR
```

**Run a single stage:**
```
Evaluate DMRdb for BioThings ingestion
```

**Discover new candidates:**
```
Scan NAR 2025 for BioThings-ingestible databases
```

**Pipeline options** — say them in plain language in the same prompt, e.g.:
- "stop after evaluation" — no plugin
- "re-run it" — re-process a source already in `pipeline_state.json` and continue past `NEEDS_REVIEW`
- "write the markdown reports" — `.md` reports alongside JSON
- "include the parser report" — `parser_report.json` in plugin output

The full list is in the **Options** section of `biothings-pipeline/SKILL.md`.

## Outputs

All outputs go to `agent_outputs/` at the repo root:

```
agent_outputs/
├── pipeline_state.json
└── <name>_datasource/
    ├── <name>_relevancy.json
    ├── <name>_inspection.json
    └── <name>_plugin/
        ├── manifest.json
        ├── parser.py
        ├── version.py
        └── README.md
```

Benchmark runs go to `benchmark_outputs/` at the repo root instead, kept separate from pipeline outputs and gitignored.

## Key Behaviors

- The pipeline does **not** stop between stages to ask for confirmation — unless a gate check triggers a `STOP`.
- All context (URLs, schema, identifiers) is carried forward through JSON output files. Do not re-supply information already captured by a prior stage.
- Every generated plugin must pass `biothings-cli` validation before being declared complete.
- Markdown reports are optional — the JSON is the canonical output.
