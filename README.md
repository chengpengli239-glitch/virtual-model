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
    ├── ccep_imro_v5_2026-12-03/         # Current IMRO v5 two-case report (10 figures, 12 CSV tables)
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

IMRO v5 resolves the v4 engineering and statistical audit findings on the same
two-patient `ds004080` dataset (5 runs, 1,956 SPES pulses): full `(trial × channel × time)`
mask propagation (`10/10` unit tests passing), strict three-track separation
(`<4 Hz` slow potential, unitary `U(1)` co-rotating `4–30 Hz` complex oscillations,
and 5 independent `STAR-Knee + HFA` envelopes), held-out curved Spectral Submanifold
(`M9a/M9b`) verification against linear state-space (`M8`) and `M10 CTRNN`,
horizon-adaptive Empirical-Bayes shrinkage eliminating late overfitting collapse,
distance-matched F1 directional permutation tests, causal curl-to-divergence auditing,
and full 1,956-pulse afterdischarge scanning (`99.90%` damped relaxation).

Because the current cohort remains `N = 2` individual-patient models, it still does
not establish a validated unified cross-patient dynamical model, a conservative
physical energy landscape, population-level developmental laws, or clinical efficacy.
