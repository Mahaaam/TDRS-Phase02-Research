# PROJECT TOMM Phase 02 — TDRS-BOT-08-FAILURE-ANALYSIS
## Documented Industrial Soderberg Electrode Failure Cases & Corrective Actions (Ferroalloy SAFs)

**Date:** 2026-12-25 (Asia/Tehran, UTC+3:30)  
**Agent:** `TDRS-BOT-08-FAILURE-ANALYSIS`  
**Coordinator:** `TDRS-MASTER-02`  
**Methodological Standard:** Zero invented causality; strict separation of `proposed_root_cause` vs `confirmed_root_cause`; strict separation of `manufacturing_paste` vs `furnace_operation` vs `combined` failures and corrective actions.

---

## 1. Audit Scope & Dataset Statistics

- **Baseline Local Corpus Audited:** 109 readable PDFs indexed across `/workspace/TDRS_EMERGENCY_RESEARCH/` (42 unique Soderberg failure-relevant papers/theses screened; 21 full-text local PDFs + 1 verified baseline thesis directly extracted into the database). Shared baseline preserved strictly read-only.
- **Targeted Web Discovery:** 6 additional industrial/technical sources identified across Chinese and Russian SAF literature (4 extracted in full; 2 Springer Russian journals returned HTTP 503 and are logged transparently as evidence gaps with zero invented data).
- **Total Unique Sources Audited:** **28** (22 baseline + 6 new web).
- **Total Documented Failure Cases (`BOT08_FAILURE_DATABASE.csv`):** **34**
  - `manufacturing_paste`: **8 cases** (23.5%)
  - `furnace_operation`: **20 cases** (58.8%)
  - `combined`: **6 cases** (17.6%)
- **Total Structured Corrective Actions (`BOT08_CORRECTIVE_ACTIONS.csv`):** **35**
  - `manufacturing_paste`: **11 actions** (31.4%)
  - `furnace_operation`: **22 actions** (62.9%)
  - `combined`: **2 actions** (5.7%)
- **Alloys / SAF Types Covered:** FeCr (charge chrome), HCFeMn / FeMn, SiMn, FeSi75, FeNi, CaC2, and PGM matte SAF (Impala Platinum, explicitly labeled as non-ferroalloy Soderberg reference).
- **Geographic Coverage:** South Africa, Australia, India, Norway, Spain, Poland, Iceland, Ukraine, Brazil, China (plus Russia logged in evidence gaps).

---

## 2. Strict Taxonomy & Forensic Boundary Lines: Manufacturing vs. Furnace-Operation Failures

A central finding across industrial ferroalloy SAF forensics is that **operational and electrical faults are frequently misattributed to electrode paste quality** until direct electrical testing, casing inspection, or microstructural forensics are performed.

### 2.1 Verified Forensic Boundary Criteria

| Diagnostic Evidence | Points to `manufacturing_paste` | Points to `furnace_operation` |
|---|---|---|
| **Contact-shoe / clamp zone microstructure** | Uniformly high baked resistivity (>100 uOhm.m at 900 C) or vertical segregation index >5% in lab-baked reference samples (`A03-036`). | Anomalous early graphitization localized in contact-shoe area of broken electrode = **operational overheating/arcing** (`A03-036`, Bullon 2007 p.9-10). |
| **Radial porosity gradient** | High raw paste fluidity (cone penetration >70%) causing coarse-fine density layering (`A03-036`, `WEB-003`). | Perimeter porosity increase with uniform diagonal Degree of Graphitization (DOG) at 0.7 m below shoes = **operational perimeter carbon oxidation**, NOT paste segregation (`A07-001`, Glastonbury 2021). |
| **Electrode column fuming / overheating** | Low binder softening point (e.g. 53 C) causing slumping during transit (`A07-002`). | Localized single-electrode fuming (TEMCO F5 No. 3 electrode) eliminated immediately by replacing **broken low-tension flexibles** carrying circulating current (`A07-002`, Wilkinson 2001 p.4). |
| **Recurring hard breakages** | High ash (10-14%), under-calcined anthracite (<1200 C reheating shrinkage), excess/low binder, or poor mixing causing weak baked carbon (`A07-039`, `A06-026`, `A03-001`). | Eliminated to **zero breaks** without changing paste by raising paste column height 1.5 -> 2.8 m, removing lid cooling water near electrode, stabilizing kiln feed, and fixing shutdown/startup ramps (`WEB-001`, Saxin 2024; `A03-044`, Kozlowski 2023; `A08-006`, Larsen 2013). |
| **Soft breaks & liquid paste leakage** | Excessive volatiles (`WEB-004`) or severe low thermal conductivity depressing 450 C isotherm (`A07-039`). | Slipping faster than baking rate pushing 500 C isotherm to/below clamp tip (`A07-007`, `A07-003`, `A07-040`), casing fin window distance 200-400 mm vs 100-130 mm (`A07-003`), unequal dropper cables putting ~80% current on half of electrode (`A07-055`), or poor casing welds (`A07-003`, `WEB-002`). |

