# Errata — Thermal-Bridge Simulation Dataset (2D), v3.3.2

Date: 2026-12-22
Author: ConsulenteIdealistas

Applies to the documents packaged with the 2D dataset, version 3.3.2 (the free teaser and all paid editions): the claim tables in `reports/DESIGN.md` (§6 and §4.1) and the summary in `reports/GENERATION.md` (§8).

These corrections concern direction claims in those documents and the record of how they were verified. The data values are not affected: case values, the ψ and fRsi ranges, case counts and package file hashes were re-checked against the verification record and match.

The corrections come from an independent re-audit on 2026-12-22, in which the shipped data were recounted at full precision, with all other parameters held fixed within each series.

## Corrections

1. **A1 (substrate conductivity λ_sub) — the fRsi pass statement is withdrawn.** `GENERATION.md` §8 stated that the A1 claims (Φ ↑, fRsi ↓) pass for F01/F08/F13/F18/F24. Recount: for F01 both claims hold (200 steps, 0 violations). For F13 the Φ ↑ claim holds (0/200 violations), but the fRsi ↓ claim fails — fRsi rises with λ_sub on 200/200 steps (e.g. 0.89933 → 0.92130; maximum reversal 2.44 % relative), by the same substrate-spreading behaviour disclosed for F24 in the same section. The correct direction for F13 is λ_sub ↑ ⇒ fRsi ↑. The A1 fRsi direction is therefore family-dependent and is not claimed dataset-wide. F08/F18/F24 were not recounted; no pass is stated for them.

2. **A2 per-metre claims — pass statement withdrawn.** The per-metre denominator is not uniquely defined in the packaged documents, so the series cannot be judged as stated. No pass is stated.

3. **Note on the verification record.** In `analysis/verification10000.txt`, the A1, A2 and A3 series are recorded with steps = 0 and violations = 0: that checker counted no steps for those series, so the recorded zeros are not evidence of a pass. Independent recount gives: A3 (reported-only in the documents) — 13 families, 8,392 steps, 0 violations; A1 — as in correction 1; A2 — as in correction 2.

4. **DESIGN.md claim tables — the A1 fRsi entry.** The table entry "λ_sub ↑ ⇒ fRsi ↓" is withdrawn as a dataset-wide claim. Per-family status: F01 — claim holds; F13 — direction is ↑; F08/F18/F24 — not recounted, no claim stated. The A1 Φ ↑ claim is unaffected.

5. **Failures already disclosed in `GENERATION.md` §8, collected here.** The following claims in the DESIGN.md tables fail as stated; each was disclosed in `GENERATION.md` §8 and is listed here so the corrections stand in one place:
   - F24, fRsi ↓ with slab height: reversed on 320/320 steps (substrate spreading).
   - F15, ψ ↑ with joist depth: 12/320 violations, in the region where the timber band (U 0.349) conducts less than the wall it replaces (U 0.486).
   - F19 Φ ↓ and F25 Φ ↓ (raw Φ): 175/320 and 206/320 violations, all section-length coupling. The ψ and fRsi claims for both families hold.
   - F13, ψ ↑ with slab height: 79/320 violations, all inside the λ_sub = 2.30 sub-population where |ψ| ≤ 1.5e-11; at λ_sub = 0.56 the claim holds (0/160).

The dataset files themselves are unchanged.

## Update (2026-12-22): corrections incorporated into the packages

The packaged documents now carry these corrections: `reports/GENERATION.md` §8 contains the erratum and the note on the verification record, and `reports/DESIGN.md` carries the errata section §4.1-E. The dataset files are unchanged — a full-entry SHA-256 comparison against the previous packages shows that only the document and manifest files differ. The reissued packages (the version remains 3.3.2; this is a document correction only) are:

| Package | Bytes | SHA-256 |
|---|---:|---|
| 1,000 cases | 115,303,177 | `7ab70c196cafde6dba5632ea5d6f0af49bae6bf3548d3f4b88c5742682105fb9` |
| 5,000 cases | 632,206,739 | `f76904d3091b91c5fce23eba0fc4dd1e64a60ac977d707a6ec12bc148b13f423` |
| 10,000 cases | 1,269,629,332 | `3a528f8bb34bbf3e128bb72e947216e29abd5cb551dfc50be2469cd49677324e` |
| Free teaser (50 cases) | 5,087,150 | `c5c42b45fc032ba0fe76fa7fae16ef178796a6155f482cdc5b269a9ca77ab9c2` |

