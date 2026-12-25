# PROJECT TOMM Phase 02 — Cross-Bot Quality & Deduplication Audit (SWEEP_1)

- **Auditor:** `TDRS-BOT-10-DATA-AUDIT`
- **Sweep:** `SWEEP_1`
- **Timestamp (Tehran, UTC+3:30):** `2026-12-25 16:57:09 +03:30`
- **Scope:** Independent READ-ONLY audit of `TDRS-BOT-01-*` through `TDRS-BOT-09-*` against the Phase-01 465-document canonical registry (`BOT10_CORRECTED_REGISTRY.csv`, 472 rows -> 465 unique canonical records) and `06_EXPERIMENTAL_FORMULATIONS.csv` (297 rows).
- **Wave-1 Integrity Guard:** All 5 Wave-1 deliverables verified UNTOUCHED (exact SHA-256 match).

---

## 1. Executive Summary

- **Peer Bot Readiness:** **6/9** completed (01, 02, 05, 06, 07, 08), **3/9** in progress (03, 04, 09). Ready for Sweep 2 re-run at 17:30-17:35 Tehran time.
- **Total Duplicate / Overlap Records Logged (`BOT10_PHASE02_CROSS_DUPLICATES.csv`):** **505**
  - `CROSS_BOT`: **132**
  - `PATENT_FAMILY_OVERLAP`: **1**
  - `PHASE02_VS_PHASE01`: **303** (claimed-new overlaps: **0**; expected baseline enrichments: **91**; unflagged overlaps: **215**)
  - `DUPLICATE_FORMULATION`: **41**
  - `INTRA_BOT`: **28**
- **Schema & Structural Issues:** **1** findings.
- **Deprecated / Orphan Phase-01 ID Citations:** **5** deprecated duplicate-ID citations and **20** non-master/orphan ID citations.
- **URL / DOI / HTTP Status Flags:** **37** URL/HTTP flags, **0** malformed DOI flags, **0** year-range flags.
- **ISO 14428:2019 Hygiene:** **11** mentions across peer bots (**6** properly caveated, **5** requiring review).
- **Aluminium / Adjacent Hygiene:** **0** direct-tagged rows mentioning Hall-Heroult / prebaked anode / ramming paste / EAF graphite.
- **Wave-1 Standard Typos (`ASTM D3014`, `ISO 51902`):** **2** occurrences.
- **Numerical Plausibility Flags:** **18** flags.

---

## 2. Peer Bot Inventory & Readiness Matrix

