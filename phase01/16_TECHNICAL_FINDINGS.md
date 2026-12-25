# PROJECT TOMM — Technical Engineering Findings: Soderberg Self-Baking Electrode Paste

**Campaign:** PROJECT TOMM — Soderberg Electrode Paste Emergency Deep Industrial Research Campaign  
**Date:** 2026-12-25 (UTC+3:30)  
**Evidence Base:** 472 unique verified documents (`139` A1 Direct Manufacturing, `121` A2 Direct Performance, `74` B1 Supporting Material, `51` B2 Supporting Process, `84` C Adjacent Transfer, `3` U Uncertain; `318` Full-Text Reviewed; `98` verified DOIs; `120` unique patent families; `159` direct PDF links; `297` structured formulation/experimental/spec rows).

> **Engineering Rigor Notice:** All numerical values below are **reported measurements, patent worked examples, standards, or commercial specifications** from the cited verified sources. They are **not** pre-validated TOMM plant recipes. Formulation bases (dry aggregate vs. total paste vs. parts by weight) are kept strictly as reported and never mixed. Adjacent-industry mechanisms (`C_ADJACENT_TRANSFER`) are explicitly labeled.

---

## 1. Feedstock Science: Anthracite Calcination (ECA / GCA) & Petroleum Coke (CPC)

### 1.1 Anthracite Calcination Kinetics, Energy & Quality Thresholds
- **Joule-Heating Onset & Packed-Bed SER (`A05-032`, Bezuglyi/Gubinsky 2019, NMetAU):** Packed-bed specific electrical resistivity (SER) of 6–25 mm Donetsk anthracite (`Ad = 5.3%`, `Vdaf = 6.9%`) drops sharply across `800–1000 °C`, establishing **950 °C** as the practical onset temperature for direct Joule heating in vertical electric calciners.
- **Industrial AC Electrocalcinator Thermal Profile & TTT Kinetics (`A08-031`, Gasik et al., INFACON XII 2010, JSC Ukrgrafit):** Vertical AC electrocalcinator (50 Hz, ±28–31 V, downward velocity ~0.2 mm/s) reaches peak temperatures of **~2650 °C (10 kA, 620 kVA)** at 2.0 m inter-electrode spacing, **~2850 °C (17 kA, 969 kVA)** at 1.5 m, and **~3200 °C (20.8 kA, 1040 kVA)** at 1.0 m. Two-parallel-reaction XRD `d(002)` kinetics (`R = 0.9934`) predict **~90% transformation to thermoanthracite in 2 h at 2200 °C**.
- **Specific Energy & Lump Size (`A04-043`, Ningxia MIIT 40,000 t/yr DC Calciner Audit 2020; `A05-036`, Kashlev 2000 PhD, Kuznetsk Ferroalloys/ChEMK; `A01` `RU2121989C1`):**
  - Modern 40 kt/yr DC electrocalcinator audit (`A04-043`): **≤919.0 kWh/t ECA** yielding ECA SER **<600 μΩ·m** (closed air-cooled slag-cooler waste heat recovery).
  - Kuznetsk Ferroalloys industrial calciner (`A05-036`): **21 t/day** throughput; optimal **8–16 mm** lump feed keeps thermoanthracite powder SER **≤1200 μΩ·m** (`GOST 4668-75`, 0.315–0.400 mm fraction at 5.88 MPa).
  - `RU2121989C1` specifies `900–1100 kWh/t` ECA energy input.
- **Porosity, Surface Area & Dimensional Stability (`A06-026`, Holm 2017 NTNU MSc):** For anthracite A11, porosity dropped from **21.30%** (raw) to **9.09%** (1100 °C) and **8.71%** (1800 °C) before rising to **14.53%** (2650 °C); BET surface area collapsed from **27.39 m²/g** (600 °C) to **0.16 m²/g** (1100 °C). Anthracite calcined at **≥1200 °C** exhibited zero shrinkage upon reheating.
- **Petrography & Ash Chemistry Controls (`A08-040`, `A08-041`, `A08-042`, `A07-039`):**
  - Vitrinite orders smoothly from 1800–3000 °C, whereas **inertinite stalls in an inactive plateau between 1800 and 2100 °C** (`d002 ≈ 0.3440 nm`) and requires `>2100 °C` to order (`A08-040`).
  - **SiO₂** catalyzes graphitization (via SiC intermediate), while **Al₂O₃-rich minerals inhibit ordering** (`A08-041`, `A08-042`).
  - **High-ash penalty (`A07-039`, Samancor Meyerton 81 MVA HCFeMn):** Paste made from **10–14% ash** anthracite caused **13 green and stump breaks in 4 months** (`450 °C` isotherm lagged to within 50 mm of contact clamp bottom). Switching to low-ash, higher-conductivity paste eliminated paste-related breaks for >1 full year.
  - **Dry magnetic/cyclone de-ashing (`A05` R1; `CN111675213B`):** Dry electromagnetic separation reduced anthracite ash from **7.26% → 3.57%**.

