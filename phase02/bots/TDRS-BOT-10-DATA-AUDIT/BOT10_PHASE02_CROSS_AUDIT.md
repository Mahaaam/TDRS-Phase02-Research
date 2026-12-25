# PROJECT TOMM Phase 02 — Cross-Bot Quality & Deduplication Audit (SWEEP_2_FINAL)

- **Auditor:** `TDRS-BOT-10-DATA-AUDIT`
- **Sweep:** `SWEEP_2_FINAL`
- **Timestamp (Tehran, UTC+3:30):** `2026-12-25 17:24:15 +03:30`
- **Scope:** Independent READ-ONLY audit of `TDRS-BOT-01-*` through `TDRS-BOT-09-*` against the Phase-01 465-document canonical registry (`BOT10_CORRECTED_REGISTRY.csv`, 472 rows -> 465 unique canonical records) and `06_EXPERIMENTAL_FORMULATIONS.csv` (297 rows).
- **Wave-1 Integrity Guard:** All 5 Wave-1 deliverables verified UNTOUCHED (exact SHA-256 match).

---

## 1. Executive Summary

- **Peer Bot Readiness:** **9/9** completed (01, 02, 03, 04, 05, 06, 07, 08, 09), **0/9** in progress (). Ready for Sweep 2 re-run at 17:30-17:35 Tehran time.
- **Total Duplicate / Overlap Records Logged (`BOT10_PHASE02_CROSS_DUPLICATES.csv`):** **653**
  - `CROSS_BOT`: **194**
  - `PATENT_FAMILY_OVERLAP`: **6**
  - `PHASE02_VS_PHASE01`: **346** (claimed-new overlaps: **12**; expected baseline enrichments: **116**; unflagged overlaps: **222**)
  - `DUPLICATE_FORMULATION`: **70**
  - `INTRA_BOT`: **37**
- **Schema & Structural Issues:** **1** findings.
- **Deprecated / Orphan Phase-01 ID Citations:** **5** deprecated duplicate-ID citations and **42** non-master/orphan ID citations.
- **URL / DOI / HTTP Status Flags:** **38** URL/HTTP flags, **0** malformed DOI flags, **0** year-range flags.
- **ISO 14428:2019 Hygiene:** **11** mentions across peer bots (**6** properly caveated, **5** requiring review).
- **Aluminium / Adjacent Hygiene:** **1** direct-tagged rows mentioning Hall-Heroult / prebaked anode / ramming paste / EAF graphite.
- **Wave-1 Standard Typos (`ASTM D3014`, `ISO 51902`):** **2** occurrences.
- **Numerical Plausibility Flags:** **30** flags.

---

## 2. Peer Bot Inventory & Readiness Matrix

