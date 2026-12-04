# Human CCEP/ECoG Research

This directory organizes the public research material for human ECoG during
clinical single-pulse electrical stimulation.

## Main reports

- **[IMRO v6 Four-Case Experimental Report (2026-12-03, Latest)](ccep_imro_v6_2026-12-03/IMRO_V6_FOUR_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)** — Complete `2 Adults × 2 Young Children` (`9` runs, `3,310` pulses) `0–1000 ms` closed-loop `RK4` rollout (`M7-ODE` vs `M9-CSSM` vs `M10-NODE`), `500–1000 ms` causal observer & pre-stimulus resting flow proof, Cross-ROI prediction & explicit Jacobian coupling (`fig11–12`), within-patient Leave-One-Stimulated-ROI-Out (`LOSRO`, `fig13`), and cross-patient few-shot transfer (`13` figures, `21` CSV tables).
- **[IMRO v6 Accessible Presentation Deck (`IMRO_四病例汇报_v6.pptx`)](ccep_imro_v6_2026-12-03/IMRO_%E5%9B%9B%E7%97%85%E4%BE%8B%E6%B1%87%E6%8A%A5_v6.pptx)** — Editable 16-slide deck with conversational speaker notes, sub-panel walkthroughs for all 13 figures, and explicit negative-result / engineering boundary summaries.
- [IMRO v5 Two-Case Experimental Report (2026-12-03)](ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md) — Mask-enforced three-track & curved Spectral Submanifold (SSM) two-patient report (`5` runs, `1,956` SPES pulses) with 10 figures and 12 CSV tables.
- [Human CCEP/ECoG Small-Sample Causal Manifold Modeling (Method Contract + v4 Audit + v5 Addendum)](CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md)

The reports cover:

- the clinical SPES/CCEP paradigm and dual-criteria N1 white-matter physiology (`0.277 ms` gold agreement);
- full-chain `(trial × channel × time)` causal mask enforcement (`10/10` unit tests passing);
- three-track separation: `<4 Hz` slow voltage, unitary `U(1)` co-rotating `4–30 Hz` complex oscillations, and 5 independent `STAR-Knee + HFA` log-envelopes;
- nonlinear curved Spectral Submanifold (`M9a/M9b`) verification versus linear state-space (`M8`), `M7_v3`, and `M10 CTRNN`;
- horizon-adaptive Empirical-Bayes response operators, reachable subspaces, and `~20 mm` nested GP spatial transfer;
- distance-matched F1 directional permutation tests, causal curl-to-divergence auditing, 1,956-pulse afterdischarge scanning, negative controls, and explicit `N = 2` non-claims.

## Evidence and outputs

### Latest IMRO v6 four-case atlas (`ccep_imro_v6_2026-12-03/`)
- [IMRO v6 Four-Case Experimental Report](ccep_imro_v6_2026-12-03/IMRO_V6_FOUR_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)
- [IMRO v6 Accessible Presentation (`IMRO_四病例汇报_v6.pptx`)](ccep_imro_v6_2026-12-03/IMRO_%E5%9B%9B%E7%97%85%E4%BE%8B%E6%B1%87%E6%8A%A5_v6.pptx)
- [IMRO v6 Directory Index](ccep_imro_v6_2026-12-03/README.md)
- Figures: `ccep_imro_v6_2026-12-03/v6_fig01_*` through `v6_fig13_*`
- Tables: `ccep_imro_v6_2026-12-03/v6_table01_*` through `v6_table17c_*`

### IMRO v5 two-case atlas (`ccep_imro_v5_2026-12-03/`)
- [IMRO v5 Two-Case Experimental Report](ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)
- [IMRO v5 Directory Index](ccep_imro_v5_2026-12-03/README.md)
- Figures: `ccep_imro_v5_2026-12-03/v5_fig01_*` through `v5_fig10_*`
- Tables: `ccep_imro_v5_2026-12-03/v5_table01_*` through `v5_table12_*`

### Historical IMRO v4 audit archive (`ccep_imro_2026-12-02/`)
- [IMRO v4 evidence review](ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md)
- Figures: `ccep_imro_2026-12-02/fig01_*` through `fig09_*`
- Tables: `ccep_imro_2026-12-02/table*.csv`

## Current interpretation

IMRO v5 resolves the engineering and statistical defects identified in the v4 audit,
confirming early N1/white-matter physiology, `STAR-Knee` unbiased band discovery,
unitary `U(1)` co-rotating demodulation gains, held-out curved Spectral Submanifold
residual compression (`-7.97` pct pts in Adult Mid, `p = 0.001`) and `M9a/M9b`
forecasting leadership (`+57.98% / +57.04%` in Adult 5-band envelope, `r = 0.323`),
horizon-adaptive shrinkage eliminating late collapse (`-22.73% → -2.21%` in Child Late),
and `99.90%` (`1,954/1,956`) damped relaxation across all 5 clinical runs.

Honest boundaries remain unchanged: open-loop cross-track gating adds `~0.00%`,
open-loop predictability naturally decays to baseline beyond `~500 ms` (Child) / `~750 ms` (Adult),
and `N = 2` individual-patient models do not establish a cross-patient law, conservative
physical potential, or population developmental trajectory (deferred to the 74-patient cohort).
