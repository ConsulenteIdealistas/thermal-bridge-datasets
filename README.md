# Thermal-Bridge Simulation Datasets

Verified heat-flow data for the places where heat escapes from a building — computed, checked, and published with the full verification record.

## What is a thermal bridge?

A thermal bridge is a spot or a line in a building's insulation where heat escapes more easily than through the plain wall around it. Think of a metal anchor that passes through an insulation layer: metal carries heat well, so each anchor is a small leak.

Two numbers describe these leaks:

- **ψ (psi), the linear thermal transmittance** — how much heat leaks along one metre of a line-shaped bridge, such as a wall corner or a balcony edge. Unit: W/(m·K).
- **χ (chi), the point thermal transmittance** — how much heat leaks through one single point-shaped bridge, such as one anchor. Unit: W/K.

Builders need these numbers to calculate a building's heat loss. Good measured values are hard to find. These datasets provide them, and each value comes with the record of how it was checked.

The data is computed with the author's own solver: a finite-volume code (a method that splits the wall into many small boxes and balances the heat flow through each box) written in Julia. The solver passed the standard test cases of ISO 10211 — the international standard that defines how thermal bridges are calculated — before any production data was made.

![Cross-section temperature map around a stainless-steel anchor passing through an insulated concrete wall, showing heat leaking along the anchor](figures/3d_axi_d08_section.png)

*Temperature field around a stainless anchor (d = 8 mm) through an externally insulated RC wall; χ = 2.368164×10⁻³ W/K. Simulation output (axisymmetric finite-volume, graded L1 grid, ΔT = 20 K).*

## Free samples

Start here. Both teasers are free and carry the same licence as the full data (CC BY 4.0, see below).

### 2D teaser — 50 cases

Fifty 2D cases with ψ values, fRsi values (a number that tells you whether a surface gets cold enough for condensation and mould), and full temperature fields (a map of the temperature at every point of the wall section).

- Figshare (canonical record, DOI): https://doi.org/10.6084/m9.figshare.35444242
- Kaggle: https://www.kaggle.com/datasets/idealistasconsulente/thermal-bridge-simulation-dataset-50-case-teaser
- Hugging Face: https://huggingface.co/datasets/ConsulenteIdealistas/thermal-bridge-2d-teaser
- Gumroad (free, $0+): https://consulenteidealistas.gumroad.com/l/thermal-bridge-2d-dataset-free-teaser

![Temperature map of a ground-floor foundation junction, the most severe thermal bridge among the 50 free 2D teaser cases](figures/2d_tempfield_case-V250.png)

*Temperature field of the ground-floor foundation junction, case V250 — the most severe of the 50 teaser cases; ψ = 2.52382 W/(m·K), fRsi = 0.5835. Simulation output (2D finite-volume, ΔT = 20 K).*

### 3D teaser — 5 cases

Five 3D cases of a single stainless-steel anchor (λ = 17 W/(m·K), the number that says how well the material carries heat) passing through an insulated concrete wall, at anchor diameters of 4, 6, 8, 10 and 12 mm. Each case gives the χ value, and the method used for that value is marked per case. The two end diameters (4 and 12 mm) use full 3D results: a simpler 2D-like shortcut disagreed with the full 3D calculation by more than the limit set in advance, so the full 3D values are the ones published.

- Figshare (canonical record, DOI): https://doi.org/10.6084/m9.figshare.35445196
- Kaggle: https://www.kaggle.com/datasets/idealistasconsulente/thermal-bridge-simulation-dataset-3d-teaser
- Hugging Face: https://huggingface.co/datasets/ConsulenteIdealistas/thermal-bridge-3d-teaser

![Chart of point thermal transmittance chi against anchor diameter for five verified stainless-anchor cases](figures/chi_vs_d_en.png)

*Point thermal transmittance χ vs shank diameter for a stainless anchor (5 verified cases; endpoints full 3D, middle three axisymmetric). Simulation output. Assembly: 200 mm reinforced concrete (λ 2.30) + 200 mm mineral wool (λ 0.037), external insulation; anchor embedded 50 mm; Rsi = 0.13, Rse = 0.04 m²K/W; ΔT = 20 K.*

## Full datasets

### 2D — on sale now

The full 2D dataset covers 25 families (groups of related wall details) and up to 10,000 cases. Every case ships with its ψ value, its fRsi value, its temperature field, and its own verification record. The three sizes differ **only** in how many cases and families you get. The data in each case, and the licence, are the same in every size.

| Size | Cases | Families | Price |
|---|---|---|---|
| 1,000 cases | 1,000 | 10 core families | $150 |
| 5,000 cases | 5,000 | all 25 families | $350 |
| 10,000 cases | 10,000 | all 25 families | $500 |