| Bot | Status | CSV Files (Rows) | JSONL Files (Rows) | MD | PDFs | ZIPs | Size (MB) | Last Modified (Tehran) |
|---|---|---|---|---:|---:|---:|---:|---|
| `TDRS-BOT-01-PDF-RECOVERY` | **COMPLETED** | `BOT01_PDF_MANIFEST.csv` (211) | — | 1 | 102 | 54 | 1263.33 | 2026-12-25 16:56:13 +03:30 |
| `TDRS-BOT-02-CHINESE-PATENTS` | **COMPLETED** | `01_EXISTING_59_CN_PATENTS_AUDIT.csv` (59), `02_NEW_TARGETED_CN_PATENTS.csv` (12), `04_CHINESE_TERMINOLOGY_GLOSSARY.csv` (37), `BOT02_CHINESE_PATENT_EXAMPLES.csv` (288) | `BOT02_CHINESE_PATENT_EVIDENCE.jsonl` (288) | 1 | 0 | 0 | 14.03 | 2026-12-25 16:57:09 +03:30 |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | **IN_PROGRESS_WITH_OUTPUTS** | `BOT03_INTERNATIONAL_PATENTS.csv` (25) | `BOT03_WORKED_EXAMPLES.jsonl` (69) | 0 | 0 | 0 | 0.11 | 2026-12-25 16:56:17 +03:30 |
| `TDRS-BOT-04-FORMULATION` | **IN_PROGRESS_NO_TABLES** | — | — | 0 | 4 | 0 | 1.29 | 2026-12-25 16:42:54 +03:30 |
| `TDRS-BOT-05-PSD-BINDER` | **COMPLETED** | `BOT05_BINDER_DATABASE.csv` (35), `BOT05_PARTICLE_SIZE.csv` (50), `BOT05_RHEOLOGY.csv` (30) | — | 1 | 2 | 0 | 2.65 | 2026-12-25 16:56:14 +03:30 |
| `TDRS-BOT-06-LAB-STANDARDS` | **COMPLETED** | `BOT06_ACCEPTANCE_SPECS_MATRIX.csv` (266), `BOT06_LAB_BAKING_PROTOCOLS.csv` (8), `BOT06_LAB_METHODS.csv` (12), `BOT06_QC_EQUIPMENT.csv` (17), `BOT06_STANDARDS.csv` (39) | — | 1 | 0 | 0 | 0.16 | 2026-12-25 16:53:43 +03:30 |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | **COMPLETED** | `BOT07_EQUIPMENT_DATABASE.csv` (50), `BOT07_INDUSTRIAL_CASES.csv` (20), `BOT07_PRODUCTION_LINES.csv` (23) | — | 2 | 21 | 0 | 75.07 | 2026-12-25 16:57:05 +03:30 |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | **COMPLETED** | `01_FAILURE_CASES_MANUFACTURING.csv` (16), `02_FAILURE_CASES_FURNACE_OPERATION.csv` (24), `03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv` (8), `04_CORRECTIVE_ACTIONS.csv` (51), `05_SOURCE_AUDIT_AND_EVIDENCE.csv` (36), `BOT08_CORRECTIVE_ACTIONS.csv` (51), `BOT08_FAILURE_DATABASE.csv` (48) | — | 1 | 1 | 0 | 1.50 | 2026-12-25 16:54:48 +03:30 |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | **IN_PROGRESS_WITH_OUTPUTS** | `BOT09_HISTORICAL_SOURCES.csv` (40) | `BOT09_TECHNICAL_FINDINGS.jsonl` (14) | 1 | 6 | 0 | 15.49 | 2026-12-25 16:55:35 +03:30 |

### Cross-File Consistency Checks
- BOT-02: CSV (288) vs JSONL (288) -> MATCH
- BOT-03: 25 patents, worked_example_count sum (69) vs JSONL rows (69) -> MATCH
- BOT-08: 01+02+03 (16+24+8=48) vs BOT08_FAILURE_DATABASE (48); 04_CORRECTIVE_ACTIONS (51) vs BOT08_CORRECTIVE_ACTIONS (51)

---

## 3. Cross-Bot Deduplication & Patent Family Overlap Summary

| Duplicate Scope | Count |
|---|---:|
| `CROSS_BOT` | 132 |
| `PATENT_FAMILY_OVERLAP` | 1 |
| `PHASE02_VS_PHASE01` | 303 |
| `DUPLICATE_FORMULATION` | 41 |
| `INTRA_BOT` | 28 |

### 3.1 HIGH-PRIORITY: Claimed-New Phase-02 Records Overlapping Phase-01 (0)
- None detected in this sweep.

