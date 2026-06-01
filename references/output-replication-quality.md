# Output, Replication, And Quality Gate

Use this reference after estimation, before writing results, and before submission.

## Publication Tables

Default table conventions:

| Element | Rule |
|---|---|
| Table style | booktabs, no vertical rules |
| Coefficients | main treatment/effect first |
| SEs | parentheses below coefficients |
| Stars | `* p<0.10`, `** p<0.05`, `*** p<0.01`, if used |
| Fixed effects | Yes/No rows, not hidden in notes |
| Controls | Yes/No or grouped rows |
| Sample | clearly stated in title/note |
| Clustering | table note states cluster level |
| Precision | do not report more decimals than SE justifies |

Stata pattern:

```stata
esttab m1 m2 m3 m4 using "$tables/table2_main.tex", replace ///
    se b(3) se(3) label booktabs ///
    star(* 0.10 ** 0.05 *** 0.01) ///
    stats(N r2, labels("Observations" "R-squared")) ///
    addnotes("Standard errors clustered at the firm level.")
```

## Required Exhibits

| Exhibit | Purpose |
|---|---|
| Table 1 | sample construction, summary statistics, balance/pre-period comparability |
| Table 2 | main treatment effect with progressive controls and FE |
| Table 3 | mechanism/channel evidence |
| Table 4 | theory-driven heterogeneity |
| Table 5 | robustness, placebo, sensitivity |
| Figure 1 | institutional timing, rollout, or treated/control raw trends |
| Figure 2 | design-specific diagnostic: event study, first stage, RD plot, SCM trajectory |
| Figure 3 | coefficient/specification stability |

If a design does not support an exhibit, state the reason and substitute the closest diagnostic.

## Figure Standards

- Export PDF for paper and PNG for slides.
- Use readable labels, no default graph titles in exported figures.
- Encode uncertainty with 95% confidence intervals.
- Make plots interpretable in grayscale; do not rely on color alone.
- For event studies, show omitted period, policy timing, and pre-period coefficients.
- For RD, show cutoff and local fit; for IV, show first-stage relationship if meaningful.

## Replication Package

A minimal package contains:

```text
replication/
├── README.md
├── data_provenance.md
├── environment.md
├── output_map.csv
├── codebook.md
└── run_instructions.md
```

`README.md` should state:

- paper title and purpose of the package;
- required software and Stata version;
- Stata packages and install commands;
- data availability and access restrictions;
- exact run order or one master command;
- expected runtime;
- where tables and figures are written.

`output_map.csv` should map every table/figure to code:

| exhibit | file | do_file | key lines/section | data input |
|---|---|---|---|---|

## Environment Note

Record:

- Stata version and edition;
- `stata-cli` version or source path;
- installed Stata packages (`reghdfe`, `estout`, `csdid`, etc.);
- OS and working directory convention;
- random seeds;
- CSMAR access date and API/script version.

## Paper-Output Quality Gate

Before finalizing, verify both directions:

1. Every numerical claim in the manuscript appears in an output table, figure, log, or generated data summary.
2. Every important output table/figure is referenced or intentionally relegated to appendix/unreported.

Claim types to check:

- coefficients and standard errors;
- p-values and significance statements;
- sample sizes;
- means, medians, percentages;
- effect magnitudes;
- table and figure references;
- citation keys if a bibliography is present.

Quality report template:

```text
VERDICT: PASS / CONDITIONAL PASS / FAIL
CLAIMS CHECKED:
UNVERIFIED CLAIMS:
MISSING OUTPUT FILES:
UNREFERENCED OUTPUTS:
MISSING CITATIONS:
BLOCKING FIXES:
```

Do not edit the paper during this check; report inconsistencies for the user to address.

## Pre-Submission Checklist

- Master Stata script runs from a clean state.
- Raw data are documented and unchanged.
- Generated data and outputs can be rebuilt.
- All tables and figures are generated from code.
- Main coefficient in text matches Table 2.
- Mechanism and heterogeneity claims match tables.
- Robustness claims are not stronger than the evidence.
- Limitations include the strongest remaining identification threat.
- Zotero/library references used in text exist in the bibliography.