| Bot | Status | CSV Files (Rows) | JSONL Files (Rows) | MD | PDFs | ZIPs | Size (MB) | Last Modified (Tehran) |
|---|---|---|---|---:|---:|---:|---:|---|
| `TDRS-BOT-01-PDF-RECOVERY` | **COMPLETED** | `BOT01_PDF_MANIFEST.csv` (211) | — | 1 | 102 | 54 | 1263.33 | 2026-12-25 16:56:13 +03:30 |
| `TDRS-BOT-02-CHINESE-PATENTS` | **COMPLETED** | `01_EXISTING_59_CN_PATENTS_AUDIT.csv` (59), `02_NEW_TARGETED_CN_PATENTS.csv` (42), `04_CHINESE_TERMINOLOGY_GLOSSARY.csv` (45), `BOT02_CHINESE_PATENT_EXAMPLES.csv` (421) | `BOT02_CHINESE_PATENT_EVIDENCE.jsonl` (421) | 1 | 0 | 0 | 16.25 | 2026-12-25 17:01:03 +03:30 |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | **COMPLETED** | `BOT03_INTERNATIONAL_PATENTS.csv` (52) | `BOT03_WORKED_EXAMPLES.jsonl` (136) | 1 | 0 | 0 | 0.23 | 2026-12-25 17:08:43 +03:30 |
| `TDRS-BOT-04-FORMULATION` | **COMPLETED** | `BOT04_FORMULATION_DATABASE.csv` (82), `BOT04_SUBSTITUTION_MATRIX.csv` (105) | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` (82) | 1 | 8 | 0 | 1.72 | 2026-12-25 17:21:12 +03:30 |
| `TDRS-BOT-05-PSD-BINDER` | **COMPLETED** | `BOT05_BINDER_DATABASE.csv` (42), `BOT05_PARTICLE_SIZE.csv` (58), `BOT05_RHEOLOGY.csv` (36) | — | 1 | 2 | 0 | 2.68 | 2026-12-25 16:58:43 +03:30 |
| `TDRS-BOT-06-LAB-STANDARDS` | **COMPLETED** | `BOT06_ACCEPTANCE_SPECS_MATRIX.csv` (266), `BOT06_LAB_BAKING_PROTOCOLS.csv` (8), `BOT06_LAB_METHODS.csv` (12), `BOT06_QC_EQUIPMENT.csv` (17), `BOT06_STANDARDS.csv` (39) | — | 1 | 0 | 0 | 0.16 | 2026-12-25 16:53:43 +03:30 |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | **COMPLETED** | `BOT07_EQUIPMENT_DATABASE.csv` (50), `BOT07_INDUSTRIAL_CASES.csv` (20), `BOT07_PRODUCTION_LINES.csv` (23) | — | 2 | 21 | 0 | 75.07 | 2026-12-25 16:57:05 +03:30 |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | **COMPLETED** | `01_FAILURE_CASES_MANUFACTURING.csv` (16), `02_FAILURE_CASES_FURNACE_OPERATION.csv` (24), `03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv` (8), `04_CORRECTIVE_ACTIONS.csv` (51), `05_SOURCE_AUDIT_AND_EVIDENCE.csv` (36), `BOT08_CORRECTIVE_ACTIONS.csv` (51), `BOT08_FAILURE_DATABASE.csv` (48) | — | 1 | 1 | 0 | 1.50 | 2026-12-25 16:54:48 +03:30 |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | **COMPLETED** | `BOT09_HISTORICAL_SOURCES.csv` (44) | `BOT09_TECHNICAL_FINDINGS.jsonl` (24) | 1 | 6 | 0 | 15.52 | 2026-12-25 16:57:46 +03:30 |

### Cross-File Consistency Checks
- BOT-04: CSV (82) vs JSONL (82) -> MATCH; unique row_id 82; substitution rows 105, unique matrix_id 105, series 15
- BOT-04: substitution rows referencing missing formulation row_id: 0
- BOT-02: CSV (421) vs JSONL (421) -> MATCH
- BOT-03: 52 patents, worked_example_count sum (136) vs JSONL rows (136) -> MATCH
- BOT-08: 01+02+03 (16+24+8=48) vs BOT08_FAILURE_DATABASE (48); 04_CORRECTIVE_ACTIONS (51) vs BOT08_CORRECTIVE_ACTIONS (51)

---

## 3. Cross-Bot Deduplication & Patent Family Overlap Summary

| Duplicate Scope | Count |
|---|---:|
| `CROSS_BOT` | 194 |
| `PATENT_FAMILY_OVERLAP` | 6 |
| `PHASE02_VS_PHASE01` | 346 |
| `DUPLICATE_FORMULATION` | 70 |
| `INTRA_BOT` | 37 |

### 3.1 HIGH-PRIORITY: Claimed-New Phase-02 Records Overlapping Phase-01 (12)
| dup_id | Match Method | Phase-02 Bot / File / ID | Phase-01 Canonical ID | Title / Key |
|---|---|---|---|---|
| `W2DUP-0278` | `EXACT_PATENT_NUMBER` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-US4534951A` | `A08-032` | Carbonaceous electrodes containing anthracite coal particles (US4534951A) |
| `W2DUP-0291` | `PATENT_BASE_FAMILY_MATCH` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-CN105590661B` | `A02-008` | Electrode paste and preparation method thereof (CN105590661B) |
| `W2DUP-0292` | `EXACT_PATENT_NUMBER` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-CN105655003A` | `A02-002` | Modified electrode paste and preparation method thereof (CN105655003A) |
| `W2DUP-0293` | `EXACT_PATENT_NUMBER` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-CN119008074A` | `A02-018` | Electrode paste and preparation method thereof (CN119008074A) |
| `W2DUP-0296` | `NORMALIZED_TITLE_AND_YEAR` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-WALKER-1966` | `A03-021` | Carbon bodies prepared from demineralized anthracite—A comparative study with delayed petr |
| `W2DUP-0297` | `NORMALIZED_URL` | `TDRS-BOT-04-FORMULATION` / `BOT04_FORMULATION_DATABASE.csv` / `BOT04-BAZHIN-2023` | `A05-011` | Substantiation of thermophysical action on electrode paste to obtain uniform structure of  |
| `W2DUP-0453` | `NORMALIZED_URL` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-006` | `A09-037` | Factors Affecting the Self-Baking Electrode Formation in Ore-Smelting Furnaces: Part 1 |
| `W2DUP-0454` | `NORMALIZED_URL` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-007` | `A04-062` | Analysis of Hard Breakage Accidents of Newly-Baked Electrodes in 25,000 kVA FeSi SAF (2500 |
| `W2DUP-0455` | `NORMALIZED_URL` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-008` | `A04-061` | Comprehensive Analysis of SAF Electrode Accident Causes (矿热炉发生电极事故的原因大全) |
| `W2DUP-0456` | `NORMALIZED_URL` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-009` | `A04-060` | Causes, Prevention and Treatment of CaC2 SAF Electrode Hard Breaks with Plant Case (附案例：电石 |
| `W2DUP-0457` | `EXACT_PATENT_NUMBER` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-010` | `A05-005` | Electrode Paste for Self-Baking Electrodes of Ferroalloy Furnaces (RU2529235C2) |
| `W2DUP-0458` | `NORMALIZED_URL` | `TDRS-BOT-08-FAILURE-ANALYSIS` / `05_SOURCE_AUDIT_AND_EVIDENCE.csv` / `WEB-012` | `A09-012` | Modelling paste flow and segregation in high performance Soderberg electrodes |

### 3.2 Cross-Bot Source & Patent Family Overlaps Across BOT-01..BOT-09 (199)
| dup_id | Scope | Method | Bot A (ID) | Bot B (ID) | Key / Title |
|---|---|---|---|---|---|
| `W2DUP-0001` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-050`) | `TDRS-BOT-05-PSD-BINDER` (`RHEO-014`) |  / academic.oup.com/imamat/article-abstract/43/1/83/655589 |
| `W2DUP-0002` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-044`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A03-044`) |  / confer.cz/metal/2023/download/4676-breakages-of-soderberg-electrodes-during-s |
| `W2DUP-0003` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A05-011`) | `TDRS-BOT-04-FORMULATION` (`BOT04-BAZHIN-2023`) |  / cyberleninka.ru/article/n/obosnovanie-termofizicheskogo-vozdeystviya-na-elekt |
| `W2DUP-0004` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A05-017`) | `TDRS-BOT-05-PSD-BINDER` (`BND-039`) |  / cyberleninka.ru/article/n/perspektivy-proizvodstva-i-sovershenstvovaniya-potr |
| `W2DUP-0005` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A05-012`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-052`) |  / cyberleninka.ru/article/n/primenenie-antratsita-kak-napolnitelya-uglerodnoy-p |
| `W2DUP-0006` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A10-027`) | `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` (`line_21`) |  / eirichusa.com/fileadmin/user_upload/Eirich_Machines/Brochures/EIRICH/Industri |
| `W2DUP-0007` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-002`) | `TDRS-BOT-04-FORMULATION` (`A03-002`) |  / eprints.nmlindia.org/3172/1/105-111.PDF |
| `W2DUP-0008` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-001`) | `TDRS-BOT-04-FORMULATION` (`A03-001`) |  / eprints.nmlindia.org/6018/1/144-151.PDF |
| `W2DUP-0009` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A03-001`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A03-001`) |  / eprints.nmlindia.org/6018/1/144-151.PDF |
| `W2DUP-0010` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-04-FORMULATION` (`A03-001`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A03-001`) | Developments in the production of soderberg paste for electrodes in ferro alloy  |
| `W2DUP-0011` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A05-001`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-050`) |  / files.stroyinf.ru/Data/808/80852.pdf |
| `W2DUP-0012` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-05-PSD-BINDER` (`RHEO-016`) | `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` (`line_22`) | Hohl, B. (2016). Equipment Improvements on Existing Anode Paste Plants. ICSOBA 2 |
| `W2DUP-0013` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A04-001`) | `TDRS-BOT-04-FORMULATION` (`A04-F01`) |  / kygczz.com/CN/PDF/10.3969/j.issn.0253-6099.2013.05.034 |
| `W2DUP-0014` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-012`) | `TDRS-BOT-05-PSD-BINDER` (`RHEO-008`) |  / maths.ox.ac.uk/system/files/attachments/Lay_Report_Kamilova_Elkem_final.pdf |
| `W2DUP-0015` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-012`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`WEB-012`) |  / maths.ox.ac.uk/system/files/attachments/Lay_Report_Kamilova_Elkem_final.pdf |
| `W2DUP-0016` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-05-PSD-BINDER` (`RHEO-008`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`WEB-012`) | Kamilova, A. (Oxford EPSRC CDT / Elkem). Modelling paste flow and segregation in |
| `W2DUP-0017` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A07-001`) | `TDRS-BOT-08-FAILURE-ANALYSIS` (`A07-001`) |  / mdpi.com/2075-4701/11/1/5/pdf |
| `W2DUP-0018` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A09-034`) | `TDRS-BOT-05-PSD-BINDER` (`BND-015`) |  / mdpi.com/2227-9717/15/1/8 |
| `W2DUP-0019` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-003`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-003`) |  / patents.google.com/patent/CN102290141A/zh |
| `W2DUP-0020` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-003`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-027`) |  / patents.google.com/patent/CN102290141A/zh |
| `W2DUP-0021` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-003`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-027`) | Method for producing closed paste with waste carbon anode green blocks / patents |
| `W2DUP-0022` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-004`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-004`) |  / patents.google.com/patent/CN102951914A/zh |
| `W2DUP-0023` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-004`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-028`) |  / patents.google.com/patent/CN102951914A/zh |
| `W2DUP-0024` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-004`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-028`) | Electrode paste produced with industrial waste carbon material and preparation m |
| `W2DUP-0025` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-005`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-005`) |  / patents.google.com/patent/CN102956281A/zh |
| `W2DUP-0026` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-005`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-029`) |  / patents.google.com/patent/CN102956281A/zh |
| `W2DUP-0027` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-005`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-029`) | Electrode paste and production method thereof / patents.google.com/patent/CN1029 |
| `W2DUP-0028` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-001`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-001`) |  / patents.google.com/patent/CN103796366A/zh |
| `W2DUP-0029` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-006`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-006`) |  / patents.google.com/patent/CN103832992A/zh |
| `W2DUP-0030` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-006`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-030`) |  / patents.google.com/patent/CN103832992A/zh |
| `W2DUP-0031` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-006`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-030`) | Electrode paste and preparation method thereof / patents.google.com/patent/CN103 |
| `W2DUP-0032` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-007`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-007`) |  / patents.google.com/patent/CN105390211B/zh |
| `W2DUP-0033` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-007`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-031`) |  / patents.google.com/patent/CN105390211B/zh |
| `W2DUP-0034` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-007`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-031`) | Production technology of high-strength electrode paste / patents.google.com/pate |
| `W2DUP-0035` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-028`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-043`) | Common electrode material in smelting field and preparation method thereof / pat |
| `W2DUP-0036` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-042`) | `TDRS-BOT-04-FORMULATION` (`A02-042`) | Conductive material for smelting industry (closed-furnace electrode paste) and p |
| `W2DUP-0037` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-042`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-047`) | Conductive material for smelting industry (closed-furnace electrode paste) and p |
| `W2DUP-0038` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-04-FORMULATION` (`A02-042`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-047`) | Conductive material for smelting industry and preparation method (CN105551569B)  |
| `W2DUP-0039` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-008`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-008`) |  / patents.google.com/patent/CN105590661A/zh |
| `W2DUP-0040` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-008`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-032`) |  / patents.google.com/patent/CN105590661A/zh |
| `W2DUP-0041` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-008`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-032`) | Electrode paste and manufacturing method thereof / patents.google.com/patent/CN1 |
| `W2DUP-0042` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-033`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-045`) | Industrial conductive material and preparation method thereof / patents.google.c |
| `W2DUP-0043` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-002`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-002`) |  / patents.google.com/patent/CN105655003A/zh |
| `W2DUP-0044` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-002`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-026`) |  / patents.google.com/patent/CN105655003A/zh |
| `W2DUP-0045` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-002`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-026`) | Modified electrode paste and preparation method thereof / patents.google.com/pat |
| `W2DUP-0046` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-051`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-051`) |  / patents.google.com/patent/CN106281392B/zh |
| `W2DUP-0047` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-010`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-034`) | A kind of electrode confinement paste and preparation method thereof / patents.g |
| `W2DUP-0048` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-059`) | `TDRS-BOT-05-PSD-BINDER` (`PSD-049`) | High-power carbon electrode for submerged arc furnace and preparation method the |
| `W2DUP-0049` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-049`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-049`) |  / patents.google.com/patent/CN107709231B/zh |
| `W2DUP-0050` | `CROSS_BOT` | `NORMALIZED_URL` | `TDRS-BOT-01-PDF-RECOVERY` (`A02-053`) | `TDRS-BOT-02-CHINESE-PATENTS` (`A02-053`) |  / patents.google.com/patent/CN108592641B/zh |