- 1,000 cases: https://consulenteidealistas.gumroad.com/l/thermal-bridge-2d-dataset-1000
- 5,000 cases: https://consulenteidealistas.gumroad.com/l/thermal-bridge-2d-dataset-5000
- 10,000 cases: https://consulenteidealistas.gumroad.com/l/thermal-bridge-2d-dataset-10000

**Errata (2026-12-22):** corrections to the direction claims in the packaged documents (`GENERATION.md` §8 and the `DESIGN.md` claim tables) are collected in [ERRATA.md](ERRATA.md). The data values are unaffected.

**Buying for work — can you expense this and get an invoice?** Yes. After purchase, open your Gumroad receipt and click "Generate" to download a PDF invoice with your company name, address, and a PO or reference number. Gumroad is the merchant of record and handles sales tax / VAT: EU business buyers can enter a VAT ID at checkout to be charged no VAT, or add it when generating the invoice to have the VAT refunded.

### 3D — in preparation

A full 3D dataset is in preparation. It is **not on sale yet**, and no price is set. The free 5-case teaser above is the current 3D release.

## How the data is verified

Short version: the checks are decided before the numbers exist, and failed checks stay in the record.

- The solver first had to pass the ISO 10211 reference test cases — problems with known correct answers. Production started only after those passed.
- The conservation identity of the finite-volume scheme — interior face fluxes cancel, so the total source equals the boundary flux — is machine-checked in Lean 4: https://github.com/ConsulenteIdealistas/Simulation-Datasets/tree/main/verification/lean
- For each production family, the acceptance limits (the "gates") are written down **before** the judged numbers are computed. The limits are not moved afterwards to make a result pass.
- Every shipped case carries its own verification data, so you can re-check the numbers yourself instead of trusting this page.
- When a check fails, the failure is kept and published with its numbers, and a rule written in advance decides what ships instead. Example: the two end diameters of the 3D teaser ship full 3D values because the shortcut method missed the pre-set limit — the miss and the replacement are both in the record.

The full run records — settings, raw results, gate outcomes — are public in the Simulation-Datasets repository: https://github.com/ConsulenteIdealistas/Simulation-Datasets (see the `thermal-bridge-3d/results/` folder and the 2D records there).

## Cite this data

If you use the free teasers, please cite the Figshare records:

> Consulente Idealistas (2026). *Thermal-Bridge Simulation Dataset — 50 Verified 2D Cases (Free Teaser)*. Figshare. https://doi.org/10.6084/m9.figshare.35444242

> Consulente Idealistas (2026). *Thermal-Bridge Simulation Dataset — 5 Verified 3D Cases: Point Thermal Bridges (χ Values) (Free Teaser)*. Figshare. https://doi.org/10.6084/m9.figshare.35445196

Author: Consulente Idealistas

## Licence

The datasets (the free teasers and the paid 2D editions alike) are licensed under **CC BY 4.0** — the Creative Commons Attribution 4.0 International License. In plain words, following the dataset's own permission statement:

- Commercial use is expressly permitted.
- Use for training AI and machine-learning models is expressly permitted.
- A model trained on this dataset, including its weights, may be distributed or sold. The trained model itself does not have to carry this dataset's licence.
- The dataset may be used as a benchmark or ground truth for other software or models, and the comparison results may be published.
- Figures, predictions, and other outputs derived from the dataset may be published in academic and commercial materials.

The one condition is **attribution**: give the handle **ConsulenteIdealistas**, the dataset name, and a link to the dataset DOI. Unattributed commercial use is a licence violation. The dataset name and the ConsulenteIdealistas handle themselves are not licensed — use them only for the factual attribution above, and not in any way that implies official status or endorsement. Finished figures rendered by the author (such as the official teaser temperature-field plots) are marketing assets and are all rights reserved; this does not restrict figures you render yourself from the data. The solver code is MIT-licensed. The full, binding wording is the `PERMISSION_STATEMENT.txt` inside each package.

## Make it yourself?

You can, and the free teasers let you test your own setup against verified answers. Just know the going rate for having it done: a bespoke calculation service charges about **£150 per 2D case** and **£450 per 3D case** (figures from a 2026 survey of thermal-bridge calculation services and competing data products). The expensive part is not the computing minutes — it is building a solver that passes the ISO 10211 test cases and proving, case by case, that the numbers are right. That proof is what these datasets sell.

## Contact

Questions about the data, the verification, or a geometry you need: reach out via the Gumroad shop page or the Figshare records above.
