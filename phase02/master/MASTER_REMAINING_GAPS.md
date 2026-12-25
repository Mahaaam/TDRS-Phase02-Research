# PROJECT TOMM — TDRS Phase 02 Master Remaining Gaps & Quality Control Notes
Generated: `2026-12-25 17:28:16 +03:30` by `TDRS-MASTER-02` (`1945d17d-711a-42cd-b4ee-40d2cbaf82f9`)

## 1. Documented Access & Paywall Gaps (Unfabricated, Explicitly Logged)
- **Original PDFs (`BOT-01`):** 185 unique validated PDFs recovered (`137/159 = 86.2%` of `12_DIRECT_PDF_LINKS.csv` recovered + 24 new Phase-02 primary PDFs). **22 URLs remain genuinely blocked/unavailable** via lawful automated access (16 `cyberleninka.ru` HTTP 403 with no OA mirror, `A09-005` NVA API HTTP 403, `A03-011` Springer HTTP 503 & KTH DiVA HTTP 403, 2 Springer Russian Metallurgy 503s).
- **Standards (`BOT-06`):** Exact numeric tables for paywalled `YB/T 4600-2018`, `YB/T 4448-2014`, and proprietary Elkem `ELSEP` specs remain unpublished in open texts and are left explicitly `null` (never invented). `GOST R 70859-2023` Table 1 Row 4 contains an original publisher unit typo (`Ом·м` printed instead of `мкОм·м` for values 65–150).
- **International Domestic Patents (`BOT-03`):** India (`IN`) and South Africa (`ZA`) yielded 0 publicly retrievable full-text domestic Soderberg paste patents with worked examples (Elkem South Africa commercial paste is benchmarked via `KR102899450B1`).

## 2. Scientific & Reporting-Basis Gaps (Flagged by `BOT-10` Independent Audit)
- **Formulation Reporting Bases:** Across Phase-01 `06_EXPERIMENTAL_FORMULATIONS.csv`, `151/297` rows had >=1 reporting-basis deficiency. In Phase-02, dry-aggregate vs total-paste bases are strictly separated, but original sources still omit total-paste basis on ~52/82 `BOT-04` rows, 74/421 `BOT-02` rows, and 23/136 `BOT-03` rows; 8 substitution pairs in `BOT-04` (`SUB-053..057`, `SUB-068..070`) compare proprietary vs dry-aggregate bases and are flagged non-like-for-like in `MASTER_EXPERIMENTAL_RESULTS.csv`.
- **Standard Applicability Corrections Applied in Master Consolidation:**
  - `ISO 14428:2019` confirmed on `iso.org` as aluminium cold/tepid ramming paste (`C_ADJACENT_TRANSFER`), NOT a direct ferroalloy Soderberg paste standard (flagged where still cited in `BOT-07` row 33 and `BOT-09` finding 11).
  - `ISO 51902` typo corrected to `DIN 51902` in consolidated master tables (`BOT-05` `BND-023`, `RHEO-020`), and `ASTM D3014` corrected to `ASTM D3104` in Phase-01 audit.
  - `YB/T 5054-2015` verified as specimen preparation & lab baking (not ECA raw-material spec) and `YB/T 5289-2017` verified as elongation test method.
- **Deduplication Hygiene:** `MASTER_DUPLICATE_REGISTER.csv` preserves all **749** audited overlap/duplicate records (`96` Phase-01 + `653` Phase-02 cross-bot/Phase-01 overlaps, including 70 formulation re-extractions and 12 Phase-02 records already present in Phase-01) with zero silent deletions.

## 3. Experimental Gaps Requiring TOMM Bench/Pilot Verification
- Direct controlled ECA vs GCA vs CPC substitution tests **using TOMM's actual local anthracite & local CPC feedstocks** under identical PSD, pitch softening point, kneading temperature, and baking ramp (`900–1000 °C`, `GOST R 70859-2023` / `YB/T 5054-2015` / `RDC-165`).
- Pitch wettability (sessile-drop contact angle) and optimum binder content (OBC) curve for TOMM's exact anthracite porosity & fines (`<0.075 mm`) fraction to avoid segregation (`flow coeff > 2.0`) and binder starvation (`VM < 9%`).
