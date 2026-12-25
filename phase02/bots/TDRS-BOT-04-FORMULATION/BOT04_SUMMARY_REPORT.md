# TDRS-BOT-04-FORMULATION — Technical Synthesis Report
**Project:** PROJECT TOMM Phase 02 — Söderberg Self-Baking Electrode Paste for Ferroalloy SAFs  
**Specialist Bot:** TDRS-BOT-04-FORMULATION  
**Coordinator:** TDRS-MASTER-02  
**Completed:** 2026-12-25 17:21 Tehran time (UTC+3:30)  
**Audit Status:** PASSED (0 errors; exact 26 required schema columns verified; zero mixed reporting bases; zero fabricated/interpolated values; `/workspace/TDRS_EMERGENCY_RESEARCH/` untouched)

---

## 1. Deliverable Inventory & Exact Verified Counts

All deliverables are persisted in `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-04-FORMULATION/`:

1. `BOT04_FORMULATION_DATABASE.csv` (90 KB) — **82 formulation rows** across **24 unique verified sources** (exact 26 required schema columns + 8 provenance columns).
2. `BOT04_SUBSTITUTION_MATRIX.csv` (47 KB) — **105 controlled intra-study pairwise comparisons** across **15 substitution series**.
3. `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` (146 KB) — **82 JSONL records** in 1:1 schema parity with the CSV database.
4. `checkpoint.json` — Final status `COMPLETED` with verified counts and file paths.
5. `BOT04_SUMMARY_REPORT.md` — This technical synthesis.

### Exact Count Breakdown
| Metric | Count |
|---|---:|
| Unique verified sources | **24** |
| — `direct_soderberg` sources | **22** |
| — `adjacent_transfer` sources | **3** *(Note: `BOT04-PIROGOV-2006` spans both direct Söderberg paste and adjacent cathode/carbon-electrode series)* |
| Total formulation rows (`BOT04_FORMULATION_DATABASE.csv` / `.jsonl`) | **82** |
| — `direct_soderberg` rows | **63** |
| — `adjacent_transfer` rows | **19** |
| — `experimentally_demonstrated` rows (database) | **82** |
| — `mathematical_inference` rows (database) | **0** |
| Controlled substitution series (`BOT04_SUBSTITUTION_MATRIX.csv`) | **15** |
| Total pairwise substitution rows | **105** |
| — `direct_soderberg` pairwise rows | **58** |
| — `adjacent_transfer` pairwise rows | **47** |
| — Rows with `experimentally_demonstrated` measured pairs | **105** |
| — Rows with clearly labeled `mathematical_inference` derived Δ / Δ% | **100** *(5 rows are qualitative or range-bounded)* |

---

## 2. Core Scientific Findings (Experimentally Demonstrated vs. Mathematical Inference)

### A. ECA vs. GCA (Calcination Degree of Anthracite)
1. **Direct Söderberg Paste (`CN120794627A`, Series S23, baked 1000 °C):** 1:1 substitution of common calcined anthracite (GCA) for electrically calcined anthracite (ECA) at fixed CPC (25 parts) + graphite (10 parts) + binder **reduces compressive strength** from **31.2 → 27.9 MPa** *(derived Δ: −10.6%)*, **reduces bulk density** from **1.52 → 1.46 g/cm³** *(−3.9%)*, **raises ash** from **5.3 → 9.6%** *(+81.1%)*, and **slightly raises electrical resistivity** from **37.2 → 38.5 μΩ·m** *(+3.5%)*.
2. **Direct Söderberg Paste (`Pirogov & Seleznev 2006`, NovEZ, Series S01):** Replacing GCA (60%) + technical graphite GNT (15%) with graphitized thermoanthracite APG (80%, 0% GNT) **lowers electrical resistivity** from **73 → 61 μΩ·m** *(−16.4%)* while achieving tensile strength **2.8 MPa** and flowability **Kt = 2.2** — eliminating expensive petroleum-coke-based technical graphite.
3. **Adjacent Transfer — Cathode Bottom Blocks (`Pirogov & Seleznev 2006`, Series S02, same plant):** 1:1 replacement of GCA (60%) by ECA (60%) at fixed 40% GNT lowers ER (**36 → 34 μΩ·m**, −5.6%), raises thermal conductivity (**11.0 → 14.0 W/(m·K)**, +27.3%), lowers CTE (**3.3 → 3.1 ×10⁻⁶ /K**, −6.1%), and lowers Young's modulus (**9.0 → 8.0 GPa**, −11.1%), while slightly lowering CCS (**42 → 37 MPa**, −11.9%).
4. **Adjacent Transfer — 2850 °C Graphitized Electrodes (`US4534951A`, Union Carbide, Series S06):** At 20% substitution into Premium CPC, all three calcination grades (Type B ECA ~2200 °C, Type C low-power ECA ~1400 °C, Type D rotary-kiln GCA 1200–1250 °C) preserve bulk density (1.69–1.72 vs 1.70 g/cm³) and ER (6.3–6.7 vs 6.5 μΩ·m) after 2850 °C graphitization, reduce with-grain CTE (0.98 → 0.75–0.81 ×10⁻⁶ /°C), and sharply reduce against-grain flexural strength (1603 → 978–1194 psi). *Caveat: 2850 °C graphitization partially graphitizes anthracite, unlike 900–1000 °C Söderberg baking.*

