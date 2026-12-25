# GPT Review Guide — PROJECT TOMM TDRS Phase 01 & Phase 02

This guide is written for ChatGPT / GPT so it can open, read, and audit every uploaded text report directly from public raw GitHub URLs. No login is required: the repository is **public**.

- Repository: https://github.com/Mahaaam/TDRS-Phase02-Research
- Branch: `main`
- Raw base URL: `https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/`
- This guide: https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/GPT_REVIEW_GUIDE.md
- README: https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/README.md

Binary PDFs and ZIP archives are **not** stored in this repository. Their filenames, disk paths, and sizes are inventoried in section 8. The unpacked UTF-8 reports, tables, and extracted text **are** in the repository.

## 1. What was published

| Location in repo | Contents | Files |
|---|---|---:|
| `phase01/` | All 19 Phase-01 deliverables (CSV, JSONL, MD, JSON) | 19 |
| `phase02/master/` | All 12 Phase-02 MASTER consolidation files | 12 |
| `phase02/bots/` | Every UTF-8 .csv, .jsonl, .md, .json, and .txt inside the 10 bot directories, including BOT-02 raw_cache JSON/MD extracts, BOT-03 patent notes, BOT-07 extracted PDF text, and checkpoints | 289 |
| repo root | `README.md`, `GPT_REVIEW_GUIDE.md` | 2 |

Total uploaded text/data deliverables: **320**, plus the two root guides = **322** files once the guides are committed.

Not uploaded: Phase-01 build_deliverables.py; 22 bot .py helper scripts; 140 .pdf; 46 .zip; 8 split parts (.part01/.part02); 89 BOT-02 raw_cache/html pages; 1 .doc.

**Byte-fidelity note.** GitHub contents API stored 30 CSV files after removing a UTF-8 BOM and/or converting CRLF line endings to LF. Textual content and row counts are unchanged, but SHA-256 values in the manifest files refer to the original on-disk bytes, so a hash of the GitHub copy of those CSVs can differ. 290 of the 320 uploaded files are byte-identical to the originals.

## 2. Phase-02 MASTER files (start here)

Counts below were re-counted from the files (CSV data rows exclude the header; JSONL counts non-empty lines) and match MASTER_BOT_STATUS.json.

| File | Verified rows / role | Raw URL |
|---|---|---|
| `phase02/master/MASTER_SOURCE_REGISTRY.csv` | 681 source rows (472 audited Phase-01 rows = 465 canonical unique documents + 209 net-new Phase-02 sources) | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.csv |
| `phase02/master/MASTER_SOURCE_REGISTRY.jsonl` | 681 JSONL records, same registry | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.jsonl |
| `phase02/master/MASTER_FORMULATION_DATABASE.csv` | 639 formulation rows (421 BOT-02 + 136 BOT-03 + 82 BOT-04) | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_FORMULATION_DATABASE.csv |
| `phase02/master/MASTER_EXPERIMENTAL_RESULTS.csv` | 289 rows (105 BOT-04 substitution pairs + 136 BOT-05 PSD/binder/rheology + 48 BOT-08 failure cases) | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EXPERIMENTAL_RESULTS.csv |
| `phase02/master/MASTER_PDF_MANIFEST.csv` | 211 manifest rows covering 185 unique validated PDFs | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_PDF_MANIFEST.csv |
| `phase02/master/MASTER_EQUIPMENT_DATABASE.csv` | 67 rows (50 BOT-07 equipment + 17 BOT-06 QC instruments) | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EQUIPMENT_DATABASE.csv |
| `phase02/master/MASTER_LABORATORY_METHODS.csv` | 20 rows (12 lab methods + 8 baking protocols) | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_LABORATORY_METHODS.csv |
| `phase02/master/MASTER_STANDARDS.csv` | 39 standards | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_STANDARDS.csv |
| `phase02/master/MASTER_DUPLICATE_REGISTER.csv` | 749 audited duplicate/overlap rows (96 Phase-01 + 653 Phase-02); zero silent deletions | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_DUPLICATE_REGISTER.csv |
| `phase02/master/MASTER_REMAINING_GAPS.md` | Access gaps, reporting-basis gaps, standard corrections | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_REMAINING_GAPS.md |
| `phase02/master/MASTER_BOT_STATUS.json` | Consolidation status and bot summaries, 2026-12-25 17:28:16 +03:30 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_BOT_STATUS.json |
| `phase02/master/MANIFEST_SHA256.json` | SHA-256 manifest of Phase-02 deliverables | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MANIFEST_SHA256.json |

## 3. Phase-01 files

| File | Verified rows | Raw URL |
|---|---|---|
| `phase01/01_MASTER_SOURCE_REGISTRY.csv` | 472 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/01_MASTER_SOURCE_REGISTRY.csv |
| `phase01/02_MASTER_SOURCE_REGISTRY.jsonl` | 472 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/02_MASTER_SOURCE_REGISTRY.jsonl |
| `phase01/03_DIRECT_MANUFACTURING.csv` | 139 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/03_DIRECT_MANUFACTURING.csv |
| `phase01/04_DIRECT_PERFORMANCE.csv` | 121 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/04_DIRECT_PERFORMANCE.csv |
| `phase01/05_PATENT_FAMILIES.csv` | 120 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/05_PATENT_FAMILIES.csv |
| `phase01/06_EXPERIMENTAL_FORMULATIONS.csv` | 297 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/06_EXPERIMENTAL_FORMULATIONS.csv |
| `phase01/07_THESES_AND_DISSERTATIONS.csv` | 34 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/07_THESES_AND_DISSERTATIONS.csv |
| `phase01/08_INDUSTRIAL_CONFERENCE_PAPERS.csv` | 65 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/08_INDUSTRIAL_CONFERENCE_PAPERS.csv |
| `phase01/09_MATERIAL_SCIENCE.csv` | 99 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/09_MATERIAL_SCIENCE.csv |
| `phase01/10_BINDER_AND_RHEOLOGY.csv` | 180 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/10_BINDER_AND_RHEOLOGY.csv |
| `phase01/11_MANUFACTURERS_AND_EQUIPMENT.csv` | 97 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/11_MANUFACTURERS_AND_EQUIPMENT.csv |
| `phase01/12_DIRECT_PDF_LINKS.csv` | 159 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/12_DIRECT_PDF_LINKS.csv |
| `phase01/13_UNCERTAIN_SOURCES.csv` | 5 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/13_UNCERTAIN_SOURCES.csv |
| `phase01/14_DUPLICATE_REGISTER.csv` | 57 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/14_DUPLICATE_REGISTER.csv |
| `phase01/15_RESEARCH_GAPS.md` | narrative | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/15_RESEARCH_GAPS.md |
| `phase01/16_TECHNICAL_FINDINGS.md` | narrative | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/16_TECHNICAL_FINDINGS.md |
| `phase01/17_AGENT_STATUS.json` | status | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/17_AGENT_STATUS.json |
| `phase01/18_CHECKPOINTS.json` | checkpoints | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/18_CHECKPOINTS.json |
| `phase01/19_MANIFEST_SHA256.json` | hashes | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/19_MANIFEST_SHA256.json |

