← [Document Control](document-control.md) · [Contents](../../README.md) · [The AI-Era Software Architect and Engineer Role](ai-era-software-architect-and-engineer-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for building software in a time in which models have entered it from two sides. They are inside the product, as components that write, read and decide. And they sit beside the engineers, as assistants and agents that produce a growing part of the code. The two halves are usually treated in separate books. In daily work, they meet in the same repository, in the same pipeline and in the head of the same person. This book therefore treats them together.

The central observation is simple. Producing text and code has become cheap. Saying what is intended, proving that a result is right and answering for it have not. Most of the methods in this book move effort to these three places. They are written for people who want to use the new tools with pleasure and still sleep well when they are on call.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help software architects, engineers and technical leads:

<div class="rc2-list-group">

1.  Understand how models and coding agents behave, and judge what the evidence says about their effect.
2.  Design components with a model inside that have clear boundaries, contracts, limits and tests.
3.  Treat prompts, context, tools and evaluations as software artifacts with versions, owners and reviews.
4.  Choose between assistance, conversation, delegation and specification-driven work for each task.
5.  Verify, review and own generated code at the speed at which it arises.
6.  Protect the architecture against erosion, and use agents to modernize what is old.
7.  Equip, measure and develop teams so that they become faster without losing their understanding.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Behaviour and limits of models and coding agents, evidence and principles. Ports, prompts, structured output, tools, agent runtimes, quality attributes and evaluation in code. Delegation, specifications, repository instructions, verification and review. Architecture work, dependency rules, legacy systems and the platform on which agents run. Parallel agents, measurement, skills and adoption.

**Out of scope.** The question of where an enterprise should use AI and under which rules, which the *Enterprise AI Governance Handbook* covers. The design of a complete AI system with retrieval, guardrails and operation, which the *AI Systems Architecture Handbook* covers. Secure delivery as a whole, which the *Secure Software Delivery Handbook* describes, with [Chapter 10](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) on AI-assisted development. General software architecture, with [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture) as the bridge to this book. The training of models, comparisons of products and instructions for particular tools are also excluded, since they are outdated before a book is printed.

<a id="B_sec_ai_software_engineering_6c0bfcd03f"></a>

## AI Software Engineering and the Three Trilogies

This handbook is the third book of the third trilogy. The architecture trilogy decides what an organization builds. The security trilogy protects what was built. The AI trilogy follows the same descent, from the enterprise through the system to the code. Its subject is software that contains models or is written with them.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the AI trilogy

|  | Enterprise AI governance | AI systems architecture | AI software engineering (this book) |
|:---|:---|:---|:---|
| Question | Where should AI be used, under which rules and on which foundations? | How is one AI system designed so that it is useful and safe? | How is software built with models and with coding agents? |
| Time horizon | Quarters to years | Weeks to months | Hours to iterations |
| Typical artifacts | Strategy, portfolio, inventory, assessments, board report | Architecture description, evaluation plan, threat model, release bundle | Code, prompts, tests, evaluation suites, agent instructions |
| Primary readers | Enterprise architects, executives, risk and audit | Solutions and AI architects, product owners | Engineers, team leads, platform teams |



The books meet at seams. From the first book come the permitted providers, the classes of data and the duties of the enterprise. From the second come goals, thresholds, limits and cases. This book turns them into code, tests and checks, and returns costs, incidents and experience. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_c_10">Appendix C.10</a> lists the seams.

One part has no counterpart in the other two books. Software that is written with agents may contain no model at all. A payment service from a conventional world is also concerned, as soon as an agent changes it.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are software architects, engineers and technical leads. Engineering managers use the last part to shape teams and measures. Platform and security engineers find the chapters on environments, permissions and supply chains.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Software architect | Boundaries, rules, decisions, erosion | The role; Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>, <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> and <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| Engineer building features with models | Components, prompts, tools, tests | Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> |
| Engineer working with agents | Tasks, specifications, verification, review | Chapters <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a> and <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> |
| Technical lead | Ways of working in the team | Chapters <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>, <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>, <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |
| Platform engineer | Environments, permissions, cost | Chapters <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |
| Security engineer | Risks of generated code and of agents | Sections <a href="../chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions">8.3</a> and <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated">15.4</a>; <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> |
| Engineer responsible for old systems | Understanding, migration, replacement | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">Chapter 18</a> |
| Engineering manager | Impact, skills, adoption | Chapters <a href="../chapters/ch03-what-the-evidence-says.md#sec-what-the-evidence-says">3</a> and <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |
| Product owner | Specifications and what can be delegated | Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> and <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a> |
| Person starting in the profession | What to learn and how | Chapters <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a> and <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a>; <a href="../chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers">Section 22.3</a> |



Readers should have experience in software development: version control, automated tests, pipelines and reviews. Knowledge of machine learning is not required. The code examples use Python because many people can read it. The ideas do not depend on the language. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>–<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> | What has changed, what is known, and what do we stand for? |
| II — Designing Model-Backed Software | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> | How is a component built that has a model inside? |
| III — Agentic Development Methods | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> | How is software written with agents and still trusted? |
| IV — Guarding the Architecture | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a>–<a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> | How does the structure survive the new speed? |
| V — Teams, Measurement and Evolution | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> | How do people work, learn and improve in this setting? |



- **The AI-Era Software Architect and Engineer Role** describes how the work of both changes.
- **Part I (Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>–<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>)** covers foundations, the behaviour of models and agents, the evidence, and principles.
- **Part II (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a>)** covers boundaries, prompts and context, output and tools. It continues with agent runtimes, quality attributes and evaluation in code.
- **Part III (Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>)** covers delegation, specifications, context for repositories, verification and review.
- **Part IV (Chapters <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a>–<a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a>)** covers architecture work with agents, rules against erosion, legacy systems and the platform.
- **Part V (Chapters <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a>)** covers parallel agents, measurement, teams and skills, and adoption.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a>** provide patterns and anti-patterns, a decision catalog, the standards cited, the glossary and the answers to the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain to others what has changed | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a> |
| Predict where an agent will fail | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">Chapter 2</a> |
| Judge a claim about productivity | Chapters <a href="../chapters/ch03-what-the-evidence-says.md#sec-what-the-evidence-says">3</a> and <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> |
| Write one page on what is allowed | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a> |
| Keep a supplier’s library out of your code | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">Chapter 5</a> |
| Shorten a prompt that nobody understands | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-context-artifacts">Chapter 6</a> |
| Give a model tools for an existing system | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">Chapter 7</a> |
| Build a process that runs for days | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">Chapter 8</a> |
| Make a component faster or cheaper | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">Chapter 9</a> |
| Stop harmful prompt changes automatically | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">Chapter 10</a> |
| Decide what to delegate today | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">Chapter 11</a> |
| Describe a feature so that others can build it | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a> |
| Improve the results of agents in a repository | Chapters <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> and <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| Clear a queue of unread pull requests | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a> |
| Compare options for an architecture | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">Chapter 16</a> |
| Stop the structure from decaying | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a> |
| Replace an old module | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">Chapter 18</a> |
| Run agents safely | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> |
| Use several agents at the same time | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> |
| Answer the question about the benefit | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">Chapter 21</a> |
| Help beginners to learn, and others not to forget | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a> |
| Plan the introduction for a whole company | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">Chapter 23</a> |
| Review a component, a repository or a practice | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |
| Check your answers to the review questions | <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Model, component and agent.** A model produces text from text. A component is software with a defined interface, with or without a model inside. A coding agent is a program that uses a model in a loop in order to change software. An assistant in the product is always called by its name, such as the order assistant.

**Numbers.** All figures of the reference scenario are illustrative. They show how to reason and must be measured again in each team. Figures from research are cited with their source and, where it matters, with their limits. Several studies come from companies that sell the products studied. The text says so where it affects the reading.

**Code.** Examples are shortened. They show a structure and are not meant for copying into production. Names in `this font` are taken from the code of the reference scenario.

**Products.** Tools, protocols and products are named as labelled examples. The handbook endorses no supplier.

**Cross-references.** References such as “<a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-structure">Section 6.2</a>” point within this handbook. References to the books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling AI books name the book and the topic it continues.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the three trilogies use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells through about 220 stores (180 own and 40 from an acquired chain), a web shop, a mobile app and a marketplace, in nine countries of Europe. It has about 7,200 employees.
- 320 engineers build and operate its software. The checkout is the centre of this book. 38 engineers in five teams look after 40 repositories there. The teams are responsible for cart, ordering, pricing, payment and fulfilment. A storefront team and a platform team work closely with them.
- Several components have a model inside. One of them accompanies Part II: the order assistant. It answers questions on orders in the web shop and changes addresses or creates returns within limits. The *AI Systems Architecture Handbook* describes the system around it.
- Coding agents have been in use for some time. At the beginning, there are several tools, eleven instruction files and no common idea of what is allowed.

Each chapter develops one step in this environment and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The AI-Era Software Architect and Engineer Role](ai-era-software-architect-and-engineer-role.md) →
