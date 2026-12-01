# LifTT: data source discovery & feature evaluation

Live overview: https://utkubarankapisiz.github.io/liftt/

LifTT measures the performance uplift each data-warehouse source adds to production models. It answers one question for every table: does it make a model that is already in production measurably better?

## How it works

1. **Catalog.** Metadata scans and aggregate-only profiling document every table (granularity, time column, join key, lag). A local LLM drafts the source definition from that metadata; its SQL is checked and compiled before anything runs.
2. **Profile.** Coverage, freshness and distributions are measured with aggregates on the fixed population of each target.
3. **Screen.** Cheap univariate checks and boosting from the baseline scores discard weak sources in seconds or minutes.
4. **Confirm.** Only promising sources get the full retrain against a gradient-boosted baseline, over three seeds. The verdict (strong / weak / none / negative) comes from a paired-bootstrap 95% confidence interval on ΔAUC, with SHAP explanations and an auto-generated dashboard.
5. **Record.** Verdicts go to a results ledger with content-keyed caching, so later runs rebuild only the sources that changed.

## Design

- **Leakage guards:** point-in-time cutoffs turn rows from after the label date into errors; a single feature with univariate AUC ≥ 0.95 is flagged and removed.
- **Parallel warehouse reader:** hash-sliced reads across sessions with row-count checks, type downcasting and on-the-fly population filtering. Billion-row tables fit on a small-disk workstation, and each table is read once for every target.
- **Long runs:** a resumable job queue lets runs last days unattended.
- **Privacy by design:** the tooling and the LLM see only metadata and aggregates, never customer rows; personal-data columns are blocked.
- **Delivery:** a tested package with a synthetic demo workspace, deployed to an offline, air-gapped production environment.

Alongside the platform, about 150 customer-journey features were engineered from five years of history (lifecycle reconstruction, channel behaviour, inflation-normalised pricing, need signals, seasonality); they became top drivers of a production model.

---

This repository holds a public architecture overview of an internal system. It contains no company data: every name and number in the demos is synthetic.

Utku Baran Kapısız · [LinkedIn](https://www.linkedin.com/in/ubkapisiz) · [GitHub](https://github.com/UtkuBaranKapisiz)
