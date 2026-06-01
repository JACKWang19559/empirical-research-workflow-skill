---
name: empirical-research-workflow
description: 经管类因果识别实证研究全流程工作流。Use when building or executing economics, finance, accounting, management, marketing, public-policy, or Chinese 经管实证 papers from topic selection to literature search, Zotero PDF collection, CSMAR data acquisition, Stata causal identification, robustness, tables, figures, and replication. Triggers include 经管实证, 因果识别, 实证论文全流程, 中文文献检索, 外文文献检索, CNKI, Web of Science, Zotero MCP, CSMAR, 国泰安, Stata, DID, 交错DID, IV, RDD, PSM, 机制检验, 异质性, 稳健性, 论文复现.
---

# Empirical Research Workflow

Use this skill as the orchestrator for a Chinese economics and management empirical paper. The default stack is:

- Literature search: CNKI for Chinese papers and Web of Science for international papers, executed through Playwright browser automation.
- Literature management: collect metadata and PDFs into Zotero through `cookjohn/zotero-mcp` when available.
- Data acquisition: use the local `CSMAR-skills` skill for CSMAR / 国泰安 data.
- Empirical design and analysis: use Stata through `ashuiGordon/stata-cli`, not Python or R.

Keep the work design-first: identify the causal estimand and source of variation before writing Stata code.

## Resource Guide

Load only the reference needed for the current stage:

- `references/research-design.md`: topic triage, causal question, mechanism, estimand, deliverable checkpoints.
- `references/literature-playwright-zotero.md`: Playwright execution pattern for CNKI/WoS and Zotero MCP ingestion / reading.
- `references/csmar-stata-pipeline.md`: CSMAR acquisition, Stata project structure, causal estimators, robustness, outputs.
- `references/method-diagnostics.md`: method selection, estimator diagnostics, clustering, sensitivity, and common econometric failures.
- `references/output-replication-quality.md`: publication tables/figures, replication package, and paper-output consistency checks.

Relevant local projects, if present in the same workspace:

- `../cnki-skills`: use its skill docs for CNKI search fields and result parsing logic; execute through Playwright.
- `../wos-skills`: use its skill docs for WoS query syntax and metadata fields; execute through Playwright.
- `../zotero-mcp`: use its MCP tool reference for Zotero library search, content extraction, tagging, metadata writing, and PDF attachment handling.
- `../CSMAR-skills`: use its `SKILL.md` and `csmar_skill.py` for 国泰安 data.
- `../stata-cli-main`: use its `SKILL.md` and CLI for running Stata commands and `.do` files.
- `../Auto-Empirical-Research-Skills/skills/50-brycewang-aer-skills`: use `aer-workflow`, `aer-identification`, `aer-robustness`, `aer-tables-figures`, and `aer-replication` as design standards, adapted to Chinese economics/management conventions.
- `../Auto-Empirical-Research-Skills/skills/11-James-Traina-compound-science/skills`: use `empirical-playbook`, `causal-inference`, `reproducible-pipelines`, and `publication-output` for method selection, diagnostics, and replication logic.
- `../Auto-Empirical-Research-Skills/skills/09-meleantonio-awesome-econ-ai-stuff/_skills`: use `stata-data-cleaning`, `stata-regression`, and `latex-tables` for concise Stata and table patterns.
- `../Auto-Empirical-Research-Skills/skills/41-sticerd-eee-sewage-econometrics-check/skills/econometrics-check`: use its claim/design/inference/polish audit pattern as a quality gate template.

## Full Workflow