---

## 3. Breakdown of Documented Industrial Failure Cases by Failure Mode

### 3.1 Soft Breaks & Green Breaks
- **IMFA Choudwar, India (48 MVA closed FeCr SAF, Ø1550 mm, `A07-007`):** Two documented soft breaks:
  - *Case 1 (11 Sep 2002, E2):* Slipping faster than baking rate lowered 500 C isotherm toward clamp tip -> casing/fin current exceeded tolerance -> casing/fin melted -> liquid paste flowed out and baked lower section fell (6-day shutdown to weld conical bottom casing).
  - *Case 2 (26 Apr 2005, E3):* 9 hours of low current (58-68 kA) after a short shutdown lowered baking zone to a marginal position, followed by short high-current peaks (83-85 kA) that punctured holes in casing below clamp tip; paste level dropped to -0.2 m (4-day shutdown).
- **Icelandic Alloys, Grundartangi (36 MW FeSi75 SAF, Ø1550 mm, `A07-046`):** Soft break on Furnace 1 (23 Oct 1994) recorded minute-by-minute by ELMO load cells: most molten paste poured into furnace in **<1 minute**, slowed over **6 minutes**, then opened a chimney hole through remaining paste allowing volatile gases to rise up the column and **explode with devastating force**.
- **Elkem Carbon Field Cases (`A07-003`):** (a) Green break during current recovery after an anomalous "long slipping" while 500 C isotherm remained at clamp tip; (b) Soft break / sliding of baked carbon out of fins due to defective fin window spacing (**200-400 mm observed vs 100-130 mm required**).
- **Mogale Alloys, South Africa (2 x 20 MVA SiMn SAFs, `A07-040`):** Green breaks from over-slipping faster than 450-500 C baking rate; contact-pad arcing indicates unbaked electrode where steel casing exceeds ~25 kA limit.
- **Chinese CaC2 SAFs (`WEB-004`):** Documented catastrophic soft break at Ningxia CaC2 plant (7 Nov 2006) burning 12 workers (1 fatality, 9 serious injuries).

