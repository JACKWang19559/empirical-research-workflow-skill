# Research Design Reference

Use this file when a project is new, the contribution is unclear, or the identification strategy is not yet stable.

## Intake Questions

Ask only what is needed, but make sure these fields are eventually explicit:

| Field | Required answer |
|---|---|
| Research question | Does X affect Y for which units and period? |
| Treatment/exposure | Policy, shock, reform, disclosure, institution, platform rule, or firm behavior. |
| Outcome | Firm, market, household, region, or individual outcome; exact measure and source. |
| Population | Listed firms, cities, industries, households, funds, banks, executives, etc. |
| Variation | Policy timing, threshold, eligibility rule, instrument, staggered rollout, intensity, or discontinuity. |
| Mechanism | Main channel and at least one rival explanation. |
| Data | CSMAR tables plus external policy or hand-collected data. |
| Power | Minimum detectable effect or at least a plausibility statement about sample size and precision. |

## Contribution Sentence

Force the project into one sentence:

```text
This paper shows that [X] affects [Y], identified by [Z], using [data/sample],
and contributes to [literature or policy debate] by showing [mechanism or new fact].
```

If any bracket is empty, do not write the introduction yet.

## Chinese Econ/Management Topic Pattern

Many publishable Chinese empirical papers combine:

```text
Chinese real-world problem + policy/institutional shock + micro mechanism + credible data
```

Examples:

- Low-carbon city pilots -> green innovation -> firm TFP.
- Free-trade zones -> financing constraints -> export upgrading.
- Digital economy policy -> information frictions -> supply-chain resilience.
- Environmental regulation -> relocation or innovation -> productivity and emissions.

## Identification Router

| Design | Use when | Minimum diagnostic |
|---|---|---|
| 2x2 DID | One treatment date, treated and never-treated controls | Pre-trend plot and treatment/control balance |
| Staggered DID | Units adopt at different times | Modern estimator plus event study; TWFE only as comparison |
| DDD | A third dimension defines exposure intensity or unaffected group | All lower-order interactions and group-specific trends considered |
| IV | Endogenous X has an external shifter Z | First stage, exclusion story, weak-IV robust inference when needed |
| RDD | Assignment changes sharply at threshold | Density test, covariate balance, bandwidth sensitivity |
| SCM / SDID | One or few treated aggregate units | Pre-fit, donor weights, placebo inference |
| PSM / entropy balancing | Selection on observables is the best available design | Balance table before/after matching; causal claims remain limited |

## Estimand Discipline

Always name the target parameter before choosing commands:

| Estimand | Interpretation | Common design |
|---|---|---|
| ATE | Mean effect for the full population | Experiment, IPW/AIPW under strong assumptions |
| ATT | Mean effect for treated units | DID, matching, policy evaluation |
| LATE | Effect for compliers | IV / fuzzy RDD |
| ATT(g,t) | Group-time effect by treatment cohort and period | Staggered DID |
| Local RD effect | Effect at the cutoff | Sharp/fuzzy RDD |

Do not interpret IV as ATE, DID as ATE, or RDD as a global effect unless additional assumptions are explicitly defended.

## Mechanism Design

Mechanism evidence should answer why the effect occurs, not replace identification. Require:

- Main channel variable with theoretical reason.
- Rival channels a reviewer would raise.
- CSMAR or external variable definitions for each channel.
- Empirical test: mechanism outcome regression, interaction, auxiliary outcome, or falsification.

Avoid claiming mediation as causal unless the mechanism variable is itself plausibly identified.

## Bad Controls

Do not include a control if it is plausibly affected by treatment. Typical bad controls:

- mediators, such as innovation when estimating total effect of a policy on productivity;
- post-treatment financial variables caused by the policy;
- survival/listing status when treatment affects exit;
- colliders created by sample selection.

Use these variables as mechanism outcomes, heterogeneity dimensions, or robustness discussion, not baseline controls, unless the estimand is explicitly a controlled direct effect.

## Design Pre-Mortem

Before data work, write the most likely reason the design could fail:

```text
If this design fails, it will likely be because [parallel trends / exclusion / manipulation / spillover / measurement / sample selection].
The diagnostic that would reveal it is [test/plot/table].
The fallback design is [alternative or narrower estimand].
```

## Handoff Template

End design-stage work with:

```text
RESEARCH QUESTION:
CONTRIBUTION SENTENCE:
ESTIMAND:
IDENTIFICATION STRATEGY:
KEY ASSUMPTION:
MAIN THREATS:
DATA SOURCES:
MECHANISM:
NEXT STEP:
```
