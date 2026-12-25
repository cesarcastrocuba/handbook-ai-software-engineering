[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | AI Software Engineering Handbook |
| Subtitle | Building with Models and Coding Agents |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.7.0 |
| Status | Released |
| Date | December 2026 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The AI-Era Software Architect and Engineer Role, Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References |
| Companion works | The architecture trilogy, the security trilogy and the sibling AI books, *Enterprise AI Governance Handbook* and *AI Systems Architecture Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced law, standard or framework publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.7.0 | December 2026 | On the web, the Reference Cards page opens with an index of the cards and has a full-screen button under each card (toolkit 0.51.0) |
| 1.6.0 | December 2026 | Infrastructure written by agents: <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> adds the division between files, plan and application, with checks at five levels. <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">Chapter 8</a> adds programs that call tools. The checklist and the references follow. |
| 1.5.0 | December 2026 | The whole life cycle with agents: <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a> adds a table with the work of agents, the blocking checks and the decisions of people for each stage; <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">Chapter 16</a> adds documentation in the same pull request; <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> adds agents in the pipeline, at the release and in operation. The checklist, the glossary and the references follow. <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">Chapter 13</a> adds commands, hooks and plugins, and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> adds agents from several providers, goals and loops. |
| 1.4.0 | December 2026 | Verification by way of working: <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a> names the levels spec-first, spec-anchored and spec-as-source, with rules for code that nobody edits by hand; <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> adds metrics as gates, fuzzing, formal verification and a table of the checks that block in each way of working; <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a> adds the balance of stability and abstraction to the display of the state. The checklist, the decision catalogue, the glossary and the references follow. |
| 1.3.0 | December 2026 | Cross-references within the AI trilogy: most sections now open with a sentence naming where the other two AI handbooks treat the same subject at their level, earlier mentions of those books point to the section meant, and the link lock includes the book’s companion case site. No other text changes. |
| 1.2.0 | December 2026 | Reference cards gathered on one Reference Cards page at the end of the book, before the References, no longer inside the Introduction and each chapter, and without the boxes that repeated the chapter’s text (toolkit 0.50.0) |
| 1.1.0 | December 2026 | Reference cards: the Introduction opens the book with a card of its parts and chapters, and every chapter has a card after “When to Use This Chapter” (one of nine shapes chosen from what the chapter holds), each quoting the chapter word for word and followed by its boxes as text; in Word the card is drawn with native shapes and text boxes laid out as in the PDF (toolkit 0.48.0) |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from engineers, architects and other practitioners are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a law, standard, specification or study name it, so that they can be rechecked when it changes. Models, coding agents and their tools change within months. The text reflects the state of December 2026, which includes:

- The Model Context Protocol, version 2026-07-28, and the open format AGENTS.md.
- The OpenTelemetry semantic conventions for generative AI, with the status “Development”.
- The OWASP Top 10 for LLM Applications, edition 2026, and the Top 10 for Agentic Applications for
  2026. 
- SLSA, version 1.2, and the Application Security Verification Standard, version 5.0.
- Studies on productivity, quality and employment that were published up to November 2026. <a href="../chapters/ch03-what-the-evidence-says.md#sec-what-the-evidence-says">Chapter 3</a> describes how quickly their results age.

<a href="../appendices/appendix-g-standards-and-specifications.md#sec_app_g">Appendix G</a> lists every standard, framework and regulation with the chapters that use it.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners and appear only as labelled examples. ISO and IEC standards are the property of their publishers. OWASP is a registered trademark of the OWASP Foundation.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
