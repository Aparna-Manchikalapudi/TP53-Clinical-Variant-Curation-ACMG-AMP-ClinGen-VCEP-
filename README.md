# TP53 Clinical Variant Curation (ACMG/AMP & ClinGen VCEP)

## Project Overview
This repository documents a clinical variant interpretation and curation project focused on germline variants in ***TP53***, associated with autosomal dominant **Li-Fraumeni syndrome** (`MONDO:0018875`). Each variant is systematically evaluated using the **ACMG/AMP 2015 guidelines**, **ClinGen TP53 Variant Curation Expert Panel (VCEP) Specifications**, and the **Tavtigian Bayesian point-based classification framework** to produce audit-ready classifications formatted for ClinVar.

---

## Clinical Scope & Standards
* **Target Gene:** *TP53*
* **Reference Genome:** GRCh38 / hg38
* **MANE Select Transcript:** `NM_000546.6` (`NP_000537.3`)
* **Associated Condition:** Li-Fraumeni syndrome (`MONDO:0018875`)
* **Classification Framework:** ACMG/AMP 2015 Standards + ClinGen TP53 VCEP Specifications + Tavtigian Bayesian Point System

---

## Curation Workflow & Databases Used
All variants were curated using standardized, reproducible clinical bioinformatics databases and web-based tools:

| Curation Step | Database / Tool | Version / Standard |
|---|---|---|
| **Variant Identification** | ClinVar (NCBI) | Current release |
| **Nomenclature Validation** | VariantValidator | GRCh38 / MANE Select |
| **Population Frequency** | gnomAD | v4.1.0 (GRCh38) |
| **In Silico & Hotspot Analysis** | Franklin by Genoox / ClinGen CSpec | BayesDel, Align-GVGD, TP53 VCEP Hotspots |
| **Literature & Functional Data** | LitVar2 & PubMed | Peer-reviewed functional assays & clinical case reports |
| **Classification Scoring** | ClinGen TP53 VCEP Rules | Bayesian Point Scale |

---

## Curated Variants Summary

| HGVS (`NM_000546.6`) | Protein Change | ClinVar ID | gnomAD v4 Max AF | ACMG Codes Applied | Points | Classification |
|---|---|---|---|---|---|---|
| `c.524G>A` | `p.Arg175His` | `VCV000012374` | `0.000005932` (NFE) | `PS3`, `PM1`, `PS4_Mod`, `PP1_Mod`, `PM2_Sup`, `PP3` | +12 | **Pathogenic** |
| *Variant 2 (TBD)* | — | — | — | — | — | *Likely Pathogenic* |
| *Variant 3 (TBD)* | — | — | — | — | — | *VUS* |
| *Variant 4 (TBD)* | — | — | — | — | — | *Likely Benign* |
| *Variant 5 (TBD)* | — | — | — | — | — | *Benign* |

---

## Repository Structure
* **`README.md`**: Project overview, clinical standards, methodology, and summary table.
* **`curated_variants.csv`**: ClinVar-formatted dataset containing genomic coordinates, HGVS nomenclature, population frequencies, in silico scores, triggered ACMG criteria, Bayesian points, and final classifications.
* **`clinical_summaries.md`**: Formal, audit-ready clinical evidence paragraphs for each curated variant with full PMID citations.

---

## Disclaimer
This project is for educational and portfolio demonstration purposes using publicly available genomic datasets (ClinVar, gnomAD, PubMed) and does not contain protected health information (PHI) or constitute clinical medical advice.