### 3.3 Intra-Bot Duplicates (37)
- `TDRS-BOT-01-PDF-RECOVERY` / `BOT01_PDF_MANIFEST.csv` — `EXACT_PDF_SHA256`: **4** duplicate pairs
- `TDRS-BOT-06-LAB-STANDARDS` / `BOT06_QC_EQUIPMENT.csv` — `DUPLICATE_URL_IN_FILE`: **3** duplicate pairs
- `TDRS-BOT-06-LAB-STANDARDS` / `BOT06_STANDARDS.csv` — `DUPLICATE_URL_IN_FILE`: **2** duplicate pairs
- `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` / `BOT07_PRODUCTION_LINES.csv` — `DUPLICATE_URL_IN_FILE`: **3** duplicate pairs
- `TDRS-BOT-08-FAILURE-ANALYSIS` / `BOT08_CORRECTIVE_ACTIONS.csv` — `DUPLICATE_ROW_ID`: **4** duplicate pairs
- `TDRS-BOT-09-HISTORICAL-RESEARCH` / `BOT09_TECHNICAL_FINDINGS.jsonl` — `DUPLICATE_URL_IN_FILE`: **21** duplicate pairs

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

### 4.3 Orphan / Non-Master Phase-01 ID Citations (42)
| Bot | File | Row ID | Cited ID | Wave-1 Recovered Canonical ID | Kind |
|---|---|---|---|---|---|
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-050` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-051` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-054` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-055` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-056` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-057` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-058` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-069` | `A03-003` | `A09-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-080` | `A07-F009` | `A07-019` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-090` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-091` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-092` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-093` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-050` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-051` | `A08-F004` | `A08-004` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-054` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-055` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-056` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-057` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-058` | `A04-F01` | `A04-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-069` | `A03-003` | `A09-001` | `WAVE1_RECOVERED_FORMULATION_ID` |
| `TDRS-BOT-04-FORMULATION` | `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | `B04-080` | `A07-F009` | `A07-019` | `WAVE1_RECOVERED_FORMULATION_ID` |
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

