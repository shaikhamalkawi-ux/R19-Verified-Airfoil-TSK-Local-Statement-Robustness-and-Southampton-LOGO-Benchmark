# FuzzyRule Guard — browser companion v0.1.1

[Open the interactive tool](https://shaikhamalkawi-ux.github.io/R19-Verified-Airfoil-TSK-Local-Statement-Robustness-and-Southampton-LOGO-Benchmark/) or download [FuzzyRule_Guard_Offline.html](https://github.com/shaikhamalkawi-ux/R19-Verified-Airfoil-TSK-Local-Statement-Robustness-and-Southampton-LOGO-Benchmark/raw/gh-pages/FuzzyRule_Guard_Offline.html). It performs numerical calculations locally in the browser, without uploading models. Choose the frozen NASA example or a compatible NPZ/JSON model, set the prediction and ridge-objective budgets, and run an audit. Results can be exported as CSV/JSON or printed.

Verification of the frozen v0.1.1 runtime: NASA, 510/510 classifications (403 protected, 107 reversible, 0 unresolved); ten complete official-UCI Concrete model states, 120/120 decisions (118 protected, 2 reversible, 0 unresolved). No incorrect conclusive decisions in these finite verification sets. The NASA browser example returns 43 protected and 7 reversible. See browser_regression.json and concrete_verification.json. Unresolved outcomes remain possible on other inputs. This is a float64 numerical audit, not a physical, industrial safety, or causal certificate.

Frozen computational commit: 7b4ac1cac1a0cac8b588fefa736987efadfcac95. The Python computational companion remains [v0.1.0](https://github.com/shaikhamalkawi-ux/R19-Verified-Airfoil-TSK-Local-Statement-Robustness-and-Southampton-LOGO-Benchmark/tree/main/FuzzyRule_Guard_v0.1.0). No computational files or numerical findings were modified by the 29 November 2026 licensing update.

## Open reuse and attribution

Original author-owned code: [MIT](LICENSE_CODE.txt). Original author-owned documentation and verification records: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Read the [component-specific notice](NOTICE.md) and [citation metadata](CITATION.cff). Third-party source rights remain applicable.

The example is a lossless JSON conversion of the P, beta, ytrain, offset, lam, Pt and R arrays in AF4 direct_derivative/inputs/states/AIRFOIL_ONESE_fold00.npz, with no refit or changes to values. Source archive SHA-256: 1edd543fb6544f8bd23de418b3108f1617518251bf35a2cb18ec966d5a7225dd. Gzip SHA-256: 39a4d78701832b152a7ed14129e1c6152f419aea4b4cccfbb0a5904a0d59fea0. Source attribution: Brooks, Pope and Marcolini, UCI Airfoil Self-Noise, DOI 10.24432/C5VW2C (CC BY 4.0 for source dataset).

The EP11 DOI https://doi.org/10.5281/zenodo.24480002 identifies the earlier research deposit, not this software release. No controlled external data, private review correspondence or confidential submission files are distributed here.
