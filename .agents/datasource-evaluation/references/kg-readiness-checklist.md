# KG Readiness Checklist

Companion to `datasource-evaluation/SKILL.md` Phase 2. Produces the `kg_readiness`
score block in `<name>_relevancy.json`.

## Why this exists

The relevance / novelty / openness scores answer *"is this a good BioThings
annotation source?"* They do not answer *"does this become a usable edge in a
knowledge graph?"* A source can pass all three and still be unusable downstream
because its entities do not resolve, its terms are too general, or its
relationship cannot be named as a predicate.

Score this **per candidate file**, not per datasource. A datasource-level average
hides the case where one file carries real accessions and another carries bare
free-text names — which is the normal case for multi-omics resources.

## Scoring — five checks, 0–5 each

### K1. Identifier resolvability

For each entity column, classify how it resolves:

| Class | Meaning | Score |
|---|---|---|
| `CURIE` | Already a prefixed CURIE in a NodeNorm-supported namespace | 5 |
| `NATIVE_ID` | A database accession that maps to a CURIE by prefixing (UniProt, PubChem CID, NCBI Gene) | 4 |
| `NAME_RESOLVABLE` | Free-text name expected to resolve via NameRes with acceptable precision | 2 |
| `NAME_ONLY` | Free-text with no realistic resolution target (enum values, prose descriptions) | 0 |

**MUST be empirically tested, not assumed.** Sample 50 values from the column and
run them through the resolver. Record the observed hit rate. A column that
"should" resolve and empirically resolves at 30% scores as `NAME_ONLY`, not
`NAME_RESOLVABLE`.

Record per column: `{"column", "class", "namespace", "sample_n", "hit_rate"}`.

**Species trap:** a bare gene symbol is not a resolvable identifier unless the
species is known and carried through resolution. `col-122` is a *C. elegans*
gene; `Aaas` is mouse. A symbol column in a multi-species file must be scored
against species-qualified resolution, and if the species column is itself
free-text ("Caenorhabditis. elegans", with the stray period), that is a
normalization cost to record here, not a detail to defer.

### K2. Category support

Is the entity's biolink category one that NodeNorm actually supports, and is the
namespace in its ID space?

Score 0 for any entity whose whole category has no normalization support —
immune-repertoire sequences (TCR/BCR clonotypes), microbiome taxa at
non-standard ranks, and ad-hoc "aging hallmark" processes are common examples.
A 0 here is not fatal to ingestion; it means the entity cannot be a KG node and
the row must either be dropped or demoted to an edge attribute.

### K3. Term specificity

Is each entity a specific instance or a general category term?

- 5 — specific instance ("metformin", "TP53")
- 3 — specific but broad (a protein family, a named pathway)
- 1 — general category ("probiotic", "exercise", "chronic inflammation")
- 0 — prose or enum values not intended as entities

General terms are the quiet failure mode: they resolve (NameRes will happily
return something for "inflammation") but produce edges that assert nothing
useful. Score specificity independently of resolvability for exactly this reason.

### K4. Predicate nameability

Can the relationship be stated as a biolink predicate, and can its accompanying
information be carried as qualifiers or edge attributes?

- 5 — direct predicate mapping, all context expressible as qualifiers
- 3 — mappable to a general predicate (`related_to`, `affects`) with loss of specificity
- 1 — requires an edge attribute with no biolink slot
- 0 — the biological relationship is not stated by the data at all

**If the source does not say what the relationship *is*, score 0 and say so
plainly.** "Gene X is differentially expressed between old and young tissue" is
an observation with a clear predicate. "Intervention I has effect E" where E is
a free-text phrase is not, until E is decomposed. This check is the one that
gates consumption by downstream edge-based tools; an unclear relationship is a
blocker, not a caveat.

### K5. Signal filtering

Does the file need filtering to isolate real associations, and is the filter
expressible from the columns present?

- 5 — every row is a curated assertion; no filter needed
- 3 — a clear threshold exists in the data (FDR, p-value, effect size) and is populated
- 1 — a threshold is needed but the necessary column is absent or sparsely populated
- 0 — no way to distinguish strong from weak associations

Record the concrete proposed filter and the row count surviving it. "Needs
filtering" without a tested rule and a resulting count is not a finding.

## Verdict

Add `kg_readiness` to the relevancy JSON alongside the existing scores:

```json
"kg_readiness": {
  "verdict": "KG_READY | NEEDS_CURATION | NOT_KG_SUITABLE",
  "per_file": [
    {
      "file": "Differential protein.xlsx",
      "K1_identifiers": {"score": 4, "columns": [{"column": "Uniprot entry", "class": "NATIVE_ID", "namespace": "UniProtKB", "sample_n": 50, "hit_rate": 1.0}]},
      "K2_category": {"score": 5, "justification": "..."},
      "K3_specificity": {"score": 5, "justification": "..."},
      "K4_predicate": {"score": 4, "proposed_predicate": "biolink:...", "justification": "..."},
      "K5_filtering": {"score": 3, "proposed_filter": "fdr < 0.05", "rows_surviving": 0},
      "blockers": []
    }
  ]
}
```

- **KG_READY** — every ingested file scores ≥3 on K1, K2, and K4
- **NEEDS_CURATION** — any file scores <3 on K1/K3/K5 but K2 and K4 are ≥3
- **NOT_KG_SUITABLE** — any ingested file scores 0 on K2 or K4

`kg_readiness` is **independent of the ingest verdict**. A source can be
`RECOMMEND_INGEST` + `NOT_KG_SUITABLE`: it is a fine annotation source and a bad
edge source. Do not collapse these into one verdict, and do not let a low
`kg_readiness` block plugin generation.

## Interaction with file selection

The plugin generator's file-selection policy drops files on document-shape
grounds. Network/interaction/intervention files are exactly the files most likely
to be dropped and most likely to be KG-valuable. **If a file that contributed to
the relevance or novelty score is excluded from ingestion, record it here with
its `kg_readiness` scores anyway** and name it as a sibling-plugin candidate. The
score should reflect the data the source actually has, not just the subset that
survived shape filtering.
