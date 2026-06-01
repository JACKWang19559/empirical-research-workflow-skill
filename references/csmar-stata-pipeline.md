# CSMAR And Stata Pipeline

Use this file for data acquisition, Stata project construction, empirical estimation, robustness, and outputs.

## CSMAR Acquisition

Use the local CSMAR skill:

```powershell
python ..\CSMAR-skills\csmar_skill.py csmar_check_auth '{}'
python ..\CSMAR-skills\csmar_skill.py csmar_get_dbs '{}'
python ..\CSMAR-skills\csmar_skill.py csmar_get_tables '{"database_name":"财务报表"}'
python ..\CSMAR-skills\csmar_skill.py csmar_get_fields '{"table_name":"FS_Combas"}'
```

If credentials are missing, ask the user for the CSMAR account and password, then call `csmar_login`. Do not invent credentials.

Recommended CSMAR process:

1. Identify table names and fields from the research design.
2. Preview fields and confirm units, date fields, report type, and firm identifiers.
3. Query counts before downloading large data.
4. Use `limit` pagination or `csmar_download` for large extracts.
5. Save raw files unchanged under `data/raw/csmar/`.
6. Create a data provenance log with database, table, fields, conditions, access date, and row count.

Common keys:

- Firm panel: `Stkcd` plus `Accper` or `year`.
- Stock returns: stock code plus trading date/month.
- City/policy merge: firm registered city, province, industry, and year.

Remember CSMAR restrictions: personal account, data permissions, query cooldown, and batch limits.

## Data Provenance Log

Create `data/provenance/csmar_sources.csv` or equivalent with:

| Field | Meaning |
|---|---|
| source | CSMAR database name |
| table | table name |
| fields | selected columns |
| condition | exact query condition |
| start/end | date filters |
| row_count | count before/after filters |
| raw_file | path under `data/raw/` |
| access_date | download/query date |
| notes | permissions, missing fields, caveats |

Raw files are immutable. Any recoding or filtering goes to `data/intermediate/` or `data/final/`.

## Stata CLI

Use `stata-cli` for all Stata execution:

```powershell
stata-cli detect
stata-cli daemon start
stata-cli skill did
stata-cli do code\00_setup.do
stata-cli --compact do code\05_estimate.do
stata-cli return e
stata-cli matrix e(b)
```

If `stata-cli` is not installed but `../stata-cli-main` is present:

```powershell
pip install -e ..\stata-cli-main
```

Requires Stata 17+ with PyStata available.

## Project Structure

Create or maintain:

```text
project/
├── code/
│   ├── 00_setup.do
│   ├── 01_import_clean.do
│   ├── 02_construct_vars.do
│   ├── 03_describe_balance.do
│   ├── 04_diagnostics.do
│   ├── 05_estimate_main.do
│   ├── 06_robustness.do
│   ├── 07_mechanism_heterogeneity.do
│   └── 08_export.do
├── data/
│   ├── raw/
│   ├── intermediate/
│   └── final/
├── literature/
├── logs/
├── tables/
├── figures/
└── replication/
```

Use relative paths in Stata. Start every `.do` file with `version`, log handling, and project globals from `00_setup.do`.

For larger projects, add a simple `Makefile` target that calls `stata-cli do code/00_master.do`, so the whole paper can be rebuilt with one command.

## Stata Setup Skeleton

```stata
version 18.0
clear all
set more off
capture log close

global root "."
global raw "$root/data/raw"
global inter "$root/data/intermediate"
global final "$root/data/final"
global tables "$root/tables"
global figures "$root/figures"
global logs "$root/logs"

cap mkdir "$tables"
cap mkdir "$figures"
cap mkdir "$logs"

log using "$logs/main.log", replace text
```

## Data Cleaning Rules

Use Stata-native checks:

```stata
describe
misstable summarize
duplicates report Stkcd year
isid Stkcd year
merge 1:1 Stkcd year using "$inter/firm_controls.dta", assert(match master) nogen
xtset Stkcd year
```

Add integrity assertions:

