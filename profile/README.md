<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-dark.svg">
    <img src="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-light.svg" alt="CodeStrata" width="360">
  </picture>
</p>

<p align="center"><strong>Engineering decisions, grounded in code.</strong></p>

<p align="center">
  <a href="https://codestrata.ai/try/"><img src="https://img.shields.io/badge/try-codestrata.ai%2Ftry-89F537?style=flat-square&labelColor=0B3F3F&color=89F537" alt="Try CodeStrata"></a>
  <a href="https://codestrata.ai/"><img src="https://img.shields.io/badge/website-codestrata.ai-0B3F3F?style=flat-square&labelColor=89F537" alt="Website: codestrata.ai"></a>
  <a href="https://docs.codestrata.ai/"><img src="https://img.shields.io/badge/docs-docs.codestrata.ai-0B3F3F?style=flat-square&labelColor=89F537&logo=readthedocs&logoColor=0B3F3F" alt="Documentation"></a>
  <a href="https://pypi.org/project/codestrata/"><img src="https://img.shields.io/pypi/v/codestrata?style=flat-square&label=PyPI&labelColor=89F537&color=0B3F3F&logo=pypi&logoColor=0B3F3F" alt="CodeStrata Engine on PyPI"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=CodeStrataAI.codestrata-assessment"><img src="https://img.shields.io/badge/VS%20Code-free%20extension-0B3F3F?style=flat-square&labelColor=89F537&logo=visualstudiocode&logoColor=0B3F3F" alt="CodeStrata for VS Code"></a>
  <a href="https://github.com/CodeStrata/codestrata-engine"><img src="https://img.shields.io/badge/open%20source-MIT-0B3F3F?style=flat-square&labelColor=89F537&logo=github&logoColor=0B3F3F" alt="Open source under MIT"></a>
</p>

AI now writes a growing share of the code. The architecture, risk boundaries, and shipping decisions still belong to engineering leaders. CodeStrata turns a repository into deterministic engineering evidence—covering both **how your software is built** and **how your AI coding agents are governed**.

<table>
  <tr>
    <td><strong><a href="#nist-ai-rmf-assessment-govern-ai-assisted-engineering">NIST AI RMF Assessment</a></strong><br><img src="https://img.shields.io/badge/hosted-codestrata.ai%2Ftry-0B3F3F?style=flat-square&labelColor=89F537" alt="Hosted at codestrata.ai/try"></td>
    <td>Audit how a repository governs AI coding agents across 7 maturity areas, Autonomy stage, and 72 NIST AI RMF subcategories—with an optional fix-pack.</td>
  </tr>
  <tr>
    <td><strong><a href="#engineering-intelligence-deterministic-codebase-audits">Engineering Assessment</a></strong><br><img src="https://img.shields.io/badge/open%20source-MIT-0B3F3F?style=flat-square&labelColor=89F537" alt="Open source MIT"></td>
    <td>Deterministic architecture, risk, and modernization assessment via open-source CLI, VS Code extension, and hosted trial.</td>
  </tr>
</table>

## NIST AI RMF Assessment: govern AI-assisted engineering

<img src="https://img.shields.io/badge/Agents-Claude%20Code%20%7C%20Cursor%20%7C%20Copilot-0B3F3F?style=flat-square&labelColor=89F537" alt="Agents covered"> <img src="https://img.shields.io/badge/NIST-72%20AI%20RMF%20subcategories-0B3F3F?style=flat-square&labelColor=89F537" alt="72 NIST AI RMF subcategories"> <img src="https://img.shields.io/badge/safety-no%20repo%20code%20executed-0B3F3F?style=flat-square&labelColor=89F537" alt="No repository code executed">

When AI agents write and modify production code, engineering leaders need proof of what agents are permitted to do and what controls actually enforce those boundaries.

- **Cross-agent configuration & governance scan:** Reads Claude Code (`CLAUDE.md`, `.claude/`), Cursor (`.cursor/rules`, `.cursorrules`), GitHub Copilot (`.github/copilot-instructions.md`), `AGENTS.md`, MCP server definitions (`.mcp.json`), guardrails, CI workflows, specs, and provenance signals.
- **7 maturity areas & Autonomy stage:** Scores each area from **Level 1 to 5**, determines your team's operating stage (*AI-Assisted*, *AI-DLC*, or *Agentic*), and maps evidence across **72 NIST AI RMF subcategories**.
- **Actionable outputs:** Produces a self-contained, print-ready `report.html`, an optional **`fix-pack.zip`** patch + starter configs to close top gaps, and a shareable report link.
- **Safe by construction:** Runs on a shallow, metadata-only clone of public GitHub repositories—never executes, imports, or installs repository code. Automated checks verify Levels 1–3; **[book a Level 4–5 / private-repo readout](https://codestrata.ai/)** for code-behavioral verification.

Try it on a public GitHub repository at **[codestrata.ai/try](https://codestrata.ai/try/)** or inspect sample outputs in **[nist-rmf-reports](https://github.com/CodeStrata/nist-rmf-reports)**.

## Engineering Intelligence: deterministic codebase audits

<img src="https://img.shields.io/badge/python-3.12%2B-0B3F3F?style=flat-square&labelColor=89F537&logo=python&logoColor=0B3F3F" alt="Python 3.12+"> <img src="https://img.shields.io/badge/findings-deterministic-0B3F3F?style=flat-square&labelColor=89F537" alt="Deterministic findings"> <img src="https://img.shields.io/badge/AI-optional-0B3F3F?style=flat-square&labelColor=89F537" alt="AI optional"> <img src="https://img.shields.io/badge/report-HTML%20%2B%20JSON-0B3F3F?style=flat-square&labelColor=89F537" alt="HTML and JSON report">

Codebases change faster than architecture reviews can keep up. CodeStrata grounds architectural, modernization, and technical-debt reviews in verifiable repository evidence.

- **[CodeStrata Engine](https://github.com/CodeStrata/codestrata-engine)** *(MIT)* — Open-source CLI that scans a repository and generates self-contained HTML and JSON Engineering Assessments backed by deterministic rules and source provenance (with optional, evidence-grounded AI interpretation). *(Actively expanding with deeper dependency/topology graphs, modernization readiness audits, and interactive report visualizations.)*
- **[CodeStrata for VS Code](https://marketplace.visualstudio.com/items?itemName=CodeStrataAI.codestrata-assessment)** *(Free)* — Run assessments and inspect findings directly in your editor.
- **[codestrata-examples](https://github.com/CodeStrata/codestrata-examples)** — Pinned real-world showcase manifests (Spring PetClinic, .NET eShop, Laravel RealWorld).
- **CodeStrata Insights & Platform** — Portfolio-wide assessment tracking across both Engineering and NIST AI RMF assessments, knowledge graph retrieval, and executive reporting.

[Try hosted](https://codestrata.ai/try/) · [Get started](https://docs.codestrata.ai/getting-started/) · [Documentation](https://docs.codestrata.ai/) · [Sample Engine report](https://codestrata.ai/assets/evidence/community-v010-sample-report.html)

---

<p align="center">
  <a href="https://codestrata.ai/">codestrata.ai</a> · <a href="https://codestrata.ai/try/">Try</a> · <a href="https://codestrata.ai/blog">Blog</a> · <a href="https://docs.codestrata.ai/">Docs</a>
  <br>
  <sub>Made by CodeStrata, Inc.</sub>
</p>
