← [Appendix B — Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — AI Engineering Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use. They are starting points to adapt. A model that is adopted without one change has probably not been compared with the situation at hand. Each entry names the section that explains it.

<a id="sec_c_1"></a>

## C.1 A Metamodel for Software with Models and by Agents

A few elements with clear relations make it possible to say what belongs together and who answers for it.

<a id="tbl-c-1"></a>



Table C.1: Metamodel for AI software engineering

| Element | Description | Key relations |
|:---|:---|:---|
| Intention | What somebody wants to achieve | Is written down in a specification or task |
| Rule | A statement about behaviour that can be violated | Has examples and tests |
| Component | Software with a port and an owner | May contain a bundle |
| Bundle | Prompt, model, schema and parameters in one version | Belongs to a component; is measured by cases |
| Tool | A function a model may propose | Has a class of effect and limits |
| Case | An input with expected properties | Tests a bundle; comes from operation |
| Agent | A program that changes software in a loop | Has an identity, an environment and rights |
| Run | One execution of an agent | Commissioned by a person; leaves a record |
| Change | A proposed difference with evidence | Results from work by a person or a run |
| Check | A program that accepts or rejects | Protects a rule or a boundary |
| Decision | A choice with reasons and a signature | Leads to checks; is read by agents |
| Person | Somebody who can explain and answer | Owns components, rules and decisions |



Five relations are missing in most organizations and explain many of the failures in <a href="appendix-a-worked-engineering-cases.md#sec_app_a">Appendix A</a>:

- **Check protects intention.** Without it, a folder is protected and not the calculation of money (<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">Section 4.6</a>).
- **Statement has an origin.** Without it, a wish becomes a hit rate of 97.4% (<a href="../chapters/ch16-architecture-work-with-agents.md#sec-deciding-pricing-cache">Section 16.6</a>).
- **Contract has readers.** Without it, a new name reaches 31 repositories (<a href="../chapters/ch11-from-assistance-to-delegation.md#sec-modes-sprint">Section 11.6</a>).
- **Run belongs to a person.** Without it, a script works at night for months (<a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">Section 1.6</a>).
- **Component is understood by two people.** Without it, eleven are on the telephone (<a href="../chapters/ch22-teams-skills-and-careers.md#sec-growing-engineers">Section 22.6</a>).

<a id="sec_c_2"></a>

## C.2 Four Kinds of Code

Software can contain a model or not, and it can be written with an agent or not (<a href="../chapters/ch01-ai-software-engineering-foundations.md#sec_1_1_4">Section 1.1.4</a>).

<a id="tbl-c-2"></a>



Table C.2: Four kinds of code and their main checks

|  | Without a model inside | With a model inside |
|:---|:---|:---|
| **Written by people** | Classic software: tests and reviews | Evaluations in addition to tests (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a>) |
| **Written with agents** | Verification independent of the author (Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>) | Both, and the author must not write the cases alone |



<a id="sec_c_3"></a>

## C.3 The Anatomy of a Component with a Model

The layers lie around each other. Each of them can be tested separately (Sections <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-deterministic-shells">5.4</a> and <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-test-pyramid-models">10.1</a>).

<a id="tbl-c-3"></a>



Table C.3: Layers of a component with a model

| Layer | Contains | Tested by | Sections |
|:---|:---|:---|:---|
| Domain | Rules, amounts, rights, states | Unit tests | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-domain-logic-outside">5.3</a> |
| Port | Operations and outcomes in the language of the domain | Contract tests | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a> |
| Shell before the call | Rights, facts, context, budget | Comparison of rendered contexts | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_4_1">5.4.1</a>, <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-assembling-context">6.3</a> |
| Adapter | Supplier’s library, parameters, reasons for the end | Recordings | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_2_2">5.2.2</a>, <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_2_4">10.2.4</a> |
| Model | Exact version | Evaluation, never unit tests | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-nondeterminism-consequences">2.2</a>, <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">10.3</a> |
| Shell after the call | Schema, validation, comparison with sources | Unit tests with invented outputs | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_4_2">5.4.2</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-validation-repair">7.2</a> |
| Runtime | Loop, state, keys, limits, stop | Tests with interruptions | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-loop-code">8.1</a>–<a href="../chapters/ch08-agent-runtime-design.md#sec-budgets-termination">8.5</a> |
| Observation | Bundle, tokens, times, outcome | A trace found in a minute | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-observability-in-code">9.5</a> |



Three rules apply to the connections:

<div class="rc2-list-group">

1.  **Nothing the model says takes effect without a check in code** (<a href="../chapters/ch08-agent-runtime-design.md#sec_8_1_2">Section 8.1.2</a>).
2.  **Nothing unknown is translated into something known** (<a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_3">Section 7.2.3</a>).
3.  **Nothing is repeated in more than one place** (<a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_2">Section 9.3.2</a>).

</div>

<a id="sec_c_4"></a>

## C.4 Modes of Work

The mode follows from the cost of checking and the damage of an error (Sections <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-three-modes">11.1</a> and <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a>).

<a id="tbl-c-4"></a>



Table C.4: Five modes of work

| Mode | The person | Suitable when | Typical danger |
|:---|:---|:---|:---|
| By hand | Thinks and writes | The decision lies in the code; learning matters | Tedious work is done out of habit |
| Completion | Writes, accepts suggestions | The way is clear | Accepting without reading |
| Conversation | Steers step by step | Searching, learning, designing | Long context, lost thread |
| Delegation | Commissions and checks | Clear goal, independent check | Reach is underestimated |
| Background | Sets limits, reads a report | Recurring, checkable, not urgent | Nobody reads |



<a id="sec_c_5"></a>

## C.5 Seven Steps of a Delegated Change

<a id="tbl-c-5"></a>



Table C.5: Steps of a delegated change

| Step | Question | Artifact | Chapter |
|:---|:---|:---|:---|
| 1 Choose | Would an error be noticed, and who else reads this? | Five questions | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> |
| 2 Say | What is to apply, and what is not included? | Task or specification | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>, <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a> |
| 3 Prove first | How do we recognize that it is right? | Tests, some of them hidden | <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| 4 Prepare | What must the agent know and be able to do? | Instructions, environment | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| 5 Build | Is it progressing, or going round in circles? | Run with limits | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a>, <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| 6 Judge | Does it fit the intention, the design and the risk? | Pull request with evidence | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| 7 Learn | What would have prevented the correction? | Check, line, case | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-supervising-agent">11.4</a>, <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |



If step 6 becomes too slow, the cause usually lies in steps 2 and 3.

<a id="sec_c_6"></a>

## C.6 Ways to Guide an Agent

A mistake that occurs twice is prevented at the highest possible stage (Sections <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_4_5">13.4.5</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> and 19.2).

<a id="tbl-c-6"></a>



Table C.6: Six stages of guidance

| Stage | Means | Effect | Example |
|:---|:---|:---|:---|
| 1 Impossible | No right, no access, type | Always | No credentials for production |
| 2 Rejected | Check with a helpful message | Always, after the attempt | Dependency rule |
| 3 Easier | Template, script, good example | Most of the time | Command for a new endpoint |
| 4 Shown when needed | Skill, guide, decision | Often | Adding a payment method |
| 5 Always said | Line in the instructions | Often, and it costs every time | Amounts are integers in cents |
| 6 Said once | Correction in a conversation | Until the end of the conversation | “Not like that” |



<a id="sec_c_7"></a>

## C.7 Classes of Risk for Changes

<a id="tbl-c-7"></a>



Table C.7: Classes of risk at the reference retailer (Section 15.6)

| Class | Examples | Proof | People |
|:---|:---|:---|:---|
| Green | Texts, patches, internal tools | All checks, limited size | None; weekly sample |
| Yellow | Normal features | Evidence, agent review | One, beginning with the intention |
| Red | Money, rights, personal data, contracts, stored data, new packages, network | Hidden cases, approved plan | Owner and a second person, in conversation |



A class is assigned by folder, kind of change and reach. Where a folder does not show the effect, the effect decides (<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">Section 4.6</a>). Everybody may raise it, and lowering needs a second person.

<a id="sec_c_8"></a>

## C.8 Permissions of Coding Agents

<a id="tbl-c-8"></a>



Table C.8: Default permissions by kind of run (Sections 19.2 and 20.4)

| Resource | Interactive on the computer | Delegated run | Unattended run |
|:---|:---|:---|:---|
| Repository | Read and write, own branch | One repository, own branch | One repository, limited number of proposals |
| Network | List of hosts | List of hosts | List without foreign content |
| Packages | Internal register | Internal register | Known packages only |
| Secrets | None visible | Through a broker, one hour | Through a broker, one hour |
| Rules and pipeline | Propose | Propose | No access |
| Production | None | Masked telemetry, read-only | None |
| Merging | No | No | Only proved classes |



<a id="sec_c_9"></a>

## C.9 Measures in Pairs

<a id="tbl-c-9"></a>



Table C.9: Pairs of measures (Sections 9.1, 15.1 and 21.1)

| Question | Figure | Counterpart | Never used for |
|:---|:---|:---|:---|
| Do we deliver faster? | Lead time | Change failure rate | Comparing teams |
| Does the work last? | Rework within 30 days | Files per feature | Rating authors |
| Is it bearable? | Satisfaction | Understanding of own code | Proof of benefit |
| Is it worth it? | Cost per lasting change | Share of dropped runs | Budgets per person |
| Is the component good? | Useful outcomes | Cost and time for each | Marketing |
| Are the reviews effective? | Time until review | Errors found later | Speed of reviewers |



<a id="sec_c_10"></a>

## C.10 Seams Between the Books of the AI Trilogy

<a id="tbl-c-10"></a>



Table C.10: What the other books supply to this one

| This book builds | The *AI Systems Architecture Handbook* supplies | The *Enterprise AI Governance Handbook* supplies |
|:---|:---|:---|
| Ports, adapters, bundles | Pattern, choice of model, second provider | Permitted providers and shared access |
| Context builders and tools | Sources, retrieval, authority per action | Owners of knowledge, standards for interfaces |
| Runtimes and limits | Agent specification, limits, supervision | Mandate, register of agents |
| Evaluation in the pipeline | Cases, thresholds per group, calibration | Requirements for evidence |
| Instrumentation | What has to be observed | Classes of incidents, reports |
| Platform for coding agents | – | Policy, budgets, classes of data |



In the other direction, this book returns what the code reveals. These are cases from errors, real costs, limits that cannot be enforced and rules that nobody can follow.

General software architecture is described in the *Software Architecture Handbook*, with [Chapter 25](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture) as the bridge to this book. The *Secure Software Delivery Handbook* deepens the protection of delivery, with [Chapter 10](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) on development with AI. [Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) treats the security of AI systems and [Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai) the response to incidents.

<a id="sec_c_11"></a>

## C.11 Viewpoints

A viewpoint answers the questions of a certain reader. One page per viewpoint is enough.

<a id="tbl-c-11"></a>



Table C.11: Viewpoints for AI software engineering

| Viewpoint | Readers and their question | Shows | Section |
|:---|:---|:---|:---|
| Map of AI | Management: where is it? | Components, tools, automatic contributors | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">1.6</a> |
| Boundary | Engineers: what may depend on what? | Ports, modules, forbidden directions | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| Path of a call | On call: where does the time go, who repeats? | Layers, deadlines, attempts | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">9.6</a> |
| State of a process | Support: where is this case? | States, permitted tools, waiting | <a href="../chapters/ch08-agent-runtime-design.md#sec-state-checkpoints">8.2</a> |
| Way of a change | Teams: what happens after the task? | Steps, checks, people | <a href="../chapters/ch14-verification-first-development.md#sec-evidence-of-done">14.5</a>, <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">15.6</a> |
| Reach of agents | Security: what can they touch? | Environment, rights, network | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials">19.2</a> |
| Knowledge | Leads: who can explain what? | Modules and names | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension">15.5</a>, <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a> |
| Difference | Architects: intention against reality | Model, extraction, deviations | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-diagrams-documentation">16.3</a> |

---

← [Appendix B — Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — AI Engineering Review Checklist](appendix-d-review-checklist.md) →
