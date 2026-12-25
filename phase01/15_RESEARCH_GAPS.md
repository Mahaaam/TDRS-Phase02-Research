# PROJECT TOMM — Soderberg Electrode Paste Research Gaps & Continuation Roadmap

**Generated:** 2026-12-25 (UTC+3:30)  
**Corpus Basis:** 472 unique verified documents (529 raw, 57 cross-agent duplicates removed), 318 full-text reviewed, 297 structured formulation/experimental/spec rows across 10 specialist research streams.

---

## 1. Critical Engineering & Scientific Gaps (What Published Literature Does NOT Resolve for TOMM)

### 1.1 Controlled Multi-Point ECA : CPC Substitution Matrices at Self-Baking Temperatures (900–1000 °C)
- **What exists:** International and Chinese patents (`US10560987B2`, `KR102899450B1`, `CN121627417B`, `CN105551569B`, `RU2264981C1`) and NML/Ferroatlántica papers (`A03-036` Bullón & Pérez 2007; Chatterjee et al. 1983) report specific worked formulations and commercial benchmarks, while `US4534951A` (`A08-032`) gives a controlled 0–30% coarse anthracite/petcoke substitution table—but at a **2850 °C graphitized endpoint** (`C_ADJACENT_TRANSFER`), not a 900–1000 °C Soderberg baking endpoint.
- **What is missing:** Peer-reviewed, open-access laboratory studies systematically varying **electrocalcined anthracite (ECA) : calcined petroleum coke (CPC) ratio (e.g., 100:0 → 80:20 → 60:40 → 50:50 → 0:100)** at fixed and optimized PSDs, with **simultaneous reporting of binder demand, green flowability/plasticity, segregation, 950–1000 °C baked electrical resistivity, UCS, flexural strength, CTE, and thermal shock resistance**.
- **Action for TOMM:** Must be resolved experimentally on TOMM's actual anthracite (post-calcination) and local/sourced CPC lots using a standardized lab baking protocol (`GOST R 70859-2023`, `YB/T 5054-2015`, or `ISO 14428:2019`).

### 1.2 Lot-Specific Anthracite Petrography & Mineral-Matter Behavior Under TOMM's Calciner
- **What exists:** `A08-040` (*Front. Earth Sci.* 2023) proves vitrinite orders smoothly across 1800–3000 °C whereas **inertinite stalls in an inactive plateau between 1800 and 2100 °C**; `A08-041`/`A08-042` show **SiO₂ catalyzes graphitization** while **Al₂O₃-rich minerals inhibit graphene ordering**; `A07-039` (Samancor Meyerton 81 MVA HCFeMn) documents **13 green/stump breaks in 4 months** caused by 10–14% ash anthracite paste.
- **What is missing:** TOMM's actual anthracite seam petrography (vitrinite/inertinite split, ash chemistry `SiO₂/Al₂O₃/Fe₂O₃/CaO`, decrepitation/thermal-shock index during rapid calcination) and actual electric/gas calciner residence-time-temperature profile. No literature formula can substitute for characterizing TOMM's own feedstock.

### 1.3 Direct Eirich vs. Twin-Shaft / Buss Continuous Kneader Head-to-Head Baking Data
- **What exists:** OEM brochures and patents confirm Eirich intensive batch mixers, Buss KX 540/650 DT Ko-Kneaders, NHC two-tier preheating kneaders (`A04-041`), and sigma-blade kneaders are all used commercially; `A06-025` (Skjeldestad 2019 NTNU PhD) documents an Eirich lab protocol (`180 °C` preheat, 1 min dry, 5 min wet), and `CN117843367A` (`C_ADJACENT_TRANSFER`) quantifies a 23.9% resistivity reduction from fines-first pre-kneading.
- **What is missing:** Open-access, controlled industrial or pilot comparisons isolating **kneader type, specific mixing energy (kWh/t), discharge temperature, and fines-first vs. all-in dosing** on Soderberg paste segregation (`D = φ₁/φ₂`) and baked mechanical/electrical properties.

### 1.4 Petroleum Coke Sulfur-Puffing & Binder-Absorption Thresholds in 900–1600 °C SAF Electrodes
- **What exists:** Puffing inhibition (`US4875979A` Na₂CO₃, `A08-046` Fe₂O₃) and pore infiltration (`A08-049` Chevarin 2016) are well documented for 2800 °C graphite electrodes and 1100 °C aluminium anodes (`C_ADJACENT_TRANSFER`).
- **What is missing:** Quantitative thresholds for how high-sulfur sponge vs. shot CPC affects **900–1600 °C** Soderberg electrode tip cracking, porosity, and binder demand when blended at 20–50% with ECA.

