# PROJECT TOMM Phase 02 — TDRS-BOT-05-PSD-BINDER Technical Summary

**Agent:** `TDRS-BOT-05-PSD-BINDER`  
**Coordinator:** `TDRS-MASTER-02`  
**Completed:** 2026-12-25 16:51:21 +03:30 (Asia/Tehran, UTC+3:30)  
**Output Directory:** `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-05-PSD-BINDER/`  
**Baseline Preserved (READ-ONLY):** `/workspace/TDRS_EMERGENCY_RESEARCH/` (untouched)

---

## 1. Deliverable Manifest & Integrity Verification

| Deliverable File | Rows | A1 (Direct Primary) | A2 (Direct Secondary/Std/Patent) | C_ADJACENT_TRANSFER | Size (bytes) | SHA256 |
|---|---:|---:|---:|---:|---:|---|
| `BOT05_PARTICLE_SIZE.csv` | 50 | 10 | 34 | 6 | 43102 | `7cb732e1c521bda323cf034e9462e07a2e0a3143956079042b02fce2e18f68a7` |
| `BOT05_BINDER_DATABASE.csv` | 35 | 10 | 18 | 7 | 28368 | `5d8aa95ebb1d5583e9a94e29d11b58f9552a29f318ca4efdbe78353ab61139ea` |
| `BOT05_RHEOLOGY.csv` | 30 | 9 | 17 | 4 | 28517 | `a4a4eba9c84dc4642546c3c2be236353f537ebb34e18fc554e41b968cba876db` |
| **TOTAL STRUCTURED ROWS** | **115** | **29** | **69** | **17** | **99987** | Verified |

- **Checkpoints:** `checkpoint.json` (finalized) + `checkpoints/checkpoint_01_baseline_audit.json/.md` + `checkpoints/checkpoint_final.json`.
- **Full-Text PDFs Parsed (13):** Skjeldestad (2019 NTNU PhD), Holm (2017 NTNU MSc), Coutouly (2020 KTH MSc), Bullón & Pérez (2007 INFACON XI), Larsen et al. (2004 INFACON X), Eidet et al. (2018 INFACON XV), Chatterjee (`NML_6018`, `NML_9.01`), Prabhakaram (`nml_3172`), `GOST R 70859-2023`, Kamilova (Oxford/Elkem), Hohl/Eirich (2016 ICSOBA `CB04`), Kim et al. (2026 MDPI *Processes* 15(1):8).

---

## 2. Key Quantitative Findings Across All 8 Technical Pillars (Strict A1/A2 Separation)

### Pillar 1 — Aggregate Particle-Size Grading (PSD) [`A1` / `A2`]
- **Elkem Industrial Soderberg ECA Grading (`SKJ-2019` Table 4-1, `A1`):** +12.5 mm <5%, +4 mm >35%, +1 mm 40–60%, +123 µm >70%, +63 µm >70%; $D_{90} = 10.6	ext{ mm}$ (3-fraction SP) vs $12.3	ext{ mm}$ (2-fraction LP).
- **Geometric Jamming & Wall-Effect Rules:**
  - Skjeldestad (`A1`, Table 4-11): Coarse-grain bridging/viscosity spike occurs universally when flow-channel height $h le (5.1	ext{–}5.2) 	imes D_{90}$ (62.7 mm for LP, 54.8 mm for SP).
  - Skjeldestad (`A1`, Table 4-12): At **60 wt% coarse (52–53 vol%)**, paste flow is severely restricted; at **70 wt% coarse (61.8–62.8 vol%)**, **ZERO FLOW** (complete granular jamming).
  - Chinese SAF rule (`A04-F08`, `A2`): $D_{max} le rac{1}{30}	ext{ Casing ID}$.
- **Fines & Superfines Control:** Closed-SAF ECA+CPC blends (`A04-F01`, `A1`) use $ge 28	ext{ wt%}$ of $-0.075	ext{ mm}$ fines; Rheinfelden Carbon (`US10560987B2`, `A2`) specifies dust $le 0.21	ext{ mm}$ at **4500–6000 cm²/g Blaine**. Recycled hard anode butts optimize at **20 wt% in the 8–20 mm cut** (`A04-F03`, `A2`).

