# PROJECT TOMM Phase 02 — Data Quality & Scientific Audit Report

**Agent:** `TDRS-BOT-10-DATA-AUDIT`  
**Coordinator:** `TDRS-MASTER-02`  
**Date:** 2026-12-25, 16:48:43 UTC+3:30  
**Baseline Audited (Strictly Read-Only):** `/workspace/TDRS_EMERGENCY_RESEARCH/`  
**Baseline Integrity Verification (`19_MANIFEST_SHA256.json`):** **PASSED — 18/18 files match exact SHA-256 (0 modifications).**

---

## Executive Summary & Key Audit Counts

| Metric | Baseline Reported | Audited Actual | Delta / Finding |
|---|---:|---:|---|
| Master Source Registry Rows (`01_MASTER_SOURCE_REGISTRY.csv`) | 472 | **465 unique** (472 rows) | **7 undetected duplicate pairs** flagged as `DUPLICATE_MERGE_CANDIDATE` (zero silent deletions) |
| Raw Source Records (`raw/agent01..10`) | 529 | 529 | 472 master + 57 `14_DUPLICATE_REGISTER.csv` = 529 (reconciles 100%) |
| `14_DUPLICATE_REGISTER.csv` Verification | 57 | **57 true duplicates** | **0 false positives**; 1 chained redirect (`A07-037 -> A03-010 -> A09-005`) |
| Experimental Formulation Rows (`06_EXPERIMENTAL_FORMULATIONS.csv`) | 297 | 297 | **70 rows** had `record_id` absent from master registry — **70/70 (100%) recovered** |
| Direct PDF Links (`12_DIRECT_PDF_LINKS.csv`) | 159 | **157 distinct URLs** | **2 duplicate PDF URL pairs** (`A03-001/A08-001`, `A03-015/A07-023`) |
| On-Disk PDFs (`/workspace/TDRS_EMERGENCY_RESEARCH/`) | — | **124 files** | **109 valid PDFs**, **14 HTML error/paywall pages**, **1 corrupt PDF**, **13 exact SHA-256 duplicate groups** |
| Patent Families (`05_PATENT_FAMILIES.csv`) | 120 "unique families" | **≤118 unique families** (120 rows) | **0 multi-member families grouped**; missed 3-way ITALGHISA family (`A01-001`, `A02-032`, `A09-004`) |
| Unique Standard Codes Audited | — | **94 codes** | **3 critical standard errors** (`ISO 14428:2019` misapplied; `ASTM D3014` typo for `D3104`; `ISO 51902` invalid for `DIN 51902`) |
| Formulation Rows with Reporting-Basis Gaps | 0 claimed | **151 / 297 (50.8%)** | 153 blank basis cols, 35 ambiguous basis, 50 phr/parts, 34 unqualified SP, 43 unqualified ER, 51 unqualified proximate |
| `document_type` Vocabulary Fragmentation | 38 distinct labels | **11 normalized types** | Normalized in `BOT10_CORRECTED_REGISTRY.csv` |
| Unresolved / Action-Required Items (`BOT10_UNRESOLVED_RECORDS.csv`) | — | **34 explicit items** | Never silently dropped; full traceability preserved |

---

## 1. Evidence-to-Registry ID Mismatch Audit (All 70 Missing IDs in `06_EXPERIMENTAL_FORMULATIONS.csv`)

`06_EXPERIMENTAL_FORMULATIONS.csv` contains **297 rows**, of which **70 rows (23.6%)** carry a `record_id` absent from `01_MASTER_SOURCE_REGISTRY.csv`. Every single one of the 70 rows has been recovered (**70/70 = 100% recovery**) in `BOT10_EVIDENCE_MAPPING.csv`.

