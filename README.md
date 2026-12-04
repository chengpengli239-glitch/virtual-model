# Virtual Model

Public research workspace for perturbation–response modeling in neural systems.

The current focus is human intracranial electrocorticography (ECoG) during
single-pulse electrical stimulation (SPES), with an emphasis on:

- cortico-cortical evoked potentials (CCEPs);
- causal forecasting from pre-stimulus history and the known stimulation plan;
- site-, run-, and patient-level validation;
- explicit separation of slow voltage, oscillatory phase, and band-power
  envelopes;
- uncertainty, negative controls, and negative-result reporting.

## Start here

- **[IMRO v6 Four-Case Experimental Report (Latest — 13 Figures & 21 Tables: 0–1000 ms RK4 Rollout, Cross-ROI Coupling, Unseen-ROI LOSRO & 2×2 Cross-Patient Transfer)](docs/human-ccep-ecog/ccep_imro_v6_2026-12-03/IMRO_V6_FOUR_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)**
- **[IMRO v6 Accessible Slide Deck (`IMRO_四病例汇报_v6.pptx` — 16 Slides + Speaker Notes, Sub-panel Walkthrough & Honest Negative Boundaries)](docs/human-ccep-ecog/ccep_imro_v6_2026-12-03/IMRO_%E5%9B%9B%E7%97%85%E4%BE%8B%E6%B1%87%E6%8A%A5_v6.pptx)**
- [IMRO v5 Two-Case Experimental Report (10 Figures & 12 Tables)](docs/human-ccep-ecog/ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)
- [Human CCEP/ECoG research overview](docs/human-ccep-ecog/README.md)
- [Method summary, validation contract & v5 addendum](docs/human-ccep-ecog/CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md)
- [IMRO v4 evidence audit (historical archive)](docs/human-ccep-ecog/ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md)
- [Technical documentation index](docs/README.md)

## Repository organization

```text
docs/
└── human-ccep-ecog/
    ├── README.md
    ├── CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md
    ├── ccep_imro_v6_2026-12-03/         # Latest IMRO v6 four-case report (13 figures, 21 CSV tables, 16-slide PPTX)
    │   ├── README.md
    │   ├── IMRO_V6_FOUR_CASE_EXPERIMENTAL_REPORT_2026-12-03.md
    │   ├── IMRO_四病例汇报_v6.pptx
    │   ├── v6_fig01_*.png ... v6_fig13_*.png
    │   └── v6_table01_*.csv ... v6_table17c_*.csv
    ├── ccep_imro_v5_2026-12-03/         # IMRO v5 two-case report (10 figures, 12 CSV tables)
    │   ├── README.md
    │   ├── IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md
    │   ├── v5_fig01_*.png ... v5_fig10_*.png
    │   └── v5_table01_*.csv ... v5_table12_*.csv
    └── ccep_imro_2026-12-02/            # Historical IMRO v4 evidence audit archive
        ├── IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md
        ├── figures
        └── tables
```

## Branch model

- `main`: reviewed, public-facing research reports and documentation.
- `docs/human-ccep-ecog`: revisions to the Human CCEP/ECoG report and evidence
  atlas.
- `research/imro-v4`: earlier exploratory analysis branch derived from the IMRO v4
  research contract.

## Scientific status

IMRO v6 (`M3-CSSM`) extends causal perturbation–response modeling to a balanced
four-patient `ds004080` cohort (`2 Adults [35F, 33F] × 2 Young Children [4M, 6F]`,
`9` SPES runs, `3,310` pulses, `19/19` automated zero-leakage and analytical-Jacobian
unit tests passing):

- **Unified-target `0–1000 ms` RK4 rollout**: curved Spectral Submanifold (`M9-CSSM`)
  outperforms flat linear `M7-ODE` in `4/4` cases (`+4.47%` to `+15.69%`, `p = 0.001`),
  and dissipative `M10-NODE` achieves positive open-loop envelope skill across all `4/4`
  cases (`+8.35%` to `+22.11%`).
- **Late near-baseline (`500–1000 ms`) observer & resting-attractor proof**: causal
  observer rollouts reach `+21.15%` to `+59.16%` (`r` up to `0.713`), and purely
  pre-stimulus resting-trained `M9-PreRest` achieves `+18.07%` to `+47.55%` (`p ≤ 0.004`),
  confirming post-500 ms return to the intrinsic pre-stimulus resting vector field.
- **Cross-ROI propagation, explicit directed Jacobian coupling & unseen-ROI `LOSRO`**:
  distal cross-lobe (`>50 mm`) open-loop rollout is positive in `4/4` brains (`+5.48%`
  to `+26.86%`), analytical `M9-CSSM` Jacobians align strongly with empirical CCEP in
  young children (`r = +0.571 / +0.453`), and `500 → 750 ms` zero-shot relaxation on `59`
  completely held-out stimulated ROIs is positive in `4/4` cases (`p ≤ 0.008`).

**Explicit negative results and current boundaries**: coarse Destrieux ROI-label
alignment across patients is null (`p = 0.14–0.98`, whereas coordinate-free latent
flow swaps retain `73.0%–110.5%`); local `≤25 mm` early (`25–250 ms`) sharp transients
and adult `<4 Hz` slow-potential open-loop phase remain challenging; cross-run open-loop
drift appears in `3/4` cases without online observer calibration; unseen-ROI acute
jump and `k = 2` few-shot cold-start still exhibit mostly negative absolute skill
despite beating from-scratch training in `24/24` settings; and `N = 4` (with L/R
hemisphere coupled to age group and `99.94%` damped pulses lacking clinical
afterdischarges) does not establish population norms or clinical seizure/bifurcation claims.