### Pillar 2 — Packing Density & Void Fraction [`A1`]
- **ECA Density & Porosity (`SKJ-2019` Table 4-2, `A1`):** Coarse ECA He true density = **1.849 g/cm³**, water envelope density = **1.665 g/cm³** → intraparticle open porosity = **9.95%**; Vibrated Bulk Density (VBD) = **1.014 g/cm³** → interparticle void fraction = **39.1%**.
- **Calcination-Temperature Control of Porosity & BET (`HOLM-2017` Tables 4.4–4.5, `A1`):** Raw anthracite (21.30% porosity, 15.58 m²/g BET) peaks at 600 °C (**27.39 m²/g BET**), then collapses at 1100 °C GCA (9.09% porosity, **0.16 m²/g BET**) and 1800 °C ECA (**8.71% porosity, 0.66 m²/g BET**), before reopening at 2650 °C graphitization (14.53% porosity, 2.47 m²/g BET). Under-calcination (<1100 °C) severely spikes pitch absorption.
- **Triaxial 3-Component Packing (`NML-3172`, `A1`):** Setting $D_{	ext{medium,max}} approx 0.25 	imes D_{	ext{coarse,max}}$ + fine filler achieves dry packing density **~1.30 g/cm³**.

### Pillar 3 — Binder Demand & Optimum Binder Content (OBC) [`A1` / `A2`]
- **Industrial Soderberg SAF Range:** **22–28 wt%** total paste basis (vs **14–16 wt%** for vibrocompacted prebaked Al anodes).
- **Direct OBC Sweeps (`A1`):**
  - `A04-F01` (57:43 ECA:CPC, $ge 28%$ $-0.075	ext{ mm}$): 20–24% pitch sweep → OBC = **23 wt%** (minimum 920 °C baked resistivity **58.73 µΩ·m**; over-pitching to 24% jumps resistivity back to 79.77 µΩ·m and drops BD 1.50 → 1.45 g/cm³).
  - `NML-6018` Table 5: Raising pitch from 28% → 30% (over-pitched) doubles plasticity (15 → 30%) but **collapses baked CCS by 39% (94 → 57 kg/cm²)** and drops baked BD (1.38 → 1.32 g/cm³). Adding 10% graphite fines drops plasticity 15 → 5% (requiring +1–2 wt% extra pitch).
  - `A09-002` (1970, `A1`): Proves OBC for peak baked strength is strictly lower than minimum binder for green self-leveling flow.
  - `A09-009` (2013 TMA, `A1`): Above the **450–475 °C baking isotherm**, CTP shrinks **~12%** while ECA expands **+0.6 to +1.0%** (~13% differential strain), explaining why over-pitching causes baking-zone cracking.

### Pillar 4 — Pitch Properties [`A1` / `A2` / `C_ADJACENT_TRANSFER`]
- **Elkem Industrial Soderberg CTP (`SKJ-2019` Table 4-3, `A1`):** Mettler SP **66.7 °C** (85 °C Mettler for briquettes in `LARSEN-2004`), CV **41.7%**, Ash **0.09%**, TI **18.4%**, QI **5.52%**, $eta$-resin (TI − QI) **12.88%**, density **1.268 g/cm³**, viscosity at 100 °C = **2.941 Pa·s**, distillation 20–360 °C = **3.6%**.
- **SP Scale Conversion Warning (`A09-017/018`, `C_ADJACENT_TRANSFER`):** $	ext{SP}_{	ext{Mettler}} approx 	ext{SP}_{	ext{R&B}} + (2	ext{–}5	ext{ °C}) approx 	ext{SP}_{	ext{Kraemer-Sarnow}} + (10	ext{–}14	ext{ °C})$. Never compare Chinese R&B or Indian/Russian K&S specs directly to European Mettler specs without conversion!
- **Furnace-Type SP Envelope (`A04-F08`, `A2`):** Closed SAF 80–90 °C (R&B), Open SAF 85–95 °C (R&B), High-Si SAF (>1600 °C) $ge 100	ext{ °C}$.
- **Low-PAH & Petroleum Pitch Alternatives:** Eramet/Elkem 2024 (`A09-005`, `A1`) validated **>95% PAH reduction** on a 33 MW SiMn SAF; Koppers `US5746906A` (`A2`) 60:40 CTP/pet-pitch cuts B(a)P eq by 44%; `A09-003` (`A1`) rescues QI-free petroleum pitch using **2.5–5 wt% colloid-milled furnace black** (synthetic QI).