### Root-Cause Breakdown
1. **`AGENT_F_SERIES_ID` (62 rows):** Agents 04, 06, 07, 08, and 09 assigned a separate `-F` formulation sequence (`A04-F01`..`A04-F11`, `A06-F001`..`A06-F007`, `A07-F001`..`A07-F015`, `A08-F001`..`A08-F016`, `A09-F01`..`A09-F13`) instead of the master source `record_id`. **Warning:** Naive `-F` stripping fails catastrophically — e.g., `A08-F012` is Russian patent `RU2264981C1` (`A05-006`), whereas `A08-012` in the master registry is an unrelated petrography paper!
2. **`DEDUP_ORPHAN_ID` (8 rows):** `build_deliverables.py` deduplicated raw source files into `14_DUPLICATE_REGISTER.csv` (57 rows) **without rewriting `record_id` in `06_EXPERIMENTAL_FORMULATIONS.csv`**. Affected rows: `A01-006 -> A05-005`, `A01-007 -> A05-006`, `A01-013 -> A05-007`, `A03-003 -> A09-001`, `A03-004 -> A08-003`, `A03-006 -> A07-001`, `A03-060 -> A08-051`, `A05-021 -> A01-008`.
3. **Secondary Dedup Redirects (8 rows):** Several `-F` rows matched one of the 7 newly detected duplicate pairs (e.g., `A08-F001/002/003`, `A09-F08` -> `A08-001 -> A03-001`; `A07-F008`, `A09-F05` -> `A07-023 -> A03-015`; `A09-F09` -> `A09-048 -> A07-002`; `A08-F010` -> `A08-031 -> A07-025`). All are resolved cleanly to their final canonical master ID in `BOT10_EVIDENCE_MAPPING.csv`.
4. **Markdown Report Broken IDs:** `15_RESEARCH_GAPS.md` and `16_TECHNICAL_FINDINGS.md` cite **3 IDs absent from the master registry**: `A03-037` (-> `A09-007`), `A04-F11` (-> `A04-053`), and `A07-037` (-> `A03-010 -> A09-005`), plus non-ID shorthand (`A05 R1`, `A08 R1`, `A10 R2 (PDF)`).

---

## 2. Deep Resolution of All 10 Flagged IDs

### 2.1 Four Flagged Evidence IDs (`06_EXPERIMENTAL_FORMULATIONS.csv`)

| Evidence ID | Canonical Master ID | Verdict | Deep Audit Findings & Primary-File Verification |
|---|---|---|---|
| **`A06-F002`** | **`A03-038`** | `REMAP_ID` + `RECLASSIFY` target | Rigas (2019), KTH MSc thesis (`diva2:1350712`, *Thermal Physical Properties of Söderberg Electrode Material*), verified directly against `tmp_pdfs_a06/kth_1350712_v2.pdf`. Missed URL match because `A06-F002` used `FULLTEXT02.pdf` while `A03-038` used `FULLTEXT02` (no extension). Note: `tmp_pdfs_a06/kth_1350712.pdf` is a 160 B `504 Gateway Time-out` HTML file, whereas `_v2.pdf` is valid. Target `A03-038` should be reclassified `A1_DIRECT_MANUFACTURING -> A2_DIRECT_PERFORMANCE` (measures thermal conductivity/diffusivity of commercial Elkem Carbon pastes with proprietary recipes). |
| **`A07-F007`** | **`A03-001`** | `REMAP_ID` + `FLAG_BASIS` | Chatterjee et al. (Oct 1983, NML Jamshedpur, pp. 144–151), verified against `raw/pdfs_a03/nml_6018.pdf`. Used hybrid URL `eprints.nmlindia.org/id/eprint/6018/1/144-151.PDF`. Maps to duplicate pair `A03-001`/`A08-001` (canonical `A03-001`). **Critical basis gap:** Table 4/5 pitch percentages (28–37%) do not state whether basis is wt% total paste or phr aggregate; must remain flagged `BASIS_UNSPECIFIED` before any mass-balance use. |
| **`A08-F012`** | **`A05-006`** | `REMAP_ID` | Russian patent `RU2264981C1` (`patents.google.com/patent/RU2264981C1/en`). Both `A08-033` and `A01-007` were deduplicated to `A05-006` (`/ru`). **Critical warning:** `A08-012` in the master registry is a completely unrelated petrography paper — never strip `-F` mechanically. Also duplicates worked-example extraction in `A01-007`. |
| **`A09-F02`** | **`A03-036`** | `REMAP_ID` + `RECLASSIFY` target | Bullón & Pérez (2007), INFACON XI (*Carbon Analysis at Ferroatlántica I+D*), verified against `agent07_pdfs/InfaconXI_769-Bullon.pdf`. Used 2-digit `-F02` numbering and duplicates `A07-F004`. Evaluates commercial pastes (proprietary recipes) for ELSA (graphite-core + Söderberg annulus) and Søderberg electrodes at 900 °C lab baking. Target `A03-036` should be reclassified `A1_DIRECT_MANUFACTURING -> A2_DIRECT_PERFORMANCE`. |

