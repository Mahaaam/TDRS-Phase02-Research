# PROJECT TOMM — TDRS Phase 01 & Phase 02 Research

Public archive of the unpacked UTF-8 deliverables from the TDRS Soderberg electrode-paste research campaign, published so ChatGPT/GPT can read and audit every report without authentication.

**Repository:** https://github.com/Mahaaam/TDRS-Phase02-Research
**Raw base:** `https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/`
**Review guide for GPT:** [GPT_REVIEW_GUIDE.md](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/GPT_REVIEW_GUIDE.md)

## Start the review here

1. [GPT_REVIEW_GUIDE.md](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/GPT_REVIEW_GUIDE.md) — audit instructions, verified counts, scientific caveats, and the full raw-URL index.
2. Phase-02 master files:
   - [MASTER_SOURCE_REGISTRY.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.csv) — 681 source rows (472 audited Phase-01 rows = 465 canonical unique documents + 209 net-new Phase-02 sources)
   - [MASTER_SOURCE_REGISTRY.jsonl](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_SOURCE_REGISTRY.jsonl) — 681 JSONL records, same registry
   - [MASTER_FORMULATION_DATABASE.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_FORMULATION_DATABASE.csv) — 639 formulation rows (421 BOT-02 + 136 BOT-03 + 82 BOT-04)
   - [MASTER_EXPERIMENTAL_RESULTS.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EXPERIMENTAL_RESULTS.csv) — 289 rows (105 BOT-04 substitution pairs + 136 BOT-05 PSD/binder/rheology + 48 BOT-08 failure cases)
   - [MASTER_PDF_MANIFEST.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_PDF_MANIFEST.csv) — 211 manifest rows covering 185 unique validated PDFs
   - [MASTER_EQUIPMENT_DATABASE.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_EQUIPMENT_DATABASE.csv) — 67 rows (50 BOT-07 equipment + 17 BOT-06 QC instruments)
   - [MASTER_LABORATORY_METHODS.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_LABORATORY_METHODS.csv) — 20 rows (12 lab methods + 8 baking protocols)
   - [MASTER_STANDARDS.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_STANDARDS.csv) — 39 standards
   - [MASTER_DUPLICATE_REGISTER.csv](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_DUPLICATE_REGISTER.csv) — 749 audited duplicate/overlap rows (96 Phase-01 + 653 Phase-02); zero silent deletions
   - [MASTER_REMAINING_GAPS.md](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_REMAINING_GAPS.md) — Access gaps, reporting-basis gaps, standard corrections
   - [MASTER_BOT_STATUS.json](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MASTER_BOT_STATUS.json) — Consolidation status and bot summaries, 2026-12-25 17:28:16 +03:30
   - [MANIFEST_SHA256.json](https://raw.githubusercontent.com/Mahaaam/TDRS-Phase02-Research/main/phase02/master/MANIFEST_SHA256.json) — SHA-256 manifest of Phase-02 deliverables

## Folder structure

```
README.md
GPT_REVIEW_GUIDE.md
phase01/                  19 Phase-01 deliverables
phase02/master/           12 Phase-02 MASTER files
phase02/bots/
  TDRS-BOT-01-PDF-RECOVERY/
  TDRS-BOT-02-CHINESE-PATENTS/
  TDRS-BOT-03-INTERNATIONAL-PATENTS/
  TDRS-BOT-04-FORMULATION/
  TDRS-BOT-05-PSD-BINDER/
  TDRS-BOT-06-LAB-STANDARDS/
  TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/
  TDRS-BOT-08-FAILURE-ANALYSIS/
  TDRS-BOT-09-HISTORICAL-RESEARCH/
  TDRS-BOT-10-DATA-AUDIT/
```

## What is included

- 19 Phase-01 CSV/JSONL/MD/JSON deliverables under phase01/.
- 12 Phase-02 MASTER files under phase02/master/.
- 289 UTF-8 bot files (.csv, .jsonl, .md, .json, .txt) under phase02/bots/, including supporting caches, patent notes, extracted text, and checkpoints.

Binary PDFs and ZIP archives are not in the git tree. The guide lists the Phase-01 ZIP, the Phase-02 ZIP, and the 24 non-duplicate PDF ZIP archives (185 validated PDFs) with sizes, for a separate Releases upload.

## Corrections a reviewer must keep

- ISO 14428:2019 is aluminium cold/tepid ramming paste, not a direct ferroalloy Soderberg paste standard.
- ISO 51902 is a typo for DIN 51902.
- Keep dry-aggregate and total-paste reporting bases separate.
- MASTER_DUPLICATE_REGISTER.csv keeps all 749 audited duplicate/overlap rows; nothing was silently deleted.
- Do not double-count the 70 formulation re-extractions against Phase 01.
