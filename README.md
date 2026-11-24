# NAR Agentic Pipeline

An agentic pipeline for discovering, evaluating, and ingesting biomedical datasources from the [Nucleic Acids Research (NAR) Database Issue](https://academic.oup.com/nar/issue/53/D1) into the [BioThings](https://biothings.io) API ecosystem (MyChem.info, MyGene.info, MyDisease.info, MyVariant.info, pending.api).

Given nothing more than a datasource name or URL, the pipeline decides whether it's worth ingesting, checks that its data is actually reachable and usable, and — if so — writes the BioThings plugin code needed to pull it in. Agent skills (plain Markdown instructions any coding agent can follow) drive each step; gated verdicts stop the run early on datasources that turn out to be duplicates, closed, or unreachable, so effort isn't wasted generating plugins for sources that shouldn't be ingested.

## Overview

The pipeline takes a datasource — identified by a NAR article URL, a datasource homepage, or a name — and drives it through two automated stages (plus an optional upstream discovery step):

```
nar-biothings-scanner (optional discovery)
        │
        ▼
Stage 0 — Triage (metadata only, ≤2 calls)
        │  Rejects: not a resource / already ingested / out of scope
        │  TRIAGE_REJECT → one line in pipeline_state.json, no files
        ▼
Stage 1 — Datasource Evaluation (relevancy + site inspection, single pass)
        │  Verdict: RECOMMEND_INGEST / NEEDS_REVIEW / DO_NOT_INGEST
        │  Status:  VERIFIED / PARTIALLY_VERIFIED / BLOCKED
        ▼
Stage 2 — Plugin Generation
        │  Output: manifest.json, parser.py, version.py, README.md
        ▼
Testing — biothings-cli validate → dump → upload → list → inspect
           (run automatically at the end of Stage 2; zero documents = failure)

pipeline-benchmarker (on demand) — re-runs the stages against curated
                                   ground-truth cases to catch regressions
```

Each stage produces structured JSON outputs. Stages are gated — a `DO_NOT_INGEST` verdict or `BLOCKED` status stops the pipeline before wasting effort on the next stage.

Testing happens at two levels:

- **Per plugin**: every generated plugin is loaded end-to-end with `biothings-cli` and its document count, `_id`s, and fields are checked (see [Testing a Generated Plugin Manually](#testing-a-generated-plugin-manually)).
- **Pipeline-wide**: `pipeline-benchmarker` scores the skills against 30 known-answer cases — checking verdicts, scores, document counts, and field coverage (28 are runnable; 2 just record known blockers) — run it after editing a skill (see [Example Prompts](#example-prompts)).

## Repository Structure

```
NAR_Agentic_Pipeline/
├── AGENTS.md                      # Project rules + setup steps for any agent (Codex, Claude Code, Cline, …)
├── CLAUDE.md                      # Pointer: imports AGENTS.md for Claude Code
├── .clinerules                    # Pointer: tells Cline to read AGENTS.md
├── .agents/                       # Agent skills (one folder per skill, each with SKILL.md + references/)
│   ├── biothings-pipeline/        # Full pipeline orchestrator (/biothings-pipeline)
│   ├── nar-biothings-scanner/     # Upstream discovery skill
│   ├── datasource-evaluation/     # Stage 1: relevancy analysis + site inspection combined
│   ├── biothings-plugin-generator/# Stage 2: plugin generation
│   └── pipeline-benchmarker/      # Evaluation: accuracy against curated ground-truth cases
├── .claude/skills -> ../.agents   # Symlink so Claude Code auto-discovers the same skills
├── benchmark_outputs/             # Results written by pipeline-benchmarker (gitignored)
├── agent_outputs/                 # All pipeline outputs (JSON + plugins)
│   └── pipeline_state.json        # Tracks every datasource processed
└── Pipeline_Scan_and_Verify_plugins.md   # Active pipeline run doc (candidates + status)
```

## Pipeline Skills

All skills live under `.agents/`. Each one can be triggered by a plain request; in agents that support it, also as a slash command (`/<skill-name>`).

| Skill | Purpose | Output |
|-------|---------|--------|
| `biothings-pipeline` | Orchestrator: runs triage → evaluation → plugin generation end to end | The outputs of each stage it reaches, plus an entry in `agent_outputs/pipeline_state.json` |
| `nar-biothings-scanner` | Scan a NAR Database Issue to discover 10–20 ingestible candidates | `agent_outputs/NAR_BioThings_Ingestion_Report_<YEAR>.md` |
| `datasource-evaluation` | Score a datasource for relevance, novelty, and openness; verify download URLs and sample the data schema — combined relevancy + inspection in one pass | `<name>_relevancy.json`, `<name>_inspection.json` (rejects: only a `pipeline_state.json` entry) |
| `biothings-plugin-generator` | Generate the plugin code and validate it with `biothings-cli` | `<name>_plugin/`: `manifest.json`, `parser.py`, `version.py`, `mapping.py`, `README.md` |
| `pipeline-benchmarker` | Evaluate pipeline accuracy against curated ground-truth cases | `benchmark_outputs/<run_id>/` |

Paths without a folder are under `agent_outputs/<name>_datasource/`. See [Outputs](#outputs) and [Skills in Detail](#skills-in-detail) for what each file contains.

## Outputs

All pipeline outputs live under `agent_outputs/`:

```
agent_outputs/
├── pipeline_state.json               # Global state: all datasources + their current stage
├── <name>_datasource/
│   ├── <name>_relevancy.json         # Stage 1 output
│   ├── <name>_inspection.json        # Stage 1 output
│   └── <name>_plugin/
│       ├── manifest.json
│       ├── parser.py
│       ├── version.py
│       └── README.md
```

## Getting Started

### Quick setup

You need Python ≥ 3.10, `git`, `curl`, and a coding agent ([Codex](https://openai.com/codex/), [Claude Code](https://claude.com/claude-code), [Cline](https://github.com/clinebot/cline), Cursor, Gemini CLI, …).

```bash
git clone https://github.com/<org>/NAR_Agentic_Pipeline.git
cd NAR_Agentic_Pipeline
```

Start your agent in that folder and paste:

```text
Read AGENTS.md and set up this repo following its Setup section.
```

The agent creates `.venv`, installs the dependencies, checks that `biothings-cli` works, and fixes the known `biothings`/`typer` version clash if it comes up. You don't run `pip` yourself. Then ask for a run, e.g. `Run the full BioThings pipeline for SIGNOR`.

### How each agent finds the instructions

All project rules live in [`AGENTS.md`](AGENTS.md), and all skills in [`.agents/`](.agents/). Nothing in the pipeline depends on one vendor.

| Agent | What it loads automatically |
|-------|----------------------------|
| Codex, Cursor, Gemini CLI, and other agents that support `AGENTS.md` | `AGENTS.md` |
| Claude Code | `CLAUDE.md`, which imports `AGENTS.md`; skills through the `.claude/skills` symlink, so `/biothings-pipeline` works |
| Cline | `.clinerules`, which points to `AGENTS.md` |
| Anything else (e.g. a chat assistant with file access, your own agent) | Nothing. Start with `Read AGENTS.md and follow it.` |

> **Windows:** git may check out the `.claude/skills` symlink as a plain text file. This only affects Claude Code's slash commands. Run `git config core.symlinks true` before cloning, or just ask for the skill in words.

### Step-by-step setup (manual)

If you'd rather install by hand, or aren't using an agent for setup:

```bash
git clone https://github.com/<org>/NAR_Agentic_Pipeline.git
cd NAR_Agentic_Pipeline
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
biothings-cli --help    # should list the `dataplugin` command, not a traceback
```

> **biothings must be ≥ 1.1.0.** `biothings` 1.0.x crashes on startup with
> `AttributeError: module 'typer' has no attribute 'rich_utils'` when `typer` ≥ 0.17 is installed
> (fixed upstream in [biothings.api#426](https://github.com/biothings/biothings.api/pull/426)).
> If you're stuck on 1.0.x, `pip install "typer<0.17"` also works.

### Optional: NCBI API key

Stage 1 verifies DOIs/PMIDs through NCBI E-utilities, which are rate-limited to 3 requests/s without a key. This is usually fine for single datasources; for scanner or benchmark runs, get a key ([NCBI account settings](https://www.ncbi.nlm.nih.gov/account/settings/)) and tell the agent to append `&api_key=<your-key>` to E-utilities calls (see [`nar-url-resolution.md`](.agents/datasource-evaluation/references/nar-url-resolution.md)).

### First run

Launch the agent from the repo root (so outputs land in `agent_outputs/`). `agent_outputs/` and `pipeline_state.json` are created on the first run. Ask: `Run the full BioThings pipeline for SIGNOR` (or, in Claude Code, `/biothings-pipeline SIGNOR`).

## Quickstart

**Run the full pipeline for a datasource:**
> Ask: `Run the full BioThings pipeline for <URL or datasource name>`, or (in agents with slash commands) type `/biothings-pipeline <URL or datasource name>`

**Run a single stage:**
> Ask the agent to invoke the individual stage skill directly (e.g., `Evaluate SIGNOR for BioThings ingestion`).

**Discover new candidates from a NAR issue:**
> Ask the agent to run `nar-biothings-scanner` on NAR 2025 or 2026.

## Pipeline Options

Say what you want in plain language, in the same prompt. Options can be combined ("stop after evaluation and write the markdown reports"). The agent asks if it can't tell what you meant. The older `--flag` spellings still work.

| Option | Say something like | What it does | Default without it |
|--------|--------------------|--------------|--------------------|
| Skip plugin | "stop after evaluation", "no plugin" | Stop after Stage 1 (evaluation); no plugin is generated | Continues to Stage 2 if the source passes |
| Skip triage | "skip triage" | Skip Stage 0 triage and go straight to Stage 1 | Triage runs first |
| Force | "re-run it", "force" | Re-run a source already in `pipeline_state.json`, continue past `NEEDS_REVIEW`, and turn off the Stage 1 early license check | Already-processed sources are skipped |
| Relevancy report | "explain the reject in writing" | Write `<name>_relevancy.json` even when the source is rejected (triage or `DO_NOT_INGEST`) | Rejects get only one line in `pipeline_state.json` |
| Markdown reports | "write the markdown reports" | Also write `.md` reports at each stage | JSON only |
| Parser report | "include the parser report" | Add `parser_report.json` to the plugin folder | Not written |

The full definitions are in the **Options** section of [`.agents/biothings-pipeline/SKILL.md`](.agents/biothings-pipeline/SKILL.md).

**What gets written by default**

| Outcome | Files |
|---------|-------|
| Triage reject (`TRIAGE_REJECT`) | One line in `pipeline_state.json` |
| `DO_NOT_INGEST` | One line in `pipeline_state.json` |
| `BLOCKED` (no usable downloads) | `_relevancy.json`, `_inspection.json`, state line |
| Passes | `_relevancy.json`, `_inspection.json`, `<name>_plugin/`, state line |

## Command Reference

| Goal | Prompt |
|------|--------|
| **Full pipeline (default, minimal output)** | `Run the full BioThings pipeline for <URL or name>` |
| Same, as a slash command | `/biothings-pipeline <URL or name>` |
| Full pipeline, every report written | `Run the full BioThings pipeline for <URL or name> and write every report` |
| Evaluate only, no plugin | `Run the full BioThings pipeline for <URL or name>, stop after evaluation` |
| Dispute a triage reject | `Run the full BioThings pipeline for <URL or name>, skip triage` |
| Explain a reject in writing, no plugin | `Run the full BioThings pipeline for <URL or name>, skip triage, stop after evaluation, and explain the verdict in writing` |
| Re-run an already processed source | `Re-run the full BioThings pipeline for <URL or name>` |
| Triage only | `Run only Stage 0 triage for <URL>` |
| Stage 1 only (no triage) | `Evaluate <name or URL> for BioThings ingestion` |
| Stage 2 only | `Generate a BioThings plugin for <name>` |
| Several URLs in one go | See [Batch](#batch) below |
| Find candidates in a NAR issue | `Run nar-biothings-scanner on NAR 2026` |
| Benchmark (default: relevancy, 10 cases) | `pipeline-benchmarker` |
| Benchmark triage rules | `pipeline-benchmarker triage` |

**Accepted inputs:** an OUP/NAR article URL, another journal URL or DOI (e.g. cell.com), a datasource homepage, or a datasource name.

## Example Prompts

Paste these into your agent from the repo root.

### Full pipeline

```text
Run the full BioThings pipeline for https://bioinformatics.charite.de/withdrawn_3/
Run the full BioThings pipeline for CircTarget, stop after evaluation
Re-run the full BioThings pipeline for HMDD and write the markdown reports
/biothings-pipeline SIGNOR
Run the full BioThings pipeline for https://www.cell.com/cell-metabolism/fulltext/S1550-4131(26)00392-X
```

### Batch

```text
Run the full BioThings pipeline for each URL below, one at a time.
Run Stage 0 triage first for each, keep default output, and don't stop between items.
At the end, print one summary table: name | DOI | decision | rule or reason.

<URL 1>
<URL 2>
<URL 3>
```

### Single stages

```text
Evaluate SIGNOR for BioThings ingestion
Generate a BioThings plugin for withdrawn using agent_outputs/withdrawn_datasource/withdrawn_inspection.json
```

### Discovery

```text
Run nar-biothings-scanner on the NAR 2026 Database Issue
```

### Testing a plugin

```text
Run the biothings-cli validation workflow on agent_outputs/withdrawn_datasource/withdrawn_plugin and report the document count
Re-test the circtarget plugin with biothings-cli and check the _id format and field coverage
```

### Benchmarking

Uses `pipeline-benchmarker`; results go to `benchmark_outputs/<run_id>/`.

```text
Run the pipeline benchmark                          # default: core cases, relevancy stage only (fastest)
Run the pipeline benchmark for triage               # the 10 Stage 0 triage cases; run after editing triage rules
Run the pipeline benchmark on all cases and stages  # slowest — includes plugin builds
Run the pipeline benchmark for plugins              # only cases with a plugin stage
Run the pipeline benchmark for ecbd and signor      # specific case IDs
Run the pipeline benchmark robustness cases         # blocked / no-license hard-stop detection
Run the pipeline benchmark, site_inspection stage only
Compare this benchmark run against the previous one in benchmark_outputs/
```

Case IDs are listed in [`benchmark-cases.json`](.agents/pipeline-benchmarker/references/benchmark-cases.json).

## Testing a Generated Plugin Manually

Stage 2 runs this automatically, but to re-check a plugin yourself:

```bash
cd agent_outputs/<name>_datasource/<name>_plugin

# 1. One-time setup: biothings-cli calls git internally — a local-only repo with a dummy remote is enough
git init && git add . && git commit -m "Initial plugin files" --allow-empty
git remote add origin /dev/null 2>/dev/null || true

# 2. On re-runs only: clear stale hub state (keeps downloaded data in .biothings_hub/archive/)
rm -f .biothings_hub/data_src_database .biothings_hub/data_src_database-journal .biothings_hub/biothings_hubdb

# 3. The 6 validation steps, in order
biothings-cli dataplugin validate                              # lint manifest.json
biothings-cli dataplugin dump                                  # run version.py, download data_url files
biothings-cli dataplugin upload                                # run parser.load_data() into local SQLite
biothings-cli dataplugin list                                  # confirm the collection exists and its doc count
biothings-cli dataplugin inspect -s <name> --limit 1000        # field types + stats (drop --limit for small sources)
biothings-cli dataplugin inspect -s <name> --mode mapping      # check mapping.py against the uploaded docs
```

| Step | Passes when |
|------|-------------|
| `validate` | Exit 0, no ERROR or FAIL lines |
| `dump` | Files downloaded and a release string returned |
| `upload` | **More than 0 documents** (exit 0 with 0 docs is a failure) |
| `list` | The collection is listed with the expected count |
| `inspect` | Expected fields present; `_id` format as expected |
| `inspect --mode mapping` | No type or structure conflicts with `mapping.py` |

**An `upload` that exits 0 but yields zero documents is a failure.** Check the doc count in `list`/`inspect`.

The full step-by-step spec (pass criteria, common failures) is in [`cli-validation-workflow.json`](.agents/biothings-plugin-generator/references/cli-validation-workflow.json).


## Skills in Detail

### `nar-biothings-scanner` — discovery (optional, upstream)

Scans a NAR Database Issue (2025+) editorial and its cited papers to find 10–20 candidate datasources worth ingesting into BioThings. Filters against known BioThings sources and pending.api plugins to avoid duplicates, scores each candidate on relevance/novelty/openness, and ranks them.

- **Output**: `agent_outputs/NAR_BioThings_Ingestion_Report_<YEAR>.md` — markdown report with per-candidate metadata (URL, DOI, identifiers, data format, BioThings fit) plus an ingestion strategy section. Feeds candidate names into Stage 1.

### `datasource-evaluation` — Stage 1 (gated)

Given one datasource (name/URL), answers five questions in one pass: **is it relevant, novel, open, actually downloadable, and what's in the files.** Verifies `DOI/PMID/PMC` via a live lookup — never from memory, (*NAR DOIs within the same issue are easy to misremember.*)

- **Outputs** (to `agent_outputs/<name>_datasource/`):
  - `<name>_relevancy.json` — verdict (`RECOMMEND_INGEST` / `NEEDS_REVIEW` / `DO_NOT_INGEST`), scores, license, URLs
  - `<name>_inspection.json` — status (`VERIFIED` / `PARTIALLY_VERIFIED` / `BLOCKED`), download files, schema/fields classified NOVEL vs REDUNDANT, recommended `_id` strategy, and a `plugin_inputs` block consumed directly by Stage 2
- **Gate**: a `DO_NOT_INGEST` verdict stops the pipeline here — no Stage 2 run. By default a rejected source gets only a `pipeline_state.json` line with the reason; ask for the relevancy report ("explain the reject in writing") to keep `<name>_relevancy.json`.

### `biothings-plugin-generator` — Stage 2

Takes the inspection JSON's `plugin_inputs` and generates the actual ingestion code. Verifies every candidate download URL actually returns data (not HTML) before writing anything, and re-verifies the DOI rather than trusting what Stage 1 recorded.

- **Outputs** (to `agent_outputs/<name>_datasource/<name>_plugin/`):
  - `manifest.json` — data URLs, parser reference, license/publication metadata
  - `parser.py` — generator function that yields `_id`-keyed documents
  - `version.py` — fetches the datasource's current release string
  - `mapping.py` — Elasticsearch mapping inferred from the parser's actual output
  - `README.md` — why these files/fields were chosen, sample output docs, field coverage %, CLI test results
- Also runs `biothings-cli validate → dump → upload → list → inspect → inspect --mode mapping` and updates `references/built-plugins-index.md`.

### `pipeline-benchmarker` — QA, run on demand

Not part of the normal per-datasource flow — used after editing a skill, or periodically, to catch regressions. Re-runs the pipeline fresh (never reuses cached `agent_outputs/`) against curated ground-truth cases in `references/benchmark-cases.json`.

- **Outputs** (to `benchmark_outputs/<run_id>/`):
  - `benchmark_run_<timestamp>.json` — verdict/score accuracy per case
  - `<case_id>_relevancy.md`, `<case_id>_site_inspection.md` — raw skill outputs per case
  - `<case_id>_parser_output.json` — 5 full sample documents, field tree, `_id` samples, field non-null stats
  - Prints a tabular summary (relevancy/inspection) and a per-session narrative report (plugin stage: PASS / PARTIAL / FAIL)

All stages read and update `agent_outputs/pipeline_state.json`, which tracks each datasource's current stage, verdict, and status.

## Contributing

- **Editing a skill**: after changing any `SKILL.md` or its references, run `pipeline-benchmarker` (ask: `Run the pipeline benchmark`) and compare against the previous run in `benchmark_outputs/` to catch regressions.
- **Adding a skill**: create `.agents/<skill-name>/SKILL.md` (with `name`/`description` frontmatter) plus a `references/` folder, then add it to the skills tables here, in `.agents/README.md`, and in `AGENTS.md`.
- **Changing project rules**: edit `AGENTS.md`. `CLAUDE.md` and `.clinerules` only point to it.
- **Adding benchmark cases**: append to `.agents/pipeline-benchmarker/references/benchmark-cases.json` (the file the benchmarker loads) following the existing schema.

## Candidates Tracked

See `Pipeline_Scan_and_Verify_plugins.md` for the current run's candidate list, built plugins, and pipeline status.