### 3.2 Hard Breaks & Thermal-Shock / Start-Up Failures
- **Chinese FeNi Plant (2 x 36 MVA FeNi SAFs, Ø1300 mm, `WEB-001`):** 3 hard breaks in 2 consecutive months (**2,844 minutes total downtime**, >=5 days per recovery). Confirmed purely operational: low paste column height (1.5 m -> loose filling), excessive working end length, frequent rotary kiln refractory outages causing rapid SAF power swings, rapid post-shutdown recovery, and furnace-lid cooling water leaking onto electrode causing arcing/thermal shock. Paste quality and full-penetration casing welds explicitly cleared.
- **Polish FeSi75 SAF (6-electrode open SAF, `A03-044`):** Soft and hard breakages during H1 2023 start-ups after a 1-month standstill and repeated 6-12 h stops; fracture cross-section showed well-baked center vs chilled outer zone from contact-clamp heat losses.
- **Elkem Shutdown/Restart Studies (`A08-006`, `A07-013`):** Validated AC-thermomechanical FEM shows shutdowns **>8 h** (especially at high pre-stop current like 110 vs 90 kA or poorly covered electrodes) and linear current ramps from 0 kA (where I^2 heating < heat loss) drive peak tensile thermal stresses causing hard breaks.
- **Samancor Meyerton, South Africa (81 MVA HCFeMn SAF M12, Ø>1600 mm, `A07-039`, `combined`):** **13 green and stump breaks in first 4 months** driven by local high-ash (10-14%) low-conductivity variable anthracite paste (450 C isotherm lagging within 50 mm of clamp bottom, physically weak baked carbon) compounded by initial rough handling/meltdown, long slips, and eruptions.
- **Chinese CaC2 SAF (`WEB-004`):** 2009 Xinjiang CaC2 hard break seriously burned 5 workers from molten CaC2 splash.

### 3.3 Cracking (Below-Clamp, Circumferential, Surface Thermal, Fin-Window Corner)
- **TEMCO Tasmania, Furnaces 3 & 5 (Ø1550 mm FeMn/SiMn, `A07-002`, `combined`):** Small cracks initiated just below contact clamps (observed on open F5) and at **square corners of casing fin windows** after 1997 upgrade to 6.2 A/cm2 current density, higher fines loading (+8 mm ore / +3 mm sinter), and high electrode movement.
- **Ferroveld / Hatch, South Africa (Ø1400 mm FeCr SAFs, `A07-006`):** Regular circumferential cracks, fluted attack between fins, and concave-cusp breaks across all three electrodes linked to excessive hard paste level (HPL) and dropping paste cylinders.
- **Nikopol Ferroalloy Plant, Ukraine (High-power FeMn/SiMn SAFs, `A03-045`):** Surface thermal-stress cracking during shutdown/reconnection; cracks widen on reconnection under thermal expansion, raising local electrical resistance and Joule heating.

### 3.4 Paste Leakage, Casing Burn-Through & Electrical Maldistribution
- **Impala Platinum, Rustenburg (PGM matte SAF, `A07-055`):** Single-node dropper cables of unequal length directed **~80% of total current to half of the electrode**, burning holes in casings and causing frequent breakages.
- **Elkem Carbon (`A07-003`) & Zibo Jucos (`WEB-002`):** Poor casing weld joints create leakage holes allowing molten paste to form an insulating layer inside contact clamps or trigger soft breaks.

### 3.5 Binder Migration, Segregation, Bridging & Voids
- **Ferroveld / Hatch (Ø1400 mm FeCr, `A07-006`):** Dropping ~100 cm paste cylinders caused cylinders to jam/bridge in fins (zero SPL rise) or plunge through low SPL into the baking zone (unmelted cylinder outline preserved in broken electrode stub, distorting 450 C isotherm), driving peripheral and top-of-SPL fines/binder segregation.
- **Ferroatlántica I+D (`A03-036`):** Lab-to-plant forensics established vertical segregation index **<5%** (anthracitic Paste 2 measured 9.4% vs coke-bearing Paste 3 at 4.0%) and cone penetration **<=70%** to prevent segregation.
- **Impala Platinum (`A07-055`) & Elkem (`A09-015`):** Cold bus-tube/contact-pad cooling water or cold upper-column melting chilled paste below its softening point, forming **gaps, cavities, and pockets** in baked carbon.
- **Hani Metallurgy (`WEB-003`) & VET-China (`WEB-004`):** Excessive oil/fluidity or unsuitable binder ratio causes coarse-fine particle layering/delamination during melting and low baked strength.

