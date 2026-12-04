# Technical Documentation

This directory contains public research notes, method contracts, and evidence
audits.

## Human CCEP/ECoG

- **[IMRO v6 Four-Case Experimental Report (Latest — 13 Figures & 21 Tables)](human-ccep-ecog/ccep_imro_v6_2026-12-03/IMRO_V6_FOUR_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)**
- **[IMRO v6 Accessible Presentation Deck (`IMRO_四病例汇报_v6.pptx` — 16 Slides + Speaker Notes)](human-ccep-ecog/ccep_imro_v6_2026-12-03/IMRO_%E5%9B%9B%E7%97%85%E4%BE%8B%E6%B1%87%E6%8A%A5_v6.pptx)**
- [IMRO v5 Two-Case Experimental Report (10 Figures & 12 Tables)](human-ccep-ecog/ccep_imro_v5_2026-12-03/IMRO_V5_TWO_CASE_EXPERIMENTAL_REPORT_2026-12-03.md)
- [Research overview](human-ccep-ecog/README.md)
- [Method summary, validation contract & v5 addendum](human-ccep-ecog/CCEP_ECOG_METHOD_SUMMARY_2026-12-02.md)
- [IMRO v4 evidence review (historical audit archive)](human-ccep-ecog/ccep_imro_2026-12-02/IMRO_V4_EVIDENCE_REVIEW_2026-12-02.md)

The Human CCEP/ECoG material covers causal forward-hold preprocessing, full pointwise
mask enforcement (`19/19` unit tests), `0–1000 ms` multi-stage RK4 closed-loop rollouts
(`M7-ODE`, `M9-CSSM`, `M10-NODE`), `500–1000 ms` landmark observer & resting-flow
verification, Cross-ROI directed Jacobian coupling, within-patient unseen-ROI `LOSRO`,
`2 Adults × 2 Children` cross-patient transfer, and transparent negative-result boundaries.
