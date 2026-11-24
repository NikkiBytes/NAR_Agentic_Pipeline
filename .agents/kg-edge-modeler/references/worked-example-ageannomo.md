# Worked Example — AgeAnnoMO

Real output from running this skill's procedure against the shipped
`NAR.API/plugins/ageannomo` plugin on 2026-09-22. All rates below were measured
against live NodeNorm / NameRes, not estimated. Source files re-downloaded from
the `manifest.json` `dumper.data_url` list.

Use this as the reference for what a completed run looks like, and as the
regression case for the skill itself.

## Step 1 — Entity types

| entity_type | docs | source file |
|---|---|---|
| gene_expression | 40,402 | Differential expression.xlsx (40,452 rows) |
| protein_expression | 16,091 | Differential protein.xlsx |
| metabolite | 2,959 | Differential metabolite.xlsx |
| lifespan_regulator | 1,881 | Lifespan regulators.xlsx |

## Step 2/3 — Resolution, gene_expression `symbol` column

Sampled 30 distinct symbols per species, `biolink_type=Gene`.

| species (as written in source) | any_hit | correct_taxon (naive) | correct_taxon (`only_taxa`) |
|---|---|---|---|
| Mouse | 100% | 0% | 97% ← **false positives, see Step 4** |
| Human | 100% | 20% | 100% |
| Danio_rerio | 73% | 23% | 87% |
| Caenorhabditis. elegans | 87% | 87% | — |
| Drosophila melanogaster | 100% | 63% | — |
| Nothobranchius furzeri | 97% | 0% | 97% |
| Naked mole rat | 100% | 3% | 93% |
| Sus scrofa | 100% | 67% | — |

**This table is the argument for reporting two rates.** `any_hit` averages ~95%
and means nothing: naive top-1 NameRes puts the majority of these rows on the
wrong species' gene. The species column itself needs normalization first —
note `Danio_rerio` (underscore), `Caenorhabditis. elegans` (stray period), and
the mix of common and Latin names across 10 values.

## Step 4 — Column contents contradict the column name

`only_taxa=NCBITaxon:10090` lifted Mouse from 0% to 97%. That number is fake.

**100% of the 4,318 Mouse rows have a purely numeric `symbol`** (4,318 of 4,318;
every other species is 0% numeric). Constrained resolution returns a
best-fuzzy-match within mouse regardless:

```
'3155' -> NCBIGene:102633820  Gm31552
'331'  -> NCBIGene:100504689  Plscr5
'Sdcbp'-> NCBIGene:53378      Sdcbp     (a real symbol, resolves correctly)
```

Two alternative interpretations tested:
- **As mouse Entrez IDs** — read 60 distinct values as `NCBIGene:<n>` via
  NodeNorm: **0/60 resolved to mouse.** Several resolved to *human* genes
  (`516`→ATP5MC1, `965`→CD58, `4058`→LTK), many did not resolve at all.
- **As human Entrez IDs mislabeled as Mouse** — partially consistent, but the
  non-resolving fraction rules it out as a clean read.

**Finding: unidentified, requires source curation.** Not a guess, not a
workaround. The shipped plugin reports `gene.symbol` at 100% field coverage,
which is true and biologically empty for every mouse row, and bakes these values
into `_id` (`amoexpr:...:3155:...`).

## Step 2 — Resolution, other entity types

| entity_type | column | method | n | any_hit | correct_hit |
|---|---|---|---|---|---|
| metabolite | `Id` (PubChem CID) | NodeNorm `PUBCHEM.COMPOUND:` | 200 | 100% | 100% |
| protein_expression | `Uniprot entry` | NodeNorm `UniProtKB:` | 200 | 95% | 94% |
| lifespan_regulator | `Gene` | NameRes | 30 | 100% | **0% to mouse** |

`O08992` → `NCBIGene:53378` (Sdcbp, `NCBITaxon:10090`) — clean.