### 3.6 Excessive Consumption, Poor Conductivity & Low Mechanical Strength (Paste-Origin)
- **TEMCO Furnaces 1 & 2 (`A07-002`):** Raising Paste D binder softening point to **75 C** caused low liquid paste levels, drum layering, and **+13.8% specific paste consumption** over 15-week comparison periods; earlier 53 C shipment slumped and deformed on arrival.
- **TEMCO Furnace 3 (`A07-002`):** Lower-conductivity Paste D consumed **4.52 kg/MWh (22.6 kg/t, 44 cm/day slip)** vs higher-conductivity Paste E at **3.93 kg/MWh (19.6 kg/t, 38 cm/day slip)** — a **13% consumption reduction**.
- **NML India (`A03-001`):** Over-pitching blended carbon aggregate (30% vs 28% pitch) dropped baked CCS from **94 to 57 kg/cm2**, dropped MOR from **39 to 30 kg/cm2**, and raised resistivity from **95 to 101 uOhm.m**; improper mixing causes non-uniformity, hot spots, and breakage.
- **NTNU Anthracite Calcination (`A06-026`):** Under-calcined anthracite (<1200 C) retains residual reheating shrinkage; calcination >=1200 C achieves zero reheating shrinkage.

---

## 4. Separate Corrective Action Matrix (Manufacturing vs. Furnace-Operation)

### 4.1 Paste Manufacturing & QA Controls (`manufacturing_paste` — 11 actions)
1. **Binder Softening Point Window (`CA-MFG-001`, `CA-MFG-002`):** Hold **60-65 C** (TEMCO) — avoids transit slumping (53 C) and in-column incomplete melting/drum layering/+13.8% consumption (75 C).
2. **Low-Ash, High-Conductivity Formulation (`CA-MFG-003`, `CA-MFG-004`, `CA-MFG-006`):** Replace high-ash (10-14%) anthracite with low-ash, high-conductivity paste (Samancor Meyerton: >1 yr zero paste-related breaks; TEMCO Paste E: -13% consumption; NML DCA + 20% graphite: resistivity 52 uOhm.m, CCS 214 kg/cm2).
3. **Rheology, Segregation & Resistivity QC Gates (`CA-MFG-005`):** Ferroatlántica acceptance limits: cone penetration **<=70%**, vertical baked segregation index **<5%**, baked resistivity at 900 C **<100 uOhm.m**.
4. **Aggregate Calcination Threshold (`CA-MFG-007`):** Calcine anthracite **>=1200 C** for zero reheating shrinkage.
5. **Thermal-Shock Resistance & Traceability (`CA-MFG-008`):** Optimize paste thermal-shock index `R'st = (lambda * Gp) / (E * alpha)` and apply bar-code/ID-tag batch traceability (Elkem).
6. **Briquette Form Factor (`CA-MFG-009`):** Use briquettes over large blocks/cylinders to reduce segregation and bridging (Ferroligas Maringa 15 MVA SiMn: 20 kg/t, zero ruptures).
7. **Mixing & Impurity Control (`CA-MFG-006`, `CA-MFG-010`, `CA-MFG-011`):** Enforce homogeneous mixing, zero foreign impurities, controlled volatiles, and clean dry storage.