### 2.2 Six Flagged Source IDs (`01_MASTER_SOURCE_REGISTRY.csv`)

| Source ID | Canonical ID | Verdict | Deep Audit Findings & Primary-File Verification |
|---|---|---|---|
| **`A03-001`** | **`A03-001`** | `KEEP_CANONICAL` | Chatterjee et al. (1983), NML eprint 6018 (`raw/pdfs_a03/nml_6018.pdf`). **Publication year `1983` confirmed** directly from `nml_5788.pdf` reference list (*NML Jamshedpur & IIM Seminar, Oct 24–26, 1983, pp. 144–151*). |
| **`A08-001`** | **`A03-001`** | `MERGE_DUPLICATE` + `CORRECT_YEAR` | Exact duplicate of `A03-001` (identical PDF `eprints.nmlindia.org/6018/1/144-151.PDF`; on-disk SHA-256 identical across 3 copies). Bypassed deduplication because `A08-001` put the direct PDF URL in `original_url`. **Wrong publication year `1980`** (actual: `1983`). |
| **`A03-015`** | **`A03-015`** | `KEEP_CANONICAL` | Bimal Chatterjee (1994), NML eprint 5788 (*Application of Electrodes in Ferro Alloy Furnaces*, `raw/pdfs_a03/nml_5788.pdf`). Correctly classified `A2_DIRECT_PERFORMANCE`. |
| **`A07-023`** | **`A03-015`** | `MERGE_DUPLICATE` + `CORRECT_METADATA` | Exact duplicate of `A03-015` (identical PDF `eprints.nmlindia.org/5788/1/9.01-9.13.PDF`). Bypassed deduplication via direct PDF URL in `original_url`. Had blank `publication_year` (should be `1994`) and inconsistent `A1_DIRECT_MANUFACTURING` class (should be `A2_DIRECT_PERFORMANCE`). |
| **`A10-006`** | **`A10-006`** | `CORRECT_DATA` (split spec row) | PCCL ECA product datasheet (`pccl.in/electrically-calcined-anthracite-eca/`). In `06_EXPERIMENTAL_FORMULATIONS.csv`, the single row under `A10-006` **conflated 3 distinct manufacturers** (`A10-006` PCCL, `A10-007` Carbon Resources, and `A10-021` Dev Energy) and set `source_url` to Dev Energy's URL (`A10-021`)! Also related to `A10-020` (Atha Group / PCCL Haldia plant case study — same corporate entity, distinct page). |
| **`A10-021`** | **`A10-021`** | `CORRECT_DATA` + `FLAG_METHOD` | Dev Energy ECA datasheet (`devenergy.co.in/.../electrically-calcined-anthracite-coal/`). Has **0 dedicated rows** in `06_EXPERIMENTAL_FORMULATIONS.csv` because its numbers were silently merged into `A10-006`. Reports `ER ≤ 650 μΩ·m (550–750 μΩ·m)` and `RD ≥ 1.8 g/cc` **without specifying the test standard** (e.g., ISO 10143 powder resistivity vs baked block), and records scrape year `2026` as `publication_year`. |

---

## 3. Duplicate Documents, PDF Links & On-Disk PDF Audit (`BOT10_DUPLICATE_AUDIT.csv`)