### 3.2 Cross-Bot Source & Patent Family Overlaps Across BOT-01..BOT-09 (133)
| dup_id | Scope | Method | Bot A (ID) | Bot B (ID) | Key / Title |
|---|---|---|---|---|---|
| `W2DUP-0001` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-050`) | `TDRS-BOT-05-PSD-BINDER` (`RHEO-014`) |  / academic.oup.com/imamat/article-abstract/43/1/83/655589 |
| `W2DUP-0002` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-044`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A03-044`) |  / confer.cz/metal/2023/download/4676-breakages-of-soderberg-electrodes-during-s |
| `W2DUP-0003` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A10-027`) | `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` (`line_21`) |  / eirichusa.com/fileadmin/user_upload/Eirich_Machines/Brochures/EIRICH/Industri |
| `W2DUP-0004` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-001`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A03-001`) |  / eprints.nmlindia.org/6018/1/144-151.PDF |
| `W2DUP-0005` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A05-001`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-050`) |  / files.stroyinf.ru/Data/808/80852.pdf |
| `W2DUP-0006` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-05-PSD-BINDER` (`RHEO-016`) | `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` (`line_22`) | Hohl, B. (2016). Equipment Improvements on Existing Anode Paste Plants. ICSOBA 2 |
| `W2DUP-0007` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-012`) | `TDRS-BOT-05-PSD-BINDER` (`RHEO-008`) |  / maths.ox.ac.uk/system/files/attachments/Lay_Report_Kamilova_Elkem_final.pdf |
| `W2DUP-0008` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-012`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`WEB-012`) |  / maths.ox.ac.uk/system/files/attachments/Lay_Report_Kamilova_Elkem_final.pdf |
| `W2DUP-0009` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-05-PSD-BINDER` (`RHEO-008`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`WEB-012`) | Kamilova, A. (Oxford EPSRC CDT / Elkem). Modelling paste flow and segregation in |
| `W2DUP-0010` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A07-001`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A07-001`) |  / mdpi.com/2075-4701/11/1/5/pdf |
| `W2DUP-0011` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-034`) | `TDRS-BOT-05-PSD-BINDER` (`BND-015`) |  / mdpi.com/2227-9717/15/1/8 |
| `W2DUP-0012` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-003`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-003`) |  / patents.google.com/patent/CN102290141A/zh |
| `W2DUP-0013` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-003`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-027`) |  / patents.google.com/patent/CN102290141A/zh |
| `W2DUP-0014` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-003`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-027`) | Method for producing closed paste with waste carbon anode green blocks / patents |
| `W2DUP-0015` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-004`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-004`) |  / patents.google.com/patent/CN102951914A/zh |
| `W2DUP-0016` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-004`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-028`) |  / patents.google.com/patent/CN102951914A/zh |
| `W2DUP-0017` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-004`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-028`) | Electrode paste produced with industrial waste carbon material and preparation m |
| `W2DUP-0018` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-005`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-005`) |  / patents.google.com/patent/CN102956281A/zh |
| `W2DUP-0019` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-005`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-029`) |  / patents.google.com/patent/CN102956281A/zh |
| `W2DUP-0020` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-005`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-029`) | Electrode paste and production method thereof / patents.google.com/patent/CN1029 |
| `W2DUP-0021` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-001`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-001`) |  / patents.google.com/patent/CN103796366A/zh |
| `W2DUP-0022` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-006`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-006`) |  / patents.google.com/patent/CN103832992A/zh |
| `W2DUP-0023` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-006`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-030`) |  / patents.google.com/patent/CN103832992A/zh |
| `W2DUP-0024` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-006`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-030`) | Electrode paste and preparation method thereof / patents.google.com/patent/CN103 |
| `W2DUP-0025` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-007`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-007`) |  / patents.google.com/patent/CN105390211B/zh |
| `W2DUP-0026` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-007`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-031`) |  / patents.google.com/patent/CN105390211B/zh |
| `W2DUP-0027` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-007`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-031`) | Production technology of high-strength electrode paste / patents.google.com/pate |
| `W2DUP-0028` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-028`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-043`) | Common electrode material in smelting field and preparation method thereof / pat |
| `W2DUP-0029` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-042`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-047`) | Conductive material for smelting industry (closed-furnace electrode paste) and p |
| `W2DUP-0030` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-008`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-008`) |  / patents.google.com/patent/CN105590661A/zh |
| `W2DUP-0031` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-008`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-032`) |  / patents.google.com/patent/CN105590661A/zh |
| `W2DUP-0032` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-008`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-032`) | Electrode paste and manufacturing method thereof / patents.google.com/patent/CN1 |
| `W2DUP-0033` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-033`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-045`) | Industrial conductive material and preparation method thereof / patents.google.c |
| `W2DUP-0034` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-002`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-002`) |  / patents.google.com/patent/CN105655003A/zh |
| `W2DUP-0035` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-002`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-026`) |  / patents.google.com/patent/CN105655003A/zh |
| `W2DUP-0036` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-002`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-026`) | Modified electrode paste and preparation method thereof / patents.google.com/pat |
| `W2DUP-0037` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-051`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-051`) |  / patents.google.com/patent/CN106281392B/zh |
| `W2DUP-0038` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-010`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-034`) | A kind of electrode confinement paste and preparation method thereof / patents.g |
| `W2DUP-0039` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-059`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-049`) | High-power carbon electrode for submerged arc furnace and preparation method the |
| `W2DUP-0040` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-049`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-049`) |  / patents.google.com/patent/CN107709231B/zh |
| `W2DUP-0041` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-053`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-053`) |  / patents.google.com/patent/CN108592641B/zh |
| `W2DUP-0042` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-009`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-009`) |  / patents.google.com/patent/CN109251032A/zh |
| `W2DUP-0043` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-009`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-033`) |  / patents.google.com/patent/CN109251032A/zh |
| `W2DUP-0044` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-009`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-033`) | A kind of high intensity electrode paste / patents.google.com/patent/CN109251032 |
| `W2DUP-0045` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-013`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-013`) |  / patents.google.com/patent/CN110510929A/zh |
| `W2DUP-0046` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-013`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-037`) |  / patents.google.com/patent/CN110510929A/zh |
| `W2DUP-0047` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-013`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-037`) | Strength and thermal shock resistant performance electrode paste and preparation |
| `W2DUP-0048` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-050`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-050`) |  / patents.google.com/patent/CN111675213B/zh |
| `W2DUP-0049` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-055`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-055`) |  / patents.google.com/patent/CN111996021B/zh |
| `W2DUP-0050` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-014`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-014`) |  / patents.google.com/patent/CN112837842A/zh |

### 3.3 Intra-Bot Duplicates (28)
- `TDRS-BOT-01-PDF-RECOVERY` / `BOT01_PDF_MANIFEST.csv` — `EXACT_PDF_SHA256`: **4** duplicate pairs
- `TDRS-BOT-06-LAB-STANDARDS` / `BOT06_QC_EQUIPMENT.csv` — `DUPLICATE_URL_IN_FILE`: **3** duplicate pairs
- `TDRS-BOT-06-LAB-STANDARDS` / `BOT06_STANDARDS.csv` — `DUPLICATE_URL_IN_FILE`: **2** duplicate pairs
- `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` / `BOT07_PRODUCTION_LINES.csv` — `DUPLICATE_URL_IN_FILE`: **3** duplicate pairs
- `TDRS-BOT-08-FAILURE-ANALYSIS` / `BOT08_CORRECTIVE_ACTIONS.csv` — `DUPLICATE_ROW_ID`: **4** duplicate pairs
- `TDRS-BOT-09-HISTORICAL-RESEARCH` / `BOT09_TECHNICAL_FINDINGS.jsonl` — `DUPLICATE_URL_IN_FILE`: **12** duplicate pairs

---

## 4. Schema Compliance & Phase-01 ID Integrity

### 4.1 Schema & Blank-Field Findings (1)
| Bot | File | Issue |
|---|---|---|
| `TDRS-BOT-01-PDF-RECOVERY` | `BOT01_PDF_MANIFEST.csv` | `BLANK_original_url:52/211 (24.6%)` |

### 4.2 Deprecated Phase-01 Duplicate ID Citations (5)
| Bot | File | Row ID | Cited Deprecated ID | Canonical Master ID |
|---|---|---|---|---|
| `TDRS-BOT-01-PDF-RECOVERY` | `BOT01_PDF_MANIFEST.csv` | `A07-023` | `A07-023` | **`A03-015`** |
| `TDRS-BOT-01-PDF-RECOVERY` | `BOT01_PDF_MANIFEST.csv` | `A08-001` | `A08-001` | **`A03-001`** |
| `TDRS-BOT-01-PDF-RECOVERY` | `BOT01_PDF_MANIFEST.csv` | `A08-031` | `A08-031` | **`A07-025`** |
| `TDRS-BOT-01-PDF-RECOVERY` | `BOT01_PDF_MANIFEST.csv` | `A09-048` | `A09-048` | **`A07-002`** |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-014` | `A09-049` | **`A07-006`** |