1. **Frame the project.** State the research question as: treatment/exposure X causes outcome Y for population P, identified by variation Z, over period T. If the question is vague, use `references/research-design.md`.
2. **Build the literature base.** Use Playwright to run CNKI and WoS searches. CNKI covers Chinese journals and policy literature; WoS covers SSCI/SCI/international papers. Save search strings, filters, and inclusion decisions. See `references/literature-playwright-zotero.md`.
3. **Collect and read papers in Zotero.** Push or import selected papers and PDFs to Zotero, then use Zotero MCP to deduplicate, tag, search full text, extract abstracts, and support intensive reading.
4. **Design the identification.** Choose DID, staggered DID, IV, RDD, SCM, PSM/entropy balancing, or another design based on the actual assignment rule. Write the identifying assumption before coding.
5. **Run the method gate.** Before data extraction, read `references/method-diagnostics.md` and confirm estimand, comparison group, diagnostics, cluster level, and expected failure modes.
6. **Acquire data.** Use CSMAR for firm, finance, governance, stock, patent, ESG, macro, and related datasets. Query fields, count rows, download in batches if needed, and record provenance.
7. **Build the Stata pipeline.** Create reproducible `.do` files for clean, construct, describe, diagnose, estimate, robustness, mechanism/heterogeneity, and export. Run with `stata-cli`.
8. **Stress-test the results.** Require diagnostics, robustness, placebo/falsification, heterogeneity tied to theory, mechanism evidence, and sensitivity checks. Do not add checks only to chase significance.
9. **Produce and audit paper artifacts.** Export Table 1, main regression table, mechanism table, heterogeneity table, robustness table, identification figure, coefficient plot, replication note, and paper-output quality check. Use `references/output-replication-quality.md`.

## Stage Gates

Do not advance past a stage until its gate is satisfied:

| Stage | Gate |
|---|---|
| Topic | One-sentence contribution, policy/event source, outcome, mechanism, and feasible data source are identified. |
| Literature | Zotero contains the core Chinese and international papers, with PDFs or documented access gaps. |
| Identification | Estimand, treatment timing, control group, identifying assumption, and main threats are written down. |
| Data | Raw data provenance, merge keys, sample restrictions, and variable definitions are logged. |
| Analysis | A clean Stata master script runs from raw/intermediate data to tables and figures. |
| Writing | Each empirical claim maps to an exact table/figure/coefficient and passes the quality gate. |

## Defaults

- Prefer Stata for all data cleaning, estimation, tables, and figures once data are local.
- Prefer modern DID estimators for staggered adoption: `csdid`, `did_imputation`, `eventstudyinteract`, or `did_multiplegt_dyn`; do not use naive TWFE as the only result.
- Prefer `reghdfe` / `ivreghdfe` / `ivreg2` / `rdrobust` / `rddensity` / `coefplot` / `esttab` / `winsor2` / `csdid` / `boottest`.
- Use CSMAR only through the local `CSMAR-skills` workflow unless the user explicitly provides another data source.
- Use Playwright for CNKI/WoS browser work. Do not substitute generic web search when the user requested CNKI/WoS.
- Use Zotero MCP for library inspection, deduplication, tags, notes, full-text reading, and metadata/PDF attachment workflows when available.

## Default Output Contract

Unless the user asks for a narrower deliverable, produce:

- A research-design memo: question, contribution, estimand, identifying variation, data sources, threats.
- A literature matrix: Chinese papers, international papers, data/design/mechanism/result columns, Zotero status.
- A data contract: CSMAR tables, fields, merge keys, sample filters, raw and cleaned file locations.
- A Stata project: `code/00_setup.do` through `code/08_export.do`, `data/`, `logs/`, `tables/`, `figures/`.
- A result package: Table 1, Table 2 main effects, mechanism, heterogeneity, robustness, and identification figures.
- A replication and quality package: output map, environment note, data provenance, and paper-output consistency report.

## Guardrails

- Do not treat data availability as a research question.
- Do not skip the literature review before mechanism design.
- Do not use CNKI/WoS scraping flows that violate login, captcha, paywall, or institutional access constraints; pause for manual login/captcha.
- Do not silently report TWFE for staggered treatment.
- Do not condition on bad controls: post-treatment variables, mediators, or colliders.
- Do not change controls, samples, or outcome definitions only to obtain significance.
- Do not rely on copied tables; every reported number should be produced by Stata code.
- Do not submit or finalize until numeric claims in the text are traceable to output files.