### Pillar 5 — Wettability & Interfacial Chemistry [`C_ADJACENT_TRANSFER`]
- Direct sessile-drop contact-angle measurements on 1800–2000 °C ECA remain a literature gap (Phase 02 confirms only 3 direct `A` records vs rich Al-anode CPC literature: `ZHANG-2025`, `SARKAR-2014`, `LU-2017`).
- **Key Transferable Mechanisms:** Contact angle decreases with $T$ and time; pitch heteroatoms (O, N, S) and aggregate surface oxygen functional groups enhance wetting; excess primary $alpha_1$-QI (~0.1–1 µm) filters out at pore mouths (**QI filtration**), blocking deep pore penetration.
- **Non-Transferable Boundary:** 1800–2000 °C ECA has far lower surface oxygen functional group density and lower open porosity (8.7–10.0%) than 1250–1350 °C sponge CPC (15–22%), making ECA intrinsically harder to wet and more prone to pitch segregation!

### Pillar 6 — Kneading & Mixing Dynamics [`A1` / `A2` / `C_ADJACENT_TRANSFER`]
- **Soderberg Lab & Plant Benchmarks:** Skjeldestad (`A1`): Eirich high-intensity mixer, **180 °C preheat** ($T_{	ext{mix}} - 	ext{SP} approx 113	ext{ °C}$), **1 min dry + 5 min wet**. Industrial lines (`A04-041`, `A2`): separate dry preheating (150–180 °C) from liquid-pitch kneading; forming controlled to **70–99 °C** before water cooling (`SU1810297A1`, `A2`).
- **Adjacent Equipment Benchmarks (`C_ADJACENT_TRANSFER`):**
  - Eirich RV23Conti → RV24Conti (`HOHL-2016`): **3.7 → 4.6 kWh/t** specific mixing energy at 35 t/h, retention **3.9 → 4.3 min**, discharge temp control **$pm 2	ext{ °C}$**.
  - Buss KX 540 DT (`A10-010`): 400 kW at 20–42 t/h → **9.5–20.0 kWh/t** with gentle shear that minimizes coarse-grain attrition.
  - Staged Fines-First Pre-Kneading (`CN117843367A`): pre-kneading $<0.075	ext{ mm}$ fines + pitch before adding coarse aggregate cut baked resistivity by **23.9% (88 → 67 µΩ·m)** at 1-ton scale.

