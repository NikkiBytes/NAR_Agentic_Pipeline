# BioThings Agentic Pipeline — Project Rules

These are the instructions for any coding agent working in this repo (Codex, Claude Code, Cline, Cursor, Gemini CLI, etc.). `CLAUDE.md` and `.clinerules` only point here.

## Setup
If the user asks to set up the repo, or if `.venv/` doesn't exist or `biothings-cli` isn't installed when a pipeline run starts:
1. Check that Python ≥ 3.10, `git` and `curl` are available. If one is missing, stop and tell the user.
2. Create the virtual environment with `python3 -m venv .venv` and install the dependencies with `.venv/bin/python -m pip install -r requirements.txt`.
3. Run `.venv/bin/biothings-cli --help` and confirm the output lists the `dataplugin` command.
4. If it fails with `AttributeError: module 'typer' has no attribute 'rich_utils'`, `biothings` is older than 1.1.0. Upgrade it (`.venv/bin/python -m pip install -U "biothings>=1.1.0"`), or if that isn't possible, run `.venv/bin/python -m pip install "typer<0.17"`.
5. Tell the user what was installed and that they can now ask for a pipeline run.

Use `.venv/bin/` (or activate `.venv`) for every `python` and `biothings-cli` command in this repo.

## Skills
The pipeline is a set of skills in `.agents/`. Each skill is a folder with a `SKILL.md` (instructions) and a `references/` folder (data and specs the instructions point to). Agents that discover skills automatically will load them. All other agents should read the right `SKILL.md` when a request matches one of the skills below.

| Skill | File | Purpose |
|-------|------|---------|
| `biothings-pipeline` | `.agents/biothings-pipeline/SKILL.md` | Full pipeline orchestrator: Stage 0 triage → Stage 1 evaluation → Stage 2 plugin generation, with gate checks |
| `datasource-evaluation` | `.agents/datasource-evaluation/SKILL.md` | Stage 1: combined relevancy analysis + site inspection (single pass) |
| `biothings-plugin-generator` | `.agents/biothings-plugin-generator/SKILL.md` | Stage 2: plugin generation and `biothings-cli` validation |
| `nar-biothings-scanner` | `.agents/nar-biothings-scanner/SKILL.md` | Optional upstream discovery of candidates from a NAR Database Issue |
| `pipeline-benchmarker` | `.agents/pipeline-benchmarker/SKILL.md` | Benchmarking / regression testing against ground-truth cases |

A request that starts with `/<skill-name>` (e.g. `/biothings-pipeline SIGNOR`) means the same as asking for that skill in words.

## Pipeline Orchestrator
When the user asks to "run the pipeline", "run the full pipeline", "evaluate a datasource", or provides a NAR/OUP article URL, follow `.agents/biothings-pipeline/SKILL.md`.

Run Stage 0 triage (defined in that file) BEFORE reading any stage skill. Most rejects can be decided from metadata alone, and reading the stage skills first wastes the most effort on inputs that are obviously out of scope.

When running the full pipeline, read each stage's `SKILL.md` as you reach that stage (after triage passes). Do not skip reading them — they contain required output schemas, decision rules, and validation steps.

## Options
Users give run options in plain language ("stop after evaluation", "re-run it", "write the markdown reports"). The orchestrator's **Options** table defines them. Older `--flag` spellings (e.g. `--skip-plugin`) mean the same thing. If a request contains an option you can't match, ask before running.

## Output Location
All outputs go to `agent_outputs/<datasource_name>_datasource/`. Pipeline state is tracked in `agent_outputs/pipeline_state.json`. Rejected datasources (triage or DO_NOT_INGEST) get only a `pipeline_state.json` entry, with no folder or JSON report, unless the user asks for the relevancy report. Benchmark runs go to `benchmark_outputs/` (gitignored).

## Key Behaviors
- Do NOT stop between pipeline stages to ask the user for confirmation (unless a gate check triggers a STOP).
- Carry all context (URLs, schema, identifiers) forward between stages via the JSON output files.
- Always validate generated plugins with `biothings-cli` before declaring them complete.
