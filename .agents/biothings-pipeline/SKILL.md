---
name: biothings-pipeline
description: >-
  Run the full BioThings plugin pipeline end-to-end for a given datasource.
  Starts with a cheap triage gate that rejects obvious non-candidates (not a
  resource, already ingested, out of scope) from metadata alone, then
  chains two stages — datasource evaluation (relevancy + site inspection in
  one pass) and plugin generation — without stopping between them. Use when
  a user provides a datasource URL (typically a NAR article link) or datasource
  name and wants the complete pipeline output: relevancy verdict, site
  inspection report, and a validated BioThings plugin. Do not use for
  single-stage runs; invoke the individual stage skills directly for those.
argument-hint: "<NAR article URL, homepage, or datasource name> [options in plain words]"
---

# BioThings Pipeline Orchestrator

## Purpose
Run the complete datasource-to-plugin pipeline in one shot. The user provides a single input (NAR article URL, datasource homepage, or datasource name) and this orchestrator drives both stages to completion, passing outputs between them automatically.

## Input
One of:
- An OUP/NAR article URL (e.g., `https://academic.oup.com/nar/article/53/D1/D1383/7832351`)
- A datasource homepage URL (e.g., `https://ecbd.eu`)
- A datasource name (e.g., `SIGNOR`)

## Options
The user states options in plain words, in the request or after the input (e.g. `/biothings-pipeline HMDD, re-run it and write the markdown reports`). Match on intent, not exact wording. Each option below is named in **bold**; the rest of this file refers to it by that name. The older `--flag` spellings in parentheses still mean the same thing.

| Option | Typical wording | Effect | Default without it |
|--------|-----------------|--------|--------------------|
| **skip plugin** (`--skip-plugin`) | "evaluate only", "stop after evaluation", "no plugin" | Stop after Stage 1 | Continue to Stage 2 when the source passes |
| **skip triage** (`--skip-triage`) | "skip triage", "I dispute the triage reject" | Bypass Stage 0 and go straight to Stage 1 | Triage runs first |
| **force** (`--force`) | "re-run", "force", "even if already processed", "don't stop for review" | Re-run a source already in `pipeline_state.json`, continue past `NEEDS_REVIEW`, and turn off the Stage 1 early license check | Already-processed sources are skipped |
| **relevancy report** (`--with-relevancy-report`) | "explain the reject in writing", "keep the relevancy report even if rejected" | Write `<name>_relevancy.json` even when the source is rejected (by triage or `DO_NOT_INGEST`) | Rejects get only one line in `pipeline_state.json` |
| **markdown reports** (`--with-reports`) | "with reports", "write markdown reports" | Also write `.md` reports at each stage | JSON only |
| **parser report** (`--with-parser-report`) | "with the parser report" | Add `parser_report.json` to the plugin folder | Not written |
| **all reports** | "every report", "all reports" | Same as markdown reports + relevancy report + parser report | — |

If a request contains an option-like instruction you can't match to this table, stop and ask before running. Do not guess.

## Pipeline Stages

### Stage 0: Triage (run FIRST — before reading any stage skill)
**Purpose**: Reject inputs that are obviously not ingestible with as little processing as possible. Do this before opening `.agents/datasource-evaluation/SKILL.md`, its references, the paper PDF, or the datasource site.

**Budget**: at most **2 network calls** (metadata lookups) plus local file reads of `agent_outputs/pipeline_state.json` and `.agents/datasource-evaluation/references/existing-biothings-plugins.json`. No site visits, no PDF/full-text fetches, no web search.

**Steps**:
1. **Already processed?** Normalize the name (lowercase, strip version numbers like `4.0`/`2.0`, punctuation → `_`). If `agent_outputs/pipeline_state.json` already has an entry for it with a final verdict (`DO_NOT_INGEST`, `TRIAGE_REJECT`, or a completed plugin), stop and report that entry. Do not rerun it unless the user asked for **force** or **skip triage**.
2. **Get metadata** (input is an article URL or DOI): one Europe PMC call (`https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=DOI:<doi>&resultType=core&format=json`) for title, abstract, journal, and publication type. If you only have a publisher PII (e.g. Cell/Elsevier `S1550-4131(26)00392-X`), first resolve it with one Crossref call: `https://api.crossref.org/works?filter=alternative-id:<PII without punctuation>`. For OUP/NAR URLs, use the PubMed esearch from [nar-url-resolution.md](../datasource-evaluation/references/nar-url-resolution.md) Step 2 instead. If the input is only a name or homepage, skip this step and apply rule R2 only.
3. **Apply the hard rules below.** If any rule matches **with certainty**, the result is `TRIAGE_REJECT`. Otherwise the result is `PASS` → continue to Stage 1.