### Pillar 7 — Segregation Mechanisms [`A1` / `A2`]
- **Anthracitic vs Coke Paste Segregation (`BULLON-2007` Table 1, `A1`):** Pure anthracitic Paste 2 suffered **9.4% segregation** (and 60% cone penetration, low 1.8 GPa Young's modulus), whereas coke-containing Paste 3 cut segregation by >57% to **4.0%** (23% cone penetration, 5.0 GPa modulus, 12.5 MPa CCS).
- **Molten-Column Thermal-Induction Segregation (`KAMILOVA-ELKEM`, `A09-049`, `A09-050`, `A1`/`A2`):** Tight copper-tube-to-casing clearance induces excess preheat → viscosity drops → pitch floats upward forming a low-viscosity "swamp" while coarse ECA sinks (Stokes settling $v_s propto (ho_{	ext{agg}}-ho_{	ext{pitch}})r^2/eta$ when yield stress $	au_y$ is exceeded).
- **Briquette Advantage (`LARSEN-2004`, `A1`):** Briquette charging rarely segregates compared to overheated cylinder columns, but steel casing wall friction carries **~50–62% of briquette weight at 70 °C**, creating bridging risk if column height/slipping is poorly controlled.

### Pillar 8 — Green Paste Flowability & Rheology [`A1` / `A2`]
- **Industrial SAF Shear Rate & Melting Window (`SKJ-2019`, `LARSEN-2004`, `A1`):** Real SAF electrode shear rates are ultra-low (**$5	imes 10^{-5}$ to $2	imes 10^{-4}	ext{ s}^{-1}$**). Major paste compression occurs at **50–80 °C** (reaching ~40% of initial height by 80 °C); briquette densification begins at **57 °C — 28 °C below the 85 °C Mettler SP** due to high local contact-point stress!
- **Standard QC Operating Windows (`A1`/`A2`):**
  - Plasticity (300 °C × 45 min): **15–40%** general (`SKJ-2019`, `TEMCO`), optimal tight window **15–31%** (`BULLON-2007` Paste 3 = 31% ±5%; `TEMCO` C/D = 15–25%).
  - `GOST R 70859-2023` Flowability Coefficient: **1.6–2.8** (ЭМ-А/Б), **1.8–2.3** (ЭМ-С); briquette caking >50 kg prohibited.
  - `YB/T 5054-2015` Elongation: **5–20%**.
  - Minimum Column Static Head (`A04-F06`): **$ge 2.8	ext{–}4.0	ext{ m}$ (~0.035–0.05 MPa)** required to eliminate hard breaks.

---

## 3. Strict Transferability Matrix (`C_ADJACENT_TRANSFER` → Ferroalloy Soderberg SAF)

| Phenomenon / Finding | Transfers Directly? | Boundary & Required Modification for TOMM |
|---|---|---|
| CTP $alpha_1$-QI / $eta$-resin / $gamma$-resin chemistry & SP scale conversions | **YES (Direct)** | Convert R&B/K&S to Mettler SP; target 65–95 °C Mettler SP, QI 5–12%, $eta$-resin $ge 12%$. |
| QI pore-mouth filtration & heteroatom-assisted wetting | **YES (Mechanism)** | Re-measure sessile-drop contact angle on TOMM's 1800–2000 °C ECA (lower surface oxygen than CPC). |
| Eirich intensive mixing/cooling ($pm 2	ext{ °C}$), Buss KX gentle shear, fines-first pre-kneading | **YES (With T scaling)** | Lower mixing/cooling temp by 25–40 °C for lower-SP Soderberg CTP; verify Buss pin clearance for $D_{max}$ 15–20 mm. |
| McGeary / Fuller / Andreasen packing ($q approx 0.30	ext{–}0.37$, $D_{	ext{coarse}}/D_{	ext{fine}} ge 7$) | **PARTIAL** | Keep coarse fraction $<50	ext{–}55	ext{ wt%}$ (<45–50 vol%) to stay safely below Skjeldestad's 52–62 vol% gravity-flow jamming limit. |
| Prebaked Al-anode OBC (14–16 wt%) & 110 °C SP pitch | **NO (Do NOT transfer)** | Gravity-driven Soderberg SAF self-leveling requires **22–28 wt%** binder and **65–95 °C** SP pitch. |
| 1100 °C ring-furnace / 2850 °C graphitized CTE & strength benchmarks | **NO (Do NOT transfer)** | Must benchmark at 900–1000 °C self-baking endpoint under `GOST R 70859-2023` / `YB/T 5054-2015`. |

---

## 4. Remaining Data Gaps for TOMM Lab DoE
1. **Direct sessile-drop contact angle ($T_w$, penetration rate) of 65–90 °C CTP on TOMM's actual 1800–2000 °C ECA vs CPC.**
2. **Controlled 5-point ECA:CPC ratio × fines (<0.075 mm) × binder wt% DoE** measuring simultaneous green plasticity, Bullón segregation index (%), and 950–1000 °C baked ER, CCS, flexural strength, and shrinkage.
3. **Pilot validation of fines-first pre-kneading (`CN117843367A`)** on Soderberg ECA+CPC paste.


---

## 5. Wave 2 Addendum — Non-Norwegian PSD, Sessile-Drop Wettability & Kneading/Flowability Gaps Closed

**Wave 2 Completed:** 2026-12-25 16:58:43 +03:30 (Asia/Tehran, UTC+3:30)  
**Wave 1 Preserved Intact:** 115 rows (50 PSD + 35 Binder + 30 Rheology)  
**Wave 2 Net-New Verified Rows:** +21 rows (+8 PSD, +7 Binder, +6 Rheology)  
**Updated Grand Total:** **136 structured rows** (`A1`: **41**, `A2`: **74**, `C_ADJACENT_TRANSFER`: **21**)

### Updated Deliverable Manifest (Wave 1 + Wave 2)
| Deliverable File | Wave 1 | Wave 2 New | Total Rows | A1 | A2 | C_ADJ | Size (bytes) | SHA256 |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| `BOT05_PARTICLE_SIZE.csv` | 50 | +8 | **58** | 13 | 37 | 8 | 51699 | `158f21151f3a6350f60a85315ab50a7682c079e2fa339316cece2ff22fcf56af` |
| `BOT05_BINDER_DATABASE.csv` | 35 | +7 | **42** | 14 | 19 | 9 | 36093 | `b450390b7d568eb6cc480865a6a3bc810e372addaf7c08bd8b8b438846cd2bb2` |
| `BOT05_RHEOLOGY.csv` | 30 | +6 | **36** | 14 | 18 | 4 | 35385 | `09e424adb99af3ad20459ec61d439f21825ab2f3281d32f9359d6243ee669ad3` |
| **TOTAL** | **115** | **+21** | **136** | **41** | **74** | **21** | **123177** | Verified |

### Newly Downloaded Open-Access PDFs in `pdfs/`
- `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-05-PSD-BINDER/pdfs/ICSOBA_2016_CB04_Hohl_Eirich.pdf` (1.2 MB — Eirich RV23/RV24/EMC intensive mixing & cooling)
- `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-05-PSD-BINDER/pdfs/Oxford_Elkem_Kamilova_Segregation.pdf` (1.3 MB — Oxford/Elkem Soderberg paste flow & segregation)

### Key Wave 2 Quantitative Highlights
1. **Non-Norwegian Sieve Grading & Packing (`A1`/`A2`/`C_ADJACENT_TRANSFER`):**
   - **NovEZ Russia (`Pirogov & Seleznev 2006`, `A1`):** Shifting from GCA (60% GCA + 15% graphite + 20% returns + 5% aspiration dust) to furnace-graphitized anthracite APG (80% APG + 15% returns + 5% dust) **eliminated 15% technical graphite** and lowered ultrasonic heterogeneity (10.0% → 7.6%).
   - **Nikopol Ferroalloy Plant / NZF (`A2`):** Industrial charge = Thermoanthracite `20–10 mm (14%)`, `10–4 mm (13%)`, `4–0 mm (21%)` + Blast-furnace coke `4–0 mm (32%)` + CTP `20%`.
   - **Particle Morphology & Andreasen/Dinger-Funk (`Powder Tech. 2014`, `MSF 802:291`, `C_ADJACENT_TRANSFER`):** Angular crushed grains elevate interparticle void fraction & binder demand relative to rounder coke; Andreasen $q$-modulus optimization maximizes dry VBD.
2. **Sessile-Drop Pitch Wettability & ECA vs GCA vs CPC (`A1`/`C_ADJACENT_TRANSFER`):**
   - **Kurakov (1983, Russian PhD, `A1`):** Direct anthracite–CTP interfacial transition at **600–800 °C** calcination: below 600–800 °C wetting/adhesion follows **diffusion theory**, whereas above 800 °C (GCA/ECA) it shifts to **adsorption theory**.
   - **Fedorova, Gavrilyuk & Malysheva (2025, *Vestnik KuzGTU*, `C_ADJACENT_TRANSFER`):** Medium-temp Russian CTP sessile-drop (60–160 °C, 10 °C steps) crosses $	heta = 90^circ$ wetting onset at **92–100 °C** on petroleum coke and artificial graphite, whereas 900 °C brown-coal coke stays **non-wetting ($	heta > 90^circ$)** across the entire 60–160 °C range.
   - **Rocha et al. (2005, *Fuel* 84:1550, `C_ADJACENT_TRANSFER`):** Powder-bed spreading-drop test (<160 °C) shows both low surface tension and low viscosity are required for pitch spreading/penetration.
   - **Sidorov & Seleznev (2006, VUKhIN Russia, `A2`):** `GOST 10200-83` Grade A (SP 65–73 °C, QI <8%) & Grade B (SP 85–90 °C, QI <12%) vs EU ISO grades; 33-lot audit reveals **$pm 137	ext{–}147%$ QI scatter** across industrial pitch lots!
3. **Non-Norwegian Kneading, Flowability & Segregation (`A1`/`A2`):**
   - **China (`Gao Chuan et al. 2013`, `A1`):** Base 104 °C CTP fluxed 100:15 with anthracene oil (**Pitch A, SP 78 °C**) or coal tar (**Pitch B, SP 82 °C**); dry mix **10–15 min at 135–145 °C (A) / 138–148 °C (B)** + wet kneading **~30 min** ($T_{	ext{mix}}-	ext{SP}=56	ext{–}67	ext{ °C}$); 200 °C × 1 h incline elongation peaks at **3.68%** (21% A), **3.87%** (22% B), and **5.18%** (+1% additive $delta$, cap $le 2%$).
   - **Australia/Tasmania (`Wilkinson 2001`, TEMCO Mn-SAF, `A1`):** 53 °C SP shipment slumped/deformed in transit; re-specified to **60–65 °C** & **75 °C** SP (15–40% / 30–50% plasticity).
   - **Brazil (`Amaro et al. 2001`, Carboindustrial, `A1`):** 6×12×13 cm extruded briquettes (45,000 t/yr, 50%→80% market share) minimize segregation; higher-SP pitch required for 25–40 °C bulk truck transport.
   - **India (`Ray et al. 2007`, IMFA 48 MVA FeCr, `A1`):** Safe slipping limit **0.44 m/day** at 93 kA (Ø1.55 m, 14 fins); excess slipping caused negative baking-zone curvature, soft break & 6-day shutdown.
   - **Ukraine/Russia (`Grinshpunt et al. 2015`, `A1`):** High-power SAF molten-mass column (100–350 °C) height = **1.5–2.0 m**.