The Phase-01 baseline directory on disk was not modified by this publication step.

## 4. Bot deliverables and verified counts

Narrative counts come from MASTER_BOT_STATUS.json, MASTER_REMAINING_GAPS.md, and BOT-10 BOT10_PHASE02_CROSS_AUDIT.md section 10 (SWEEP_2_FINAL, 2026-12-25 17:24:15 +03:30). Row counts were independently recounted from the CSV/JSONL files.

### BOT-01 PDF recovery
- Status: WAVE2_COMPLETED. 211 manifest rows; 185 unique validated PDFs.
- Recovery: 137/159 = 86.2% of Phase-01 direct PDF URLs recovered, plus 24 new Phase-02 primary PDFs. 22 URLs remain blocked/unavailable and are logged, not invented.
- BOT-10 recorded 102 PDFs and 54 ZIPs inside the BOT-01 directory at audit time; the delivered unique-PDF set is 185.

### BOT-02 Chinese patents
- 59 baseline CN patents + 42 new targeted CN patents = 101 audited.
- 421 worked/comparative example rows in both BOT02_CHINESE_PATENT_EXAMPLES.csv and BOT02_CHINESE_PATENT_EVIDENCE.jsonl (up from 288 at Sweep 1).
- Glossary: 45 terminology rows.
- Reporting basis: 196 total_paste_100pct, 138 parts_by_weight_raw, 13 dry_aggregate_100_plus_binder, 74 unclear_in_source. 42 baked-property rows missing baking_conditions.
- Leftover HTML <sup> tags remain in CN106376121B density cells.

### BOT-03 international patents
- 52 non-Chinese patents (17 baseline/enriched + 35 marked new), 136 worked examples (up from 69).
- 52 patent note files under patents/.
- Composition basis: 89 total-paste wt%, 23 not stated, 8 dry-aggregate wt%, 16 parts by weight.
- India and South Africa yielded 0 publicly retrievable full-text domestic Soderberg paste patents with worked examples.

### BOT-04 formulation and substitution
- 24 verified sources; 82 formulation rows (CSV and JSONL match, 82 unique IDs): 63 direct_soderberg, 19 adjacent_transfer.
- 105 substitution pairs, 105 unique IDs, 15 series, 58 direct / 47 adjacent, 0 broken references.
- Arithmetic: 100/105 derived deltas verified; 5 range-only pairs (SUB-020, SUB-055, SUB-056, SUB-057, SUB-092) have derived_delta_abs = NR.
- 19 BOT-04 sources are formulation re-extractions of Phase-01 06_EXPERIMENTAL_FORMULATIONS.csv and must not be double-counted.

### BOT-05 PSD, binder, rheology
- 58 PSD rows, 42 binder rows, 36 rheology rows = 136.
- 35/58 PSD rows lack an explicit binder-basis label; 14/42 binder rows say Reported in source.
- ISO 51902 typo (should be DIN 51902) remains in BOT-05 BND-023 and RHEO-020. Master consolidation corrected this to DIN 51902.

### BOT-06 lab standards
- 39 standards, 266 acceptance-spec rows, 12 lab methods, 17 QC instruments, 8 baking protocols.
- Paywalled numeric tables for YB/T 4600-2018, YB/T 4448-2014, and proprietary Elkem ELSEP specs are left null, not invented.

### BOT-07 industrial equipment
- 50 equipment rows, 23 production lines, 20 industrial cases, 21 primary PDFs.
- ISO 14428:2019 is still misapplied as a Soderberg paste baking/QC standard in BOT07_EQUIPMENT_DATABASE.csv line 33.
- Extracted PDF text is under pdfs/txt/.

### BOT-08 failure analysis
- 48 failure cases (16 manufacturing/paste, 24 furnace operation, 8 coupled/ambiguous), 51 corrective actions, 36 sources.
- 4 duplicate action_id primary keys were flagged by BOT-10.
- Six records labelled new (WEB-006, WEB-007, WEB-008, WEB-009, WEB-010, WEB-012) already exist in Phase 01.

### BOT-09 historical research
- 44 sources, 24 technical findings.
- ISO 14428:2019 is still misapplied in BOT09_TECHNICAL_FINDINGS.jsonl line 11 and BOT09_TECHNICAL_SYNTHESIS.md line 30.

### BOT-10 data audit
- Sweep 2 final: 9/9 peer bots audited.
- 70/70 missing-ID evidence rows and 10/10 flagged IDs resolved.
- BOT10_PHASE02_CROSS_DUPLICATES.csv: 653 rows.
- BOT10_DUPLICATE_AUDIT.csv: 96 Phase-01 duplicate-audit rows.
- BOT10_CORRECTED_REGISTRY.csv: 472 rows.
- BOT10_EVIDENCE_MAPPING.csv: 70 rows.
- BOT10_UNRESOLVED_RECORDS.csv: 34 rows.

### Main bot files

