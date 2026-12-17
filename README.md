---
license: cc-by-nc-4.0
language:
  - en
  - fr
  - es
  - de
pretty_name: IntoleranceChecker (Yllo) Public Food Intolerance Reference Dataset (v1.0.1)
size_categories:
  - 1K<n<10K
task_categories:
  - tabular-classification
  - text-generation
  - question-answering
tags:
  - nutrition
  - food-intolerance
  - fodmaps
  - histamine
  - salicylates
  - oxalates
  - nickel
  - food-composition
  - multilingual
  - scientific-provenance
configs:
  - config_name: foods
    data_files:
      - split: train
        path: foods_200.csv
  - config_name: intolerance_ratings
    data_files:
      - split: train
        path: intolerance_ratings_200.csv
---

# IntoleranceChecker (Yllo) Public Food Intolerance Reference Dataset (v1.0.1)

[![DOI](https://zenodo.org/badge/github/1488312352.svg)](https://doi.org/10.5281/zenodo.24972342)

**Interactive Web Explorer:** [intolerancechecker.com](https://intolerancechecker.com) ([Dataset Page](https://intolerancechecker.com/en/dataset) · [Sources](https://intolerancechecker.com/en/sources) · [Methodology](https://intolerancechecker.com/en/method)) · **Mobile App:** Yllo · **Publisher:** [Arynass](https://arynass.com) (SIREN 991371543, France) · **DOI (v1.0.1):** [10.5281/zenodo.24972342](https://doi.org/10.5281/zenodo.24972342) · **License:** CC-BY-NC-4.0

A source-audited, multilingual (**EN / FR / ES / DE**) scientific reference dataset covering **200 common foods** across **12 dietary intolerance axes** (**2,400 food–axis ratings**), curated and published by **[Arynass](https://arynass.com)** to power **[IntoleranceChecker](https://intolerancechecker.com)** and the **Yllo** app, with full primary-source provenance and SHA-256 verification hashes.

> **Disclaimer:** This dataset is intended for scientific research, nutrition informatics, and educational reference only. It is not medical advice and does not replace individualized clinical guidance. All ratings and notes in v1.0.1 are independently curated by **Arynass** from peer-reviewed scientific publications, open national food composition databases, and EU regulations.

---

## 1. Dataset Contents (`releases/v1.0.1/`)

| File | Description | Records |
|---|---|---:|
| `foods_200.csv` / `foods_200.json` | Canonical list of 200 public foods with localized names & categories (EN/FR/ES/DE) | 200 |
| `intolerance_ratings_200.csv` / `.jsonl` | Complete 200 × 12 matrix of intolerance levels and 4-language evidence-linked notes | 2,400 |
| `level_reviews_200.json` | Per-pair primary-source verification record (`verified` vs. `needs-source`) | 205 |
| `sources_200.json` | Bibliographic registry strictly scoped to references cited by the 200 foods | 168 |
| `PRIMARY_SOURCE_TRACE.md` | Human-readable verbatim-quote and table-row audit log across Passes 1–6 | — |
| `primary_source_trace.json` | Machine-readable SHA-256 manifest of downloaded primary PDFs, XMLs, datasets, and EU laws | — |
| `schema.json` | JSON Schema / field-level data dictionary | — |
| `schema_org_dataset.jsonld` | Schema.org `Dataset` JSON-LD metadata for Google Dataset Search integration | — |
| `.zenodo.json` | Zenodo / DataCite DOI release metadata (auto-ingested on GitHub Release) | — |
| `LICENSE` | Creative Commons Attribution-NonCommercial 4.0 International (CC-BY-NC-4.0) | — |
| `CITATION.cff` | CFF 1.2.0 citation metadata (GitHub & Zenodo DOI ready) | — |
| `checksums.sha256` | SHA-256 integrity checksums for all release artifacts | — |

---

## 2. Coverage & Primary-Source Verification Metrics (Exact Computed Counts)

### 2.1 Sourcing Coverage by Intolerance Band (200 Public Foods, 2,400 Pairs)

| Level | Total Pairs | With Explanatory Note | Explicitly Sourced (`Sources:`) | Coverage (of Total / of Noted) |
|---|---:|---:|---:|---:|
| `HIGH` | 210 | 210 | 207 | 98.6% / 98.6% |
| `MODERATE` | 157 | 157 | 155 | 98.7% / 98.7% |
| `YES` (Gluten) | 10 | 10 | 10 | 100.0% / 100.0% |
| `POSSIBLE` (Gluten) | 22 | 22 | 22 | 100.0% / 100.0% |
| `LOW` | 393 | 393 | 219 | 55.7% / 55.7% |
| `NONE` / `NO` | 1608 | 49 | 40 | — / 81.6% |
| **Combined `HIGH` + `MODERATE`** | **367** | **367** | **362** | **98.6%** |

### 2.2 `HIGH` + `MODERATE` Sourcing Coverage by Axis

| Axis | Sourced / Total (`HIGH`+`MODERATE`) | Coverage | Remaining Unsourced |
|---|---:|---:|---:|
| Excess Fructose | 12 / 12 | 100.0% | 0 |
| FODMAPs | 65 / 65 | 100.0% | 0 |
| Histamine (+liberators / DAO inhibitors) | 87 / 87 | 100.0% | 0 |
| Lactose | 14 / 14 | 100.0% | 0 |
| Nickel | 32 / 32 | 100.0% | 0 |
| Oligosaccharides | 27 / 27 | 100.0% | 0 |
| Oxalates | 32 / 32 | 100.0% | 0 |
| Salicylate | 35 / 40 | 87.5% | 5 |
| Sorbitol | 15 / 15 | 100.0% | 0 |
| Sucrose | 11 / 11 | 100.0% | 0 |
| Tyramine | 32 / 32 | 100.0% | 0 |

### 2.3 Bibliographic Verification Depth (`sources_200.json`)

- **Total references cited by the 200 public foods:** **168**
  - **Directly verified (`status: "verified"`):** **158** (94.0%)
    - `full-text` (open-access PDFs, PMC XML, official surveillance reports): **47**
    - `dataset` (USDA FDC, UK CoFID, Norwegian Matvaretabellen, Swedish Livsmedelsverket, Swiss FCDB, ANSES Ciqual): **7**
    - `legal-text` (EUR-Lex official EU food & allergen regulations): **7**
    - `abstract` (verbatim PubMed / Crossref / OpenAlex abstracts): **86**
    - `partial` (verified excerpts / PDO specifications): **11**
  - **Cited but paywalled/unopened (`status: "cited"`):** **10** (6.0%) — explicitly separated and never misrepresented as verified.

### 2.4 Primary-Source Verification Log (`level_reviews_200.json`)

- **Total audited pairs:** **205**
  - `verified` (confirmed against directly inspected primary papers, national food composition tables, or EU regulations): **184**
  - `needs-source` (retained cautiously pending open primary assay or resolution of literature conflict): **21**

---

## 3. Scientific Methodology, Axis Definitions & Quality Controls

1. **Axis Scope — `Excess Fructose` vs. Hereditary Fructose Intolerance (HFI):** The `Excess Fructose` axis scores **excess free fructose over glucose** (relevant to dietary fructose malabsorption / FODMAPs, where co-ingested glucose facilitates absorption). Foods whose fructose is balanced by glucose or bound in sucrose (e.g., grapes, bananas, table sugar) therefore score `NONE` or `LOW` on `Excess Fructose`. This axis **must not** be used to evaluate total fructose load for **Hereditary Fructose Intolerance (HFI, aldolase B deficiency)**.
2. **Direct Primary Verification:** Every `verified` source was opened directly (full-text PDF, PMC XML, official national food composition API/spreadsheet, EUR-Lex regulation HTML, or verbatim PubMed/Crossref/OpenAlex abstract) and recorded with explicit `depth`, `scope`, `carries`, and `cannot` fields. Third-party blogs and search-engine summaries are never cited.
3. **Scope Discipline & Pre-Release Verification:** Prior to v1.0.1 publication, all 200 foods underwent five primary-source verification passes against analytical literature, national food composition tables, and EU regulations. Mis-scoped citations were removed, factual discrepancies resolved, and open analytical gaps or inter-study conflicts transparently flagged as `needs-source` in `level_reviews_200.json` and `PRIMARY_SOURCE_TRACE.md`.
4. **Automated Integrity Audits:** All four languages (EN/FR/ES/DE) pass 28 automated consistency checks (zero missing translations, zero duplicate notes, zero unregistered quantitative claims on sourced rows, zero UTF-8 mojibake, zero internal developer tags, and zero stylistic ALL-CAPS emphasis).

---

## 4. Transparent Limitations & Known Gaps

1. **5 Remaining Unsourced Salicylate Warnings:** Across all 11 non-Salicylate axes, **100% of `HIGH` and `MODERATE` ratings are sourced (0 gaps)**. The only remaining unsourced `HIGH`/`MODERATE` pairs in v1.0.1 are **5 Salicylate entries** whose underlying analytical tables (e.g., Swain et al. 1985 full table, Venema et al. 1996, Paterson et al. 2006, Scotter et al. 2007) remain behind publisher paywalls and had no edible-flesh open-access assay in PMC:
- `galia-melon` / Salicylate (`MODERATE`)
- `hazelnut` / Salicylate (`HIGH`)
- `kimchi` / Salicylate (`HIGH`)
- `shallot` / Salicylate (`MODERATE`)
- `tamarind` / Salicylate (`HIGH`)
2. **Open Literature Conflicts & `needs-source` Entries:** 21 audited pairs carry `status: "needs-source"` where primary analytical measurements either conflict across studies (e.g., `blackberry / Sorbitol`: Muir 2009 `4.76 g/100 g` vs Lee 2015 `73/74 ND`; `fig / Excess Fructose`: balanced G/F in Dottato cultivar vs legacy clinical lists; `pistachio nuts / Salicylate`: free salicylic acid ND in İzol 2026 LC-MS/MS vs clinical lists pending hydrolyzed total-salicylate assays) or lack an open species-specific quantitative assay (e.g., raw `Tamarind` sugar speciation, `coconut water` polyol/fructan assay, unaged wine vinegar / prepared mustard mg/kg total salicylates).
3. **Unopened Legacy Citations:** 10 references in `sources_200.json` (primarily Elsevier pre-2012 journal articles without open abstracts and printed reference books such as Fox 2012 and Swain *Friendly Food*) remain labeled `status: "cited"` rather than `verified`.
4. **`LOW`-Band Sourcing:** Sourcing priority focused on actionable `HIGH`/`MODERATE`/`YES`/`POSSIBLE` warnings; 219 of 393 `LOW` pairs carry explicit inline citations.

---

## 5. Publisher, Attribution & Citation

- **Interactive Web Database:** [IntoleranceChecker](https://intolerancechecker.com)
- **GitHub Repository:** [https://github.com/arynass/intolerancechecker-dataset](https://github.com/arynass/intolerancechecker-dataset)
- **Zenodo Archive (v1.0.1 DOI):** [https://doi.org/10.5281/zenodo.24972342](https://doi.org/10.5281/zenodo.24972342) *(Concept DOI for all versions: [https://doi.org/10.5281/zenodo.24972342](https://doi.org/10.5281/zenodo.24972342))*
- **Mobile Application:** **Yllo**
- **Publisher:** **[Arynass](https://arynass.com)** (France — SIREN [991371543](https://www.societe.com/societe/arynass-991371543.html) · Contact: `contact@arynass.com`)
- **License:** Creative Commons Attribution-NonCommercial 4.0 International (**CC-BY-NC-4.0**). Commercial licensing inquiries: [https://arynass.com](https://arynass.com).

### How to Cite

**APA:**
> Arynass. (2026). *IntoleranceChecker (Yllo) Public Food Intolerance Reference Dataset (200 Foods, 12 Axes, 4 Languages)* (Version 1.0.1) [Data set]. Zenodo / IntoleranceChecker (Yllo). https://doi.org/10.5281/zenodo.24972342

**BibTeX:**
```bibtex
@dataset{arynass_intolerancechecker_2026,
  author       = {Arynass},
  title        = {IntoleranceChecker (Yllo) Public Food Intolerance Reference Dataset (200 Foods, 12 Axes, 4 Languages)},
  year         = {2026},
  version      = {1.0.1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24972342},
  url          = {https://doi.org/10.5281/zenodo.24972342},
  note         = {Interactive portal: https://intolerancechecker.com; Publisher: https://arynass.com; App: Yllo; License: CC-BY-NC-4.0}
}
```

Structured citation metadata is provided in `CITATION.cff` (CFF 1.2.0) and `.zenodo.json`.