### 1.2 Petroleum Coke (CPC / GPC) & Anthracite Blending
- **Standard CPC Quality (`A05-052`, `GOST 22898-78`):** 8 low-sulfur grades with moisture `≤3.0%`, ash `≤0.15–0.80%`, sulfur `≤0.20–1.50%`, volatiles `≤6.0–11.5%`, and post-calcination true density (`1300 °C × 5 h`) **2.04–2.13 g/cm³**.
- **Anthracitic vs. Coke-Containing Paste Behavior (`A03-036`, Bullón & Pérez, Ferroatlántica I+D, INFACON XI 2007):**
  - Commercial anthracitic paste (`3.9%` ash, `1.55 g/cm³` green BD) gave lower `500–950 °C` shrinkage (`0.1%`) and lower 900 °C resistivity (`84 μΩ·m`), but higher segregation (`9.4%`) and lower Young's modulus (`1.8 GPa`).
  - Coke-containing paste (`1.9%` ash, `1.62 g/cm³` green BD, `31%` plasticity) cut segregation to **`4.0%`**, raised Young's modulus to **`5.0 GPa`**, and delivered **`12.5 MPa` CCS** and **`5.2 MPa` flexural strength** (`89 μΩ·m`).
- **Worked-Example ECA + CPC Substitution Formulations:**
  - **`CN121627417B` (Wuhai Sunshine Carbon, granted 2026, Example 6):** Pure **55:45 anthracite:CPC** aggregate with coke-powder fines (55 : 15 : 25 : 5 parts) achieved **29.5 μΩ·m** resistivity and **45.3 MPa** compressive strength (Example 4 with modified core-shell pitch additive achieved **27.6 μΩ·m** / **48.5 MPa** vs. **65.3 μΩ·m** / **21.5 MPa** additive-free control).
  - **`CN105551569B` (granted 2018):** Closed-furnace paste combining 2000 °C AC ECA (4–6 parts) + CPC (2–4 parts) + pitch-modified resin (1.0–1.8) + medium-temp CTP powder (1.5–1.8) across **5 exact PSD fractions** (`6.25–15.5`, `1.35–6.25`, `0.65–1.35`, `0.14–0.65`, `0.08–0.14 mm`).
  - **`KR102899450B1` & 2024–2026 POSCO/RIST family (`A01-032`..`A01-038`):** Full calcined-anthracite + 10–50% pitch/petroleum coke substitution tables with 3-fraction PSD and `d(002)` crystallinity control.
  - **`US3065094A` (Elkem) & `US10560987B2` (Rheinfelden Carbon 2020):** Document graphitized petcoke / ECA blends with lab and FeSi furnace core benchmarks.
- **Puffing & Pore Absorption (`C_ADJACENT_TRANSFER` mechanisms):** High-S petcoke desulfurization/puffing initiates near `1230 °C` (`A08` R1); `US4875979A` (`A08-045`) cut puffing from `62.0 → 0.0` with `1.0% Na₂CO₃`, and Chevarin et al. (`A08-049`, *Fuel* 2016) quantified pitch infiltration reducing petcoke pore volume (`0.45 → 0.35 cm³/g`) and SSA (`12 → 0.5 m²/g`). Angular sponge coke shows higher shear resistance/breakage than round shot coke (`A08-051`).

---

## 2. Formulation Envelopes, Particle-Size Grading & Binder Rheology

### 2.1 Industrial Formulation & Acceptance Envelopes (Multiple Independent Sources)
- **Chinese Closed/Open SAF Industrial Envelope (`A04-037`, `A04-060`–`A04-063`):**
  - Binder (coal-tar / modified pitch): **22–28 wt%** (`<20%` causes cracking; `>30%` causes porosity/red tip).
  - Pitch softening point (SP): **80–90 °C** (closed SAF), **85–95 °C** (open SAF), **≥100 °C** (high-Si `>1600 °C`).
  - Max coarse aggregate grain: **≤3 mm** (`<Ø600 mm` casing) and **≤5 mm** (`>Ø800 mm` casing; never `>1/30` casing ID).
  - Conductive graphite scrap: **15–20%** of aggregate (open FeSi/SiMn) vs. **8–12%** (closed SAF; `>15%` causes spalling).
  - Volatile matter (VM): **12–18%** general envelope (`CN101325828A` narrows VM to **12.5–15 wt%** with **4.0–4.5 m** paste column height to boost Ø800–1200 mm baked density from `1.38–1.42` to `1.45–1.50 g/cm³` and UCS from `~15` to `>19 MPa`). In a 12.5 MVA plant case (`A04-062`), raising VM to `16.5%` triggered severe segregation and alternating hard/soft breaks, eliminated by dropping VM to `11.5%`.