| Bot | File | Raw URL |
|---|---|---|
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_PDF_MANIFEST.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_PDF_MANIFEST.csv |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/remote_download_results.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/remote_download_results.json |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/local_pdf_inventory.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/local_pdf_inventory.json |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/checkpoint.json |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/wave2_recovery_results.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/wave2_recovery_results.json |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/part01_items.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/part01_items.json |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_SUMMARY.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_SUMMARY.md |
| `TDRS-BOT-01-PDF-RECOVERY` | `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/BOT01_LARGE_SINGLE_PDFS.txt` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/BOT01_LARGE_SINGLE_PDFS.txt |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EVIDENCE.jsonl` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EVIDENCE.jsonl |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/01_EXISTING_59_CN_PATENTS_AUDIT.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/01_EXISTING_59_CN_PATENTS_AUDIT.csv |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/05_TECHNICAL_SYNTHESIS_CN_PATENTS.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/05_TECHNICAL_SYNTHESIS_CN_PATENTS.md |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/STATUS.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/STATUS.json |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/04_CHINESE_TERMINOLOGY_GLOSSARY.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/04_CHINESE_TERMINOLOGY_GLOSSARY.csv |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/checkpoint.json |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/02_NEW_TARGETED_CN_PATENTS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/02_NEW_TARGETED_CN_PATENTS.csv |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EXAMPLES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EXAMPLES.csv |
| `TDRS-BOT-02-CHINESE-PATENTS` | `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/MANIFEST_SHA256.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/MANIFEST_SHA256.json |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_INTERNATIONAL_PATENTS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_INTERNATIONAL_PATENTS.csv |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_WORKED_EXAMPLES.jsonl` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_WORKED_EXAMPLES.jsonl |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/checkpoint.json |
| `TDRS-BOT-03-INTERNATIONAL-PATENTS` | `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/00_INTERNATIONAL_PATENTS_SUMMARY.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/00_INTERNATIONAL_PATENTS_SUMMARY.md |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/STATUS.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/STATUS.json |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_EXPERIMENTAL_EVIDENCE.jsonl |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUBSTITUTION_MATRIX.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUBSTITUTION_MATRIX.csv |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_FORMULATION_DATABASE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_FORMULATION_DATABASE.csv |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/checkpoint.json |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUMMARY_REPORT.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUMMARY_REPORT.md |
| `TDRS-BOT-04-FORMULATION` | `phase02/bots/TDRS-BOT-04-FORMULATION/checkpoints/checkpoint_01_baseline.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/checkpoints/checkpoint_01_baseline.json |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_RHEOLOGY.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_RHEOLOGY.csv |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_BINDER_DATABASE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_BINDER_DATABASE.csv |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_PARTICLE_SIZE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_PARTICLE_SIZE.csv |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_TECHNICAL_SUMMARY.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_TECHNICAL_SUMMARY.md |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoint.json |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_final.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_final.json |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.json |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.md |
| `TDRS-BOT-05-PSD-BINDER` | `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_wave2_final.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_wave2_final.json |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_STANDARDS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_STANDARDS.csv |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_BAKING_PROTOCOLS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_BAKING_PROTOCOLS.csv |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_QC_EQUIPMENT.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_QC_EQUIPMENT.csv |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_SUMMARY.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_SUMMARY.md |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_METHODS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_METHODS.csv |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/checkpoint.json |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_ACCEPTANCE_SPECS_MATRIX.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_ACCEPTANCE_SPECS_MATRIX.csv |
| `TDRS-BOT-06-LAB-STANDARDS` | `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/MANIFEST_SHA256.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/MANIFEST_SHA256.json |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_PRODUCTION_LINES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_PRODUCTION_LINES.csv |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_EQUIPMENT_DATABASE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_EQUIPMENT_DATABASE.csv |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/EXECUTIVE_SUMMARY.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/EXECUTIVE_SUMMARY.md |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/checkpoint.json |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_INDUSTRIAL_CASES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_INDUSTRIAL_CASES.csv |
| `TDRS-BOT-07-INDUSTRIAL-EQUIPMENT` | `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/06_CLAIMS_VS_VERIFIED_MEASUREMENTS.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/06_CLAIMS_VS_VERIFIED_MEASUREMENTS.md |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_FAILURE_DATABASE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_FAILURE_DATABASE.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/05_SOURCE_AUDIT_AND_EVIDENCE.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/05_SOURCE_AUDIT_AND_EVIDENCE.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/02_FAILURE_CASES_FURNACE_OPERATION.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/02_FAILURE_CASES_FURNACE_OPERATION.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/06_FAILURE_ANALYSIS_SYNTHESIS.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/06_FAILURE_ANALYSIS_SYNTHESIS.md |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoint.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/01_FAILURE_CASES_MANUFACTURING.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/01_FAILURE_CASES_MANUFACTURING.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/04_CORRECTIVE_ACTIONS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/04_CORRECTIVE_ACTIONS.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/07_MANIFEST_SHA256.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/07_MANIFEST_SHA256.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_CORRECTIVE_ACTIONS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_CORRECTIVE_ACTIONS.csv |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_final.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_final.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_01.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_01.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_01.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_01.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_02.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_02.json |
| `TDRS-BOT-08-FAILURE-ANALYSIS` | `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_final.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_final.json |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_FINDINGS.jsonl` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_FINDINGS.jsonl |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_HISTORICAL_SOURCES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_HISTORICAL_SOURCES.csv |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/checkpoint.json |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/MANIFEST_SHA256.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/MANIFEST_SHA256.json |
| `TDRS-BOT-09-HISTORICAL-RESEARCH` | `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_SYNTHESIS.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_SYNTHESIS.md |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_QUALITY_REPORT.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_QUALITY_REPORT.md |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/AUDIT_SUMMARY.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/AUDIT_SUMMARY.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_DUPLICATES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_DUPLICATES.csv |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoint.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoint.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_DUPLICATE_AUDIT.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_DUPLICATE_AUDIT.csv |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/wave2_audit_summary.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/wave2_audit_summary.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_EVIDENCE_MAPPING.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_EVIDENCE_MAPPING.csv |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_UNRESOLVED_RECORDS.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_UNRESOLVED_RECORDS.csv |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_CORRECTED_REGISTRY.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_CORRECTED_REGISTRY.csv |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_AUDIT.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_AUDIT.md |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_FINAL.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_FINAL.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_02.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_02.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_01.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_01.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_wave2_audit_summary.json` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_wave2_audit_summary.json |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_AUDIT.md` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_AUDIT.md |
| `TDRS-BOT-10-DATA-AUDIT` | `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_DUPLICATES.csv` | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_DUPLICATES.csv |

BOT-03 patent notes are under phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/. BOT-02 cache extracts are under phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/. BOT-07 extracted texts are under phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/. The complete path index is section 9.

## 5. Duplicate and overlap accounting

BOT10_PHASE02_CROSS_DUPLICATES.csv has **653** rows:

- CROSS_BOT: 194
- PATENT_FAMILY_OVERLAP: 6
- PHASE02_VS_PHASE01: 346, of which 116 are expected baseline enrichments, 222 are unflagged overlaps, and 12 are marked-new records already in Phase 01
- DUPLICATE_FORMULATION: 70 re-extractions (BOT-02: 36, BOT-03: 15, BOT-04: 19). Do **not** double-count these against Phase 01.
- INTRA_BOT: 37, including 4 exact PDF SHA-256 duplicates in BOT-01 and 4 duplicate action_id keys in BOT-08

The 12 marked-new records already in Phase 01:

- BOT-04 (6): BOT04-US4534951A -> A08-032; BOT04-CN105590661B -> A02-008; BOT04-CN105655003A -> A02-002; BOT04-CN119008074A -> A02-018; BOT04-WALKER-1966 -> A03-021; BOT04-BAZHIN-2023 -> A05-011
- BOT-08 (6): WEB-006 -> A09-037; WEB-007 -> A04-062; WEB-008 -> A04-061; WEB-009 -> A04-060; WEB-010 -> A05-005; WEB-012 -> A09-012
- BOT-02, BOT-03, and BOT-09 claimed-new records: 0 overlaps with Phase 01

MASTER_DUPLICATE_REGISTER.csv preserves **749** audited rows = 96 Phase-01 + 653 Phase-02. There were zero silent deletions.

## 6. Scientific and QC rules GPT must respect

1. **ECA vs GCA vs CPC.** Direct 1:1 tests show electrically calcined anthracite (ECA) outperforming gas-calcined anthracite (GCA): higher compressive strength, lower electrical resistivity, lower ash. Example from BOT-04, CN120794627A, baked 1000 C: replacing ECA with GCA reduced compressive strength 31.2 -> 27.9 MPa, reduced bulk density 1.52 -> 1.46 g/cm3, raised ash 5.3 -> 9.6%, and raised resistivity 37.2 -> 38.5 uOhm.m.
2. **Standard CPC vs ECA is a trade-off, not a simple win.** Standard CPC can mean lower ash and lower segregation (Ferroatlantica / Bullon & Perez 2007: segregation 4.0% vs 9.4%) but higher baked resistivity and shrinkage, unless the CPC is densified or partially graphitized. Densified/graphitized CPC exceptions can match or outperform ordinary calcined anthracite.
3. **Industrial blends** typically put ECA in the coarse skeleton (about 1-20 mm) and CPC in the fines (about 0-4 mm).
4. **Keep adjacent studies separate.** BOT-04 adjacent rows include US4534951A graphite electrodes graphitized at 2850 C, Pirogov cathode/carbon-electrode series, and Walker 1966. Do not mix 2850 C graphitized results into 900-1000 C Soderberg baking statistics. Adjacent substitution pairs: 47 of 105.
5. **ISO 14428:2019** is aluminium cold/tepid ramming paste (C_ADJACENT_TRANSFER), not a direct ferroalloy Soderberg paste baking/QC standard. BOT-05 and BOT-06 caveat it correctly. It is still misapplied in BOT-07 BOT07_EQUIPMENT_DATABASE.csv line 33 and BOT-09 findings line 11 / synthesis line 30. Reclassify those citations as adjacent before treating them as Soderberg QC standards.
6. **Standard corrections.** ISO 51902 should be DIN 51902 (still wrong in BOT-05 BND-023 and RHEO-020; corrected in master tables). ASTM D3014 was corrected to ASTM D3104 in the Phase-01 audit. YB/T 5054-2015 is specimen preparation and lab baking, not an ECA raw-material specification. YB/T 5289-2017 is an elongation test method. GOST R 70859-2023 Table 1 Row 4 has a publisher unit typo: ohm-metre printed instead of microohm-metre for values 65-150.
7. **Reporting basis.** Do not compare dry-aggregate percentages with total-paste percentages or proprietary undisclosed bases as if they were the same. BOT-04 separates aggregate_reporting_basis and total_paste_reporting_basis, but total-paste basis is unreported/unclear on about 52/82 BOT-04 rows. Eight substitution pairs (SUB-053..057, SUB-068..070) are proprietary_vs_dry_aggregate and are not like-for-like. BOT-02 has 74/421 unclear basis. BOT-03 has 23/136 not_stated.
8. **Aluminium separation.** BOT-10 found aluminium/prebaked/ramming contamination clean across the bots. Flag B04-078 is a false positive: recycled prebaked-anode slotting powder tested to YB/T 4448-2014, classified direct_soderberg.
9. **Do not invent missing values.** Unreported fields are NR or null. Paywalled standards and 22 blocked PDF URLs stay gaps.
10. **Non-master Phase-01 IDs.** BOT-04 uses A04-F01 -> A04-001, A08-F004 -> A08-004, A07-F009 -> A07-019, A03-003 -> A09-001, and alias A07-BULLON-2007 -> A03-036. BOT-05 has additional non-master ID citations. Resolve through the duplicate registers before declaring a source missing.

## 7. Step-by-step review checklist for GPT

1. Open this guide and README.md from the raw URLs above.
2. Read phase02/master/MASTER_BOT_STATUS.json and phase02/master/MASTER_REMAINING_GAPS.md.
3. Read phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_AUDIT.md, especially section 10.
4. Count rows in each MASTER CSV/JSONL and compare with section 2 of this guide. A mismatch is a finding. BOM/CRLF normalization does not change row counts.
5. Check MASTER_SOURCE_REGISTRY.csv for 681 rows and confirm the Phase-01 contribution is the audited 472-row registry (465 canonical unique documents), not a silent drop.
6. Check MASTER_FORMULATION_DATABASE.csv = 639 = 421 + 136 + 82, and that dry-aggregate and total-paste bases are not mixed.
7. Check MASTER_EXPERIMENTAL_RESULTS.csv = 289 = 105 + 136 + 48.
8. Check MASTER_DUPLICATE_REGISTER.csv = 749 and that the 70 formulation re-extractions are marked so they are not double-counted.
9. Review BOT-04 substitution evidence for ECA/GCA/CPC, separating direct Soderberg rows from adjacent 2850 C or cathode rows, and excluding the 8 mixed-basis pairs from like-for-like deltas.
10. Search all bot files for ISO 14428 and confirm whether each mention is caveated as aluminium ramming paste. Flag BOT-07 line 33 and BOT-09 line 11 / synthesis line 30 if still uncaveated.
11. Search BOT-05 for ISO 51902 and confirm master tables use DIN 51902.
12. Read each bot synthesis listed in section 4 and compare its claims with the corresponding database rows.
13. Use section 9 to open any supporting file, including raw_cache extracts, patent notes, extracted PDF text, and checkpoints.
14. Do not treat ZIP/PDF binaries as present in the repo. Use section 8 only as an inventory of archives that remain on disk and are intended for a separate GitHub Release upload.
15. Report confirmed counts, contradictions, misclassified standards, basis errors, duplicate double-counting, and unresolved gaps. Do not fill NR/null values.

## 8. Binary ZIP inventory (on disk, not committed)

These archives were **not** uploaded into the git tree because they are binary. They are ready for a GitHub Releases upload.

| Role | Filename | Bytes | MiB | MB | Disk path |
|---|---|---:|---:|---:|---|
| Phase 01 research archive | `TDRS_SODERBERG_RESEARCH_EMERGENCY.zip` | 1686057 | 1.61 | 1.69 | `/workspace/TDRS_SODERBERG_RESEARCH_EMERGENCY.zip` |
| Phase 02 research archive | `TDRS_PARALLEL_RESEARCH_PHASE_02.zip` | 1587940 | 1.51 | 1.59 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_01A.zip` | 20910623 | 19.94 | 20.91 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_01A.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_01B.zip` | 9573054 | 9.13 | 9.57 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_01B.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_02.zip` | 20261651 | 19.32 | 20.26 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_02.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_03.zip` | 20239366 | 19.30 | 20.24 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_03.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_04.zip` | 20256199 | 19.32 | 20.26 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_04.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_05.zip` | 20332162 | 19.39 | 20.33 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_05.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_06.zip` | 20326012 | 19.38 | 20.33 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_06.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_07.zip` | 20326068 | 19.38 | 20.33 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_07.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_08.zip` | 20217764 | 19.28 | 20.22 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_08.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_09.zip` | 20312689 | 19.37 | 20.31 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_09.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_10.zip` | 20311517 | 19.37 | 20.31 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_10.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_11.zip` | 20201631 | 19.27 | 20.20 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_11.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_12.zip` | 20323611 | 19.38 | 20.32 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_12.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_13.zip` | 20332182 | 19.39 | 20.33 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_13.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_14.zip` | 20330931 | 19.39 | 20.33 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_14.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_PART_15.zip` | 11143257 | 10.63 | 11.14 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_15.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_OVERSIZED_LOUHI.zip` | 32911192 | 31.39 | 32.91 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_LOUHI.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_OVERSIZED_SKJELDESTAD.zip` | 29407199 | 28.04 | 29.41 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_SKJELDESTAD.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_01.zip` | 5759143 | 5.49 | 5.76 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_01.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_02.zip` | 12282319 | 11.71 | 12.28 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_02.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_03.zip` | 18608290 | 17.75 | 18.61 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_03.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_04.zip` | 9573091 | 9.13 | 9.57 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_04.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_05.zip` | 16156186 | 15.41 | 16.16 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_05.zip` |
| Non-duplicate PDF archive | `TDRS_PDF_WAVE2_DELTA_06.zip` | 17214335 | 16.42 | 17.21 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_WAVE2_DELTA_06.zip` |