The protein file spans **9 species**, not the Mouse/Human pair the first pass
assumed (Human 6,001 / Rhesus monkeys 3,256 / Rabit 2,055 / C. elegans 2,021 /
N. furzeri 1,568 / D. melanogaster 481 / C. jacchus 419 / Rat 190 / Mouse 118).
An incomplete taxon map scored this column at 24% correct before the map was
fixed — a reminder that a low `correct_hit` can be a bug in the measurement.
Always enumerate the species column before scoring. Accessions also normalize to
inconsistent categories: 125/190 → `biolink:Gene`, 65/190 → `biolink:Protein`.

`Lifespan regulators.xlsx` has **no species column at all** (4 columns: Gene,
R_value, p_value, Category). The mouse assumption comes from the design
rationale's prose, not the data. Per Step 3.4 the column is unresolvable as
shipped.

## Step 6 — Filters

| file | rows | proposed filter | surviving |
|---|---|---|---|
| Differential expression | 40,452 | `FDR < 0.05` | 12,933 (32%) |
| " | " | `FDR < 0.05 & abs(logFC) > 1` | 10,666 (26%) |
| Differential metabolite | 2,960 | `is_AgeRelatedMetabolite == True` | **77 (2.6%)** |
| " | " | `plsda_vip > 1` | 2,956 (99.9%) — useless as a filter |
| Lifespan regulators | 1,881 | `p_value < 0.05` | 1,881 (100%) — pre-filtered |

Notes: 788 expression rows carry `FDR == 1`; 1,577 have null `logFC` (so the
`direction` field is absent for those, matching the rationale's 96.1% coverage).
The plugin currently ingests all rows unfiltered.

The metabolite case is the sharpest: the file's own curator flag marks 77 of
2,960 rows as age-related. `plsda_vip` looks like a threshold column but
discriminates nothing.

## Step 5 — Predicates

| entity_type | subject | predicate | object | notes |
|---|---|---|---|---|
| gene_expression | Gene | `biolink:associated_with` (qualified) | age-group comparison | Observational. Needs qualifiers for tissue, species, direction, comparison group. Blocked on subject resolution for mouse. |
| protein_expression | Protein | same shape | same | Most KG-ready entity type in the source. |
| metabolite | ChemicalEntity | same shape | same | Resolves cleanly; filter to the 77 flagged rows. |
| lifespan_regulator | Gene | correlation with max lifespan — no clean biolink predicate | lifespan | `Pos-MLS`/`neg-MLS` is a correlation sign, not a causal claim. Do **not** map to a lifespan-extension predicate. Blocked on species. |

Unmodelable context encountered:
- `Age group` free text: `"Old: 59、92 weeks old; Young: 3、16 weeks old"` — note
  the ideographic comma `、`; parsing this into structured ages needs a
  locale-aware split, and it is the concrete form the "resources are in Chinese"
  concern takes *inside the data*, not just in the docs.
- `comparison group` is a 3-value enum (`Aged vs Young`, `Aged vs Mid`,
  `Mid vs Young`) — clean, usable as a qualifier.

## Files never examined

The evaluation scored AgeAnnoMO on 10 aging hallmarks. The inspection enumerated
9 files across 4 hallmark directories. The plugin ingests 4. Never inspected at
all: **Anti-aging interventions**, microbiota/dysbiosis, immune repertoire
(TCR/BCR), epigenetic alterations, intercellular communication.

The intervention file — intervention → effect → target → hallmark — is the most
edge-shaped content in the source and the most likely to be KG-valuable. It was
excluded before any shape-based selection policy ran, by never being listed.

## Summary verdict

```
kg_usable_entity_types: [protein_expression, metabolite]
blocked_entity_types:   [gene_expression (mouse subset unidentified),
                         lifespan_regulator (no species column)]
curation_required:      [species column normalization,
                         Mouse symbol column provenance,
                         Anti-aging interventions file — never inspected]
```

`RECOMMEND_INGEST` + `NEEDS_CURATION`. The plugin is a valid annotation source.
Two of its four entity types are not KG-usable as shipped, for reasons that are
fixable with curation rather than re-engineering.