---

## 2. Source Access, Repository & Paywall Limitations Encountered

| Domain / Repository | Limitation Observed | Impact on Corpus |
|---|---|---|
| **Chinese Paywalled Journals & Standards** (`CNKI`, `Wanfang`, `《炭素技术》`, `《铁合金》`, CNIS standard PDFs) | Full-text PDFs behind institutional/paid paywalls; metadata and abstracts captured, exact internal tables of `YB/T 4600-2018`, `YB/T 5054-2015`, `YB/T 5289-2017` not directly downloadable without purchase. | Active standard numbers and scopes are fully mapped (`A04-F11`), but TOMM should purchase official copies of `YB/T 5054-2015`, `YB/T 5289-2017`, `YB/T 4600-2018`, and `ISO 14428:2019` for QC lab setup. |
| **Ukrainian NBUV Archive** (`irbis-nbuv.gov.ua`) | Server timed out on 3 *Metallurgicheskaya i Gornorudnaya Promyshlennost* PDFs (2014–2016 Nikopol/Zaporozhye electrode breakage cases). | Excluded from verified records rather than fabricated; can be retried when server is reachable. |
| **University Thesis Repositories** (Shodhganga India, Stellenbosch SA, RWTH/Freiberg Germany, DiVA search UI) | Bot-checks/403s or heavy noise from electrochemical carbon-paste sensor theses. | 29 verified theses captured (including full-text NWU, UCT, KTH, NTNU, Helsinki UT); specific leads for future manual download: González Moreno (2012, UIS Cerro Matoso), Brandtzæg (1985), Madshus (2005, NTNU), Chmelar (2006, NTNU). |
| **Commercial Paste Producers & Equipment OEMs** | Ferroglobe, Elkem China, Nippon Electrode, Tokai Carbon, SEC Carbon, HEG, Rain Carbon, and SGL do not publish public grade TDS PDFs on open web pages; electric anthracite calciner and pitch-fume RTO OEMs rarely publish public sizing manuals. | Offset by **11 direct Rheinfelden Carbon PDF TDS**, **Ukrgrafit A/C/Prime specs**, **El 6 Novosibirsk GCA vs. ECA TDS**, **Graphite India**, **Boote Godaz (Iran)**, **Ningxia Tianbao**, **Eirich**, **Buss**, **Köppern**, **Hwapeng**, **Fives Solios**, and **R&D Carbon**. |
| **INFACON XVII (Beijing 2024) & SSRN** | INFACON XVII proceedings are not yet mirrored on `pyrometallurgy.co.za`; `papers.ssrn.com` timed out (DOI verified via Crossref). | Key INFACON XVII PAH-free Mn paste paper (`A07-037`) and SINTSENSE (`A07-057`) were captured; full INFACON XVII proceedings should be checked once archived. |
| **Round-3 Patent Expansion** | `Agent-01 R3` and `Agent-02 R3` stalled at ~180 tool calls and were stopped to protect consolidation time; all Round-1 + Round-2 outputs (51 intl + 59 CN = 110 patent records + 10 from other agents = 120 unique patent families) remain 100% intact. | High-value patent coverage is already deep (120 unique families, 166 worked-example rows across Agents 01 & 02), with remaining headroom in Japanese (`JP`) and Indian (`IN`) domestic filings. |

---

## 3. Recommended Next Experimental & Procurement Steps for TOMM

1. **Acquire Official QC Standards:** Purchase `ISO 14428:2019` (pitch/paste), `GOST R 70859-2023` (already downloaded as full PDF in `pdfs/gostr70859-2023.pdf`), `YB/T 5054-2015`, `YB/T 5289-2017`, and `GB/T 24525-2009` to establish TOMM's lab baking, cone flowability, elongation, 4-probe resistivity, and UCS protocols.
2. **Characterize TOMM Feedstocks Before Fixing Any Recipe:** Measure raw and calcined anthracite proximate analysis, ash oxide composition (`SiO₂/Al₂O₃`), vitrinite/inertinite petrography, powder SER (`GOST 4668-75` at 5.88 MPa), real density, and porosity alongside candidate CPC sulfur, true density, pore volume, and sponge-vs-shot morphology.
3. **Run a Design-of-Experiments (DoE) Lab Baking Matrix (950–1000 °C):** Test 3–4 ECA:CPC ratios (e.g., 100:0, 75:25, 55:45), 2–3 fines levels (`<0.075 mm`), and 3 binder levels around the literature envelopes (strictly tracking dry-aggregate vs. total-paste basis) while measuring green flowability/segregation (`D = φ₁/φ₂`) and baked resistivity, UCS, flexural strength, and CTE.