### 4.2 Furnace-Operation, Baking & Casing Controls (`furnace_operation` — 22 actions)
1. **Slip-Index & Baking-Zone Control (`CA-OPS-001`, `CA-OPS-003`, `CA-OPS-015`, `CA-OPS-016`):** Govern 8-hour slip index strictly by electrode current; maintain 500 C isotherm inside contact clamps on high-current ferroalloy SAFs; deploy continuous 2-point clamp temperature monitoring (Samancor) and liquid paste level feedback (Mogale Alloys).
2. **Paste Column Height & Controlled Charging (`CA-OPS-002`, `CA-OPS-008`, `CA-OPS-017`):** Maintain adequate hydrostatic paste column height (e.g. **2.8 m** on 36 MVA FeNi SAF, raised from 1.5 m; **3-5 m** dry briquettes above holder on 48 MVA FeCr); prohibit dropping cylinders; fit dust covers with continuous laser HPL sensors.
3. **Shutdown & Start-Up Ramp Schedules (`CA-OPS-007`, `CA-OPS-009`, `CA-OPS-014`):** Fast recovery for short stops (<=4-5 h); pre-stop ramp-down (80% 2 h prior for 6-12 h stop; 60% >=4 h prior for >12 h stop) and non-zero initial start setpoint (50% / 20%) with extended ramp for long stops (>8-12 h); lift and cover electrodes.
4. **Casing, Fin & Electrical Hardware Integrity (`CA-OPS-004`, `CA-OPS-005`, `CA-OPS-006`, `CA-OPS-007`, `CA-OPS-011`, `CA-OPS-020`):** Fin window spacing **100-130 mm** with rounded corners (remove square stress concentrators); equal-length dropper cables from split feed point + online compressed-air pad purge (Impala); test/replace damaged low-tension flexibles (TEMCO); heated blowing air & leak-free casing welds (Elkem); remove furnace-lid cooling water near electrode (Saxin); Chromanite/304 casing-fin upgrades where 450 C isotherm is low (Samancor/CSIR FEM).
5. **Warm Contact-Shoe Cooling Water (`CA-OPS-007`, `CA-OPS-008`, `CA-OPS-012`):** Maintain contact-shoe/bus-tube cooling water **>40 C** (above paste softening point) to prevent cold-zone voids/pockets and raise baking zone.
6. **Online Weighing / Breakage Detection & Hollow Geometry (`CA-OPS-010`, `CA-OPS-019`, `CA-OPS-021`):** Deploy ELMO (Icelandic Alloys) or Pyromet EBDS mass-based length/breakage detection to catch soft breaks early and reduce chimney explosion risk; consider hollow electrodes for FeSi75 hard-break reduction.

---

## 5. Evidence Gaps & Recommendations for Phase 02 Integration

1. **Paywalled / HTTP-503 Russian Plant Case Studies:** Two relevant Springer Russian ferroalloy/ore-smelting papers (`WEB-005` Nadezhdinsk Metallurgical Plant *Metallurgist* 2021; `WEB-006` *Russian Metallurgy (Metally)* 2025) returned HTTP 503 on automated fetch. Institutional/browser retrieval is recommended if Russian-plant quantitative metrics are needed.
2. **Forensic Isolation of Binder Migration in Industrial Breakages:** While laboratory segregation indices (`A03-036`) and operational plunging/buoyancy mechanisms (`A07-006`) are well documented, peer-reviewed industrial post-mortems that *forensically isolate* pitch QI/TI chemistry as the sole confirmed root cause of a specific dated SAF breakage remain scarce — most multi-plant breakages involve coupled operational + paste factors (`A07-039`, `A07-002`).
3. **Standardized Post-Mortem Protocol:** For PROJECT TOMM Phase 02, adopt the combined **Bullon (contact-shoe graphitization) + Glastonbury (DOG + SEM radial profile) + Elkem (barcode batch trace + 500 C model)** protocol so plant trials cleanly separate paste-manufacturing defects from furnace-operation faults.


---

## 6. Wave 2 Multilingual & Manufacturing-Paste Expansion Addendum (2026-12-25)

Wave 2 closed the Chinese, Russian/CIS, Norwegian/Brazilian, and `manufacturing_paste` evidence gaps while preserving all 34 Wave 1 cases and 35 Wave 1 corrective actions intact.

### 6.1 Wave 1 -> Wave 2 Dataset Growth
| Metric | Wave 1 | Wave 2 Delta | Final Total |
|---|---:|---:|---:|
| **Total Failure Cases (`BOT08_FAILURE_DATABASE.csv`)** | 34 | +14 | **48** |
| — `manufacturing_paste` | 8 (23.5%) | +8 (+100%) | **16 (33.3%)** |
| — `furnace_operation` | 20 (58.8%) | +4 | **24 (50.0%)** |
| — `combined` | 6 (17.6%) | +2 | **8 (16.7%)** |
| **Total Corrective Actions (`BOT08_CORRECTIVE_ACTIONS.csv`)** | 35 | +16 | **51** |
| — `manufacturing_paste` | 11 | +8 | **19 (37.3%)** |
| — `furnace_operation` | 22 | +7 | **29 (56.9%)** |
| — `combined` | 2 | +1 | **3 (5.9%)** |
| **Unique Sources Audited (`05_SOURCE_AUDIT_AND_EVIDENCE.csv`)** | 28 | +8 | **36** |

