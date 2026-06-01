# empirical-research-workflow

经管类因果识别实证研究全流程 Codex skill。

这个 skill 面向经济学、金融、会计、管理、营销、公共政策等经管类实证论文，从选题、文献检索、Zotero 文献管理、CSMAR 数据获取，到 Stata 因果识别、稳健性、机制检验、表格图形和复现质量门，提供一个可执行的工作流。

## Stack

| Stage | Tooling |
|---|---|
| 中文文献 | `cookjohn/cnki-skills`, executed with Playwright |
| 外文文献 | `cookjohn/wos-skills`, executed with Playwright |
| 文献管理 | `cookjohn/zotero-mcp` |
| 国泰安数据 | local `CSMAR-skills` |
| 数据处理与实证 | `ashuiGordon/stata-cli` + Stata |
| 方法标准 | curated patterns from `Auto-Empirical-Research-Skills` |

## Workflow

1. Frame the research question, estimand, treatment, outcome, mechanism, and data feasibility.
2. Search CNKI and Web of Science with Playwright, then organize selected papers and PDFs in Zotero.
3. Use Zotero MCP for deduplication, tagging, full-text search, annotations, and intensive reading.
4. Choose the identification strategy: DID, staggered DID, IV, RDD, SCM, PSM/weighting, or another justified design.
5. Acquire CSMAR data and document fields, table names, filters, and access dates.
6. Build a reproducible Stata project with ordered `.do` files and logs.
7. Run diagnostics, robustness, placebo/falsification, mechanism, and heterogeneity checks.
8. Export publication-ready tables and figures.
9. Run a quality gate linking paper claims back to generated output files.

## Files

```text
empirical-research-workflow/
├── SKILL.md
└── references/
    ├── csmar-stata-pipeline.md
    ├── literature-playwright-zotero.md
    ├── method-diagnostics.md
    ├── output-replication-quality.md
    └── research-design.md
```

## Installation

Copy this folder into your Codex skills directory:

```powershell
$skills = if ($env:CODEX_HOME) { "$env:CODEX_HOME\skills" } else { "$env:USERPROFILE\.codex\skills" }
Copy-Item -Recurse -Force ".\empirical-research-workflow" $skills
```

Restart Codex after installation.

## Notes

- The workflow is Stata-first for empirical analysis.
- CNKI and WoS browser actions should be executed with Playwright in this Codex environment.
- Zotero MCP is expected to be configured separately through the Zotero plugin.
- CSMAR credentials and access rights are the user's responsibility.
- The skill does not bypass database logins, captchas, paywalls, or institutional access controls.

## License

MIT