1. **`14_DUPLICATE_REGISTER.csv` (57 rows):** All 57 rows are confirmed **true duplicates (0 false positives)**. One row (`A07-037 -> A03-010`) is a chained redirect whose target `A03-010` is itself an undetected duplicate of `A09-005`.
2. **7 Undetected Exact-Document Duplicate Pairs in `01_MASTER_SOURCE_REGISTRY.csv`:**
   - `A08-001 -> A03-001` (NML eprint 6018, direct PDF vs landing URL; year 1980 vs 1983)
   - `A07-023 -> A03-015` (NML eprint 5788, direct PDF vs landing URL; blank year vs 1994)
   - `A03-010 -> A09-005` (SINTEF 2024 PAH-free Mn paste, UUID URL vs numeric ID URL)
   - `A09-048 -> A07-002` (Wilkinson 2001 INFACON IX, `pyro.co.za` vs `pyrometallurgy.co.za` domain alias)
   - `A09-049 -> A07-006` (Nelson & Prins 2004 INFACON X, `onetunnel.org` mirror vs official PDF)
   - `A08-031 -> A07-025` (Gasik 2010 INFACON XII, `pyro.co.za` vs `pyrometallurgy.co.za` domain alias)
   - `A09-004 -> A01-001` (`US20120248385A1` pre-grant application of granted patent `US9131538B2`, ITALGHISA SpA)
   - *Verified Non-Duplicate:* `A09-037` (Part 1, DOI `...25700910`) and `A03-014` (Part 2, DOI `...25700922`) of Zolotarev et al. (2025) are distinct parts of a 2-part series.
3. **Duplicate PDF Links in `12_DIRECT_PDF_LINKS.csv`:** **159 rows across 157 distinct URLs** — exact 2-row excess caused by `A03-001`/`A08-001` (`eprints.nmlindia.org/6018/1/144-151.PDF`) and `A03-015`/`A07-023` (`eprints.nmlindia.org/5788/1/9.01-9.13.PDF`).
4. **On-Disk PDF Audit (124 `.pdf` files across all baseline folders):**
   - **109 valid PDFs** (`%PDF-` header, `pdfinfo` OK)
   - **14 HTML error/paywall/Cloudflare pages masquerading as `.pdf`** (including `tmp_pdfs_a06/kth_1350712.pdf` 504 timeout, `pdfs/MGRP_2014_6_7.pdf` & `MGRP_2016_4_8.pdf` Cloudflare challenges, 4 Springer HTML pages, 1 IAS 403 page, 1 ChinaMet error page, and 5 `pdfs_a07_r2/*.pdf` HTML pages)
   - **1 corrupt PDF** (`raw/pdfs/gtyjxb_20220122.pdf`, `pdfinfo` failure)
   - **13 exact SHA-256 duplicate groups** (11 valid PDF duplicate groups + 2 duplicate HTML error-page groups).

---

## 4. Patent Family Grouping Audit (`05_PATENT_FAMILIES.csv`)

`05_PATENT_FAMILIES.csv` contains **120 rows** and **120 unique `patent_family` strings (0 multi-member families)** because `build_deliverables.py` stored raw semicolon-separated family lists verbatim without cross-linking shared patent tokens. Cross-token union-find analysis proves:
- **Missed 3-Way ITALGHISA SpA Family:** `A01-001` (`US9131538B2`, 2015), `A09-004` (`US20120248385A1`, 2012 US pre-grant), and `A02-032` (`CN102726120A`, 2012 CN family member) all belong to the exact same patent family (`US9131538B2`).
- Therefore, the headline claim of **"120 unique patent families"** in `16_TECHNICAL_FINDINGS.md` and `15_RESEARCH_GAPS.md` is **false** (actual count: **≤118 families**; 119 distinct jurisdiction filings after merging `A09-004` into `A01-001`).

---

## 5. Standards Applicability & Scientific Classification Audit

