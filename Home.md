# Comparative Effectiveness of Newer Oral Anticoagulant Drugs in Non-valvular Atrial Fibrillation: Systematic Review and Network Meta-analysis

[![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.47532.svg)](http://dx.doi.org/10.5281/zenodo.47532)

A note about the sensitivity analyses:

* *Sensitivity Analysis 1* in the manuscript refers to branch [`sensitivityD`](https://github.com/benjamin-chan/NOAC/tree/sensitivityD)
  * The ROCKET-AF study is excluded
  * The issue only affects the bleeding outcome
* *Sensitivity Analysis 2* in the manuscript refers to branch [`sensitivityA`](https://github.com/benjamin-chan/NOAC/tree/sensitivityA)
  * The warfarin arm of the ROCKET-AF is forced to have a response rate equal to the Rivaroxaban arm
  * The effect of this sensitivity analysis is the assume a zero effect of ROCKET-AF and the see how that affects indirect comparisons
  * The issue only affects the bleeding outcome.