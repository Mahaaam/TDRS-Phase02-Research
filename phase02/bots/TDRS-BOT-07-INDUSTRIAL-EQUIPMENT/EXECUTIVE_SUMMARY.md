# PROJECT TOMM Phase 02 — Industrial Equipment & Plant Research Executive Summary
**Agent:** TDRS-BOT-07-INDUSTRIAL-EQUIPMENT | **Coordinator:** TDRS-MASTER-02 | **Completed:** 2026-12-25 (UTC+3:30)

---

## 1. Deliverable Inventory
All files located in `/workspace/TDRS_PARALLEL_RESEARCH_PHASE_02/TDRS-BOT-07-INDUSTRIAL-EQUIPMENT/`:
- **`BOT07_EQUIPMENT_DATABASE.csv`**: **36** verified OEM & plant-installed equipment records spanning all 9 unit operations (calcination, crushing/grinding/screening, storage/pitch melting, dry preheating, heated mixing/kneading, cooling, forming/briquetting/extrusion, QC lab, dust/pitch-fume APC). Zero B2B marketplace listings.
- **`BOT07_PRODUCTION_LINES.csv`**: **18** verified operating Soderberg electrode paste & upstream ECA/pitch plants across Norway, China, South Africa, Brazil, Malaysia, India, Germany, Russia, Ukraine, Poland/France, and Qatar.
- **`BOT07_INDUSTRIAL_CASES.csv`**: **14** verified primary industrial cases (EIAs, 3rd-party acceptance stack monitoring reports, government energy audits, EU 2016/1032 BAT Conclusions, TMS Light Metals 2014 ISO 11338-1 stack tests, audited prospectus, peer-reviewed calciner energy studies).
- **`06_CLAIMS_VS_VERIFIED_MEASUREMENTS.md`**: Side-by-side discrepancy analysis separating vendor claims from independent measurements.
- **`pdfs/`**: **16** downloaded primary PDF documents (extracted to text in `pdfs/txt/`).
- **`checkpoint.json`**: Final status, row counts, and file inventory.

---

## 2. Top Verified Quantitative Findings

### A. Global Operating Soderberg Paste Plants (Verified Capacities)
- **Elkem Carbon Global Network (344.5 kt/yr combined, >43% global share ex-China, audited IPO Prospectus)**: Fiskaa Norway **126 kt/yr** (81 staff), Shizuishan China **70 kt/yr** site / **40 kt/yr** verified paste line (109 staff), Ferroveld South Africa **60 kt/yr** (50/50 JV with Samancor Chrome, 64 staff), Carboindustrial Brazil **60 kt/yr** paste + **10 kt/yr** other + **60 kt/yr** Carboderivados coal tar distillation (+40% NOK 200M expansion in 2024), and Sarawak Malaysia **28.5 kt/yr** mixing-only satellite plant (22 staff).
- **India**: **Carbon Resources Bobbili** (MoEFCC PFR 2019: expanding **24 -> 90 kt/yr CEP** + **48 kt/yr ECA** across 8 electric furnaces + **60 kt/yr coal tar distillation**, 5 MVA power, 165 KLD water, 8.5 acres, Rs. 75 Cr CAPEX); **PCCL Haldia** (**48 kt/yr CEP** + **48 kt/yr ECA** commissioning 2026); **India Carbon** (60 kt/yr CPC Guwahati + Budge Budge); **Graphite India**.
- **China**: **Elkem Carbon China** (40 kt/yr upgraded 2024), **Ningxia Shizuishan Rongyi** (36 kt/yr EIA approved Nov 2024), **Zunyi Zili Carbon** (25 kt/yr acceptance report), **Ningxia Lanbo Carbon** (~25.66 kt/yr ECA from 4 electric calciners).
- **CIS & Europe**: **El 6 Novosibirsk** (60 kt/yr green anodes + GCA/ECA paste lines, RUB 1.2B upgrade), **PLC Ukrgrafit** (Zaporizhzhia), **Rheinfelden Carbon** (Germany, ELPA & Limak low-BaP/PAH-free grades), **Tokai COBEX** (4 plants in Poland & France).

### B. Verified Process Flow & Equipment Sizing
- **Electric Anthracite Calcination**: 6-25 mm anthracite heated to **900->2,000 C**. Verified energy: **<= 914.56 kWh/t ECA** (Ningxia Lanbo 2019 govt audit, ~90.8% mass yield, >=14.26M Nm3/yr tail-gas recovery; GB 50765-2012 limit <900 kWh/t; DB64/1147-2015 limit <=960 kWh/t) vs. **1,360-1,380 kWh/t** in legacy Ukrgrafit dense-bed pit calciners (4.5-10 kg/t electrode consumption).
- **Dry Preheating & Heated Kneading**: Elkem Carbon China operates **4x dry preheaters (ambient -> ~160 C)** with a **1,000 kW electric thermal-oil heater** gravity-feeding **4x 3,100 L heated batch kneaders** (~10 kt/yr per kneader; Ningxia bans <3 m3 kneaders). Continuous high-capacity alternatives: **Buss KX 540/650/750 DT** (20-90 t/h, 400-900 kW) and **Eirich EMC** (15-65+ t/h, up to 180 C+).
- **Forming & Briquetting**: **Hwapeng HP-EPB** chain-mold lines (2-4 t/h, 7.5 kW, 3,000-4,000 L oil-heated tank), **Hwapeng YJ500-YJ850** roller briquetters (3-25 t/h, 11-30 kW, 9Cr2Mo rollers), **Koppern** roller presses (25-140 kN/cm), **Buss CT Soderberg Paste Extruder**.
- **Verified Paste-Line Electricity**: **~160.5 kWh/t** (6.42M kWh/yr on 40 kt/yr paste line, excluding calcination) at Elkem Carbon China.

