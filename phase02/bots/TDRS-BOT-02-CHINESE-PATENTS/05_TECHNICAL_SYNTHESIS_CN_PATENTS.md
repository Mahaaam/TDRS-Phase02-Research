# PROJECT TOMM Phase 02 — Chinese Soderberg Electrode Paste Patent Synthesis

**Bot:** TDRS-BOT-02-CHINESE-PATENTS
**Completed:** 2026-12-25 16:48:42 +03:30 (Asia/Tehran, UTC+3:30)
**Master Deliverables:** BOT02_CHINESE_PATENT_EXAMPLES.csv & BOT02_CHINESE_PATENT_EVIDENCE.jsonl

## 1. Corpus Audit & Extraction Summary
- Baseline Phase 01 CN patents audited (full Chinese HTML HTTP 200): **59 / 59 (100%)**
- Baseline CN patents with extracted worked/comparative examples: **43** (16 are equipment/calciner/calculation/recovery patents)
- Priority patents fully extracted (CN121627417B, CN103796366A, CN105655003A, CN105551569B): **4 / 4 (20 rows)**
- Newly discovered targeted CN patents fetched & extracted: **12** (**9 granted CN...B** + 3 CN...A)
- **Total unique CN patents with extracted examples:** **55**
- **Total extracted formulation rows:** **288** (191 worked examples, 97 comparative examples)
- Rows with explicit resistivity: **88** | UCS: **100** | density: **78**

### Breakdown by Formulation Basis (strictly separated)
- parts_by_weight_raw: **125** rows
- total_paste_100pct: **112** rows
- unclear_in_source: **38** rows
- dry_aggregate_100_plus_binder: **13** rows

## 2. Priority Patent Deep-Dive Highlights
1. **CN121627417B** (Wuhai Sunshine Carbon, granted 2026-04-10, 8 rows: 3 worked + 5 comparative): Total-paste basis (骨料:粉料:黏结剂:改性添加剂 = 60:16:20:4, 65:17:15:3, 55:15:25:5) with aggregate sub-ratios (无烟煤:残极:石墨碎:煅烧石油焦 = 40:40:10:10; 35:45:20; pure 55:45). Core-shell GO/nanocellulose/modified-pitch additive cuts 900C YB/T 4448-2014 resistivity from 65.3 uOhm*m (对比例1) to 27.6-30.8 uOhm*m and raises UCS from 21.5 MPa to 45.3-48.5 MPa.
2. **CN103796366A** (Fangda Carbon, 2014, 2 formulation rows + process): Classic closed-furnace SAF paste (密闭电极糊). Explicit dual-basis: total paste 炭素骨料 75-80% + 有机粘结剂 20-25% (中温沥青 80-90% + 蒽油 10-20%); aggregate basis 电煅无烟煤 20-30%, 煅烧石油焦粉 15-20%, 沥青焦粉 15-20%, 残阳极 20-30%, 人造石墨 7-8%, 天然土状石墨 7-8%; 6-tier PSD (20-30mm 4%, 12-20mm 19%, 8-12mm 15%, 4-8mm 9%, 0.075-4mm 26-28%, <0.075mm 25-27%).
3. **CN105655003A** (2016, 5 worked examples, parts_by_weight_raw, 50 kg/份): ECA 3-5 parts (6-18 & 3-6mm) + CPC 3-6 parts (1-3 & 0.080-1mm) + resin-modified pitch 1.2-1.8 + medium-temp pitch powder 1.0-1.2 + attapulgite & ZrO2 (0.08-0.12 each, <0.080mm). Ex5 vs conventional paste (YB/T 5215-1996): ash -29.2%, UCS +23.6%, resistivity -28.6%.
4. **CN105551569B** (granted 2018-09-25, 5 worked examples, parts_by_weight_raw, 50-90 kg/份): ECA 4-6 parts + CPC 2-4 parts + pitch-modified resin 1.0-1.8 + medium-temp pitch powder 1.5-1.8 + bentonite 0.05-0.10 + MoSi2 0.05-0.15; 5-tier PSD (6.25-15.5 down to 0.08-0.14mm); kneaded 155-175C for 60-90 min; flowability D=phi1/phi2 at 300C kept in 1.0-2.0 (Ex5 optimal); Ex5 vs GB Grade 1: ash -38.75% to -59.17%, UCS +0.72-0.82x, resistivity -18.46% to -29.33%, bulk density +13.77%.