**Hard rules** (reject only when unambiguous; any doubt → `PASS`):

| Rule | Reject when | Do NOT reject when |
|------|-------------|--------------------|
| R1 `not_a_resource` | Publication type or abstract shows a primary study, clinical trial, review, commentary, or method paper, AND the abstract never describes a database, atlas, portal, knowledgebase, or web resource with its own URL | The paper presents a resource as its main output, even if it also reports analyses |
| R2 `already_ingested` | The normalized name (check both the full name and any parenthesized acronym, e.g. "Comparative Toxicogenomics Database (CTD)" → `comparative toxicogenomics database` and `ctd`) exactly matches a `name`, `aliases` entry, `source_key`, or `sub_sources` entry under a core API section (`mygene_info`, `mychem_info`, `myvariant_info`, `mydisease_info`) of `.agents/datasource-evaluation/references/existing-biothings-plugins.json` | It matches only `pending-api-datasources.json` (updated versions may add value), it only partly matches, or it is a derived/integrated resource that merely uses that source |
| R3 `out_of_scope` | The abstract makes clear the resource covers only non-biomedical subjects (plants/crops, environmental or industrial microbiomes, non-model invertebrates, ecology) with no human/model-organism genes, variants, chemicals, drugs, or diseases | Any human, mouse/rat, pathogen, drug, or disease content is mentioned |

Openness and license problems are **not** triage rules. They need a site visit and are decided in Stage 1.

**On `TRIAGE_REJECT`**:
- Do NOT create `agent_outputs/<name>_datasource/` and do NOT write any JSON report (unless the user asked for the **relevancy report**, in which case write a minimal `_relevancy.json` with `verdict: "DO_NOT_INGEST"`, the triage rule as the justification, and the verified citation).
- Append one entry to `agent_outputs/pipeline_state.json` (create the file if needed):
  ```json
  "<name>": {"stage": "triaged", "verdict": "TRIAGE_REJECT", "rule": "R1_not_a_resource", "reason": "<one sentence>", "doi": "<from the lookup, omit if none>", "eval_date": "<YYYY-MM-DD>"}
  ```
- Print the short summary (see Output Summary) and STOP.

**On `PASS`**: print one line with the metadata you found (title, DOI) and go to Stage 1. Carry the metadata forward so Stage 1 does not look it up again.

### Stage 1: Datasource Evaluation (Relevancy + Inspection)
**Skill**: `.agents/datasource-evaluation/SKILL.md`
**Action**: Read and follow all instructions in `.agents/datasource-evaluation/SKILL.md`. This skill performs relevancy analysis and site inspection in a single pass. It handles the relevancy gate internally — if the verdict is `DO_NOT_INGEST`, the skill stops and reports without proceeding to inspection.
**Output**: Both `agent_outputs/<name>_datasource/<name>_relevancy.json` and `agent_outputs/<name>_datasource/<name>_inspection.json`

### Gate — Inspection Check
| Status                | Action                                                  |
|------------------------|--------------------------------------------------------|
| `VERIFIED`             | Proceed to Stage 2 immediately                         |
| `PARTIALLY_VERIFIED`   | Proceed to Stage 2 (log warnings about unverified items)|
| `BLOCKED`              | **STOP.** Report the blocker. Do not generate a plugin. |

Note: The `DO_NOT_INGEST` relevancy verdict is handled internally by the evaluation skill — it will not produce an inspection JSON, so the pipeline stops before this gate.

### Stage 2: Plugin Generation
**Skill**: `.agents/biothings-plugin-generator/SKILL.md`
**Action**: Read and follow all instructions in `.agents/biothings-plugin-generator/SKILL.md`. Use the inspection JSON from Stage 1 to populate download URLs, schema fields, primary key, and target API — do not re-prompt the user for information already captured.
**Output**: `agent_outputs/<name>_datasource/<name>_plugin/` containing `manifest.json`, `parser.py`, `version.py`, `README.md`

This stage includes the full `biothings-cli` validation workflow (validate → dump → upload → list → inspect) as defined in the plugin generator skill.

