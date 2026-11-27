<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-dark.svg">
    <img src="https://raw.githubusercontent.com/CodeStrata/.github/main/profile/assets/codestrata-light.svg" alt="CodeStrata" width="360">
  </picture>
</p>

<p align="center"><strong>Engineering decisions, grounded in code.</strong></p>

AI now writes a growing share of the code. The decisions, and what follows from them, still belong to engineering leaders. CodeStrata builds tools that give those leaders evidence from the code itself: what the system does, what each AI agent is allowed to do, what changed, and what is still open.

We exist for three jobs:

<table>
  <tr>
    <td><strong><a href="#ai-dlc-govern-how-ai-builds-your-software">AI-DLC</a></strong></td>
    <td>Run an AI-driven development lifecycle you can govern and audit</td>
  </tr>
  <tr>
    <td><strong><a href="#engineering-intelligence-reviews-that-build-on-what-you-learned">Engineering Intelligence</a></strong></td>
    <td>Know your codebase, and carry each decision forward to the next review</td>
  </tr>
  <tr>
    <td><strong><a href="#modernization-from-legacy-source-to-what-you-rebuild">Modernization</a></strong></td>
    <td>Turn a legacy system into requirements and business rules you can rebuild from</td>
  </tr>
</table>

## AI-DLC: govern how AI builds your software

When agents write and change code, a leader needs to know what each agent can do, and how every one of its tool calls is controlled.

- **AI-DLC control-plane assessment** *(in preview)*. It reads every Claude Code configuration surface on a machine: managed policy, settings, `CLAUDE.md` and rules, subagents, skills, hooks, MCP servers, plugins, the sandbox and CI workflows. It works out how each agent's tool calls are actually controlled, and scores four maturity dimensions: agent inventory and ownership, least privilege, enforced guardrails, and audit and traceability. Evidence is tagged against the NIST AI RMF. No model, no network, and nothing is executed.
- **[Reframe](https://github.com/CodeStrata/reframe)** ends in an AI-DLC package: final specifications and golden datasets that an AI-driven build starts from.

The assessment is the first step of a CodeStrata engagement. [Talk to us](https://codestrata.ai/) to run it on your team.

## Engineering Intelligence: reviews that build on what you learned

Code changes faster than reviewers can rediscover why it matters. CodeStrata keeps the concern, the evidence and the decision together, so each review starts from what the team already knows.

- **[CodeStrata Engine](https://github.com/CodeStrata/codestrata-engine)**, open source under MIT. A CLI that assesses a repository and writes a self-contained HTML and JSON Engineering Assessment. Its findings are deterministic and point back to the source; AI is optional and never invents a finding.
- **[CodeStrata for VS Code](https://marketplace.visualstudio.com/items?itemName=CodeStrataAI.codestrata-assessment)**, free. Run an assessment and read its findings in your editor.
- **[codestrata-examples](https://github.com/CodeStrata/codestrata-examples)**. Pinned real-world showcases: Spring PetClinic, .NET eShop and Laravel RealWorld.
- **CodeStrata Platform** *(in development)*. An engineering knowledge graph, answers grounded in your repositories, and portfolio Engineering Intelligence Reports across many assessments.

[Get started](https://docs.codestrata.ai/getting-started/) · [Documentation](https://docs.codestrata.ai/) · [Sample report](https://codestrata.ai/assets/evidence/community-v010-sample-report.html)

## Modernization: from legacy source to what you rebuild

- **[Reframe](https://github.com/CodeStrata/reframe)**, open source under MIT. It assesses one snapshot of a legacy codebase with Claude's code-modernization plugin, and with AWS Transform alongside it if you choose. It checks every rule the two describe differently against the source code itself, and produces reviewed requirements, business rules, modern screens and a design to build from. Tested end to end on mainframe COBOL and CICS, with 91% of sampled rules confirmed correct in its accuracy audit.

[Example output: CardDemo](https://codestrata.github.io/reframe/) · [Quick start](https://github.com/CodeStrata/reframe#quick-start) · [How it works](https://github.com/CodeStrata/reframe#how-it-works)

---

<p align="center">
  <a href="https://codestrata.ai/">codestrata.ai</a> · <a href="https://codestrata.ai/blog">Blog</a> · <a href="https://docs.codestrata.ai/">Docs</a>
  <br>
  <sub>Made by CodeStrata, Inc.</sub>
</p>