### 4.3 Orphan / Non-Master Phase-01 ID Citations (20)
| Bot | File | Row ID | Cited ID | Wave-1 Recovered Canonical ID | Kind |
|---|---|---|---|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-003` | `A09-006` | `UNRESOLVED` | `UNKNOWN_PHASE01_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-005` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-007` | `A09-002` | `UNRESOLVED` | `UNKNOWN_PHASE01_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-008` | `A09-003` | `UNRESOLVED` | `UNKNOWN_PHASE01_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-009` | `A09-009` | `UNRESOLVED` | `UNKNOWN_PHASE01_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-011` | `A04-F08` | `A04-037` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-013` | `A06-F007` | `A06-028` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-018` | `A09-026` | `UNRESOLVED` | `UNKNOWN_PHASE01_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-021` | `A09-F13` | `A09-042` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-024` | `A01-006` | `A05-005` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-025` | `A01-007` | `A05-006` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-028` | `A01-013` | `A05-007` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-006` | `A06-F006` | `A06-026` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-007` | `A06-F006` | `A06-026` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-010` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-017` | `A04-F03` | `A04-003` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-018` | `A04-F08` | `A04-037` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-012` | `A04-F06` | `A04-019` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-013` | `A09-F09` | `A07-002` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-022` | `A01-013` | `A05-007` | `WAVE1_RECOVERED_FORMULATION_ID` |

---

## 5. URL, DOI & HTTP Status Audit

- **URL / HTTP Status Flags:** 37
- **Malformed DOI Flags:** 0
- **Out-of-Range Year Flags:** 0

| Bot | Issue Type | Count |
|---|---|---:|
| `TDRS-BOT-01-PDF-RECOVERY` | `PDF_RECOVERY_FAILED` | 22 |
| `TDRS-BOT-05-PSD-BINDER` | `NON_HTTP_URL` | 10 |
| `TDRS-BOT-05-PSD-BINDER` | `WHITESPACE_IN_URL` | 2 |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `NON_200_HTTP_STATUS` | 3 |

**Sample Non-BOT-01 URL/HTTP Flags (up to 25):**
| Bot | File | Row ID | Column | Issue | Value |
|---|---|---|---|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-011` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A04-F08` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-021` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A09-042 / A09-F13` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-016` | `url_or_pdf_path` | `WHITESPACE_IN_URL` | `https://patents.google.com/ (Phase 01 record A02-001)` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-017` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A04-F03` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-018` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A04-F08` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-019` | `url_or_pdf_path` | `WHITESPACE_IN_URL` | `https://patents.google.com/ (Phase 01 records A01-011, A01-036)` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-021` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A01-051` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_PARTICLE_SIZE.csv` | `PSD-022` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A03-049 / A09-039` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-011` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified records A10-017, A04-F05` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-012` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A04-F06` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-013` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified record A09-F09` |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | `RHEO-015` | `url_or_pdf_path` | `NON_HTTP_URL` | `Phase 01 verified records SU1810297A1, A04-041` |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `BOT09_HISTORICAL_SOURCES.csv` | `BOT09-RU-015` | `http_status` | `NON_200_HTTP_STATUS:503 (verified via webSearch snippet; temporary server maintenance)` | `https://libsmr.ru/card/num/730469` |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `BOT09_HISTORICAL_SOURCES.csv` | `BOT09-RU-016` | `http_status` | `NON_200_HTTP_STATUS:503 (verified via webSearch snippet; temporary server maintenance)` | `https://libsmr.ru/card/num/1092759` |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `BOT09_HISTORICAL_SOURCES.csv` | `BOT09-EE-006` | `http_status` | `NON_200_HTTP_STATUS:503 (Springer bot-check; DOI & title confirmed via webSearch)` | `https://link.springer.com/chapter/10.1007/978-3-662-00208-7_11` |