- **Norwegian / Indian / Russian Historical & Modern PSD Benchmarks:**
  - Prabhakaram & Murthy (`A03` R1, 1961): Norwegian paste fines fraction **`46.6% <0.075 mm`**.
  - Chatterjee et al. (`A03` R1, NML 1983): CPC-based paste with `33%` CTP + `20%` graphite tailings passed 50 t FACOR/VISL trials (`plasticity 15–25`).
  - Skjeldestad (`A06-025`, NTNU PhD with Elkem Carbon, 2019): Paste is shear-thinning between `20–80 °C`, begins flowing `~25 °C` below binder SP, reaches half-height at `70–80 °C`; **fines/pitch mixes stop flowing at 73% fines**, and pastes with **70% coarse particles barely flow up to 120 °C**.

### 2.2 Flowability, Segregation & Baking-Zone Physics
- **Flowability Control Window (`CN105551569B`, `A04-061`, `GOST R 70859-2023`, `A05-037`):**
  - Chinese 300 ± 5 °C flowability coefficient **`D = φ₁/φ₂` must stay within `1.0–2.0`** (`>2.0` + elongation `>40` causes binder/aggregate segregation and soft-break leakage; `<1.0` + plasticity `<5%` causes voids, hanging, and bridging).
  - Ukrgrafit commercial Grades A/C/Prime (`A05-037`) specify flowability **`1.6–2.6`** and plasticity **`15–60%`**.
  - `UA57873C2` (`A01` R2) mitigates gravity segregation by density-matching coke and anthracite fractions; Elkem/Carboindustrial (`A03-037`) show partial briquette charging reduces column segregation.
- **Thermal Conductivity Valley & Shrinkage/Cracking (`A03-038`, `A03-039`, `A09` R1/R2):**
  - **TPS measurements (`A03-038` Rigas KTH 2019; `A03-039` White et al. *MetTransB* 2020):** Thermal conductivity of green Söderberg paste (`65 °C` SP) plunges from **`3.26 W/(m·K)` (RT) to `0.50 W/(m·K)` at `400 °C`** across softening/devolatilization before recovering to **`2.57 W/(m·K)` at `800 °C`** (prebaked electrode rises monotonically `3.85 → 7.97 W/(m·K)`).
  - **Baking isotherm & differential shrinkage (`A09` Beukes/Shoko 2013; `A04-063`; `A03-049`):** Baking occurs across **`450–500 °C`** (peak gas evolution ~500 °C, carbonization onset ~750 °C, max strength ~800–900 °C). Coal-tar pitch shrinks **~12%** while calcined anthracite expands **~0.6–1%**, generating tensile stress; `<300 °C` plastic zone has CS `3–10 MPa` and TS `~0 MPa` (soft-break zone), vs. `300–800 °C` baked zone CS `17–33 MPa`, FS `7–17 MPa`, TS `4–8 MPa`.
  - **AC Skin-Depth Scale-Up Limit (`A07-038`, Barker JSAIMM 2011):** Baked-carbon AC skin depth is **`~0.3–0.4 m`**, creating core-heating deficits in Soderberg electrodes **`>1.2–1.5 m` diameter** where high-conductivity paste and disciplined slipping/power control become mandatory.
- **Alternative & Low-PAH Binders (`A09` R1/R2, `A03-041`, `A03-048`, `A10` R2):**
  - Koppers `US5746906A` (`60:40` CTP/petroleum pitch); carbon-black-modified catalytically cracked petroleum pitch (`2.5–5%` furnace black at `~30%` binder, `A03-041`); Larsen et al. 2024 / Eramet 33 MW SiMn PAH-free paste (`>95%` PAH reduction, `A07-037`, `A03-048`); Rheinfelden Carbon commercial low-PAH Limak & eco grades (`A10` R2).

---

## 3. Industrial Manufacturing Process, Equipment & Commercial TDS Benchmarks

