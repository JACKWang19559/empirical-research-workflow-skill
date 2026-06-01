# Method Diagnostics

Use this reference before estimation, while debugging empirical results, or when reviewing whether the design is credible.

## Method Selection

Start with the identifying variation:

| Source of variation | Preferred design | Core assumption |
|---|---|---|
| Random assignment | Experimental regression | Random assignment and compliance |
| Random assignment with noncompliance | IV | Exclusion, relevance, monotonicity |
| Policy threshold | RDD | Continuity and no manipulation |
| Policy time shock with affected/unaffected units | DID | Parallel trends and no anticipation |
| Staggered rollout | Modern staggered DID | Valid cohort-time comparisons |
| One/few treated aggregate units | SCM / SDID | Donor pool reproduces counterfactual trend |
| Exogenous shifter of endogenous variable | IV / shift-share | Exclusion or shock/share exogeneity |
| Rich pre-treatment observables only | PSM/IPW/AIPW | Selection on observables and overlap |
| No credible variation | Bounds/sensitivity/descriptive analysis | Explicit limits on causal claims |

## DID Gate

Ask:

1. Is treatment timing common or staggered?
2. Are there never-treated or only not-yet-treated controls?
3. Could treatment effects differ by cohort or event time?
4. Is there anticipation or policy leakage before official adoption?
5. Is treatment assigned at city, province, industry, firm, or another cluster?

Minimum diagnostics:

- raw mean trends by treatment group;
- event-study plot with omitted period stated;
- joint test of pre-treatment coefficients;
- cluster level at or above treatment assignment;
- for staggered timing, `csdid`, `eventstudyinteract`, `did_imputation`, or `did_multiplegt_dyn`;
- if TWFE is shown, treat it as a comparison and report Bacon/negative-weight concerns when feasible.

Red flags:

- using already-treated units as controls without discussion;
- interpreting insignificant pre-trends as proof of parallel trends;
- controlling for post-treatment mechanisms in the baseline;
- changing event window until pre-trends look acceptable.

## IV Gate

State the IV story in one sentence:

```text
Z shifts X, and affects Y only through X, for compliers defined by [context].
```

Minimum diagnostics:

- first-stage coefficient and F / Kleibergen-Paap statistic;
- reduced form;
- comparison of OLS and IV magnitude;
- overidentification test only when overidentified, with caveat that exclusion is not proven;
- weak-IV robust inference when first stage is weak or clustered;
- placebo outcome or falsification path that Z should not affect.

Interpret IV as LATE for compliers, not the population ATE.

## RDD Gate

Minimum diagnostics:

- running variable histogram and density test;
- covariate balance at cutoff;
- local linear estimate with triangular kernel;
- bandwidth sensitivity around the optimal bandwidth;
- donut check if sorting/manipulation near cutoff is plausible;
- placebo cutoffs when meaningful.

Avoid high-order global polynomials and global extrapolation far from the cutoff.

## SCM / SDID Gate

Use when one or few aggregate units are treated and pre-treatment data are long enough.

Minimum diagnostics:

- donor pool justification;
- pre-treatment fit / RMSPE;
- donor weights and dominant donors;
- in-space placebo;
- in-time placebo if possible;
- leave-one-out donor sensitivity.

If pre-treatment fit is poor, the post-treatment gap is not credible.

## Matching / Weighting Gate

Use only when selection on observables is a plausible identifying assumption.

Minimum diagnostics:

- propensity score overlap/common support;
- standardized mean differences before and after matching/weighting;
- no post-treatment variables in the propensity model;
- trimming rule for extreme propensity scores;
- sensitivity to unobserved confounding.

Prefer AIPW when both propensity and outcome models are uncertain, but do not overstate causal credibility.

## Clustering And Inference

Cluster at the treatment assignment level at minimum. If treatment varies at province-year, city, industry, school, or firm cluster, clustering below that level typically understates uncertainty.

Rules:

- fewer than 30-40 clusters: report wild cluster bootstrap when feasible;
- very few clusters: consider randomization inference, aggregation, or design-specific inference;
- multi-dimensional shocks: consider two-way clustering or shock-level inference;
- serial correlation in panels: do not rely on iid or simple robust SEs.

## Sensitivity And Robustness

Choose robustness checks that target the main identifying threat:

| Threat | Useful checks |
|---|---|
| Omitted trends | group-specific trends, placebo dates, alternative controls |
| Spillovers | exclude neighboring units, vary geographic buffers |
| Measurement error | alternative treatment/outcome definitions |
| Influential units | leave-one-region/firm/industry out |
| Bad overlap | trim, matching balance, reweighting diagnostics |
| Weak IV | AR confidence sets, LIML, alternative instrument set |
| RDD manipulation | donut, density, covariate RD |

Do not present a long robustness appendix without saying which threat each check addresses.

## Econometrics Audit

Before writing results, run a four-part audit:

1. Claim: what causal parameter is being claimed?
2. Design: does the estimator match the assignment rule and assumptions?
3. Inference: are standard errors, clustering, and finite-sample corrections appropriate?
4. Polish: are robustness checks, mechanism, tables, and text aligned?

If Step 2 fails, stop and redesign; do not continue polishing.