---

## 5. URL, DOI & HTTP Status Audit

- **URL / HTTP Status Flags:** 38
- **Malformed DOI Flags:** 0
- **Out-of-Range Year Flags:** 0

| Bot | Issue Type | Count |
|---|---|---:|
| `TDRS-BOT-01-PDF-RECOVERY` | `PDF_RECOVERY_FAILED` | 22 |
| `TDRS-BOT-04-FORMULATION` | `NON_HTTP_URL` | 1 |
| `TDRS-BOT-05-PSD-BINDER` | `NON_HTTP_URL` | 10 |
| `TDRS-BOT-05-PSD-BINDER` | `WHITESPACE_IN_URL` | 2 |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `NON_200_HTTP_STATUS` | 3 |

**Sample Non-BOT-01 URL/HTTP Flags (up to 25):**
| Bot | File | Row ID | Column | Issue | Value |
|---|---|---|---|---|---|
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-069` | `source_url` | `NON_HTTP_URL` | `NR (baseline A03-003)` |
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

- **BOT-02 (421 rows):** `basis_type` = `{"total_paste_100pct": 196, "parts_by_weight_raw": 138, "dry_aggregate_100_plus_binder": 13, "unclear_in_source": 74}`; baked props missing `baking_conditions`: **42**.
- **BOT-03 (136 rows):** `composition_basis` = `{"total_paste_wt_pct": 89, "not_stated": 23, "dry_aggregate_wt_pct": 8, "parts_by_weight": 16}`.
- **BOT-05 (42 binder / 58 PSD / 36 rheology rows):** `binder_basis` = `{"Total paste wt%": 14, "Total paste wt% (57% ECA + 43% CPC dry aggregate)": 1, "TMA raw-material characterization": 1, "Binder blend": 1, "55:45 ECA:CPC aggregate": 1, "Total mix wt%": 2, "Pitch composition": 1, "Interface study": 2, "Pure pitch rheology": 1, "Reported in source": 14, "Pure pitch specification": 1, "Direct anthracite-pitch contact": 1, "Sessile-drop interface": 1, "Powder-bed spreading": 1}`; SP missing method: **0**; CV missing method: **1**; PSD binder_wt_pct without explicit basis label: **35**.
- **BOT-04 (82 formulation rows):** `aggregate_reporting_basis` = `{"wt%_dry_aggregate": 41, "proprietary_undisclosed": 13, "wt%_total_paste_only": 16, "parts_by_weight": 8, "NR": 2, "parts_per_100_dry_aggregate": 2}`; `total_paste_reporting_basis` = `{"NR": 42, "NR (33% pitch basis not explicitly stated as total vs over-100 dry)": 5, "proprietary_undisclosed": 8, "wt%_total_paste": 16, "NR (Pitch A sweep 20-24%)": 5, "parts_by_weight": 4, "dry_aggregate_plus_extra_binder": 2}`; `study_type` = `{"direct_soderberg": 63, "adjacent_transfer": 19}`; rows with baked properties but missing/NR `baking_procedure`: **0**.
- **BOT-04 substitution matrix (105 pairs):** `reporting_basis` = `{"wt%_dry_aggregate": 62, "proprietary_vs_dry_aggregate": 8, "proprietary_undisclosed": 23, "wt%_total_paste": 4, "parts_by_weight": 8}`; mixed-basis pairs (`proprietary_vs_dry_aggregate`): **8**; `study_type` = `{"direct_soderberg": 58, "adjacent_transfer": 47}`; baking temps = `{"Industrial QC": 1, "Industrial cathode baking": 12, "Industrial prebaked carbon electrode": 5, "Baked Soderberg": 4, "2850 C (graphitized, unimpregnated)": 10, "2850 C (graphitized, pitch-impregnated)": 20, "1000 C": 32, "1200 C": 3, "900 C": 14, "Commercial QC": 4}`; units = `{"uOhm*m": 21, "MPa": 11, "GPa": 3, "W/(m*K)": 3, "1e-6 /K": 1, "g/cm3": 20, "%": 13, "kg/cm2": 12, "1e-6 /C": 6, "psi": 13, "index": 2}`.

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

### 7.2 Aluminium Hall-Heroult / Prebaked Anode / EAF Graphite Separation (1 flags)
| Bot | File | Row ID | Assigned Classification | Matched Term | Title |
|---|---|---|---|---|---|
| `TDRS-BOT-04-FORMULATION` | `BOT04_FORMULATION_DATABASE.csv` | `B04-078` | `direct_soderberg` | `Prebaked` | Electrode paste and preparation method thereof (CN119008074A) |

### 7.3 Wave-1 Standard Typo Regression Check (2 hits)
| Bot | File | Line | Typo | Excerpt |
|---|---|---:|---|---|
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_BINDER_DATABASE.csv` | 24 | `ISO 51902` | BND-023,A01-002,A2,Electrode composition (US10560987B2 - Rheinfelden Carbon) (Phase 01 AGENT01 verified),https://patents.google.com/patent/US10560987B2/en,Examples 1-3 and two comp |
| `TDRS-BOT-05-PSD-BINDER` | `BOT05_RHEOLOGY.csv` | 21 | `ISO 51902` | RHEO-020,A01-002,A2,Electrode composition (US10560987B2 - Rheinfelden Carbon) (Phase 01 AGENT01 verified),https://patents.google.com/patent/US10560987B2/en,Examples 1-3 and two com |

