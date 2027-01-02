← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Specifications and Frameworks

This appendix brings together the standards, specifications, laws and frameworks that matter for building software with models and with coding agents. Each entry gives the edition on which the text relies, its use and the chapters to which it belongs. An asterisk after the name marks entries that no chapter names. They complete the picture, and their numbers point to chapters on a related subject. The References give the full details of the sources that the chapters recommend.

**How to read the catalogue.** *Laws* bind, within their scope. *Standards* describe requirements or guidance that can be adopted. *Specifications* define protocols and formats. *Frameworks and catalogues* help to ask complete questions. None of them replaces a test in your own repository.

**Editions.** The state is December 2026. Specifications in development are marked. Check the current edition before you rely on a field name, a clause or a date.

<a id="sec_g_1"></a>

## G.1 Protocols and Formats

<a id="tbl-g-1"></a>



Table G.1: Protocols and formats

| Specification | Issuer and edition | Use in development | See |
|:---|:---|:---|:---|
| <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> | Agentic AI Foundation, version 2026-07-28 | Offering tools and data to applications and coding agents | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| <span data-source="agentic-ai-foundation-agents-md">AGENTS.md</span> | Agentic AI Foundation, open format | Instructions for agents in a repository | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |
| Agent Skills | Open specification, agentskills.io | Reusable procedures that are loaded when needed | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| JSON Schema | Draft 2020-12 | Form of outputs and tool parameters | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> |
| <span data-source="openapi-initiative-openapi-specification">OpenAPI Specification</span>\* | OpenAPI Initiative, version 3.1 or later | Description of interfaces, comparison of versions | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| <span data-source="cloudevents-cloudevents-specification">CloudEvents</span>\* | Cloud Native Computing Foundation, version 1.0 | Common envelope for events | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| <span data-source="w3c-2021-trace-context">Trace Context</span>\* | W3C Recommendation, 2021 | One trace across services and agents | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a> |
| Semantic conventions for generative AI | OpenTelemetry; status Development | Names of fields for calls, tools and agents | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| MADR | Markdown Architectural Decision Records, version 4.0.0 | Form of a decision record | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> |
| <span data-source="conventional-commits-conventional-commits-specification">Conventional Commits</span>\* | Version 1.0.0 | Machine-readable kinds of changes | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |
| <span data-source="preston-werner-semantic-versioning">Semantic Versioning</span>\* | Version 2.0.0 | Promise on the compatibility of a version | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |



<a id="sec_g_2"></a>

## G.2 Secure Development and Supply Chain

<a id="tbl-g-2"></a>



Table G.2: References on secure development

| Reference | Issuer and edition | Use in development | See |
|:---|:---|:---|:---|
| <span data-source="nist-2022-secure-software-development">Secure Software Development Framework</span> | NIST SP 800-218, version 1.1, 2022 | Practices for secure development in general | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |
| SSDF Community Profile for generative AI | <span data-source="nist-2024-secure-software-development">NIST SP 800-218A</span>, 2024 | Additions for the development of AI models and systems | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |
| <span data-source="slsa-spec">SLSA</span> | OpenSSF, version 1.2, 2025 | Integrity of builds and sources | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| Guide for AI code assistant instructions | OpenSSF, 2025 | Security in instruction files | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>, <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> |
| <span data-source="owasp-2025-application-security-verification">Application Security Verification Standard</span> | OWASP, version 5.0, 2025 | Requirements that a review can check | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> |
| <span data-source="ogsp-2026-owasp-top-10">Top 10 for LLM Applications</span> | OWASP, edition 2026 | Common weaknesses of components with a model | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> |
| <span data-source="ogsp-2025-owasp-top-10">Top 10 for Agentic Applications</span> | OWASP, for 2026 | Common weaknesses of agents, including coding agents | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| SPDX and <span data-source="owasp-foundation-cyclonedx-bill-materials">CycloneDX</span>\* | <span data-source="spdx-2024-spdx-specification-3">SPDX 3.0</span>, 2024; OWASP Foundation | Inventory of components | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |



The *Secure Software Delivery Handbook* treats these references in depth. [Chapter 10](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) covers development with AI.

<a id="sec_g_3"></a>

## G.3 Quality, Requirements and Architecture

<a id="tbl-g-3"></a>



Table G.3: References on quality, requirements and architecture