```stata
assert !missing(Stkcd)
assert inrange(year, 2000, 2025) if !missing(year)
assert !missing(treat, y)
count if missing(y, treat)
```

Guard against Stata pitfalls:

- Missing values sort high: use `if x > 0 & !missing(x)`.
- Use `==` for comparison.
- Use `bysort`, not unsorted `by`.
- Check `_merge` after every merge unless `nogen` with `assert()` is used.
- Store estimates before running the next model.
- Label variables and value labels before producing tables.
- Never overwrite files in `data/raw/`.

## Main Estimator Patterns

### High-dimensional FE baseline

```stata
eststo clear
eststo m1: reg y treat, vce(cluster firm_id)
eststo m2: reg y treat controls, vce(cluster firm_id)
eststo m3: reghdfe y treat controls, absorb(firm_id) vce(cluster firm_id)
eststo m4: reghdfe y treat controls, absorb(firm_id year) vce(cluster firm_id)
eststo m5: reghdfe y treat controls, absorb(firm_id year industry#year) vce(cluster firm_id)
esttab m1 m2 m3 m4 m5 using "$tables/table2_main.tex", replace se booktabs star(* 0.10 ** 0.05 *** 0.01)
```

### Staggered DID

Prefer modern estimators:

```stata
csdid y controls, ivar(firm_id) time(year) gvar(first_treat) method(dripw)
estat event
csdid_plot

did_imputation y firm_id year first_treat, allhorizons pretrend(5)
eventstudyinteract y rel_*, cohort(first_treat) control_cohort(never_treated) absorb(firm_id year) vce(cluster firm_id)
```

Use TWFE only as a comparison, not as the sole result.

### IV

```stata
ivreg2 y controls (x = z), cluster(firm_id) first endog(x)
ivreghdfe y controls (x = z), absorb(firm_id year) cluster(firm_id) first
```

Report first stage, weak-IV diagnostics, exclusion story, and placebo/sensitivity checks.

### RDD

```stata
rddensity running, c(0) plot
rdrobust y running, c(0) kernel(triangular) bwselect(mserd)
rdplot y running, c(0)
```

Report density, covariate balance, bandwidth sensitivity, and placebo cutoffs.

## Required Outputs

| Artifact | Stata source |
|---|---|
| Table 1 descriptive/balance | `tabstat`, `balancetable`, `estpost summarize` |
| Table 2 main results | progressive `eststo` / `esttab` |
| Mechanism table | loop over mechanism outcomes or channel regressions |
| Heterogeneity table | interactions or theory-driven subsamples |
| Robustness table | alternative samples, outcomes, clustering, estimators |
| Identification figure | event study, RD plot, SCM trajectory, or first-stage plot |
| Coefficient plot | `coefplot` |

## Robustness Battery

Choose checks tied to the design:

- Alternative outcome definitions and winsorization.
- Alternative fixed effects and clustering.
- Alternative samples: balanced panel, exclude large cities/firms, exclude special industries.
- Placebo treatment timing or placebo outcomes.
- Pre-trend and sensitivity bounds for DID.
- Weak-IV robust inference for IV.
- Bandwidth and donut checks for RDD.
- Mechanism and rival-channel tests grounded in the literature.

See `method-diagnostics.md` for design-specific diagnostics before choosing the robustness set.

## Quality Checks Before Export

- The analysis sample is identical across columns unless explicitly labeled.
- Treatment coefficient row is consistent across main and robustness tables.
- Fixed effects and controls are shown as Yes/No rows.
- Every table note states clustering, sample, and whether controls/FE are included.
- Every graph is exported as PDF and PNG and can be read in grayscale.
- Stata logs contain no unhandled errors, failed merges, or dropped variables from collinearity that change the intended specification.

## Completion Gate

The Stata stage is complete only when:

- `stata-cli do code\00_setup.do` or the master script runs without errors.
- Logs are saved.
- Tables and figures are regenerated from code.
- Sample restrictions and variable definitions are documented.
- Results are interpreted by economic magnitude, not only p-values.
