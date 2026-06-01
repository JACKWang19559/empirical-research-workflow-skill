# Literature Search With Playwright And Zotero

Use this file for CNKI/WoS literature discovery, PDF collection, Zotero ingestion, and intensive reading.

## Local References

Read these only when needed:

- CNKI search/export/download patterns: `../cnki-skills/skills/cnki-search/SKILL.md`, `cnki-advanced-search`, `cnki-paper-detail`, `cnki-download`, `cnki-export`.
- WoS search/export/download patterns: `../wos-skills/skills/wos-search/SKILL.md`, `wos-paper-detail`, `wos-download`, `wos-export`, `wos-dom.md`.
- Zotero MCP tools: `../zotero-mcp/README.md` or `README-zh.md`.
- Playwright CLI usage: the installed `playwright` skill.

Use CNKI/WoS skill docs for query fields and parsing targets, but execute the browser flow with Playwright.

## Prerequisites

Before browser work:

1. Verify Playwright CLI availability. If the wrapper is available, use it; otherwise call `npx --yes --package @playwright/cli playwright-cli`.
2. Open a headed browser when login, captcha, downloads, or institutional SSO are involved.
3. Ask the user to complete CNKI, WoS, or publisher login/captcha manually when required.
4. Ensure Zotero is running and Zotero MCP is enabled when using Zotero tools.

## Search Strategy

Build paired Chinese and English queries:

| Concept | CNKI | WoS |
|---|---|---|
| Policy/event | Official Chinese policy name and common abbreviation | English translation plus `China`, `policy`, `reform`, `pilot` |
| Outcome | Chinese variable names used by domestic journals | International construct names |
| Mechanism | Chinese mechanism terms such as 融资约束, 绿色创新, 资源配置 | financing constraints, green innovation, resource allocation |
| Method | DID, 双重差分, 准自然实验, 工具变量 | difference-in-differences, IV, RDD, quasi-experiment |

Always run both a broad query and a precise query. Record filters: years, journal categories, database edition, sort order, and inclusion/exclusion rules.

## Playwright Pattern

Use the CLI loop:

```powershell
$env:CODEX_HOME = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { "$env:USERPROFILE\.codex" }
$env:PWCLI = "$env:CODEX_HOME\skills\playwright\scripts\playwright_cli.sh"

# If the wrapper is not runnable in PowerShell, use:
npx --yes --package @playwright/cli playwright-cli open https://www.cnki.net --headed
npx --yes --package @playwright/cli playwright-cli snapshot
```

Core loop:

1. `open` the site with `--headed`.
2. `snapshot` before interacting.
3. Fill query fields and apply filters using element refs from the latest snapshot.
4. Re-snapshot after navigation, filter changes, pagination, or result-page updates.
5. Extract result titles, authors, year, journal, abstract, DOI, source, cited count, download link, and detail URL.
6. Save PDFs to a project folder such as `literature/pdf-inbox/` when direct Zotero attachment is not available.

Do not automate around captchas or access controls. Pause for manual login/captcha.

## CNKI Workflow

Use CNKI for:

- Chinese core journals, CSSCI, 北大核心, policy evaluation literature.
- Chinese policy terms and institutional background.
- Domestic variable definitions and CSMAR-based measurement conventions.

Recommended flow:

1. Search broad policy/outcome terms.
2. Use advanced search for CSSCI/北大核心, year range, journal, author, and exact phrase.
3. Parse the first 2-5 result pages, sorted by relevance and cited count.
4. Open detail pages for shortlisted papers and extract abstract, keywords, fund, journal, DOI, and download options.
5. Download PDF/CAJ only when the user's institutional access permits it.

## Web Of Science Workflow

Use WoS for:

- SSCI/SCI international literature.
- Citation-ranked seminal papers.
- English mechanism and identification standards.

Recommended flow:

1. Search topic terms in Core Collection, usually SSCI for economics/management.
2. Sort by citations and then by newest.
3. Extract DOI, abstract, keywords, JCR/JIF where available, cited count, and publisher link.
4. Download full text through institutional access or publisher links when permitted.

## Zotero MCP Ingestion

Preferred Zotero MCP tool sequence:

1. `search_library` by DOI/title to detect duplicates.
2. If an item exists, use `write_tag` to add project tags such as `project:<slug>`, `cnki`, `wos`, `mechanism`, `method-did`.
3. If a standalone PDF already exists in Zotero, use `write_item` with `action: create` and `attachmentKeys`, or `action: reparent` to attach it to the correct metadata item.
4. If no direct local-file attachment tool is exposed, use Zotero Connector or manual Zotero import for the PDF, then use MCP to verify, tag, reparent, and read. Do not pretend the MCP imported a local PDF if the exposed tool schema cannot do that.
5. Use `get_item_details`, `get_content`, `search_fulltext`, `search_annotations`, and `semantic_search` for intensive reading.

When write operations modify Zotero, announce the intended action and avoid duplicates.

## Literature Matrix

Maintain a matrix with:

| Column | Meaning |
|---|---|
| Source | CNKI, WoS, publisher, Zotero |
| Citation | Authors, year, title, journal |
| Research question | What X/Y relationship is studied |
| Data | Sample, years, country, unit |
| Identification | DID, IV, RDD, SCM, etc. |
| Mechanism | Channel tested |
| Main result | Direction and magnitude |
| Relevance | Background, method, mechanism, benchmark, rival explanation |
| Zotero status | item key, PDF yes/no, tags |

## Completion Gate

Finish literature stage only when:

- Core CNKI and WoS searches are documented.
- Zotero contains the selected papers or a documented reason for missing PDFs.
- The literature matrix identifies closest papers, mechanisms, methods, and the remaining contribution gap.