| Reference | Issuer and edition | Use in development | See |
|:---|:---|:---|:---|
| <span data-source="iso-iec-25010">ISO/IEC 25010</span>\* | ISO/IEC, 2023 | Names of quality attributes | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a> |
| <span data-source="iso-iec-25059">ISO/IEC 25059</span>\* | ISO/IEC, 2023 | Quality model for AI systems | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a>, <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> |
| <span data-source="iso-iec-ieee-29148-2018-2018-systems-software-engineering">ISO/IEC/IEEE 29148</span>\* | ISO/IEC/IEEE, 2018 | Properties of good requirements | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a> |
| EARS | Mavin and others, 2009 | Simple forms of sentences for requirements | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a> |
| <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>\* | ISO/IEC/IEEE, 2022 | Views and descriptions of an architecture | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> |
| C4 model | Brown, c4model.com | Levels of architecture diagrams | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> |
| <span data-source="iso-iec-ieee-29119-software-systems-engineering">ISO/IEC/IEEE 29119</span>\* | ISO/IEC/IEEE, several parts | Terms and documents of testing | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a>, <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| <span data-source="iso-iec-ts-42119-2">ISO/IEC TS 42119-2</span>\* | ISO/IEC, 2025 | Overview of testing AI systems | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> |



<a id="sec_g_4"></a>

## G.4 Laws

Which duties apply to a company and from when is a question for the legal function. The *Enterprise AI Governance Handbook* treats the <span data-source="eu-regulation-2024-1689">AI Act</span> in detail.

<a id="tbl-g-4"></a>



Table G.4: Laws with consequences for development

| Law | Edition | Consequence for development | See |
|:---|:---|:---|:---|
| Product liability | <span data-source="eu-directive-2024-2853">Directive (EU) 2024/2853</span> | Software is a product; missing updates can be a defect | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |
| Cyber Resilience Act | <span data-source="eu-regulation-2024-2847">Regulation (EU) 2024/2847</span> | Security over the life of products with digital elements | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |
| AI Act | Regulation (EU) 2024/1689, amended by (EU) 2026/1744 | Duties for systems that contain models, according to their use | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |
| General Data Protection Regulation\* | <span data-source="eu-regulation-2016-679">Regulation (EU) 2016/679</span> | Personal data in prompts, logs, cases and test data | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>, <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a>, <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> |
| Copyright in the digital single market\* | <span data-source="eu-directive-2019-790">Directive (EU) 2019/790</span> | Text and data mining, reservation of rights | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> |



Employee representatives have rights in several countries when tools could monitor behaviour or performance. This concerns records of agent runs and dashboards (Sections <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">19.5</a> and <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-misuse-metrics">21.5</a>).

<a id="sec_g_5"></a>

## G.5 Delivery, Teams and Measurement

<a id="tbl-g-5"></a>



Table G.5: References on delivery, teams and measurement

| Reference | Issuer and edition | Use in development | See |
|:---|:---|:---|:---|
| DORA measures | DORA, Google Cloud, state of 2025 | Speed and stability of delivery | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> |
| AI Capabilities Model | DORA, 2025 | Conditions under which AI helps | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |
| SPACE | Forsgren and others, 2021 | Several dimensions of productivity | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> |
| DevEx | Noda and others, 2023 | Feedback, cognitive load and flow | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> |
| Goal Question Metric | Basili and others, 1994 | From the goal to the figure | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> |
| Team Topologies | Skelton and Pais, 2nd edition, 2025 | Kinds of teams, cognitive load | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a>, <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">22</a> |
| Technology Radar | Thoughtworks, volume 35, November 2026; some chapters quote volume 34, April 2026 | Opinion on techniques and tools, as a labelled example | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a>, <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |



<a id="sec_g_6"></a>

## G.6 Benchmarks

Benchmarks are neither standards nor frameworks. They are listed here because they are quoted as if they were (<a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">Section 2.5</a>).

<a id="tbl-g-6"></a>



Table G.6: Benchmarks and their reservations

| Benchmark | What it measures | Reservation | See |
|:---|:---|:---|:---|
| HumanEval | Small functions with tests | Saturated; tasks are widely known | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a> |
| SWE-bench and variants | Corrections in open source projects | Contamination and faulty tests are documented | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a> |
| Time horizon (METR) | Length of tasks solved with a certain probability | Half of the attempts fail at the 50% value | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |
| Your own tasks | What matters to you | Must stay private and be renewed | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |



<a id="sec_g_7"></a>

## G.7 Keeping the Catalogue Current

**Prefer open formats.** Instructions, skills and connections in open formats survive a change of tool (<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_3">Section 23.4.3</a>).

**Put a layer in between.** Names of fields and versions of protocols change faster than code. A name of your own inside and a translation in the adapter limit each change to one place (Section 5.2).

**Read the status.** A specification in development may rename a field next month. A draft is not a standard.

**Treat a new version as a change.** It passes through the same tests and cases as a new model (<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-tool-model-change">Section 23.4</a>).

**Give each study a date.** Results on productivity describe tools that may no longer exist. Quote the year, the participants and the range (<a href="../chapters/ch03-what-the-evidence-says.md#sec-reading-productivity-studies">Section 3.1</a>).

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
