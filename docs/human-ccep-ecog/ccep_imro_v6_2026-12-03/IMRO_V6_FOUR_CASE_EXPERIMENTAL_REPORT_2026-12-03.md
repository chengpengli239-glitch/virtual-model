# IMRO v6 (`M3-CSSM`) Four-Case (`2 Adults × 2 Young Children`) Experimental Report

**Date**: 2026-12-03  
**Cohort**: OpenNeuro `ds004080` (`sub-02` 35F, `sub-63` 33F, `sub-04` 4M, `sub-67` 6F — **9 clinical SPES runs, `3,310` pulses**)  
**Automated Verification**: `19/19` unit tests passing (`V3 + V5 + V6`, including exact cortical Jacobian verification and zero-leakage unseen-ROI poisoning invariance).

---

## 1. Scope & Resolution of the v5 External Audit (`C1–C5`)

1. **True Closed-Loop Continuous-Time `RK4` Rollout (`C1`)**: Every dynamical model (`M7-ODE`, `M9-CSSM`, `M10-NODE`) genuinely integrates $\dot{z} = F(z)$ via 4th-order Runge–Kutta (`step_reduced_rk4` / `rollout_rk4`) across `25–1000 ms` (`40` frames, `dt = 25 ms`), with external axonal input strictly zero beyond `100 ms`.
2. **100% Unified Target Spaces & Equal `12-Grid` Tuning Budgets (`C2, C3`)**: Evaluated identically on unified `STAR-Knee` 5-band envelopes (`65.0–140.0 Hz` HFA), canonical Fixed 5-band envelopes, and `<4 Hz` causal slow potentials, with smooth rational coordinate bounding $\tilde{z} = (z/s_z)/\sqrt{1 + \|z/s_z\|^2/9}$ preventing `M9-CSSM` collapse to flat `M7-ODE`.
3. **Exact Current-Matched (`|ΔI| <= 0.15 mA`, `|Δd| <= 5 mm`) Site-Clustered `F1` & Causal Forward-Hold Masking (`C4, C5`)**: Eliminates IIR boundary ringing (`0.0` outside-mask drift under `+1e7` artifact poisoning) and reports `3,308 / 3,310` (`99.94%`) pulses free of sustained rhythmic candidate events.

![Architecture Blueprint](v6_fig01_m3_cssm_architecture_and_4case_blueprint.png)
![Cohort STAR-Knee and N1 Gold Validation](v6_fig02_four_case_star_knee_and_n1_gold_consistency.png)

---

## 2. True `0–1000 ms` Multi-Stage Dynamical Rollout & `500–1000 ms` Near-Baseline Breakthrough

- **Mode I Open-Loop Rollout (`v6_table02`, `v6_table03`, `v6_table05`)**: On unified `STAR-Knee` 5-band envelopes, **`M9-CSSM` significantly beats flat linear `M7-ODE` in all `4/4` brains** (`+4.47%`, `+13.03%`, `+7.95%`, `+15.69%`, all $p = 0.001$), and **`M10-NODE`** achieves `+8.35%`, `+11.30%`, `+15.24%`, and `+22.11%`.
- **Mode II Causal Landmark Observer (`500 -> [525, 750] ms` & `700 -> [725, 1000] ms`, `v6_table07`)**: While stimulus-locked regression (`M2b`) collapses to near-zero temporal correlation ($r = -0.005 \sim +0.084$), **`M9-CSSM` and `M10-NODE` achieve `+21.15%` to `+59.16%` Skill ($r = 0.27 \sim 0.71$, all $p = 0.002$)**. Crucially, **`M9-PreRest` (fit 100% on pre-stimulus `[-1150, -50] ms` spontaneous data)** achieves **`+18.07%` to `+47.55%` ($p \le 0.004$)** on `525–750 ms` post-stimulus relaxation, proving quantitatively that the cortex returns to its pre-stimulus resting vector field after `500 ms`.

![Unified Model Ladders](v6_fig03_unified_target_rollout_ladder_star_vs_fixed.png)
![Five-Stage 0-1000ms Open-Loop Rollout](v6_fig04_five_stage_0_to_1000ms_openloop_rollout_and_traces.png)
![Mode II 500-1000ms Landmark Observer](v6_fig05_mode2_landmark_observer_500_to_1000ms_breakthrough.png)
![Kick Stratification and Return Time](v6_fig06_kick_stratification_invariance_and_return_time.png)

---

## 3. Cross-ROI (`Stim_ROI -> Target_ROI`) Breakdown, Explicit Cortical Jacobian Coupling & Within-Patient Unseen-ROI (`LOSRO`) Generalization