- Phase 01 ZIP: `TDRS_SODERBERG_RESEARCH_EMERGENCY.zip`, 1686057 bytes (1.61 MiB).
- Phase 02 ZIP: `TDRS_PARALLEL_RESEARCH_PHASE_02.zip`, 1587940 bytes (1.51 MiB).
- 24 non-duplicate PDF ZIPs: 447310472 bytes (426.59 MiB / 447.31 MB), covering 185 unique validated PDFs.
- Combined inventory of these 26 archives: 450584469 bytes (429.71 MiB / 450.58 MB).

The 24 PDF archives are TDRS_PDF_PART_01A.zip, TDRS_PDF_PART_01B.zip, TDRS_PDF_PART_02.zip through TDRS_PDF_PART_15.zip, TDRS_PDF_OVERSIZED_LOUHI.zip, TDRS_PDF_OVERSIZED_SKJELDESTAD.zip, and TDRS_PDF_WAVE2_DELTA_01.zip through TDRS_PDF_WAVE2_DELTA_06.zip. TDRS_PDF_PART_01.zip is the combination of 01A+01B and is excluded as a duplicate. The oversized theses also exist as lossless split chunks (*.zip.part01 / *.zip.part02) and as copies under deliverable_20mb/ named TDRS_PDF_LARGE_*; those are duplicates of the full oversized ZIPs. deliverable_20mb/TDRS_PDF_CHAT_01.zip through TDRS_PDF_CHAT_19.zip are an alternate chat-sized packaging of the same PDF set and are not part of the 24.

