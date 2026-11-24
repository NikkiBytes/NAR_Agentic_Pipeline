---
name: kg-edge-modeler
description: >-
  Model a generated BioThings plugin's documents as knowledge-graph edges.
  Tests identifier resolution against NodeNorm and NameRes, proposes biolink
  predicates and qualifiers per entity type, defines the filter that isolates
  strong associations, and reports per-column resolution hit rates. Use after
  plugin generation when a datasource is a candidate for downstream KG or
  Translator consumption, or when an evaluation flagged kg_readiness as
  NEEDS_CURATION. Do not use to decide whether to build a plugin — that is the
  datasource-evaluation skill's job, and a plugin that fails this skill can
  still be a valid annotation source.
---

# KG Edge Modeler

## When to Use
- After `biothings-plugin-generator` has produced a plugin and parser output
- When `<name>_relevancy.json` carries a `kg_readiness` block with verdict `NEEDS_CURATION`
- When a downstream consumer (edge-based tooling, Translator ingest) needs to know
  whether this source yields usable edges and at what cost

**Not a gate.** This skill never blocks plugin generation and never changes an
ingest verdict. It produces an edge-model proposal and an honest resolution
report. A source that scores badly here is still a legitimate BioThings
annotation source — it is just not, as shipped, a KG source.

## Input
- `agent_outputs/<name>_datasource/<name>_plugin/` — the generated plugin
- `agent_outputs/<name>_datasource/<name>_inspection.json` — column classifications
- `agent_outputs/<name>_datasource/<name>_relevancy.json` — `kg_readiness` block if present
- The downloaded source files (re-download from `manifest.json` `dumper.data_url` if absent)

## Instructions

### 1. Enumerate entity types

Read `parser.py` and find the discriminator field (commonly `entity_type`). Each
value is modeled separately — a multi-omics plugin will have entity types with
wildly different resolvability, and a single datasource-level answer is useless.

Run the parser and count documents per entity type. Work from actual documents,
not from the plugin README's claims.

### 2. Resolve identifiers — empirically, per column

For each entity column in each entity type, sample **at least 30 distinct
values** and resolve them. Never assert a hit rate you did not measure.

**NodeNorm** — for columns already carrying a database accession:
```
https://nodenormalization-sri.renci.org/get_normalized_nodes?curie=<CURIE>&curie=<CURIE>
```
Batch up to ~200 CURIEs per request. A column is `NATIVE_ID` if prefixing yields
a resolved node; record the resolved biolink category and taxon.

**NameRes** — for free-text name columns:
```
https://name-resolution-sri.renci.org/lookup?string=<name>&limit=1&biolink_type=<Category>
```

**Report two rates, never one:**
- `any_hit` — the resolver returned something
- `correct_hit` — the returned node is the right entity (right taxon for genes,
  right category for everything else)

These diverge badly and `any_hit` alone is actively misleading. Report both or
report neither.

### 3. The species trap (MUST follow for any gene/protein column)

Gene symbols are not unique across species and resolvers are case-insensitive, so
a mouse symbol silently resolves to its human ortholog. Steps:

1. Map the source's species column to `NCBITaxon:` CURIEs. Expect the species
   column itself to be dirty (mixed common and Latin names, underscores, stray
   punctuation) and record that normalization as a cost.
2. Re-resolve with `only_taxa=<NCBITaxon CURIE>`.
3. **Then verify the constraint did not manufacture false positives.** A
   taxon-constrained resolver returns the best fuzzy match *within* that taxon
   even for a nonsense query. Confirm by round-tripping: does the returned
   node's label actually match the queried string? If `only_taxa` raises
   `correct_hit` from 0% to ~97% while the input column contains values that are
   obviously not symbols, the constraint converted silent cross-species errors
   into silent within-species errors. Say so; do not report the improved number.

4. If the species is not stated in the file at all, do not assume one. Record
   the column as unresolvable and name the missing context as the blocker.

### 4. Sanity-check the column actually contains what it is labeled

Before modeling any edge, profile each identifier column:
- What fraction is purely numeric? Purely alphanumeric? Empty?
- Does the profile differ by species / dataset / sub-file?