## Data Flow Between Stages

```
User Input (URL or name)
        │
        ▼
┌─────────────────────────┐
│  Stage 0: Triage        │──→ TRIAGE_REJECT → one line in pipeline_state.json → STOP
│  (≤2 metadata calls,    │    (no folder, no JSON unless relevancy report)
│   local lookups only)   │
└────────────┬────────────┘
             │ PASS (title, DOI, abstract carried forward)
             ▼
┌─────────────────────────┐
│  Stage 1: Evaluation    │──→ <name>_relevancy.json
│  (datasource-evaluation │    + <name>_inspection.json
│   /SKILL.md)            │    Contains: verdict, scores, download URLs,
│                         │    license, verified schema, ingestion path,
│  Phases:                │    novel/redundant fields, primary key
│   1. Research & Gather  │
│   2. Relevancy Scoring  │    Internal gate: DO_NOT_INGEST → STOP
│   3. Deep Inspection    │    (no inspection JSON produced)
│   4. Save Both JSONs    │    (relevancy JSON on DO_NOT_INGEST only
│                         │     with relevancy report option)
└────────────┬────────────┘
             │ Gate: BLOCKED → STOP
             ▼
┌─────────────────────────┐
│  Stage 2: Plugin Gen    │──→ <name>_plugin/
│  (biothings-plugin-     │    Contains: manifest.json, parser.py,
│   generator/SKILL.md)   │    version.py, README.md
└─────────────────────────┘
```

Stage 2 reads Stage 1's inspection JSON from `agent_outputs/<name>_datasource/`. Do not ask the user to re-supply information that was already captured.

## Pipeline State Tracking

Maintain `agent_outputs/pipeline_state.json` throughout the run. Each stage updates this file (as specified in the individual skill instructions). The file tracks all datasources processed and their current stage.

Initialize the file if it does not exist:
```json
{
  "datasources": {}
}
```

Each datasource entry is updated by the individual stage skills as they execute.

## Execution Rules

0. **Triage before reading.** Run Stage 0 before reading any stage SKILL.md or reference file other than `existing-biothings-plugins.json` and `pipeline_state.json`. Read `.agents/datasource-evaluation/SKILL.md` only after triage returns `PASS`.
1. **No stopping between stages.** Unless a gate condition triggers a STOP, proceed directly from one stage to the next. Do not ask the user for confirmation between stages.
2. **Carry context forward.** The evaluation stage's JSON outputs feed the plugin generation stage. Do not discard or re-derive information already captured.
3. **Follow sub-skill instructions exactly.** This orchestrator defines the sequencing and gates. The detailed work of each stage is defined in its own SKILL.md — read and follow those instructions completely.
4. **Report progress briefly.** At the start of each stage, print one line: `── Stage N: <stage name> ──`. At gates, print the verdict/status and whether the pipeline continues or stops.
5. **On failure mid-stage**: If any stage encounters an unrecoverable error (e.g., cannot resolve the article URL, all download URLs are inaccessible), stop and report what succeeded and what failed. Do not silently skip a stage.

## Output Summary

After the final stage completes (or a gate stops the pipeline), print a brief summary:

```
Pipeline complete for <datasource_name>
─────────────────────────────────
Stage 1 — Evaluation:   RECOMMEND_INGEST (relevance: 5, novelty: 4, openness: PASS)
                        VERIFIED (3 files, bulk_download)
Stage 2 — Plugin:       GENERATED (validate ✓, dump ✓, upload ✓, N docs)
─────────────────────────────────
Output: agent_outputs/<name>_datasource/
```

For a triage reject, print only:

```
Pipeline stopped at triage for <name>
─────────────────────────────────
Stage 0 — Triage:       TRIAGE_REJECT (R1_not_a_resource): <one-sentence reason>
                        <title> — DOI <doi>
─────────────────────────────────
Logged: agent_outputs/pipeline_state.json (no files written)
Override: re-run and ask to skip triage
```

## Examples
- `Run the full BioThings pipeline for https://academic.oup.com/nar/article/53/D1/D1383/7832351`
- `Run the BioThings pipeline for SIGNOR`
- `Run the pipeline for https://ecbd.eu and write the markdown reports`
- `Evaluate https://academic.oup.com/nar/article/53/D1/D1016/7905315 for the pipeline, but stop before the plugin`
- `/biothings-pipeline HMDD, re-run it even though it's already processed`