---

## 6. Reporting-Basis Separation Audit

- **BOT-02 (288 rows):** `basis_type` = `{"total_paste_100pct": 112, "parts_by_weight_raw": 125, "dry_aggregate_100_plus_binder": 13, "unclear_in_source": 38}`; baked props missing `baking_conditions`: **38**.
- **BOT-03 (69 rows):** `composition_basis` = `{"total_paste_wt_pct": 41, "not_stated": 18, "dry_aggregate_wt_pct": 6, "parts_by_weight": 4}`.
- **BOT-05 (35 binder / 50 PSD / 30 rheology rows):** `binder_basis` = `{"Total paste wt%": 11, "Total paste wt% (57% ECA + 43% CPC dry aggregate)": 1, "TMA raw-material characterization": 1, "Binder blend": 1, "55:45 ECA:CPC aggregate": 1, "Total mix wt%": 2, "Pitch composition": 1, "Interface study": 2, "Pure pitch rheology": 1, "Reported in source": 14}`; SP missing method: **0**; CV missing method: **1**; PSD binder_wt_pct without explicit basis label: **28**.
- **BOT-04:** Status at SWEEP_1 is **IN_PROGRESS_NO_TABLES** (will be audited in Sweep 2).

---

## 7. Direct-vs-Adjacent Classification Hygiene

