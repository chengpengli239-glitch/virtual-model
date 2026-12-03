# IMRO v5 Two-Case Evidence Atlas (2026-12-03)

This directory contains the complete, verified two-patient (`sub-ccepAgeUMCU02` 35Y Adult, 3 runs; `sub-ccepAgeUMCU04` 4Y Child, 2 runs; `1,956` SPES pulses total from OpenNeuro `ds004080` v1.2.4) **IMRO v5** experimental report, publication-grade 10-figure atlas, and 12 machine-readable CSV tables.

## Main experimental report

- [IMRO v5 Two-Case Experimental Report (with all 10 embedded figures)](IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)

## Figures (`v5_fig01`–`v5_fig10`)

- `v5_fig01_unified_three_track_ssm_blueprint.png` — Unified mask-enforced three-track & curved Spectral Submanifold (SSM) architecture blueprint
- `v5_fig02_tract_n1_dual_criteria_and_delay_alignment.png` — Dual-criteria strict N1 gold validation (`0.277 ms`), white-matter velocities, site-cluster bootstrap CI, and delay-normalized SVD alignment
- `v5_fig03_star_knee_and_complex_corotating_demodulation.png` — Lorentzian knee background (`ΔBIC = +109.6 / +85.5`), `STAR-Knee` bands, complex SVD phase spread, and unitary $U(1)$ co-rotating demodulation
- `v5_fig04_dpca_jpca_and_6way_representation_ablation.png` — Paired dPCA, jPCA/DMD damped relaxation negative result, and 6-way representation ablation
- `v5_fig05_spectral_submanifold_curvature_and_on_off_dynamics.png` — Held-out flat `M0` vs quadratic/cubic curved SSM residual compression (`-7.97` pct pts in Adult Mid) and deconfounded cross-run 6 mA vs 8 mA audit
- `v5_fig06_model_ladder_m0_to_m10_ssm_vs_statespace_ctrnn.png` — Dual-track `M0–M10` held-out model ladder comparing curved SSM (`M9a/M9b`) against linear state-space (`M8`), `M7_v3`, and `M10 CTRNN`
- `v5_fig07_three_track_interpretable_gating_ablation.png` — Strict zero-leakage open-loop cross-track gating ablation and phase-rotation surrogate null
- `v5_fig08_reachable_subspace_horizon_and_nested_gp_transfer.png` — Reachable subspace geometry, horizon-adaptive Empirical-Bayes shrinkage operator, `15–1000 ms` predictability horizon curve, and `~20 mm` nested GP spatial transfer
- `v5_fig09_deconfounded_f1_reciprocity_and_silence_audit.png` — Distance-matched (`|Δd| <= 5 mm`) F1 directional permutation test, polarity-reversal pairs, and exploratory silence scatter
- `v5_fig10_causal_phase_space_curl_rank_stability_and_ad_scan.png` — Causal backward-difference curl-to-divergence ratio (`1.22` / `0.51`), local damping $\operatorname{Re}(\lambda)$, rank $d \in [2..10]$ stability, and 5-run `1,956`-pulse afterdischarge scan

## Tables (`v5_table01`–`v5_table12`)

- `v5_table01_strict_n1_dual_criteria_edges.csv`
- `v5_table02_slow_track_m0_to_m10_ladder.csv`
- `v5_table03_envelope_track_m0_to_m10_ladder.csv`
- `v5_table04_three_track_interpretable_gating.csv`
- `v5_table05_six_way_representation_ablation.csv`
- `v5_table06_flat_m0_vs_curved_ssm_residuals.csv`
- `v5_table07_horizon_shrinkage_operator_and_reachable.csv`
- `v5_table08_continuous_predictability_horizon_curve.csv`
- `v5_table09_manifold_rank_and_splithalf_stability.csv`
- `v5_table10_five_runs_afterdischarge_scan.csv`
- `v5_table11_deconfounded_6mA_vs_8mA_audit.csv`
- `v5_table12_distance_matched_f1_reciprocity.csv`

## Relation to earlier archive

- The prior exploratory audit (`ccep_imro_2026-12-02/`) is preserved intact as the historical V4 baseline and audit trail.
- All findings remain scoped to `N = 2` individual-patient models; cross-patient generalization and population developmental inference require the 74-patient `ds004080` cohort.