---

## Addendum (2026-12-23) — Realism classification of the F03/F09/F12 penetration levels and F07 levels

This addendum applies to the same dataset and version as the errata above (Thermal-Bridge Simulation Dataset (2D), v3.3.2; the free teaser and all paid editions). It records a realism audit of the shipped set carried out on 2026-12-23, which classified the cases by whether they represent details that are actually built. It concerns the classification and description of cases, not their computed values: **the data values are not affected, and no case is removed.**

1. **F03, F09, F12 — the intermediate penetration levels are parametric interpolations.** The primary axis of F03 (balcony slab), F09 (partition-wall stub) and F12 (eaves/ceiling slab) is a penetration fraction of {0, 25, 50, 75, 100 %}. The endpoints are realised configurations: 0 % is the cut-off / no-feature limit and 100 % is full penetration of the insulation layer. At the intermediate levels (25, 50, 75 %) the tip of the slab or stub terminates inside the insulation layer. That configuration is not built: the element has no support at its tip, no product realises it, and partial thermal-break performance is in practice provided by discrete connector products rather than by a continuous penetration fraction. The intermediate levels are therefore parametric interpolations between the two realised endpoints. Their computed values are correct for the geometries as modelled and remain valid as the response curve between the endpoints; they should not be read as cases of buildable details. Count: the intermediate levels are 240 of the 400 cases in each of the three families (60 %), 720 of the 10,000 cases (7.2 %) in the full edition, and 60 % of each family in every edition (in the 1,000-case edition F12 is not present; it enters at the 5,000-case edition). The packaged documents did not previously state this classification; it is stated in §4.1-R of `reports/DESIGN.md` from the next package revision.

2. **F07 — two level groups outside the practical range (next-version item).** The 40 mm strip thickness has no corresponding product or detail for a steel strip crossing the insulation layer (as a section it belongs to the beam-end territory covered by F14), and the density levels n = 3 and n = 4 correspond to strip spacings of about 0.5–0.65 m, outside practical spacing for full-depth strips. Distinct cases affected in the full edition: 240 (the 40 cases combining both groups counted once). The ψ values along these levels are not saturated or invariant; the classification concerns the practical range only. These levels are retained in v3.3.2 with this classification stated; reframing or removal is a next-version decision.

3. **Already disclosed — no new finding.** Two items from the same audit were already disclosed in the packaged documents and are recorded here only so that the audit's outcome can be read in one place: the F13 sub-population at λ_sub = 2.30 (200 cases in the full edition), in which the feature is λ-invisible and ψ ≈ 0 (dataset card ledger entry L-07; `GENERATION.md` §7; `DESIGN.md` §4.1-E item 5), and the near-invariance of F18's extent axis (`GENERATION.md` §6).

The packaged documents will carry the classification in items 1 and 2 from the next package revision. The dataset files themselves are unchanged.

---

# Errata — Thermal-Bridge Simulation Dataset (2D): licence change for the paid editions

Date: 2026-12-23
Author: ConsulenteIdealistas

Applies to: the paid 2D editions of the dataset (1,000 / 5,000 /
10,000 cases), from version 3.4 onward. The free teasers are not
affected.

## Change

Until version 3.3.2, the paid 2D editions were distributed
under CC BY 4.0, the same licence as the free teasers. From
version 3.4, the paid editions are licensed under the
**ThermalBridge Paid Dataset Licence v1.0** (the full text is
`PAID_LICENCE.md` inside each paid package). The free teasers
remain CC BY 4.0.

What does not change for buyers: commercial use and AI/ML
training remain permitted; trained models, including their
weights, may be distributed and sold; benchmark and validation
use with published comparison results remains permitted;
derived figures and outputs may be published; the attribution
condition (ConsulenteIdealistas + dataset name + DOI link) is
unchanged; the solver code remains MIT, except the paid
case-definition / parameter files listed in each package's
`LICENCE_MAP.md`, which are part of the dataset.

What changes: the dataset itself — the case data as a
collection — may not be sold, redistributed or otherwise
passed on, except sharing within the licensee's own
organisation (including affiliates) and provision to its
contractors and service providers under the licence. Artefacts
designed to, or capable of, outputting the original cases in
substantial form are treated as the dataset itself. Small
excerpts for reproducibility are permitted under §2.7 of the
licence.

The change takes effect with the v3.4 packages, which are the
first packages distributed under the new licence; it does not
alter the terms of any copy already delivered.
