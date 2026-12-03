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

- [Human CCEP/ECoG research overview](docs/human-ccep-ecog/README.md)
- [Method summary and validation contract](docs/human-ccep-ecog/CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md)
- [IMRO v4 evidence audit](docs/human-ccep-ecog/ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md)
- [Technical documentation index](docs/README.md)

## Repository organization

```text
docs/
└── human-ccep-ecog/
    ├── README.md
    ├── CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md
    └── ccep_imro_2026-12-02/
        ├── IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md
        ├── figures
        └── tables
```

## Branch model

- `main`: reviewed, public-facing research reports and documentation.
- `docs/human-ccep-ecog`: revisions to the Human CCEP/ECoG report and evidence
  atlas.
- `research/imro-v4`: future experimental analysis derived from the IMRO v4
  research contract.

## Scientific status

The current two-patient analysis is exploratory. It does not establish a
validated unified cross-patient dynamical model, a physical attractor,
population-level developmental effects, or clinical efficacy.