Alternate/duplicate archives not counted in the 24:

| Filename | Bytes | Disk path |
|---|---:|---|
| `TDRS_PDF_OVERSIZED_LOUHI.zip.part01` | 17825792 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_LOUHI.zip.part01` |
| `TDRS_PDF_OVERSIZED_LOUHI.zip.part02` | 15085400 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_LOUHI.zip.part02` |
| `TDRS_PDF_OVERSIZED_SKJELDESTAD.zip.part01` | 17825792 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_SKJELDESTAD.zip.part01` |
| `TDRS_PDF_OVERSIZED_SKJELDESTAD.zip.part02` | 11581407 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_OVERSIZED_SKJELDESTAD.zip.part02` |
| `TDRS_PDF_PART_01.zip` | 30483655 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/TDRS_PDF_PART_01.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_01.zip` | 20331135 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_01.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_02.zip` | 20317425 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_02.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_03.zip` | 20327053 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_03.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_04.zip` | 20328023 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_04.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_05.zip` | 20329951 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_05.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_06.zip` | 20313687 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_06.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_07.zip` | 20318598 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_07.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_08.zip` | 20319563 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_08.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_09.zip` | 20210308 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_09.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_10.zip` | 20325651 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_10.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_11.zip` | 20301239 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_11.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_12.zip` | 20328491 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_12.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_13.zip` | 20201631 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_13.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_14.zip` | 20305737 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_14.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_15.zip` | 20260613 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_15.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_16.zip` | 20282041 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_16.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_17.zip` | 20323835 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_17.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_18.zip` | 20325784 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_18.zip` |
| `deliverable_20mb/TDRS_PDF_CHAT_19.zip` | 19541250 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_CHAT_19.zip` |
| `deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip` | 32911192 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip` |
| `deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip.part01` | 17825792 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip.part01` |
| `deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip.part02` | 15085400 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_LOUHI.zip.part02` |
| `deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip` | 29407199 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip` |
| `deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip.part01` | 17825792 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip.part01` |
| `deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip.part02` | 11581407 | `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/TDRS_PDF_LARGE_SKJELDESTAD.zip.part02` |

## 9. Complete index of uploaded text files

Every uploaded deliverable path and its raw URL:

| Path | Local bytes | Raw URL |
|---|---:|---|
| `phase01/01_MASTER_SOURCE_REGISTRY.csv` | 972267 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/01_MASTER_SOURCE_REGISTRY.csv |
| `phase01/02_MASTER_SOURCE_REGISTRY.jsonl` | 1278649 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/02_MASTER_SOURCE_REGISTRY.jsonl |
| `phase01/03_DIRECT_MANUFACTURING.csv` | 327354 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/03_DIRECT_MANUFACTURING.csv |
| `phase01/04_DIRECT_PERFORMANCE.csv` | 224290 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/04_DIRECT_PERFORMANCE.csv |
| `phase01/05_PATENT_FAMILIES.csv` | 119666 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/05_PATENT_FAMILIES.csv |
| `phase01/06_EXPERIMENTAL_FORMULATIONS.csv` | 367734 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/06_EXPERIMENTAL_FORMULATIONS.csv |
| `phase01/07_THESES_AND_DISSERTATIONS.csv` | 66945 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/07_THESES_AND_DISSERTATIONS.csv |
| `phase01/08_INDUSTRIAL_CONFERENCE_PAPERS.csv` | 113604 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/08_INDUSTRIAL_CONFERENCE_PAPERS.csv |
| `phase01/09_MATERIAL_SCIENCE.csv` | 210260 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/09_MATERIAL_SCIENCE.csv |
| `phase01/10_BINDER_AND_RHEOLOGY.csv` | 402167 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/10_BINDER_AND_RHEOLOGY.csv |
| `phase01/11_MANUFACTURERS_AND_EQUIPMENT.csv` | 183761 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/11_MANUFACTURERS_AND_EQUIPMENT.csv |
| `phase01/12_DIRECT_PDF_LINKS.csv` | 65632 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/12_DIRECT_PDF_LINKS.csv |
| `phase01/13_UNCERTAIN_SOURCES.csv` | 7546 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/13_UNCERTAIN_SOURCES.csv |
| `phase01/14_DUPLICATE_REGISTER.csv` | 24257 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/14_DUPLICATE_REGISTER.csv |
| `phase01/15_RESEARCH_GAPS.md` | 7936 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/15_RESEARCH_GAPS.md |
| `phase01/16_TECHNICAL_FINDINGS.md` | 14283 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/16_TECHNICAL_FINDINGS.md |
| `phase01/17_AGENT_STATUS.json` | 5984 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/17_AGENT_STATUS.json |
| `phase01/18_CHECKPOINTS.json` | 5250 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/18_CHECKPOINTS.json |
| `phase01/19_MANIFEST_SHA256.json` | 3512 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase01/19_MANIFEST_SHA256.json |
| `phase02/master/MASTER_SOURCE_REGISTRY.csv` | 316729 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.csv |
| `phase02/master/MASTER_SOURCE_REGISTRY.jsonl` | 605764 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.jsonl |
| `phase02/master/MASTER_FORMULATION_DATABASE.csv` | 398168 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_FORMULATION_DATABASE.csv |
| `phase02/master/MASTER_EXPERIMENTAL_RESULTS.csv` | 219028 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EXPERIMENTAL_RESULTS.csv |
| `phase02/master/MASTER_PDF_MANIFEST.csv` | 57780 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_PDF_MANIFEST.csv |
| `phase02/master/MASTER_EQUIPMENT_DATABASE.csv` | 43152 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EQUIPMENT_DATABASE.csv |
| `phase02/master/MASTER_LABORATORY_METHODS.csv` | 18383 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_LABORATORY_METHODS.csv |
| `phase02/master/MASTER_STANDARDS.csv` | 31589 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_STANDARDS.csv |
| `phase02/master/MASTER_DUPLICATE_REGISTER.csv` | 316957 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_DUPLICATE_REGISTER.csv |
| `phase02/master/MASTER_REMAINING_GAPS.md` | 3362 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_REMAINING_GAPS.md |
| `phase02/master/MASTER_BOT_STATUS.json` | 4358 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_BOT_STATUS.json |
| `phase02/master/MANIFEST_SHA256.json` | 29864 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MANIFEST_SHA256.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_PDF_MANIFEST.csv` | 56115 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_PDF_MANIFEST.csv |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/remote_download_results.json` | 86225 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/remote_download_results.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/local_pdf_inventory.json` | 39230 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/local_pdf_inventory.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/checkpoint.json` | 10989 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/checkpoint.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/wave2_recovery_results.json` | 8375 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/wave2_recovery_results.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/part01_items.json` | 23079 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/part01_items.json |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_SUMMARY.md` | 3130 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/BOT01_SUMMARY.md |
| `phase02/bots/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/BOT01_LARGE_SINGLE_PDFS.txt` | 1788 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-01-PDF-RECOVERY/deliverable_20mb/BOT01_LARGE_SINGLE_PDFS.txt |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EVIDENCE.jsonl` | 1107954 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EVIDENCE.jsonl |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/01_EXISTING_59_CN_PATENTS_AUDIT.csv` | 23183 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/01_EXISTING_59_CN_PATENTS_AUDIT.csv |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/05_TECHNICAL_SYNTHESIS_CN_PATENTS.md` | 6832 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/05_TECHNICAL_SYNTHESIS_CN_PATENTS.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/STATUS.json` | 1293 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/STATUS.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/04_CHINESE_TERMINOLOGY_GLOSSARY.csv` | 4914 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/04_CHINESE_TERMINOLOGY_GLOSSARY.csv |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/checkpoint.json` | 1293 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/checkpoint.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/02_NEW_TARGETED_CN_PATENTS.csv` | 9851 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/02_NEW_TARGETED_CN_PATENTS.csv |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EXAMPLES.csv` | 804967 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/BOT02_CHINESE_PATENT_EXAMPLES.csv |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/MANIFEST_SHA256.json` | 2220 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/MANIFEST_SHA256.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115011130B.md` | 22530 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115011130B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_new_fetch_summary.json` | 9841 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_new_fetch_summary.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108046803B.md` | 40968 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108046803B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107557813B.json` | 15780 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107557813B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113737224B.json` | 20962 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113737224B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107651961B.json` | 18056 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107651961B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102980388A.json` | 4115 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102980388A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103952721B.json` | 15452 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103952721B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103754860B.json` | 14439 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103754860B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113658740A.json` | 12211 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113658740A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102355759B.json` | 20853 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102355759B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121342531B.json` | 50132 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121342531B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101808435B.json` | 12061 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101808435B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102887503B.json` | 45978 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102887503B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114457383B.json` | 10870 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114457383B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN110510929A.json` | 24079 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN110510929A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113336552B.json` | 23708 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113336552B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108592641B.json` | 13240 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108592641B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121627417B.json` | 26561 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121627417B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchE_basefix.json` | 11485 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchE_basefix.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN110430632A.json` | 17479 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN110430632A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120794627A.json` | 26570 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120794627A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105074970B.md` | 34149 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105074970B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119570443B.json` | 22481 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119570443B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105551569B.json` | 24950 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105551569B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122167168B.json` | 22904 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122167168B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN1047006A.json` | 6491 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN1047006A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108766664A.json` | 21327 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108766664A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117700241B.json` | 24596 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117700241B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114988889B.md` | 52416 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114988889B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_batch1.json` | 209602 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_batch1.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchB_verified_baseline.json` | 324147 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchB_verified_baseline.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109251032A.json` | 16618 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109251032A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121872753A.json` | 18755 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121872753A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122254887A.json` | 22264 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122254887A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN112837842A.json` | 15663 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN112837842A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122167168B.md` | 29938 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122167168B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101696003B.json` | 16034 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101696003B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_batch2.json` | 174693 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_batch2.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117700241B.md` | 27405 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117700241B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103249194B.md` | 10926 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103249194B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105074970B.json` | 18160 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105074970B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122520465A.json` | 13079 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122520465A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103553439B.json` | 14262 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103553439B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103864048B.json` | 17478 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103864048B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105645843A.json` | 26004 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105645843A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchD_new_patents.json` | 195362 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchD_new_patents.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN118619675B.json` | 27766 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN118619675B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117843367A.json` | 41524 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117843367A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121895062A.json` | 22052 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121895062A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103796366A.json` | 19157 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103796366A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107116087A.json` | 18147 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107116087A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103754860B.md` | 21519 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103754860B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_ti_found.json` | 2 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_ti_found.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105590661A.json` | 14651 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105590661A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103561498B.json` | 15358 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103561498B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101325828A.json` | 11954 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101325828A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchC_missing13.json` | 200908 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchC_missing13.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105132951B.json` | 13991 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105132951B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105655003A.json` | 18242 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105655003A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121779040A.json` | 22517 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121779040A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN106376121B.json` | 22421 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN106376121B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122080575A.json` | 47186 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122080575A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101983002B.json` | 14186 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101983002B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108046803B.json` | 24037 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN108046803B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113720153B.json` | 20112 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113720153B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115334703A.json` | 7196 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115334703A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102951914A.json` | 7061 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102951914A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_candidates.json` | 1557 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_wave2_candidates.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119289692A.json` | 25996 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119289692A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103249194B.json` | 9470 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103249194B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102290141A.json` | 6695 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102290141A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109824299B.json` | 11316 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109824299B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116304492A.json` | 16501 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116304492A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121021146A.json` | 35832 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121021146A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101774566B.json` | 16027 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101774566B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102345142B.json` | 18270 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102345142B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107245346B.json` | 12018 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107245346B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121135422B.json` | 18871 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121135422B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchE_extra.json` | 15455 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchE_extra.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111465132B.json` | 15778 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111465132B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN118851767A.json` | 38211 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN118851767A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107230510A.json` | 12083 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107230510A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120874469A.json` | 27272 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120874469A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114988889B.json` | 28797 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN114988889B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102101664B.json` | 16879 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102101664B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105390211B.json` | 12415 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105390211B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111675213B.json` | 25817 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111675213B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_baseline59_fetch_summary.json` | 26283 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_baseline59_fetch_summary.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121990827A.json` | 34413 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121990827A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101608319B.json` | 7599 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101608319B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107709231B.json` | 27040 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN107709231B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101289624B.json` | 18345 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101289624B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116259433A.json` | 14530 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116259433A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111996021B.json` | 26523 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN111996021B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119008074A.json` | 29969 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119008074A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103952721B.md` | 25889 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103952721B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_extracted_rows_store.json` | 1164791 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_extracted_rows_store.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102956281A.json` | 6583 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102956281A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122393050B.json` | 53753 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122393050B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN104211038B.json` | 11680 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN104211038B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101255572B.json` | 6453 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101255572B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105884383A.json` | 11880 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105884383A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120965173A.json` | 21631 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120965173A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113501515A.json` | 26519 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN113501515A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101674688A.json` | 29227 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101674688A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102051060B.json` | 13080 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102051060B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109824299B.md` | 32896 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109824299B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN106281392B.json` | 9467 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN106281392B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchA.json` | 53008 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/_batchA.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102726120A.json` | 45308 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN102726120A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101289624B.md` | 28245 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101289624B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116041064B.json` | 27401 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116041064B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121181951B.json` | 44386 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121181951B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101983002B.md` | 24899 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN101983002B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105132951B.md` | 23629 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105132951B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119774916A.json` | 17175 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119774916A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121609573B.json` | 36404 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN121609573B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116041064B.md` | 44188 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN116041064B.md |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119547159A.json` | 63367 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN119547159A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117263706B.json` | 27258 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN117263706B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120932962A.json` | 42773 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120932962A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103832992A.json` | 6622 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN103832992A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105513664B.json` | 23030 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105513664B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105551560A.json` | 18661 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN105551560A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109768277B.json` | 11976 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN109768277B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115011130B.json` | 13520 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN115011130B.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120483722A.json` | 20284 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN120483722A.json |
| `phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122079540B.json` | 41664 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-02-CHINESE-PATENTS/raw_cache/CN122079540B.json |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_INTERNATIONAL_PATENTS.csv` | 37994 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_INTERNATIONAL_PATENTS.csv |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_WORKED_EXAMPLES.jsonl` | 142389 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/BOT03_WORKED_EXAMPLES.jsonl |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/checkpoint.json` | 1357 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/checkpoint.json |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/00_INTERNATIONAL_PATENTS_SUMMARY.md` | 12385 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/00_INTERNATIONAL_PATENTS_SUMMARY.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4613375A.md` | 626 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4613375A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/UA57873C2.md` | 484 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/UA57873C2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2521178C1.md` | 445 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2521178C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4430193A.md` | 525 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4430193A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2132411C1.md` | 497 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2132411C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20080017549A1.md` | 608 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20080017549A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP0142476A2.md` | 537 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP0142476A2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1555311A1.md` | 541 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1555311A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US2835605A.md` | 572 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US2835605A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US5746906A.md` | 445 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US5746906A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/JP4311777B2.md` | 659 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/JP4311777B2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4339328A.md` | 690 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4339328A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1014818A1.md` | 559 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1014818A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR102899450B1.md` | 1147 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR102899450B1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2242538C2.md` | 645 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2242538C2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4445996A.md` | 669 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4445996A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/UA58409C2.md` | 753 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/UA58409C2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2317944C2.md` | 623 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2317944C2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/JP2022059594A.md` | 855 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/JP2022059594A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4961837A.md` | 509 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4961837A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP0957150A1.md` | 571 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP0957150A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/NO149451B.md` | 562 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/NO149451B.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/WO2003029496A1.md` | 552 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/WO2003029496A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1057417A1.md` | 717 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1057417A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3065094A.md` | 577 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3065094A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4959139A.md` | 439 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4959139A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/NO177066B.md` | 480 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/NO177066B.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR20230037888A.md` | 726 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR20230037888A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2586139C1.md` | 763 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2586139C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US6352637B1.md` | 600 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US6352637B1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20020185411A1.md` | 540 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20020185411A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2464360C1.md` | 465 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2464360C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1502463A1.md` | 484 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/SU1502463A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2151824C1.md` | 591 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2151824C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3102041A.md` | 686 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3102041A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2264981C1.md` | 529 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2264981C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US10560987B2.md` | 1458 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US10560987B2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20040195149A1.md` | 520 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US20040195149A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2255043C1.md` | 601 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2255043C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2091511C1.md` | 519 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2091511C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4188235A.md` | 549 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4188235A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2121989C1.md` | 888 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2121989C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US7186357B2.md` | 649 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US7186357B2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP4215597A1.md` | 986 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP4215597A1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2569355C1.md` | 501 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2569355C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2529235C2.md` | 678 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2529235C2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP1130077A2.md` | 763 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/EP1130077A2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2088694C1.md` | 533 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/RU2088694C1.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3035932A.md` | 517 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US3035932A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US8580105B2.md` | 714 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US8580105B2.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4086156A.md` | 474 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/US4086156A.md |
| `phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR20240072737A.md` | 976 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-03-INTERNATIONAL-PATENTS/patents/KR20240072737A.md |
| `phase02/bots/TDRS-BOT-04-FORMULATION/STATUS.json` | 275 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/STATUS.json |
| `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_EXPERIMENTAL_EVIDENCE.jsonl` | 149324 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_EXPERIMENTAL_EVIDENCE.jsonl |
| `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUBSTITUTION_MATRIX.csv` | 48056 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUBSTITUTION_MATRIX.csv |
| `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_FORMULATION_DATABASE.csv` | 91150 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_FORMULATION_DATABASE.csv |
| `phase02/bots/TDRS-BOT-04-FORMULATION/checkpoint.json` | 1409 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/checkpoint.json |
| `phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUMMARY_REPORT.md` | 8210 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/BOT04_SUMMARY_REPORT.md |
| `phase02/bots/TDRS-BOT-04-FORMULATION/checkpoints/checkpoint_01_baseline.json` | 1592 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-04-FORMULATION/checkpoints/checkpoint_01_baseline.json |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_RHEOLOGY.csv` | 35546 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_RHEOLOGY.csv |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_BINDER_DATABASE.csv` | 36247 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_BINDER_DATABASE.csv |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_PARTICLE_SIZE.csv` | 56599 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_PARTICLE_SIZE.csv |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_TECHNICAL_SUMMARY.md` | 16967 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/BOT05_TECHNICAL_SUMMARY.md |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoint.json` | 1729 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoint.json |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_final.json` | 2413 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_final.json |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.json` | 4875 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.json |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.md` | 1665 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_01_baseline_audit.md |
| `phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_wave2_final.json` | 1729 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-05-PSD-BINDER/checkpoints/checkpoint_wave2_final.json |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_STANDARDS.csv` | 31548 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_STANDARDS.csv |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_BAKING_PROTOCOLS.csv` | 7621 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_BAKING_PROTOCOLS.csv |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_QC_EQUIPMENT.csv` | 12003 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_QC_EQUIPMENT.csv |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_SUMMARY.md` | 5678 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_SUMMARY.md |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_METHODS.csv` | 14987 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_LAB_METHODS.csv |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/checkpoint.json` | 1167 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/checkpoint.json |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_ACCEPTANCE_SPECS_MATRIX.csv` | 84497 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/BOT06_ACCEPTANCE_SPECS_MATRIX.csv |
| `phase02/bots/TDRS-BOT-06-LAB-STANDARDS/MANIFEST_SHA256.json` | 2866 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-06-LAB-STANDARDS/MANIFEST_SHA256.json |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_PRODUCTION_LINES.csv` | 19122 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_PRODUCTION_LINES.csv |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_EQUIPMENT_DATABASE.csv` | 28270 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_EQUIPMENT_DATABASE.csv |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/EXECUTIVE_SUMMARY.md` | 7532 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/EXECUTIVE_SUMMARY.md |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/checkpoint.json` | 877 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/checkpoint.json |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_INDUSTRIAL_CASES.csv` | 16779 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/BOT07_INDUSTRIAL_CASES.csv |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/06_CLAIMS_VS_VERIFIED_MEASUREMENTS.md` | 7741 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/06_CLAIMS_VS_VERIFIED_MEASUREMENTS.md |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_cmu_2026.txt` | 29165 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_cmu_2026.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_ningxia_gxt_energy_audit_2022.txt` | 3936 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_ningxia_gxt_energy_audit_2022.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_shizuishan_eia_2023.txt` | 181550 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_shizuishan_eia_2023.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/icsoba_2016_cb04_carbon_paste.txt` | 11933 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/icsoba_2016_cb04_carbon_paste.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/buss_kneader_kx_brochure.txt` | 5807 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/buss_kneader_kx_brochure.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/fives_eolios_pfts_lightmetals2014.txt` | 24519 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/fives_eolios_pfts_lightmetals2014.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_mee_carbon_2017.txt` | 48777 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_mee_carbon_2017.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_fiskaa_krsand_presentation.txt` | 3264 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_fiskaa_krsand_presentation.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elex_esp_brochure_de.txt` | 8393 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elex_esp_brochure_de.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_shizuishan_puduan_2022.txt` | 297902 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_shizuishan_puduan_2022.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/india_moefcc_pfr_2019.txt` | 15559 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/india_moefcc_pfr_2019.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/ukraine_calciner_2013.txt` | 18379 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/ukraine_calciner_2013.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_asa_prospectus.txt` | 1683822 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/elkem_asa_prospectus.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/eirich_carbon_paste_km1895.txt` | 20697 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/eirich_carbon_paste_km1895.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/eirich_emc_anode_paste.txt` | 4459 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/eirich_emc_anode_paste.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/carbon_paste_kneader_ref_book.txt` | 15637 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/carbon_paste_kneader_ref_book.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/buss_ct_al_key_equipment_2024.txt` | 3973 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/buss_ct_al_key_equipment_2024.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_wuhai_calciner_eia_2026.txt` | 534195 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_wuhai_calciner_eia_2026.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_lyg_eia.txt` | 87645 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_lyg_eia.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_electrode_paste_eia_1.txt` | 98070 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_electrode_paste_eia_1.txt |
| `phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_yiyang_carbon_2023.txt` | 8987 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/pdfs/txt/china_yiyang_carbon_2023.txt |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_FAILURE_DATABASE.csv` | 66968 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_FAILURE_DATABASE.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/05_SOURCE_AUDIT_AND_EVIDENCE.csv` | 13943 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/05_SOURCE_AUDIT_AND_EVIDENCE.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/02_FAILURE_CASES_FURNACE_OPERATION.csv` | 32350 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/02_FAILURE_CASES_FURNACE_OPERATION.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/06_FAILURE_ANALYSIS_SYNTHESIS.md` | 20376 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/06_FAILURE_ANALYSIS_SYNTHESIS.md |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoint.json` | 1156 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoint.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/01_FAILURE_CASES_MANUFACTURING.csv` | 20433 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/01_FAILURE_CASES_MANUFACTURING.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/04_CORRECTIVE_ACTIONS.csv` | 28736 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/04_CORRECTIVE_ACTIONS.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/07_MANIFEST_SHA256.json` | 2541 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/07_MANIFEST_SHA256.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv` | 12184 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/03_FAILURE_CASES_COUPLED_OR_AMBIGUOUS.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_CORRECTIVE_ACTIONS.csv` | 28736 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/BOT08_CORRECTIVE_ACTIONS.csv |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_final.json` | 1021 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_final.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_01.json` | 831 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_01.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_01.json` | 475 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_01.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_02.json` | 476 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_02.json |
| `phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_final.json` | 1156 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-08-FAILURE-ANALYSIS/checkpoints/checkpoint_wave2_final.json |
| `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_FINDINGS.jsonl` | 46738 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_FINDINGS.jsonl |
| `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_HISTORICAL_SOURCES.csv` | 32041 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_HISTORICAL_SOURCES.csv |
| `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/checkpoint.json` | 1715 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/checkpoint.json |
| `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/MANIFEST_SHA256.json` | 1934 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/MANIFEST_SHA256.json |
| `phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_SYNTHESIS.md` | 10691 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-09-HISTORICAL-RESEARCH/BOT09_TECHNICAL_SYNTHESIS.md |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_QUALITY_REPORT.md` | 19169 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_QUALITY_REPORT.md |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/AUDIT_SUMMARY.json` | 1841 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/AUDIT_SUMMARY.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_DUPLICATES.csv` | 310257 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_DUPLICATES.csv |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoint.json` | 4945 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoint.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_DUPLICATE_AUDIT.csv` | 26773 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_DUPLICATE_AUDIT.csv |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/wave2_audit_summary.json` | 195485 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/wave2_audit_summary.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_EVIDENCE_MAPPING.csv` | 34827 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_EVIDENCE_MAPPING.csv |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_UNRESOLVED_RECORDS.csv` | 10579 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_UNRESOLVED_RECORDS.csv |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_CORRECTED_REGISTRY.csv` | 1005885 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_CORRECTED_REGISTRY.csv |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_AUDIT.md` | 47932 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/BOT10_PHASE02_CROSS_AUDIT.md |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_FINAL.json` | 1905 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_FINAL.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_02.json` | 1062 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_02.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_01.json` | 1308 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/CHECKPOINT_01.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_wave2_audit_summary.json` | 122233 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_wave2_audit_summary.json |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_AUDIT.md` | 30738 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_AUDIT.md |
| `phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_DUPLICATES.csv` | 237945 | https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/bots/TDRS-BOT-10-DATA-AUDIT/checkpoints/SWEEP1_BOT10_PHASE02_CROSS_DUPLICATES.csv |

End of guide.