### 5.1 Critical Standard Errors (94 Unique Codes Audited)
1. **`ISO 14428:2019` (CRITICAL MISAPPLICATION IN MARKDOWN REPORTS):** Official title is *"Carbonaceous materials for the production of aluminium — Cold and tepid ramming pastes — Expansion/shrinkage during baking."* In `01_MASTER_SOURCE_REGISTRY.csv` (`A09-051`), it is **correctly** classified as `C_ADJACENT_TRANSFER`. However, `16_TECHNICAL_FINDINGS.md` (§3.1) lists it under "Active test standards" for ferroalloy Soderberg paste, and `15_RESEARCH_GAPS.md` (§3, item 1) recommends purchasing `"ISO 14428:2019 (pitch/paste)"` for TOMM QC. **Action:** Remove from direct ferroalloy Soderberg QC list or label explicitly as adjacent aluminium cathode ramming-paste analogy only.
2. **`ASTM D3014` (TYPO FOR `ASTM D3104`):** Cited in `06_EXPERIMENTAL_FORMULATIONS.csv` (`A03-003` and `A09-F01`) as `"ASTM D3014 (Mettler SP)"`. `ASTM D3014` is actually flame height of cellular plastics; the Mettler Softening Point standard is **`ASTM D3104`**.
3. **`ISO 51902` (INVALID CODE — TYPO FOR `DIN 51902`):** Cited in `06_EXPERIMENTAL_FORMULATIONS.csv` (`A01-002`). No such ISO carbon standard exists; the 3-point flexural strength standard for carbon materials is **`DIN 51902`**.
4. **Aluminium ISO Test Suite (`ISO 12985-1`, `12986-1`, `12987`, `11713`, `18515`, `8005`, `5940-2`, `6998`, `9406`, `14420`, `14427`, `15906`, `9088`):** Scoped to carbonaceous materials for aluminium production; usable as *supporting/transferable* lab methods for baked carbon blocks or pitch, not ferroalloy SAF product specifications.
5. **Superseded Standards:** Multiple rows cite superseded versions (`YB/T 5215-1996`, `YB/T 5289-2001`, `GB/T 1431-2009`, `GB/T 1429-2009`, `GB/T 1427-2000`, `GOST 10200-83`, `GOST 22898-78`) alongside active revisions (`YB/T 5215-2015`, `YB/T 5289-2017`, `GB/T 1431-2019`, `GB/T 1429-2025`, `GOST 10200-2017`, `GOST R 70859-2023`).

### 5.2 Scientific Relevance & `document_type` Classifications
- **Relevance Corrections Applied in `BOT10_CORRECTED_REGISTRY.csv`:**
  - `A03-038` (Rigas 2019 thermal property thesis) & `A03-036` (Bullón 2007 customer QC paper) & `A07-023` (duplicate of `A03-015`): `A1_DIRECT_MANUFACTURING -> A2_DIRECT_PERFORMANCE`.
  - `A10-003` (Elkem Brazil corporate page) & `A10-047` (Elkem China corporate page): `A1_DIRECT_MANUFACTURING -> B2_SUPPORTING_PROCESS` (no manufacturing formulation data).
  - `A07-025` (Gasik 2010 electrocalcinator modeling): `B1_SUPPORTING_MATERIAL -> B2_SUPPORTING_PROCESS` (matches duplicate `A08-031`).
  - `A07-054` & `A07-055` (industrial SAF Söderberg electrode performance in PGM smelting): `C_ADJACENT_TRANSFER -> A2_DIRECT_PERFORMANCE` (direct SAF Söderberg operational mechanics).
  - *Confirmed Correct:* `A04-003` (recycled aluminum anode butts used as aggregate *inside ferroalloy Soderberg paste*) is legitimately `A1_DIRECT_MANUFACTURING`.
- **`document_type` Normalization:** 38 fragmented raw labels collapsed into 11 clean canonical types in `normalized_document_type`.

---

## 6. Reporting Bases, Mixed Manufacturer Measurements & Unsupported Numerical Claims

### 6.1 Formulation & Property Reporting-Basis Gaps (`06_EXPERIMENTAL_FORMULATIONS.csv`)
Contrary to the Engineering Rigor Notice in `16_TECHNICAL_FINDINGS.md`, **151 of 297 formulation rows (50.8%)** exhibit at least one reporting-basis deficiency:
- **153 rows** leave all three basis columns (`dry_aggregate_basis`, `total_paste_basis`, `binder_basis`) completely blank.
- **35 rows** explicitly note an unstated or ambiguous basis (e.g., `A07-F007` Chatterjee 1983 pitch %).
- **50 rows** report formulations in unnormalized `parts` / `phr` (chiefly Chinese patents in 份) without normalized wt% total-paste conversion.
- **34 rows** report pitch softening point without specifying test method (Ring & Ball vs Mettler vs Kraemer-Sarnow vs Cube-in-Air — which differ by 10–18 °C on the exact same pitch).
- **43 rows** report electrical resistivity without specifying baked/green state, baking temperature, or test method.
- **51 rows** report proximate analysis (ash, VM, moisture, FC) without specifying dry / air-dried / as-received / DAF basis.