### 6.2 Key Wave 2 Industrial Highlights
1. **OAO Serov Ferroalloy Plant, Russia (`WEB-010`, `RU2529235C2`, 22 MVA FeSi/HCFeCr SAFs, Ø1,200 mm):** Baseline plant paste (39% thermoanthracite, 39% foundry coke, 22% pitch) exhibited **93 uOhm.m** baked resistivity and **1.78 MPa** strength (electrode losses = 25–45% of furnace network losses). Adding **4.5–6.0 wt.%** powdered FeSi45/FeSi65 + HCFeCr crushing fines cut baked resistivity to **86–87 uOhm.m** and raised strength to **1.85–1.92 MPa**.
2. **Sichuan CaC2 Plant, China (`WEB-009`, 3 × 12.5 MVA open SAFs, `combined`):** Unshielded copper clamps suffered **>180 clamp burn-outs/year**; raising paste volatile matter to **16.5%** triggered alternating aggregate-layer **hard breaks** and binder-layer **paste leakage / soft breaks**. Retrofitting water-cooled sealing sleeves + cutting paste VM **16.5% -> 11.5%** eliminated all clamp burn-outs and breaks. Same Chinese industry source reports paste quality accounts for **10–20%** of SAF electrode accidents vs **80–90%** from operation/equipment, and flags **VM <9%** as binder-starvation hard-break risk.
3. **Shizuishan Hengtai Carbon Forensic Cross-Section Atlas, Ningxia, China (`WEB-008`):** Establishes quantitative paste QA & fracture-surface diagnostic boundaries: **flow coefficient >2.0 & elongation >40%** -> aggregate/fines segregation; **flow coefficient <1.0 & plasticity <5%** -> internal voids & bridging; **above-burden tapering** -> poor paste oxidation resistance vs **below-burden tapering** -> burden carbon deficiency; **fin-aligned petal splitting ("分瓣开花")** with normal paste QA -> excessive/long casing fins.
4. **Northwest Ferroalloy Plant, China (`WEB-007`, 25 MVA FeSi SAF):** Recurring **1.3–1.6 m** newly-baked hard breaks during feeding at 160–175 V / 65–75 kA / 16–17.5 MW eliminated via 3-stage baking control (400–700 C volatile window), flat hearth contact, enlarged crucible cleanup, and a **30-hour** start-up ramp with a **3–4 h hold <65 kA** at 10–15 MW.
5. **Elkem Carbon / University of Oxford (`WEB-012`, downloaded `pdfs/Kamilova_Elkem_Oxford_Segregation.pdf`):** Reduced copper bus-tube-to-casing spacing induces unwanted upper-column electromagnetic heating -> low-viscosity pitch binder migrates upward into a hot **"swamp"** -> cylinders sink, dry anthracite strands below, causing casing-anchoring loss, baked-column drop, fires/explosions costing **up to GBP 1M per incident**.
6. **Elkem Norway & Carboindustrial Brazil (`A09-007`, `A07-029`) & Russian FeSi SAF (`WEB-011`):** Shear-thinning briquette densification criteria below pitch SP (`A09-007`); full-scale 6-month A/B crossover trials statistically proving **0.71–1.15 kg/MWh** paste-grade consumption differences (p<=0.013, `A07-029`); and differential cylindrical-block vs briquette charging across phases to equalize silica-slag-driven asymmetric consumption in 3-phase Russian FeSi SAFs (`WEB-011`).