### C. Verified Emissions & Air Pollution Control (APC)
- **EU 2016/1032 BAT-AELs (Division 1.9, Binding)**: Storage/grinding baghouse **Dust 2-5 mg/Nm3**, **BaP <=0.01 mg/Nm3** (BAT 178); Green paste & shapes **Dust 2-10 mg/Nm3**, **BaP 0.001-0.01 mg/Nm3** (BAT 179); Mixing/baking **TVOC <=10-40 mg/Nm3** (BAT 183).
- **Elkem Carbon China 3rd-Party Stack Test (Nov 2024)**: Crushing baghouse+cartridge (DA006, 10,397 Nm3/h): **PM 5.1 mg/m3** avg. Kneading/forming baghouse + 2# ESP tar precipitator + activated carbon (DA011, ~5,900 Nm3/h): **PM 6.8 mg/m3**, **Pitch fumes 6.6 mg/m3** (limit 40), **BaP 1.15e-5 mg/m3** (limit 3.0e-4).
- **Fives Solios Eolios PFTS (ISO 11338-1 Stack Tests)**: **Qatalum** 4,000 Nm3/h RTO (**91.2% @ 840 C -> 96.2% @ 870 C**, 99% global) + 42,000 Nm3/h dry scrubber; **Alcoa Mosjoen** 0.05 kg/h (**0.8 mg/Nm3**) PAH16 verified over 6 years.

---

## 3. Remaining Gaps & Access Limitations
- **APPCB Bobbili Full Draft EIA PDF** (pcb.ap.gov.in) timed out on direct curl; superseded by the downloaded MoEFCC 2019 PFR PDF for the same plant.
- **Paywalled Chinese Standards** (YB/T 4600-2018, YS/T 131-2010, full GB 50765-2012) — key clauses verified via open excerpts, full tables require paid acquisition.
- **Elkem Proprietary Electric Calciner Specific kWh/t** — not publicly disclosed; benchmarked via Ningxia Lanbo govt audit (<=914.56 kWh/t) and Ukrgrafit study (1,360-1,380 kWh/t).
---

## 4. Wave-2 Gap Expansion Update
- **Updated Totals (all Wave-1 rows preserved intact):**
  - `BOT07_EQUIPMENT_DATABASE.csv`: **36 -> 50 rows (+14)**
  - `BOT07_PRODUCTION_LINES.csv`: **18 -> 23 rows (+5)**
  - `BOT07_INDUSTRIAL_CASES.csv`: **14 -> 20 rows (+6)**
  - `pdfs/`: **16 -> 21 valid primary PDFs (+5)**
- **Key Wave-2 Verified Additions:**
  - **Wuhai Sunshine Carbon (300 kt/yr paste complex, Inner Mongolia — 271-page Feb 2026 EIA PDF)**: 6x EAC + 4x 13-layer counter-current pot calciners (1,600x360 mm, 1,230-1,250 C, 298.45 kgce/t) feeding waste-heat thermal-oil boilers; verified acceptance stack max: EAC **PM 4.5 / SO2 7 / NOx 91 mg/m3**, GCA **PM 12.5 / SO2 18 mg/m3**; 200 kt/yr paste shop upgraded with 22x 112-bag filters + ESP tar precipitators.
  - **Alcoa Lista / R&D Carbon Söderberg Paste Plant Audit (Light Metals 2012 PDF)**: BUSS K500KE-7D @ 13.0 t/h; measured net mixing energy **0.6 kWh/t (worn) -> 2.0-3.4 kWh/t (refurbished)**; ball mill bottleneck at 4,000 Blaine.
  - **Ningxia Zhongying 40 kt/yr DC EAC Govt Energy Audit (2020)**: **<=919.00 kWh/t** for <600 uOhm*m ECA; water **<=1.10 m3/t** (>=99.08% recycle).
  - **Pingluo Ningxiang 2022 EIA (30 kt/yr GCA, 2x 18-retort 18 m shaft calciners, 2.6 t/d/retort)** & **SPIC Ningdong 160 kt/yr 2200-type pot calciner (Nov 2024: 13 kWh/t, zero external NG)**.
  - **GB 50673-2011 Sec. 12.2**: DC electric calciner rectifier (<30 kA, 3-5 V tap step, 0.6 A/mm2 Al busbar, VFD discharge turntable, Class-1 dual-power water pumps) + 2,000-4,000 kVA furnace transformers.
  - **Additional European/US OEMs**: Buss ChemTech dynamic whirling pitch melting, Winkworth ZX sigma mixer-extruder, Komarek DH-Series & B100RXA roll presses, ELEX AG RS-electrode ESP (10-page brochure PDF), LUEHR FILTER KUV activated-coke dry sorption.