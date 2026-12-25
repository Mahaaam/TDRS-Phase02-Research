# PROJECT TOMM Phase 02 — Historical Literature Synthesis: Söderberg Self-Baking Electrode Paste
**Bot:** TDRS-BOT-09-HISTORICAL-RESEARCH  
**Date:** 2026-12-25 (Asia/Tehran, UTC+3:30)  
**Corpus:** 40 verified non-patent historical & industrial sources (**38 net-new** vs. shared baseline; 2 baseline-expanded), spanning Russian/Soviet (16), Eastern European & Historical European (9), and Native Chinese (15) traditions, plus **5 verified downloaded open-access PDFs** and **14 structured technical finding records** (`BOT09_TECHNICAL_FINDINGS.jsonl`).

---

## 1. Executive Summary & Cross-Regional Comparison

Three distinct yet historically interconnected industrial traditions shaped Söderberg self-baking electrode paste manufacturing for ferroalloy submerged-arc furnaces (SAFs):

| Engineering Dimension | Soviet / Russian Tradition | Eastern European / Central European Tradition | Native Chinese Tradition |
|---|---|---|---|
| **Canonical Authors / Manuals** | M. I. Gasik (`BOT09-RU-001`, `007`), E. F. Chalykh (`002`, `003`), A. S. Fialkov (`016`), V. P. Sosedov (`015`), M. A. Ryss (`008`), B. M. Strunsky (`005`), O. M. Sosonkin (`006`), A. I. Levashova & A. V. Kravtsov (`004`) | K. Kubica et al. (`BOT09-EE-003`, Silesian UT), IMN Legnica BAT R12 (`004`), J.-Chr. Leye & R. Becker (`005`, Freiberg DKG), Kutuzov & Gasik (`001`, Ukrgrafit/NMetAU), F. Gall (`009`, 1925) | Hai Bingliang / Lanzhou Yangguang Carbon (`BOT09-CN-001`), Li Shenghua (`006`), Qian Zhanfen (`002`), Jiang Wenzhong (`003`), He Xuanming (`004`), Xu Bin & Wang Jinduo (`005`), Xu Chuancai (`007`, `008`), Zhang Peiwu (`010`) |
| **Primary Aggregate** | Donbass & Siberian thermoanthracite (4–8% ash) + petroleum/pitch coke; up to 2% graphite for formability (`BOT09-RU-004`) | Calcined anthracite + calcined petroleum coke + metallurgical/lignite coke & graphite (`BOT09-EE-004`, `005`) | Ningxia Taixi & regional electrically calcined anthracite (ECA) + metallurgical/petroleum coke + controlled plant return fines (`BOT09-CN-001`, `010`) |
| **Calcination Regime** | Historical gas/shaft calcination at 1300–1400 °C (anthracite) & 1500–1700 °C (petcoke desulfurization); volatile peak 550–850 °C (`BOT09-RU-004`) | Ukrgrafit/NMetAU regression modeling across 400–1400 °C via TGA/IR (`BOT09-EE-001`); dedicated 10 kt/yr European anthracite calciners (`BOT09-EE-005`) | Shift from early shaft/gas calciners to vertical AC/DC electrocalcinators (ECA) for closed-furnace paste (`BOT09-CN-001`, `005`) |
| **Granulometry / PSD** | Empirical maximum-bulk-density packing (0.1 μm–25 mm); historical gap-graded `fine:coarse = 1:10` (`BOT09-RU-004`, `016`) | Crushed/milled multi-fraction coke & anthracite matched to paste plasticity and anti-bridging (`BOT09-EE-004`, `005`) | Dedicated ball-mill dust generation & multi-fraction powder blending (`BOT09-CN-001` Sec. 3.4.3 & 3.5.3) |
| **Pitch Binder** | Coal tar pitch with 20–28% free carbon, high α₂+β, low α₁ (QI) & γ; 18–25% dosage for coarse aggregates; larger diameter -> higher SP (`BOT09-RU-004`, `009`) | Up to 28% coal tar pitch (Mettler SP 60–100 °C) in historical green paste vs 14–18% in prebaked; strong BAT shift to dry/low-PAH paste (`BOT09-EE-004`, `005`) | Coal tar pitch SP/QI/TI/coking-value control; separate specs for standard paste vs closed-furnace paste (`BOT09-CN-001`, `011`, `014`) |
| **Mixing & Kneading** | Two-stage: dry aggregate tumble-blending -> hot kneading at **+50–70 °C above pitch MP**; petcoke sorbs up to 15% pitch (`BOT09-RU-004`) | Heated mixers with closed pitch tanks, back-venting & oil scrubbers/condensers (`BOT09-EE-004`) | Heated kneading & briquetting/cylinder forming tailored to closed SAF casing thermal windows (`BOT09-CN-001`, `010`) |
| **Plant & Failure Focus** | Coupled electro-thermal modeling: busbar impedance (Strunsky), roof cooling (Sosonkin), baking isotherm & slipping (Gasik, Ryss) | 1919 (850 mm) -> 100 MVA (2.0 m) scaling; thermal shock under intermittent operation, bridging, PAH compliance (`BOT09-EE-005`) | Six-mode operational failure taxonomy: hard break, soft break, paste leakage, bridging, slipping jam, over-baking (`BOT09-CN-007`, `010`) |