### 6.2 Mixed Manufacturer Measurements (`agent10_specs.jsonl` & `16_TECHNICAL_FINDINGS.md` §3.2)
- **Blended Multi-Source Rows:** `A10-006` conflates 3 manufacturers (`A10-006` PCCL + `A10-007` Carbon Resources + `A10-021` Dev Energy); `A10-012` blends 2 R&D Carbon equipment pages (`A10-012` + `A10-013`); `A10-025` blends 2 unrelated OEMs (Fives Solios + SBM Mill).
- **Mixed Baking Temperatures & Standards:** Section 3.2 of `16_TECHNICAL_FINDINGS.md` compares baked resistivity side-by-side across **900 °C** (Ferroatlántica `A03-036`), **1000 °C** (Rheinfelden `ELPA 30/50L`, Graphite India `A10-042`, Amritesh `A10-016`), **1100 °C** (Rheinfelden `ELPA 30 L eco` `A10-038`), **950 °C** (`YB/T 5215`), and **unstated temperatures** (Ukrgrafit `A05-037`, Boote Godaz `A10-043`). Because baked resistivity drops sharply between 900 °C and 1100 °C, cross-vendor comparisons without a normalized baking temperature column are scientifically invalid.
- **Unit & Font-Encoding Inconsistencies:** Rheinfelden PDFs (`A10-035`, `A10-036`, `A10-037`) print `"mWm"` (Symbol-font artifact for `μΩ·m`, not milliwatt-meters); Amritesh (`A10-016`) reports strength in `kg/cm²` (`≥150 kg/cm² ≈ 14.7 MPa`); Boote Godaz (`A10-043`) reports density in `kg/m³` (`1580 / 1380 kg/m³`).

### 6.3 Unsupported / Inaccurate Numerical Statements in Markdown Reports
1. `16_TECHNICAL_FINDINGS.md` header claims `472 unique verified documents`, `120 unique patent families`, and `159 direct PDF links` — audited actuals are **465 unique documents**, **≤118 patent families**, and **157 distinct PDF URLs**.
2. `16_TECHNICAL_FINDINGS.md` uses non-registry shorthand (`A05 R1`, `A08 R1`, `A10 R2 (PDF)`) and 3 broken/orphan IDs (`A03-037`, `A04-F11`, `A07-037`) for key numerical claims.

---

## 7. Deliverables Produced & Baseline Integrity Verification

All deliverables are located in `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-10-DATA-AUDIT/`:
1. `BOT10_CORRECTED_REGISTRY.csv` — 472 rows (zero silent deletions; 465 `KEEP`, 7 `DUPLICATE_MERGE_CANDIDATE`, normalized types/families/years/relevance)
2. `BOT10_EVIDENCE_MAPPING.csv` — 70 rows (100% recovery of all 70 missing-ID rows in `06_EXPERIMENTAL_FORMULATIONS.csv`)
3. `BOT10_DUPLICATE_AUDIT.csv` — 96 rows (57 `14_DUPLICATE_REGISTER` verified, 7 new registry duplicates, 1 patent family overlap, 1 non-duplicate check, 2 duplicate PDF links, 13 on-disk PDF duplicate groups, 15 corrupt/HTML PDFs)
4. `BOT10_UNRESOLVED_RECORDS.csv` — 34 explicit unresolved/action-required items
5. `BOT10_QUALITY_REPORT.md` — this report
6. `checkpoint.json` & `AUDIT_SUMMARY.json` — final machine-readable audit summary & checkpoint

**Baseline Integrity Check:** Re-hashed all **18** files in `/workspace/TDRS_EMERGENCY_RESEARCH/19_MANIFEST_SHA256.json` -> **18/18 MATCHED, 0 mismatches.** Zero baseline files were modified.