---

## 8. Numerical Plausibility, Arithmetic & Unit Checks (30 flags)
| Bot | File | Row ID | Flag | Details |
|---|---|---|---|---|
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-020` | `SUBSTITUTION_RANGE_OR_NONNUMERIC_VALUE` | baseline=25-35 test=51 delta=NR (range/qualitative; derived delta not computed) |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-055` | `SUBSTITUTION_RANGE_OR_NONNUMERIC_VALUE` | baseline=180-210 test=250-280 delta=NR (range/qualitative; derived delta not computed) |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-056` | `SUBSTITUTION_RANGE_OR_NONNUMERIC_VALUE` | baseline=40-45 test=75-80 delta=NR (range/qualitative; derived delta not computed) |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-057` | `SUBSTITUTION_RANGE_OR_NONNUMERIC_VALUE` | baseline=85-90 test=80-85 delta=NR (range/qualitative; derived delta not computed) |
| `TDRS-BOT-04-FORMULATION` | `BOT04_SUBSTITUTION_MATRIX.csv` | `SUB-092` | `SUBSTITUTION_RANGE_OR_NONNUMERIC_VALUE` | baseline=85-90 test=65-70 delta=NR (range/qualitative; derived delta not computed) |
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
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN102051060B#实施例1` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度提高了3.5 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN102051060B#实施例2` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度提高了5.5 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN102051060B#实施例3` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度提高了4.8 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN102051060B#实施例4` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=体积密度提高了7.3 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN105074970B#主配方/工艺实例` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=表观密度可特别地为0.05 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN114457383B#实施例三` | `DENSITY_OUTLIER_OR_UNIT_CHECK` | density=表观密度降低11 |
| `TDRS-BOT-02-CHINESE-PATENTS` | `BOT02_CHINESE_PATENT_EXAMPLES.csv` | `CN117263706B#对比例2` | `COMPRESSIVE_STRENGTH_HIGH_OR_UNIT_CHECK` | compressive_strength=抗压强度参考JB/T 8133.8 |