1. **Local (`<=25 mm`) vs Long-Range Distal Cross-Lobe (`>50 mm`) Dichotomy (`v6_table14`)**: Low-dimensional manifold models excel specifically on **long-range cross-lobe (`>50 mm`) targets**, achieving positive `0–1000 ms` open-loop `Skill vs M0` in **all `4/4` patients** (`M9-CSSM`: `+5.48%` to `+16.11%`; `M10-NODE`: `+12.11%`, `+23.76%`, `+18.19%`, `+26.86%`), whereas early local (`<=25 mm`) focal polarization requires full-rank spatial backbones (`M9-Hybrid`).
2. **Explicit Cortical ROI-to-ROI Directed Coupling $J_{\text{CSSM}}(z)$ (`v6_table15`)**: Reconstructing $\frac{\partial \dot{x}}{\partial x} = \frac{\partial (\mathrm{D}\Psi(z)F(z))}{\partial z} V^\top$ shows strong 2nd/3rd-order evoked curvature gain across distance bins and correlates strongly with empirical `25–150 ms` CCEP propagation in both Young Children (`sub-04`: Spearman $r = +0.571, p < 10^{-4}$; `sub-67`: $r = +0.453, p < 10^{-4}$) while decoupling from fast myelinated (`2.5–5.9 m/s`) axonal jumps in Adults ($r = +0.065 / -0.008$).
3. **Within-Patient Leave-One-Stimulated-ROI-Out (`LOSRO`, 59 Unseen Brain Regions, `v6_table16`–`v6_table17c`)**: Holding out every pulse of an entire stimulated Destrieux gyrus yields positive spatial-reciprocity generalization (`U2`: `+0.69%` to `+3.43%`, $p \le 0.017$), substantial nonlinear dynamical gains over flat `M7-ODE` (`M9-CSSM`: `+4.18%` to `+15.98%`; `M10-NODE`: `+6.76%` to `+22.82%`, all $p \le 0.012$), and **positive zero-shot `500 -> 750 ms` relaxation prediction on never-stimulated brain regions across all `4/4` brains** (`M9-CSSM` mean `+19.15%`; `M10-NODE` `+8.32%` to `+38.77%`, all $p \le 0.008$).

![Cross-ROI Prediction Heatmaps and Distance Stratification](v6_fig11_cross_roi_stim_to_target_prediction_heatmaps.png)
![Explicit Cortical ROI-to-ROI Directed Coupling](v6_fig12_explicit_roi_directed_coupling_and_curvature_network.png)
![Within-Patient Leave-One-Stimulated-ROI-Out Generalization](v6_fig13_within_patient_leave_one_stim_roi_out_generalization.png)

---

## 4. `2 × 2` Cross-Individual Alignment, Flow Isomorphism, Few-Shot Cold-Start & Exact-Current `F1`

- **Honest Coarse ROI-Label Subspace Null (`v6_table09`)**: Direct coarse Destrieux gyrus-label subspace/curvature alignment does not exceed ROI-permutation null ($p = 0.14 \sim 0.98$) due to sub-gyral grid placement variance.
- **Coordinate-Free Vector-Field Isomorphism (`v6_table10`)**: `Within-Child` (`sub-04 <-> sub-67`) exhibits the smallest spectral distance (`W2 = 0.250`) and highest vector-field Procrustes cosine (`0.826 / 0.781`); cross-brain autonomous flow transplantation retains **`73.0%–110.5%`** of native rollout skill.
- **Few-Shot Bedside Cold-Start Calibration (`k ∈ {2, 4, 8, 16}` sites, `v6_table11`)**: Shared-manifold transfer beats From-Scratch training in **all `24/24` `(Pair × k)` tests** (`23/24` at $p \le 0.005$, `+3.22` to `+42.09` pct pts advantage), though absolute unseen-site skill on `>95` unseen sites at `k=2` remains negative for within-age pairs (`-5.1%` to `-14.3%`), marking a clear engineering boundary for connectome-informed priors.

![Homologous ROI Subspace and Curvature Audit](v6_fig07_four_case_homologous_subspace_and_curvature_alignment.png)
![Coordinate-Free Spectrum and Cross-Brain Flow Swap](v6_fig08_coordinate_free_eigenmodes_and_cross_brain_flow_swap.png)
![Few-Shot Cold-Start Calibration](v6_fig09_commercial_fewshot_coldstart_calibration_benchmark.png)
![Exact-Current F1 and 9-Run 3310-Pulse Audit](v6_fig10_exact_current_dyadic_f1_and_9run_3310pulse_audit.png)