## 3. Newly Discovered Granted CN...B Patents Added (9 Granted B + 3 A)
- Granted CN...B: CN121181951B (8 rows), CN121342531B (10 rows), CN122079540B (6 rows), CN105513664B (5 rows), CN103864048B (4 rows), CN101696003B (1 row), CN106376121B (5 rows with properties), CN109768277B (3 rows), CN102345142B (4 rows).
- Targeted CN...A: CN121895062A (6 rows), CN119547159A (1 row), CN105884383A (22 rows).

## 4. Data Integrity & Source-Access Notes
- Zero invented values: Where Google Patents CNIPA XML omits the HTML table body for 表1/表2, property cells are left blank (or hold verbatim narrative ratios) and transparently tagged in comparative_example_notes.
- /workspace/TDRS_EMERGENCY_RESEARCH/ remained 100% read-only and untouched.

---

## 5. Wave 2 Gap Expansion Summary (30 Additional Granted CN...B Patents)
**Updated:** 2026-12-25 17:01:03 +03:30 (Asia/Tehran, UTC+3:30)
- **Wave-2 new patents added:** **30** (**30 / 30 granted CN...B**, publication years **2010-2026**, including **16 granted in 2018-2026**).
- **Theme breakdown:** Theme A (ECA/CPC & carbon electrode aggregate substitution): **12** | Theme B (closed-furnace, eco/low-PAH, anti-break & ramming pastes): **9** | Theme C (PSD grading & modified coal-tar pitch binders): **9**.
- **Wave-2 rows appended:** **133** (**107** worked examples, **26** comparative examples), with all **288 Wave-1 rows preserved 100% intact**.
- **Combined Wave 1 + Wave 2 totals:** **421 total rows** (**298** worked, **123** comparative) across **85 unique CN patents** (out of **101** total audited CN patents: 59 baseline + 12 Wave-1 new + 30 Wave-2 new).
- **Combined property coverage:** Resistivity: **103** rows | UCS: **135** rows | Bulk/true density: **126** rows | Thermal/porosity/ash/flexural: **148** rows.
- **Combined basis_type breakdown:** total_paste_100pct: 196, parts_by_weight_raw: 138, unclear_in_source: 74, dry_aggregate_100_plus_binder: 13.

### Top Wave-2 Granted CN...B Quantitative Lab Highlights
1. **CN113336552B** (2023, Theme C — low-resistivity carbon anode block, 6 worked examples): resistivity **40.6-41.7 uOhm*m**, UCS **58.8 MPa**, bulk density **1.63 g/cm3**, porosity **18.9%**.
2. **CN113737224B** (2023, Theme A — continuous Soderberg anode & paste, 11 rows: 6 worked + 5 comp with Table): UCS **30 MPa**, bulk density **1.53 g/cm3**.
3. **CN117700241B** (2025, Theme B — eco-friendly high thermal-conductivity carbon ramming paste, 11 rows: 6 worked + 5 comp): bulk density **1.78 g/cm3**, thermal conductivity **27.28 W/(m*K)**.
4. **CN114988889B** (2023, Theme B — eco-friendly binder ultra-microporous carbon block, 4 worked examples): UCS **66 MPa**, apparent porosity **9.7%**.
5. **CN121135422B** (2026, Theme A — coal-tar pitch self-sintering high-density carbon, 6 rows: 5 worked + 1 comp): bulk density **1.65 g/cm3**, UCS up to **166 MPa**.
6. **CN101255572B** (2010, Theme C — calcined anthracite carbon anode, 3 worked examples): resistivity **62 uOhm*m**, UCS **35.8 MPa**, bulk density **1.54 g/cm3**, true density **1.97 g/cm3**.
7. **CN103952721B** (2016, Theme B — semi-coke carbon anode, 5 worked examples): resistivity **40 uOhm*m**, UCS **35 MPa**, true density **2.1 g/cm3**, ash **0.45 wt%**.
8. **CN103249194B** (2016, Theme A — large-diameter high-graphite carbon electrode): resistivity **10.0-15.0 uOhm*m**, flexural strength **9.0-10.0 MPa**, ash **<=2.0%**.
9. **CN102887503B** (2014, Theme C — reduced coal-tar pitch content carbon products, 4 worked examples): bulk density **>1.64-1.68 g/cm3**.
10. **CN102051060B** (2012, Theme C — inorganic-modified coal-tar pitch, 4 worked examples): UCS **+6.8%**, bulk density **+3.5%**.
11. **CN105074970B** (2019, Theme A — Elkem/CN granted method for manufacturing Soderberg electrode paste).