---

## 9. Wave-1 Integrity & Sweep-2 Readiness

- **Wave-1 SHA-256 Integrity Check:** **PASS (ALL 5 UNTOUCHED)**
- **Reusable Audit Script:** `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-10-DATA-AUDIT/scripts/run_wave2_cross_audit.py`
- **Sweep status:** FINAL Sweep 2 over all peer outputs present at run time.

---

## 10. SWEEP_2_FINAL — Manual Adjudication & Delta vs Sweep 1

- **Sweep 2 timestamp:** 2026-12-25 17:24:15 +03:30 (Tehran). **Peer readiness: 9/9 COMPLETED** (BOT-03 finished 17:08, BOT-04 finished 17:20–17:21, BOT-09 wave-2 finished 16:57:46).
- **Peer files updated since Sweep 1 (16:57):** BOT-02 (examples 288 → 421 rows; new targeted CN patents 12 → 42), BOT-03 (patents 25 → 52; worked examples 69 → 136), BOT-04 (new: 82 formulation rows CSV + 82 JSONL mirror + 105 substitution pairs), BOT-05 (binder 35 → 42, PSD 50 → 58, rheology 30 → 36), BOT-07 (summary MD only), BOT-09 (sources 40 → 44; findings 14 → 24). BOT-01, BOT-06, BOT-08 unchanged since 16:57.
- **Script extension:** `scripts/run_wave2_cross_audit.py` now treats `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` as a 1:1 mirror of the CSV and excludes `BOT04_SUBSTITUTION_MATRIX.csv` from source-level matching; collapses BOT-04 formulation rows to one entity per `source_id`; reads patent numbers embedded in `BOT04-*` source IDs; treats `BOT04-*` IDs, BOT-02 `wave2_new_*` cohorts and BOT-08 `new_web*` origins as claimed-new; adds BOT-04 consistency, reporting-basis, substitution-arithmetic and adjacency checks, and BOT-04 vs Phase-01 formulation re-extraction matching.

