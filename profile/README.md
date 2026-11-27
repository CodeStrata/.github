<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-dark.svg">
    <img src="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-light.svg" alt="CodeStrata" width="360">
  </picture>
</p>

<p align="center"><strong>Engineering decisions, grounded in code.</strong></p>

<p align="center">
  <a href="https://codestrata.ai/"><img src="https://img.shields.io/badge/website-codestrata.ai-0B3F3F?style=flat-square&labelColor=89F537" alt="Website: codestrata.ai"></a>
  <a href="https://docs.codestrata.ai/"><img src="https://img.shields.io/badge/docs-docs.codestrata.ai-0B3F3F?style=flat-square&labelColor=89F537&logo=readthedocs&logoColor=0B3F3F" alt="Documentation"></a>
  <a href="https://pypi.org/project/codestrata/"><img src="https://img.shields.io/pypi/v/codestrata?style=flat-square&label=PyPI&labelColor=89F537&color=0B3F3F&logo=pypi&logoColor=0B3F3F" alt="CodeStrata Engine on PyPI"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=CodeStrataAI.codestrata-assessment"><img src="https://img.shields.io/badge/VS%20Code-free%20extension-0B3F3F?style=flat-square&labelColor=89F537&logo=visualstudiocode&logoColor=0B3F3F" alt="CodeStrata for VS Code"></a>
  <a href="https://github.com/CodeStrata/codestrata-engine"><img src="https://img.shields.io/badge/open%20source-MIT-0B3F3F?style=flat-square&labelColor=89F537&logo=github&logoColor=0B3F3F" alt="Open source under MIT"></a>
</p>

AI now writes a growing share of the code. The decisions, and what follows from them, still belong to engineering leaders. CodeStrata builds tools that give those leaders evidence from the code itself: what the system does, what each AI agent is allowed to do, what changed, and what is still open.

These are the use cases we are actively working on:

<table>
  <tr>
    <td><strong><a href="#ai-dlc-govern-how-ai-builds-your-software">AI-DLC</a></strong></td>
    <td>Run an AI-driven development lifecycle you can govern and audit</td>
    <td><img src="https://img.shields.io/badge/status-in%20preview-0B3F3F?style=flat-square&labelColor=89F537" alt="Status: in preview"></td>
  </tr>
  <tr>
    <td><strong><a href="#engineering-intelligence-reviews-that-build-on-what-you-learned">Engineering Intelligence</a></strong></td>
    <td>Know your codebase, and carry each decision forward to the next review</td>
    <td><img src="https://img.shields.io/badge/status-available%20today-0B3F3F?style=flat-square&labelColor=89F537" alt="Status: available today"></td>
  </tr>
  <tr>
    <td><strong><a href="#modernization-understand-a-legacy-system-before-you-change-it">Modernization</a></strong></td>
    <td>Understand a legacy system before you change it, and check each step of the move</td>
    <td><img src="https://img.shields.io/badge/status-active%20work-0B3F3F?style=flat-square&labelColor=89F537" alt="Status: active work"></td>
  </tr>
</table>

## AI-DLC: govern how AI builds your software

<img src="https://img.shields.io/badge/Claude%20Code-control%20plane-0B3F3F?style=flat-square&labelColor=89F537&logo=claude&logoColor=0B3F3F" alt="Claude Code control plane"> <img src="https://img.shields.io/badge/NIST-AI%20RMF-0B3F3F?style=flat-square&labelColor=89F537" alt="NIST AI RMF"> <img src="https://img.shields.io/badge/no%20model-no%20network-0B3F3F?style=flat-square&labelColor=89F537" alt="No model, no network">

When agents write and change code, a leader needs to know what each agent can do, and how every one of its tool calls is controlled.

- **AI-DLC control-plane assessment** *(in preview)*. It reads every Claude Code configuration surface on a machine: managed policy, settings, `CLAUDE.md` and rules, subagents, skills, hooks, MCP servers, plugins, the sandbox and CI workflows. It works out how each agent's tool calls are actually controlled, and scores four maturity dimensions: agent inventory and ownership, least privilege, enforced guardrails, and audit and traceability. Evidence is tagged against the NIST AI RMF. No model, no network, and nothing is executed.

The assessment is the first step of a CodeStrata engagement. [Talk to us](https://codestrata.ai/) to run it on your team.

## Engineering Intelligence: reviews that build on what you learned

<img src="https://img.shields.io/badge/python-3.12%2B-0B3F3F?style=flat-square&labelColor=89F537&logo=python&logoColor=0B3F3F" alt="Python 3.12+"> <img src="https://img.shields.io/badge/findings-deterministic-0B3F3F?style=flat-square&labelColor=89F537" alt="Deterministic findings"> <img src="https://img.shields.io/badge/AI-optional-0B3F3F?style=flat-square&labelColor=89F537" alt="AI optional"> <img src="https://img.shields.io/badge/report-HTML%20%2B%20JSON-0B3F3F?style=flat-square&labelColor=89F537" alt="HTML and JSON report">

Code changes faster than reviewers can rediscover why it matters. CodeStrata keeps the concern, the evidence and the decision together, so each review starts from what the team already knows.

- **[CodeStrata Engine](https://github.com/CodeStrata/codestrata-engine)**, open source under MIT. A CLI that assesses a repository and writes a self-contained HTML and JSON Engineering Assessment. Its findings are deterministic and point back to the source; AI is optional and never invents a finding.
- **[CodeStrata for VS Code](https://marketplace.visualstudio.com/items?itemName=CodeStrataAI.codestrata-assessment)**, free. Run an assessment and read its findings in your editor.
- **[codestrata-examples](https://github.com/CodeStrata/codestrata-examples)**. Pinned real-world showcases: Spring PetClinic, .NET eShop and Laravel RealWorld.
- **CodeStrata Platform** *(in development)*. An engineering knowledge graph, answers grounded in your repositories, and portfolio Engineering Intelligence Reports across many assessments.

[Get started](https://docs.codestrata.ai/getting-started/) · [Documentation](https://docs.codestrata.ai/) · [Sample report](https://codestrata.ai/assets/evidence/community-v010-sample-report.html)

## Modernization: understand a legacy system before you change it

<img src="https://img.shields.io/badge/first%20focus-mainframe%20COBOL%20%C2%B7%20CICS-0B3F3F?style=flat-square&labelColor=89F537" alt="First focus: mainframe COBOL and CICS"> <img src="https://img.shields.io/badge/output-business%20rules%20%2B%20requirements-0B3F3F?style=flat-square&labelColor=89F537" alt="Output: business rules and requirements">

Most legacy systems hold business rules that nobody wrote down. Before a team rewrites, replatforms or rebuilds, it needs to know what the system really does, and afterwards, whether the new system still does it.

CodeStrata is working on modernization as an active use case: establishing a system's current state from its code, capturing its business rules and requirements in a form business experts can review, agreeing the target, and reassessing as the changes land. [Reframe](https://github.com/CodeStrata/reframe), an open-source tool that turns legacy source into reviewed requirements and business rules, is one small part of that work.

---

<p align="center">
  <a href="https://codestrata.ai/">codestrata.ai</a> · <a href="https://codestrata.ai/blog">Blog</a> · <a href="https://docs.codestrata.ai/">Docs</a>
  <br>
  <sub>Made by CodeStrata, Inc.</sub>
</p>