### 7.1 ISO 14428:2019 Audit (11 mentions)
| Bot | File | Line | Properly Caveated? | Excerpt |
|---|---|---:|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | 20 | YES | RHEO-019,A09-051 / ISO-14428-2019,C_ADJACENT_TRANSFER,ISO 14428:2019 (ISO/TC 226/WG 2). Carbonaceous materials for the production of aluminium — Cold and tepid ramming pastes — Expansion/shrinkage during baking.,https:// |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_LAB_BAKING_PROTOCOLS.csv` | 9 | YES | BAKE-08,ISO 14428:2019,ALUMINIUM_RAMMING_PASTE_ONLY - NON-SODERBERG CONTROL ROW,,,,,,,,,,"Scope verified on iso.org: 'Carbonaceous materials for the production of aluminium — Cold and tepid ramming pastes — Expansion/shr |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_LAB_METHODS.csv` | 10 | YES | 9_thermal_expansion,Linear Coefficient of Thermal Expansion (CTE) & Baking Expansion/Shrinkage,"GB/T 3074.4-2016 (CTE); ISO 14420 (CTE, aluminium carbon); ISO 14428:2019 (ADJACENT: aluminium ramming paste baking expansio |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_STANDARDS.csv` | 23 | YES | ISO 14428:2019,ISO (ISO/TC 226),2019,2019-11-01,Active (Confirmed 2025),ISO 14428:2005,Carbonaceous materials for the production of aluminium — Cold and tepid ramming pastes — Expansion/shrinkage during baking,Carbonaceo |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_SUMMARY.md` | 11 | **REVIEW** | - **`BOT06_STANDARDS.csv`**: **39 independently verified standards** (all 12 named standards + ISO 14428:2019 + ISO 12985/12986/12988/18515/11713/6998 + YB/T 5215-2015, YB/T 5189-2022, GB/T 24525-2009, GB/T 1431-2019, GB |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_SUMMARY.md` | 19 | **REVIEW** | 1. **ISO 14428:2019 Misclassification in Baseline (HIGH-PRIORITY CORRECTION):** |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_SUMMARY.md` | 20 | YES | - Verified directly on [iso.org/standard/73942.html](https://www.iso.org/standard/73942.html): **ISO 14428:2019** (Edition 2, published 2019-11, reviewed and confirmed in 2025, ISO/TC 226, 7 pp.) is titled *"Carbonaceous |
| `TDRS-BOT-06-LAB-STANDARDS` | `BOT06_SUMMARY.md` | 21 | YES | - **Discrepancy:** Baseline `15_RESEARCH_GAPS.md` (Sec 1.1) and `16_TECHNICAL_FINDINGS.md` cite ISO 14428:2019 alongside GOST R 70859-2023 and YB/T 5054-2015 as a standardized Soderberg SAF lab baking protocol. In realit |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `BOT07_EQUIPMENT_DATABASE.csv` | 33 | **REVIEW** | R&D Carbon Ltd. (Switzerland),BF12 (RDC-165) Söderberg Baking Furnace & RDC-150 Resistivity/Density System,QC Lab & Paste Characterization,Laboratory Soderberg paste baking & QC testing (ISO 14428 / standard protocols),L |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `BOT09_TECHNICAL_FINDINGS.jsonl` | 11 | **REVIEW** | {"finding_id":"BOT09-TF-011","category":"laboratory_procedures_historical_qc","region":"Cross-Regional","source_ids":["BOT09-EE-003","BOT09-RU-010","BOT09-CN-010","BOT09-CN-014"],"verified_urls":["http://yadda.icm.edu.pl |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `BOT09_TECHNICAL_SYNTHESIS.md` | 30 | **REVIEW** | 5. **QC Testing:** Historical single-point plasticity tests and muffle-furnace coking (`BOT09-CN-010`, `BOT09-EE-003`) are now supplemented by dynamic rheometry/TMA, standardized baking protocols (`YB/T 5215-2015`, `GOST |

### 7.2 Aluminium Hall-Heroult / Prebaked Anode / EAF Graphite Separation (0 flags)
- Zero direct-tagged rows found with unseparated aluminium/EAF terminology.

### 7.3 Wave-1 Standard Typo Regression Check (2 hits)
| Bot | File | Line | Typo | Excerpt |
|---|---|---:|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | 24 | `ISO 51902` | BND-023,A01-002,A2,Electrode composition (US10560987B2 - Rheinfelden Carbon) (Phase 01 AGENT01 verified),https://patents.google.com/patent/US10560987B2/en,Examples 1-3 and two comp |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | 21 | `ISO 51902` | RHEO-020,A01-002,A2,Electrode composition (US10560987B2 - Rheinfelden Carbon) (Phase 01 AGENT01 verified),https://patents.google.com/patent/US10560987B2/en,Examples 1-3 and two com |

---

## 8. Numerical Plausibility, Arithmetic & Unit Checks (18 flags)
| Bot | File | Row ID | Flag | Details |
|---|---|---|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-003` | `SOFTENING_POINT_OUTLIER` | softening_point_C=Coal tar: 15-20; Soft: 50-70; Medium: 70-90; Hard: 90-140 |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | `BND-007` | `SOFTENING_POINT_OUTLIER` | softening_point_C=Similar across all 8 pitches (~65-80 C) |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN105551569B#实施例5` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度相对国标提高13.77% (表1绝对值HTML缺省) |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN120794627A#对比例六` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度 / g/cm3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN120794627A#对比例四` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率 376.6 μΩ·m; 376.6 μΩ·m |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN120794627A#对比例四` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度 0.85 g/cm3; 0.85 g/cm3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#对比例1` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率/μΩ·m: 890 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#对比例2` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率/μΩ·m: 850 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#对比例3` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率/μΩ·m: 870 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#实施例1` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率/μΩ·m: 720; 电阻率1150μΩ·m |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#实施例2` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率1150μΩ·m; 电阻率600μΩ·m |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN122254887A#实施例3` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率1150μΩ·m; 电阻率600μΩ·m |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN103864048B#实施例1` | `RESISTIVITY_HIGH_OR_UNIT_CHECK` | measured_resistivity=电阻率达到500±50μΩm |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN106376121B#对比例1` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度（g/cmm<sup>3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN106376121B#实施例1` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度（g/cmm<sup>3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN106376121B#实施例2` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度（g/cmm<sup>3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN106376121B#实施例3` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度（g/cmm<sup>3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN106376121B#实施例4` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度（g/cmm<sup>3 |

---

## 9. Wave-1 Integrity & Sweep-2 Readiness

- **Wave-1 SHA-256 Integrity Check:** **PASS (ALL 5 UNTOUCHED)**
- **Reusable Audit Script:** `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-10-DATA-AUDIT/scripts/run_wave2_cross_audit.py`
- **Next Action:** Re-run with --sweep SWEEP_2_FINAL at 17:30-17:35 Tehran time once BOT-03, BOT-04, and BOT-01 Wave-2 recovery complete.