### 10.1 Delta vs Sweep 1

| Metric | Sweep 1 (16:57) | Sweep 2 FINAL (17:24) |
|---|---:|---:|
| Total duplicate/overlap rows | 505 | **653** |
| CROSS_BOT | 132 | **194** |
| PATENT_FAMILY_OVERLAP | 1 | **6** |
| PHASE02_VS_PHASE01 | 303 | **346** |
| DUPLICATE_FORMULATION | 41 | **70** |
| INTRA_BOT | 28 | **37** |
| Claimed-new overlaps with Phase-01 | 0 | **12** |
| Numerical flags | 18 | **30** |

### 10.2 Claimed-New Records That Duplicate Phase-01 (12) — HIGH PRIORITY
- **BOT-04 (6):** `BOT04-US4534951A` → `A08-032` (US4534951A; adjacent graphite-electrode study, 12 rows); `BOT04-CN105590661B` → `A02-008` (granted B vs baseline A publication = same CN105590661 family); `BOT04-CN105655003A` → `A02-002`; `BOT04-CN119008074A` → `A02-018`; `BOT04-WALKER-1966` → `A03-021` (adjacent, demineralized anthracite carbon bodies); `BOT04-BAZHIN-2023` → `A05-011`. BOT-04 assigned new `BOT04-*` IDs without flagging baseline presence; remap to the Phase-01 canonical IDs.
- **BOT-08 (6):** `WEB-006` → `A09-037`, `WEB-007` → `A04-062`, `WEB-008` → `A04-061`, `WEB-009` → `A04-060`, `WEB-010` → `A05-005` (RU2529235C2), `WEB-012` → `A09-012` (Kamilova/Elkem). These are labelled `new_web_search*` in `05_SOURCE_AUDIT_AND_EVIDENCE.csv` but already exist in Phase-01.
- BOT-02 new CN patents (42) and BOT-03 `new_family` patents (35) and BOT-09 `net_new` sources: **0** claimed-new overlaps with Phase-01 detected.