---

## 2. Historical Practices vs. Modern Industrial Recommendations (Critical Engineering Distinctions for PROJECT TOMM)

1. **Anthracite Calcination (GCA vs. ECA):** Historical Soviet textbooks (`BOT09-RU-004`, Levashova & Kravtsov 2008) document conventional air-excluded anthracite calcination at **1300–1400 °C** (gas-calcined anthracite, GCA). Modern high-power ferroalloy SAFs require electrically calcined anthracite (ECA, 1800–2800 °C peak) or ECA/CPC blends to achieve low specific electrical resistivity (<600–800 μΩ·m) and eliminate residual high-temperature shrinkage.
2. **Granulometry (Gap-Graded vs. Continuous Fuller/Andreasen):** Classic Soviet practice often used discontinuous gap-graded PSDs (`fine:coarse = 1:10`, omitting intermediate sizes, `BOT09-RU-004`). In modern large-diameter (1.2–2.0 m) Söderberg casings, omitting intermediate fractions increases the risk of liquid-pitch drainage and aggregate segregation; modern plants enforce controlled multi-fraction continuous curves with tight <75 μm dust tolerances.
3. **Binder Dosage & PAH Compliance:** Historical European and Soviet "wet" Söderberg pastes used up to **25–28 wt% coal tar pitch** (often containing 3–5% benzo[a]pyrene, `BOT09-RU-004`, `BOT09-EE-004`). Modern BAT standards (`BOT09-EE-004`, `005`) mandate "dry" lower-pitch formulations, closed molten-pitch storage with back-venting/condensers, and modified low-PAH or petroleum-pitch blends.
4. **Mixing Equipment vs. Physics:** While the fundamental Soviet two-stage mixing physics—dry-blending solids first, then hot-kneading at **+50–70 °C above pitch melting point** without oxidative overheating (`BOT09-RU-004`)—remains valid, modern plants replace open batch Z-blade kneaders with closed intensive mixers or continuous Ko-kneaders with automated loss-in-weight dosing.
5. **QC Testing:** Historical single-point plasticity tests and muffle-furnace coking (`BOT09-CN-010`, `BOT09-EE-003`) are now supplemented by dynamic rheometry/TMA, standardized baking protocols (`YB/T 5215-2015`, `GOST R 70859-2023`, `ISO 14428`), and thermal-shock resistance testing for furnaces subject to frequent grid/maintenance shutdowns (`BOT09-EE-005`).

---

## 3. Verified Downloaded Open-Access PDFs

All 5 PDFs in `pdfs/` were downloaded from lawful public academic/institutional servers and verified via `file`, `pdfinfo`, and `pdftotext`:
1. `pdfs/RU_TPU_Levashova_Carbon_Electrode_UchPos.pdf` (112 pp., Tomsk Polytechnic University, 2008) — `BOT09-RU-004`
2. `pdfs/PL_IMN_Legnica_BAT_Metallurgy_R12.pdf` (34 pp., IMN Legnica, 2004) — `BOT09-EE-004`
3. `pdfs/PL_DE_DKG_2013_Leye_Soderberg_Electrodes.pdf` (DKG/AKK Freiberg, 2013) — `BOT09-EE-005`
4. `pdfs/UA_Paton_SEM_2024_02.pdf` (8 pp., Paton Institute NAS Ukraine, 2024) — `BOT09-EE-002`
5. `pdfs/DE_DNB_998637130_TOC.pdf` (6 pp., German National Library TOC, 2010) — `BOT09-EE-007`


---

## 4. Wave 2 Quantitative Extraction Addendum (Verbatim Tables & Engineering Benchmarks from Downloaded PDFs)

### 4.1 Thermoanthracite Internal Resistivity & Thermal Conductivity (293–2773 K)
*Source: V. I. Lakomsky (2004), Paton Institute NAS Ukraine (`BOT09-EE-010`, `pdfs/UA_Paton_SEM_2004_02.pdf`, Table 2, p. 47; Lorenz function `L = 0.00043·T⁻¹·⁰⁵`, p. 45).*

