# TDRS-BOT-06-LAB-STANDARDS — Phase 02 Verification Summary

**Date:** 2026-12-25 (Asia/Tehran, UTC+3:30)  
**Coordinator:** TDRS-MASTER-02  
**Output Directory:** `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-06-LAB-STANDARDS/`  
**Shared Baseline Integrity:** `/workspace/TDRS_EMERGENCY_RESEARCH/` was strictly READ-ONLY and remains 100% untouched.

---

## 1. Deliverable Counts
- **`BOT06_STANDARDS.csv`**: **39 independently verified standards** (all 12 named standards + ISO 14428:2019 + ISO 12985/12986/12988/18515/11713/6998 + YB/T 5215-2015, YB/T 5189-2022, GB/T 24525-2009, GB/T 1431-2019, GB/T 1427-2016, GB/T 24526-2009, GB/T 3074.4-2016 + ASTM D3104-25, D2318-25, D4072-23, D2416-25, C611, C695-21, C559, D2638 + GOST 9951, GOST 22692-77).
- **`BOT06_LAB_METHODS.csv`**: **12 laboratory test method groups** covering **all 11 required categories** (sampling, ash, sulfur, volatile matter, bulk/true density, porosity, electrical resistivity, compressive/flexural/diametral tensile strength, thermal expansion, paste flowability/elongation/plasticity, laboratory baking) plus **binder pitch QC** (Mettler SP, QI, TI, beta-resin, coking value).
- **`BOT06_QC_EQUIPMENT.csv`**: **17 verified QC laboratory instruments/rigs** (explicitly covering R&D Carbon RDC-165 BF12, RDC-150, RDC-185, RDC-135, RDC-187, RDC-175, RDC-169, RDC-179; GosNIIEP UESP-1 & AO Uralelectrodin UESP-2/UESP-21; Mettler Toledo DP70/DP90; Micromeritics AccuPyc II 1340; LECO 832 Series; NETZSCH DIL 402; GOST R 70859-2023 baking/flowability rigs; UTM; sample prep & QI/TI rigs).

---

## 2. Critical Verification Findings & Baseline Discrepancies

1. **ISO 14428:2019 Misclassification in Baseline (HIGH-PRIORITY CORRECTION):**
   - Verified directly on [iso.org/standard/73942.html](https://www.iso.org/standard/73942.html): **ISO 14428:2019** (Edition 2, published 2019-11, reviewed and confirmed in 2025, ISO/TC 226, 7 pp.) is titled *"Carbonaceous materials for the production of aluminium — Cold and tepid ramming pastes — Expansion/shrinkage during baking"*.
   - **Discrepancy:** Baseline `15_RESEARCH_GAPS.md` (Sec 1.1) and `16_TECHNICAL_FINDINGS.md` cite ISO 14428:2019 alongside GOST R 70859-2023 and YB/T 5054-2015 as a standardized Soderberg SAF lab baking protocol. In reality, ISO 14428:2019 applies exclusively to **aluminium reduction cell cold/tepid ramming paste expansion/shrinkage**, NOT ferroalloy Soderberg self-baking electrode paste.
   - Similarly, ISO 12985-1/2:2018, ISO 12986-1/2:2014, ISO 12988-1:2000, ISO 12988-2:2004, ISO 18515:2014, and ISO 11713:2000 are ISO/TC 226 **aluminium-cell carbon standards** that are widely *adapted* in SAF paste laboratories (e.g., via R&D Carbon RDC-150/135/187) for baked core characterization, whereas **GOST R 70859-2023**, **YB/T 5215-2015**, **YB/T 5054-2015**, and **YB/T 5289-2017** are the true **direct ferroalloy SAF Soderberg paste standards**.

2. **GOST R 70859-2023 Full Direct Verification (Official PDF Extracted):**
   - Developed by **AO "Uralelectrodin"** (TC 109), approved 2023-08-23 (Order No. 709-st), effective **2024-04-01**, introduced for the first time as a national standard for electrothermal SAF Soderberg paste.
   - **Exact Repeatability ($r$, $P=0.95$) verified from Section 9:**
     - Cone flowability $K = d_p / d_n$ (Sec 9.2.4, 250 ± 20 °C × 30 min, 20–40 mm fraction, 150 ± 1 g): **≤ 8% relative**.
     - Volatile matter (Sec 9.3, per GOST 9951): **≤ 2% relative**.
     - Ash content (Sec 9.4, per GOST 22692-77, 1 g ± 0.0002 g): **≤ 6% relative**.
   - **Exact Lab Baking Protocol (Sec 9.5):** Preheat 150 ± 10 °C (60 ± 5 min) → pack 4 cardboard-lined split stainless casings at 3.0–3.5 kg/cm² (5.5 kg weight, 2–5 min) → embed in 0.5–5 mm carbon packing coke → shaft furnace ramp 2 h at 100 ± 10 °C/h, then 8 h uniformly to 900 °C, soak 3 h at 900 ± 20 °C, furnace-cool ≤ 200 °C → discard bottom 50 ± 2 mm of Ø60 ± 2 mm baked cylinders, cut H = 60 ± 1 mm for SER (GOST 23776) and diametral tensile (GOST 23775).
   - **Printed Typo Flagged in Official Table 1:** Row 4 header prints `Ом · м` instead of `мкОм · м` (`μΩ·m`), whereas the numerical limits (`75–90`, `90–150`, `65–80`) are unambiguously `μΩ·m`.

3. **Chinese Standard Consolidations (2024–2026 Active Status):**
   - **GB/T 1429-2025** (*Proximate analysis of carbon materials*, issued 2025-08-29, effective **2026-03-01**): Active; consolidates and replaces `GB/T 1429-2009` (ash) and `GB/T 24527-2009` (intrinsic moisture).
   - **GB/T 24203-2024** (*Bulk density, true density, true porosity, open porosity*, issued 2024-09-29, effective **2025-04-01**): Active; consolidates and replaces `GB/T 24203-2009`, `GB/T 24528-2009`, and `GB/T 24529-2009`.
   - **YB/T 5215-2015** (*Electrode paste*, effective 2016-01-01): Confirmed **Active** (supersedes `YB/T 5215-1996`).
   - **YB/T 5189-2022** (VM, effective 2023-04-01), **GB/T 1431-2019** (UCS, effective 2020-05-01), **GB/T 24525-2009** (SER), **YB/T 5054-2015** (sample prep/baking), **YB/T 5289-2017** (elongation), and **YB/T 4600-2018** (ECA) are all confirmed **Active**.

4. **GosNIIEP UESP-1 → AO Uralelectrodin UESP-2 / UESP-21 Lineage Verified:**
   - **GOST 4668-75** (Clause 2.1) normatively specifies **GosNIIEP UESP-1** (0.315–0.400 mm powder compacted at 5.88 ± 0.03 MPa, annual verification).
   - Its modernized commercial successor from **AO Uralelectrodin** (Chelyabinsk, successor to GosNIIEP) is **UESP-2 / UESP-21** (Russian State Register of Measuring Instruments #40565-09, TU 4215-001-00201023-2008, range 5–10,000 μΩ·m, permissible relative error ±2.5%).
