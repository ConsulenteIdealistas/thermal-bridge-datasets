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