| Temperature (K) | Internal Specific Electrical Resistivity (μΩ·m) | Internal Thermal Conductivity λ (W/(m·K)) |
|---:|---:|---:|
| 293 | 104.5 | 3.1 |
| 773 | 89.8 | 3.4 |
| 973 | 83.6 | 3.6 |
| 1273 | 73.1 | 4.1 |
| 1773 | 58.5 | 5.1 |
| 2273 | 42.8 | 6.9 |
| 2773 | 27.2 | 10.2 |

### 4.2 Crushed Anthracite Contact Thermal Conductivity vs. Grain Size (10 MPa Briquettes)
*Source: V. I. Lakomsky (2004) (`BOT09-EE-010`, `pdfs/UA_Paton_SEM_2004_02.pdf`, Table 1, pp. 46–47; mean uncalcined anthracite Brinell hardness = `51 ± 14 MPa`).*

| Sieve Fraction (mm) | Mean Radius (mm) | External Thermal Conductivity λ (W/(m·K)) | Contact Spot Radius (mm) | Brinell Hardness HB (MPa) |
|---|---:|---:|---:|---:|
| Monolith | — | 0.295 (0.343 in ref. [10]) | — | — |
| 0 – 0.45 | 0.1125 | 0.175 | 0.066 | 37 |
| 0.45 – 1.0 | 0.3625 | 0.155 | 0.192 | 45 |
| 1.0 – 5.0 | 1.5000 | 0.125 | 0.630 | 72 |

### 4.3 Baking / Coking Volatile Gas Evolution Across 250–950 °C
*Source: A. I. Levashova & A. V. Kravtsov (2008), Tomsk Polytechnic University (`BOT09-RU-004`, `pdfs/RU_TPU_Levashova_Carbon_Electrode_UchPos.pdf`, Table 5.2, p. 68).*

| Baking Temp (°C) | CO₂ (% vol.) | O₂ (% vol.) | CₙHₘ (% vol.) | CO (% vol.) | H₂ (% vol.) | CH₄ + N₂ (% vol.) |
|---:|---:|---:|---:|---:|---:|---:|
| 250 | 21.2 | 8.3 | 0.0 | 1.1 | 13.6 | 55.8 |
| 450 | 21.8 | 3.2 | 0.7 | 2.6 | 29.6 | 42.1 |
| 570 | 6.5 | 4.5 | 1.0 | 1.4 | 50.3 | 36.3 |
| 670 | 2.4 | 1.4 | 1.0 | 1.9 | 64.4 | 28.9 |
| 870 | 0.4 | 0.5 | 0.3 | 0.3 | 75.8 | 22.7 |
| 950 | 0.5 | 0.8 | 0.5 | 0.8 | 76.0 | 21.4 |

### 4.4 Soviet Calciner, Electrode & Polish BAT Plant Benchmarks
- **Electric Calciner for Anthracite (`BOT09-RU-004`, p. 43):** Lump feed `6–25 mm` (tight spread), `500 kW`, `5 kA`, upper electrode immersion `0.5 m`, discharge `15–20 kg` into rotary drum coolers, throughput `700 kg/h` (`~714 kWh/t`).
- **Rotary Drum Calciner (`BOT09-RU-004`, p. 42):** Drum fill `6–15%`, residence time `>=0.5 h`, temperature `1250 °C`, carbon burn-off loss `up to 10%`.
- **Retort Calciner (`BOT09-RU-004`, p. 40):** Oval retort `1580 × 360 mm`, 4 retorts/section, 2–5 sections, water-jacketed cooler.
- **Carbon vs. Graphitized Electrode Benchmarks (`BOT09-RU-004`, Table 3.1, p. 16):** Carbon electrodes = ash `0.2–0.5%`, density `1900–2050 kg/m³`, SER `30–80 μΩ·m`, `λ = 4.2–8.4 W/(m·K)` (vs. graphitized: ash `0.05–0.10%`, density `2200–2250 kg/m³`, SER `7–15 μΩ·m`, `λ = 122–210 W/(m·K)`).
- **Pitch Coke Yield Pre-Hold Effect (`BOT09-RU-004`, Fig. 5.28, p. 69):** Holding paste at `200–300 °C` before 550 °C coking increases pitch coke yield from `~50–55 wt%` to `~75–80 wt%` across pitch:petcoke ratios `8:2` to `3:7`.
- **Polish/European BAT Plant Benchmarks (`BOT09-EE-004`, pp. 3 & 15, Table 12.2):** Packing coke consumption `12–18 kg/t`; emissions = dust `0.01–1.0 kg/t`, BaP `0.0015–3.0 g/t`, SO₂ `0.1–6.0 kg/t`, NOₓ `0.1–0.4 kg/t`, fluorides `0.01–0.1 kg/t`.
- **Additional Wave 2 Verified PDF Downloaded:** `pdfs/UA_Paton_SEM_2004_02.pdf` (54 pp., Paton Institute NAS Ukraine, 2004 — brings verified PDFs from **5 -> 6**).