A column named `symbol` that is 100% numeric for one species is not a symbol
column for that species. Test the obvious alternative interpretations (Entrez
gene ID, row index, internal accession) and report which, if any, resolved. If
none do, the correct finding is **"unidentified, requires source curation"** —
not a guess.

### 5. Propose predicates

For each entity type, propose:
- `subject` — resolved node + its biolink category
- `predicate` — a biolink predicate
- `object` — resolved node + category
- `qualifiers` — context that biolink can carry as qualifier slots
- `unmodelable` — context with no biolink home, listed explicitly

If the source does not state what the relationship *is*, do not invent a
predicate to fill the slot. Record `predicate: null` with the reason. An
observational association ("differentially expressed between age groups") and a
causal claim ("extends lifespan") are different edges and must not be collapsed.

**Splitting rule.** A row asserting one intervention against N targets and M
effects becomes N×M edges only if each combination is independently supported by
the source. If the row does not say which target produces which effect, the
split is not licensed by the data — emit the edges at the granularity the source
actually asserts and note the ambiguity.

### 6. Define the filter

Propose a concrete filter that isolates strong associations, then **run it and
report the surviving row count**. "Needs filtering" without a rule and a count is
not a finding. Prefer thresholds already present in the data (FDR, p-value,
effect size, curator flags) over invented ones. Check how sparsely the threshold
column is populated — a filter on a column that is 40% null discards data for a
reason unrelated to signal.

### 7. Save output

Save to `agent_outputs/<name>_datasource/<name>_edges/edge_model.json`:

```json
{
  "name": "<datasource>",
  "modeled_at": "YYYY-MM-DD",
  "source_plugin": "agent_outputs/<name>_datasource/<name>_plugin/",
  "entity_types": [
    {
      "entity_type": "protein_expression",
      "doc_count": 0,
      "resolution": [
        {"column": "protein.xrefs.uniprot", "method": "nodenorm",
         "namespace": "UniProtKB", "sample_n": 50,
         "any_hit": 1.0, "correct_hit": 1.0, "notes": "..."}
      ],
      "edge": {
        "subject": "...", "predicate": "biolink:...", "object": "...",
        "qualifiers": {}, "unmodelable": []
      },
      "filter": {"rule": "fdr < 0.05", "rows_in": 0, "rows_out": 0},
      "blockers": []
    }
  ],
  "summary": {
    "kg_usable_entity_types": [],
    "blocked_entity_types": [],
    "curation_required": []
  }
}
```

Also write `edge_model.md` with the resolution tables and the reasoning — the
JSON is for downstream tooling, the markdown is for the human deciding whether
to fund the curation.

### 8. Update pipeline state

Add to this datasource's entry in `agent_outputs/pipeline_state.json`:
`stage: "edge_modeled"`, `kg_verdict`, `edge_model_date`.

## Decision Rules

- Report measured rates only. An unmeasured hit rate is omitted, not estimated.
- `any_hit` without `correct_hit` is not a result.
- Never report a resolution rate that a taxon or category constraint produced
  without round-trip verification that the match is real.
- A column whose contents contradict its name is a finding, not an obstacle to
  route around.
- Entity types that cannot be modeled are listed in `blocked_entity_types` with
  the specific reason — never silently dropped.
- If files were excluded from the plugin on document-shape grounds, name them in
  `curation_required`. Interaction, network, and intervention files are the most
  likely to be excluded and the most likely to be KG-valuable.

## Interaction with Other Skills
- Consumes output from `biothings-plugin-generator`; does not modify the plugin
- Consumes the `kg_readiness` block produced by `datasource-evaluation` via
  [../datasource-evaluation/references/kg-readiness-checklist.md](../datasource-evaluation/references/kg-readiness-checklist.md)
- Worked example: [references/worked-example-ageannomo.md](references/worked-example-ageannomo.md)
- Not part of the default 2-stage pipeline in `SKILL.md` — invoke explicitly

## Examples
- `Model AgeAnnoMO's plugin output as KG edges`
- `Check whether the hmdd plugin's identifiers resolve against NodeNorm`
- `Run the edge modeler on open_genes and tell me what needs curation`