### 10.3 BOT-04 Formulation Audit
- 82 formulation rows (CSV = JSONL, 82 unique `row_id`), 24 sources; 105 substitution pairs, 105 unique `matrix_id`, 15 series, 0 dangling `baseline_row_id`/`test_row_id` references.
- `study_type`: 63 `direct_soderberg` / 19 `adjacent_transfer` formulation rows; substitution pairs 58 direct / 47 adjacent. Adjacent rows = `BOT04-US4534951A` (12, extruded/graphitized 2850 °C graphite electrodes), `BOT04-PIROGOV-2006` cathode/carbon-electrode series (6), `BOT04-WALKER-1966` (1). Adjacent substitution pairs: US4534951A 30, Pirogov 17. Keep these separated from direct SAF paste statistics.
- Non-registry `source_id`s used by BOT-04: `A04-F01` → `A04-001`, `A08-F004` → `A08-004`, `A07-F009` → `A07-019`, `A03-003` → `A09-001` (Wave-1 recovered formulation/orphan IDs); `A07-BULLON-2007` is a custom alias that resolves by URL to `A03-036` (Bullón & Pérez 2007).
- Duplicate formulation re-extractions vs Phase-01 `06_EXPERIMENTAL_FORMULATIONS.csv`: **19** BOT-04 sources (15 by source ID, 4 by patent number) — do not double-count.
- Reporting basis: `aggregate_reporting_basis` = 41 dry aggregate wt%, 16 total-paste-only wt%, 13 proprietary, 8 parts by weight, 2 phr (parts per 100 dry aggregate), 2 NR; `total_paste_reporting_basis` = 42 NR, 16 total paste wt%, 8 proprietary, 10 NR-with-caveat (basis not stated), 4 parts by weight, 2 dry-aggregate-plus-extra-binder. Bases are kept in separate columns (good separation), but the total-paste basis is unreported for ~52/82 rows.
- Substitution matrix: 8 pairs (`SUB-053..057` A03-001, `SUB-068..070` A03-002) are labelled `proprietary_vs_dry_aggregate` — mixed-basis comparisons; do not treat their deltas as like-for-like. 30/105 adjacent pairs are graphitized at 2850 °C; compare only within the same baking regime.
- Arithmetic: 100/105 derived deltas verified; 5 pairs (`SUB-020`, `SUB-055`, `SUB-056`, `SUB-057`, `SUB-092`) use range values with `derived_delta_abs = NR` (acceptable, flagged for transparency). 0 delta/direction mismatches.
- Aluminium flag `B04-078` (CN119008074A, "Prebaked Anode Slotting Powder"): **false positive** — slotting powder is a recycled aggregate ingredient; the row is tested per YB/T 4448-2014 (self-baking electrode paste). Classification `direct_soderberg` is acceptable.

### 10.4 ISO 14428:2019 — Final Adjudication (11 mentions)
- Correctly caveated as aluminium ramming paste / adjacent: BOT-05 `BOT05_RHEOLOGY.csv:20` (RHEO-019, `C_ADJACENT_TRANSFER`); BOT-06 `BOT06_STANDARDS.csv:23`, `BOT06_LAB_METHODS.csv:10`, `BOT06_LAB_BAKING_PROTOCOLS.csv:9` (`ALUMINIUM_RAMMING_PASTE_ONLY`), `BOT06_SUMMARY.md:20-21` (explicit correction).
- `BOT06_SUMMARY.md:11` and `:19` were auto-flagged REVIEW but are **benign** (inventory listing and the correction heading).
- **Confirmed misapplications (still present in final outputs):** `BOT07_EQUIPMENT_DATABASE.csv:33` (R&D Carbon BF12 "Laboratory Soderberg paste baking & QC testing (ISO 14428 / standard protocols)") and BOT-09 `BOT09_TECHNICAL_FINDINGS.jsonl:11` (`BOT09-TF-011`) + `BOT09_TECHNICAL_SYNTHESIS.md:30` (lists ISO 14428 among "standardized ... baking protocols" for Soderberg paste QC). ISO 14428:2019 covers cold/tepid ramming pastes for aluminium production only → reclassify as `C_ADJACENT_TRANSFER`.
- BOT-04: no ISO 14428 mentions.

### 10.5 Other Final Notes
- Standard typo `ISO 51902` (→ `DIN 51902`) persists in BOT-05 `BND-023` and `RHEO-020`.
- Orphan/non-master Phase-01 ID citations: 42 row-level hits = 20 unique (bot, ID) pairs (BOT-04 4 distinct IDs, counted across CSV/JSONL/substitution rows; BOT-05 16). The 5 BOT-05 `A09-00x/026` IDs resolve through `14_DUPLICATE_REGISTER.csv` (e.g., `A09-006` → `A07-023` → `A03-015`).
- Intra-bot: BOT-09 findings JSONL reuses URLs across 21 finding pairs (expected: multiple findings per source); BOT-01 4 exact-SHA PDF pairs are the Wave-1 deprecated duplicate IDs (A07-023/A03-015, A08-001/A03-001, A08-031/A07-025, A09-048/A07-002); BOT-08 `action_id`/`case_id` repeats in corrective actions (4).
- Numerical flags: 25 in BOT-02 (mostly threshold artifacts: resistivity 370–1150 μΩ·m plausible for paste specs, relative density-change phrases, unstripped HTML `<sup>` in CN106376121B density — the HTML artifact is a real cleanup item), 5 BOT-04 range pairs, 2 BOT-05 softening-point strings parsed from multi-grade text (false positives).
- **Integrity:** all 5 Wave-1 files match their SHA-256; no peer directory or `/workspace/TDRS_EMERGENCY_RESEARCH/` file modified by this audit.