### 3.1 Production-Line Equipment & Process Parameters
- **Dry Preheating & Intensive Kneading (`A04-039`, `A04-041`, `A06-025`, `A10` R1/R2, `EP0182014A1`, `CN117843367A`):**
  - Modern lines separate dry aggregate preheating (`~150–180 °C`) from liquid-pitch kneading to avoid coarse-grain crushing and dry spots seen in single-vessel sigma-blade kneaders.
  - Verified industrial equipment OEMs: **Eirich** (Batch & EMC continuous intensive mixers), **Buss** (`KX 540/650 DT` Ko-Kneaders), **Shandong Longxing** (`NHC 3500 L` two-tier plowshare preheater + differential twin-blade kneader), **B&P Littleford** (sigma mixers), **Paul O. Abbé**, **Fives Solios** (PFTS/Eolios pitch-fume scrubbers + RTO).
  - *Transferable mechanism (`CN117843367A`, `C_ADJACENT_TRANSFER`):* Pre-kneading `<0.075 mm` fines with binder before adding coarse aggregate cut baked resistivity by **23.9% (`88 → 67 μΩ·m`)** and eliminated surface blisters at 1-ton scale.
- **Forming & Cooling (`SU1810297A1`, `US2874417A`, `A10` R1/R2):**
  - **Briquetting:** Köppern & Hwapeng `YJ` roller presses (`3–25 t/h`), Elkem `US2874417A` roll briquetting; `SU1810297A1` controls forming temperature to **`70–99 °C`** prior to water cooling.
  - **Cylinders / Blocks:** Hwapeng paste forming machines (`2–4 t/h`); Ukrgrafit cylinders `Ø400–900 mm` (`193–1000 kg`) and briquettes `105×90×70 mm` (`0.7 kg`).
- **QC Laboratory Suite (`A10` R1/R2, `A04-F11`, `A05-049`–`A05-051`):**
  - **R&D Carbon** (`BF12` baking furnace, `RDC-150` resistivity/strength/CTE equipment, full catalogue PDF in `12_DIRECT_PDF_LINKS.csv`).
  - Active test standards: `GOST R 70859-2023` (cone flowability & lab baking), `GOST 23775-79` (UCS/bending/tension at 4–10 mm/min), `GOST 23776-79` (4-probe DC resistivity, `L/D > 2`), `GOST 4668-75` (powder SER at 5.88 MPa), `ISO 14428:2019`, `YB/T 5054-2015`, `YB/T 5289-2017`, `GB/T 24525-2009`, `GB/T 24203-2024`.

### 3.2 Selected Verified Commercial Paste Specifications (Original Manufacturer TDS)

| Manufacturer / Grade | Source ID | Ash (%) | Volatiles (%) | Green BD (g/cm³) | Baked BD (g/cm³) | Baked Resistivity (μΩ·m) | Baked UCS (MPa) | Notes |
|---|---|---|---|---|---|---|---|---|
| **Rheinfelden Carbon `ELPA 50L`** | `A10` R2 (PDF) | `2` | — | — | — | `55` | — | High-conductivity / low-ash grade (direct PDF TDS) |
| **Rheinfelden Carbon `ELPA 30`** | `A10` R2 (PDF) | `6` | — | — | — | `80` | — | Standard ECA-based grade (direct PDF TDS) |
| **Ukrgrafit Grade A / C / Prime** | `A05-037` | `<6` (`<4` Prime) | `<15` | `>1.58` | `≥1.43` | `<90` (A) / `<80` (C, Prime) | `≥14` (A) / `≥17` (C) / `≥13` (Prime) | Flowability `1.6–2.6`; plasticity `15–60%`; true density `≥1.82 g/cm³` |
| **Ferroatlántica Paste 2 (Anthracitic)** | `A03-036` | `3.9` | — | `1.55` | — | `84` (900 °C) | — | Segregation `9.4%`; shrinkage `0.1%` (500–950 °C); Young's modulus `1.8 GPa` |
| **Ferroatlántica Paste 3 (Coke-bearing)** | `A03-036` | `1.9` | — | `1.62` | — | `89` (900 °C) | `12.5` | Flexural `5.2 MPa`; modulus `5.0 GPa`; segregation `4.0%`; plasticity `31%` |

*(See `06_EXPERIMENTAL_FORMULATIONS.csv` for all 297 structured formulation, patent worked-example, experimental, and commercial TDS rows, and `11_MANUFACTURERS_AND_EQUIPMENT.csv` for all 97 manufacturer/equipment sources including El 6 Novosibirsk, Graphite India, Boote Godaz, Ningxia Tianbao, Amritesh, PCCL, and Carbon Resources.)*