### B. ECA vs. CPC in Direct Söderberg Electrode Paste (1000 °C & 900 °C)
Evidence across independent studies reveals a **clear, repeatable split between standard commercial CPC vs. densified/graphitized CPC**:
1. **Standard Commercial Dual-Grade QC Specs (Baked 1000 °C — Graphite India S14, Western Electrodes S15, Amritesh S16):** Across all three Indian dual-grade manufacturers, **100% ECA-based paste** consistently guarantees **lower electrical resistivity** (≤70 vs ≤80 μΩ·m; 65–70 vs 85–90 μΩ·m; ≤80 vs ≤90 μΩ·m), **higher CCS** (≥250 vs ≥200 kg/cm²; ≥175 vs ≥150 kg/cm²), **higher baked apparent density** (≥1.45 vs ≥1.35–1.40 g/cm³), and **lower porosity** (≤30% vs ≤35%) than **100% standard CPC-based paste**, at the trade-off of **higher ash** (≤5–5.5% vs ≤1.0%).
2. **Ferroatlántica Commercial Benchmark (`Bullón & Pérez, INFACON XI 2007`, Baked 900 °C, Series S12):** Anthracitic Paste 2 (3.9% ash) exhibits **lower ER** (**84 μΩ·m** vs **89–104 μΩ·m** for coke-containing Pastes 1 & 3), **much lower baking shrinkage 500–950 °C** (**0.1% vs 0.5%**), and **lower Young's modulus** (**1.8 vs 3.2–5.0 GPa**), but **much higher segregation index** (**9.4% vs 4.0–4.7%**) and slightly lower baked apparent density (**1.32 vs 1.34–1.35 g/cm³**).
3. **Densified / Graphitized CPC Exceptions (`NML_6018` S08, `NML_3172` S11, `US3065094A` S04, `CN119008074A` S26):** When petroleum coke is specially processed into **Dense Carbon Aggregate (DCA)** (`NML_6018` at 1000 °C: BD 1.49 vs 1.37 g/cm³, CCS 250–280 vs 180–210 kg/cm², ER 80–85 vs 85–90 μΩ·m; `NML_3172` at 1200 °C: ER 37 vs 175 μΩ·m), **prebaked anode slotting powder** (`CN119008074A`: Ash 0.69–0.88%, ER 51–53 μΩ·m, BD 1.45–1.49 g/cm³), or **~30%-graphitized petroleum coke** (`US3065094A`: ER 48–64 μΩ·m, bending 45–51 vs 25–35 kg/cm²), CPC-derived aggregates **match or outperform** ordinary calcined anthracite.

### C. Mixed ECA + CPC Formulations & Grain-Size Allocation
Industrial Chinese and European Söderberg paste studies (`Gao Chuan et al. 2013` S17, `CN105590661B` S24, `CN105655003A` S25, `CN105551569B` S20, `US10560987B2` S13) show a consistent structural architecture when blending anthracite and petroleum coke:
- **Coarse fraction (1–20 mm):** Predominantly **ECA** (or GCA in Rheinfelden Ex 1–2) to provide structural skeleton, thermal shock resistance, and low shrinkage.
- **Fine fraction (0–4 mm / 0–0.21 mm dust):** Predominantly **CPC** (e.g., 43% CPC 4–0 mm + 57% ECA in Gao Chuan 2013; 50:50 coarse ECA / fine CPC in CN105590661B & CN105655003A) to reduce ash, improve packing/segregation stability, and tune binder demand.
- **Binder demand (`US10560987B2`, Rheinfelden):** 100% ECA aggregate (Ex 3) required **26 wt%** hard bitumen vs **24 wt%** for coke-rich Ex 2 and **22 wt%** for GCA-rich Ex 1 (total paste basis).

---

## 3. Methodological Discipline & Limitations
- **Zero base mixing:** Every row explicitly records both `aggregate_reporting_basis` and `total_paste_reporting_basis` (e.g., `wt%_dry_aggregate`, `wt%_total_paste`, `parts_per_100_dry_aggregate`, `parts_by_weight`, `proprietary_undisclosed`). No values were converted across bases without disclosed binder fractions.
- **Strict evidence separation:** All 82 rows in `BOT04_FORMULATION_DATABASE.csv` and `BOT04_EXPERIMENTAL_EVIDENCE.jsonl` are `experimentally_demonstrated`. All calculated absolute and percentage deltas in `BOT04_SUBSTITUTION_MATRIX.csv` are isolated in dedicated columns with `derived_evidence_type = mathematical_inference`.
- **Unreported/paywalled data:** Missing fields and paywalled academic full-text values (e.g., `Walker et al. 1966`, `Bazhin et al. 2023`) are strictly marked `NR` with zero fabrication or interpolation.
