# Where to spend a caliper check on a printed bead

Using camera and caliper readings that Badarinath and Prabhu published for one printed specimen, I compared four ways of correcting the camera. The camera alone came closer to the caliper readings than any of the four single-check corrections. The comparison uses the same 15 downstream stations on five paths from one printed specimen.

| Correction applied to the camera | Mean absolute discrepancy (mm) |
| --- | ---: |
| Caliper offset at the start | 0.0395 |
| Caliper offset at 20 mm | 0.0167 |
| Caliper offset at 60 mm | 0.0231 |
| Caliper offset at 100 mm | 0.0147 |
| Camera alone | 0.0111 |
| Fixed offset learned from the other four paths | 0.0096 |

Badarinath and Prabhu plotted the camera trace and mechanical measurements for each print speed. This analysis digitized that figure and held out one path at a time. Scoring every rule at 120, 160 and 200 mm prevents a later check from changing the comparison set. Across 54 ways of reading the figure, the fixed offset and the uncorrected camera both beat every single-check rule on average. [Figure 10 and source credit](https://doi.org/10.3390/ma15020618) · [Three measurements per path and policy](study/outputs/interior_checks.csv)

The current reproduction starts in [study/](study/README.md). With NumPy installed, run `python study/scripts/verify.py` from the repository root to check the 54 extraction settings and the held-out stations. The root-level simulator models a separate inspection experiment.

Measurement report by Vedant Thaker. [Edition history](study/PREPARATION.md) · [Technical-report catalog](https://github.com/VEDANT1602/research-library/blob/main/CATALOG.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/bead-width-inspection/tree/4d1d6ec46b26c2d4b54c17304b7c461a22259511)
