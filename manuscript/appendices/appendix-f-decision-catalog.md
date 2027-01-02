← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, and read the options and their consequences in the cited section. Then record the choice with its reasons, the origin of its numbers and the event that would reopen it (<a href="appendix-b-artifact-templates.md#sec_b_10">Appendix B.10</a>).

**Using the catalogue.** Go through one part of the book per meeting. Mark the decisions that your team has already taken without noticing. These are the interesting ones. The default setting of a tool is a decision as well, taken by somebody who did not know your code (<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-twelve-month-plan">Section 23.6</a>).

**Which decisions are hard to reverse.** Most choices in this catalogue can be changed within days, provided that ports, bundles and checks exist. A few cannot. They concern published contracts, stored states and data, the hiring and training of people, and what users have been told. Spend the time on these.

**Which decisions expire.** Choices of models, tools and modes of work are valid for months. Decisions on boundaries, evidence and answerability are valid for years. Write the expiry into the record (Sections <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> and <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_3_1">23.3.1</a>).

<a id="sec_f_1"></a>

## F.1 Chapter 1: AI Software Engineering Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to organize the rules for both subjects. | One common guideline with two chapters; Separate rules and owners; Rules per kind of code, checked in the pipeline | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents">1.1</a> |
| Decide where to invest the time that agents save. | More features; Understanding and design; Structure and tests | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-stays-the-same">1.2</a> |
| Decide how to react to a new ability of a tool. | Adopt after a trial with your own tasks; Wait and review each quarter; Adopt at once for everybody | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-changes">1.3</a> |
| Choose where to place the most effort in verification. | Before building, in specification and tests; In the pipeline; In human review | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-lifecycle">1.4</a> |
| Decide how much code experienced engineers still write themselves. | Core and difficult parts by hand; Mostly delegated, with intensive review; Alternating by plan | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-roles-of-engineer-and-architect">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: How Models and Coding Agents Behave

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide what to do when an answer is unsatisfactory. | Correct in the same conversation; Start again with a better request; Write it yourself | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-tokens-context-sampling">2.1</a> |
| Decide how many runs a statement needs. | One run; Three to five runs per case; Large set with statistics | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-nondeterminism-consequences">2.2</a> |
| Choose the first line of defence for generated code. | Strong types and compiler; Tests from the specification; Restriction to familiar areas | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-failure-modes-generated-code">2.3</a> |
| Decide where to invest in order to improve results of agents. | Faster and clearer tests; Better written context; Other model or tool | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-coding-agents-work">2.4</a> |
| Choose the basis for selecting an agent. | Public benchmark only; Trial period with impressions; Own tasks, measured | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: What the Evidence Says

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how much weight a study receives in a decision. | Basis of the decision; Hypothesis for your own experiment; Background only | <a href="../chapters/ch03-what-the-evidence-says.md#sec-reading-productivity-studies">3.1</a> |
| Decide which effect on speed to assume in planning. | None, benefit goes into quality and learning; A cautious value from your own measurement; Value from studies or suppliers | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-speed">3.2</a> |
| Decide which signals of quality to observe while introducing agents. | Defects after release and changes undone; Size, complexity, duplicates; Opinion of reviewers and on-call staff | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-quality-and-security">3.3</a> |
| Decide what the organization improves first. | Platform, tests and small batches; Policy and access to tools; Training and exchange | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-delivery-and-teams">3.4</a> |
| Choose the effort for evidence before a decision. | Short record over four weeks; Experiment with chance; External study with experts | <a href="../chapters/ch03-what-the-evidence-says.md#sec-building-local-evidence">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Principles and an Engineering AI Stance

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how new questions about the use of AI are answered. | By the engineer, on the basis of principles; By a small group within two days; By a central office | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-principles-ai-engineering">4.1</a> |
| Choose how strict the stance is at the beginning. | Open, with few clear limits; Limited to certain tasks and repositories; Prohibited for certain areas | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">4.2</a> |
| Decide what is demanded of the author of a generated change. | Explanation on request; Short written answer to one question; Presentation to a second engineer | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-accountability-generated-work">4.3</a> |
| Choose the protection for highly sensitive repositories. | Same tools with additional filter; Self-hosted model; No AI tools in this place | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-data-licences-confidentiality">4.4</a> |
| Decide how the list of non-delegated work is set. | By each team, with reasons; Common minimum for all; Checked by the environment | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-what-not-to-delegate">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Model-Backed Components and Boundaries

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how the component reacts when no usable answer arrives. | Show the function without the model; Hand over to a person; Say honestly that it does not work | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-unreliable-dependency">5.1</a> |
| Choose the degree of separation for a component with a model. | Direct call in one place; Port with one adapter; Port with two running adapters | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a> |
| Decide where a rule is enforced. | In code, before or after the model; In the prompt; By the model as a judgement, with a limit | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-domain-logic-outside">5.3</a> |
| Choose what happens with a rejected answer. | Ask again once, with the reason; Smaller answer from verified facts; Hand over to a person | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-deterministic-shells">5.4</a> |
| Choose the basic form of a new component. | Extractor; Grounded answer; Tool user with approval | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-design-patterns-models">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Prompts and Context as Software Artifacts

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the prompts of a component live. | In the component’s repository, released with it; In the repository, released separately as a bundle; In a separate management tool | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">6.1</a> |
| Decide how two prompts with similar content are handled. | Shared fragment with a version; Two independent texts; Generate the passage from common data | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-structure">6.2</a> |
| Choose how the model receives additional facts. | Loaded beforehand by code; Requested by the model through tools; Both: basics beforehand, details on request | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-assembling-context">6.3</a> |
| Choose the way to a better prompt. | By hand, based on analysed errors; With an optimizer and a measure; Not the prompt, but facts or task | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-optimization">6.4</a> |
| Decide on the depth of review for a prompt change. | One reviewer and automatic evaluation; Specialist and engineer, differences read; In addition gradual release with observation | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-reviewing-prompts">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Structured Output, Tools and Contracts

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the way to structured data. | Schema guaranteed by the interface; Tool request with typed parameters; Free text with subsequent extraction | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-schemas-output">7.1</a> |
| Decide what happens with a value that does not fit. | Reject and hand over; Mark as unclear and continue; Ask the model again with the error | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-validation-repair">7.2</a> |
| Choose the scope of a tool. | One tool per user task; Several small tools to combine; General query tool, reading only | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools">7.3</a> |
| Decide how tools are offered to an application. | Functions in the same program; MCP server of the domain team; Foreign server | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers">7.4</a> |
| Choose the treatment of a new value in a list. | Readers reject unknown values; Readers mark unknown values and continue; New field beside the old one | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-versioning-tool-contracts">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Agent Runtime Design

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the form of control. | Workflow in code, model in individual steps; Loop with limited tools per state; Existing engine for durable processes | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-loop-code">8.1</a> |
| Choose how running processes survive a new release. | Translate old states; Finish with the old version; End in an orderly way and hand over | <a href="../chapters/ch08-agent-runtime-design.md#sec-state-checkpoints">8.2</a> |
| Choose the safeguard for a step with an effect. | Limit and record; Confirmation by the user; Approval by an employee | <a href="../chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions">8.3</a> |
| Decide what follows an unknown outcome. | Query the state with the key; Repeat with the same key; Hand over to a person | <a href="../chapters/ch08-agent-runtime-design.md#sec-retries-idempotency">8.4</a> |
| Choose the reaction when a limit is reached. | Hint to the model to finish; Orderly handover to a person; End with compensation | <a href="../chapters/ch08-agent-runtime-design.md#sec-budgets-termination">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Quality Attributes of Model-Backed Components

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the first tactic against long waiting times. | Shorten the output; Load in parallel and in advance; Smaller model for this step | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-latency-streaming">9.1</a> |
| Choose the first measure against rising costs. | Shorten input and output; Fix reuse of the beginning; Smaller model for clear steps | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-cost-tactics">9.2</a> |
| Choose the alternative for a function. | Second model at another supplier; Answer from facts without a model; Accept later or ask people | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-availability-fallback">9.3</a> |
| Decide when a new model is adopted. | At every notable improvement; On fixed dates, for instance each quarter; Only when the old one ends | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-modifiability-model-change">9.4</a> |
| Decide how much content is recorded. | Only basic data and references; Content for errors and a sample; Complete content in a protected area | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-observability-in-code">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Testing and Evaluation in Code

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the layer for a new test. | Unit test without a model; Adapter test with recorded answers; Evaluation with the real model | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-test-pyramid-models">10.1</a> |
| Choose how a supplier’s answer enters a test. | Written by hand; Recorded and cleaned; Real call, once a day | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-deterministic">10.2</a> |
| Choose how a property is judged. | Check in code; Judge based on a model; People | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">10.3</a> |
| Decide which part blocks a merge. | Only critical cases; Critical cases and decline per group; Nothing, report only | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci">10.4</a> |
| Choose the treatment of a case that fails now and then. | Clarify the expectation; Several runs with a rate; Repair the environment | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-flakiness-cost-data">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: From Assistance to Delegation

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the mode when you begin a task. | Completion or by hand; Conversation; Delegation | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-three-modes">11.1</a> |
| Decide on a task with high damage and expensive checking. | By hand, agent as an opponent; In small steps, each one checked; First make checking cheaper, then delegate | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a> |
| Choose how to divide a larger piece of work. | By behaviour, one visible function each; By layer: first the interface, then the content; Mechanical part separated from the thoughtful one | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-sizing-framing">11.3</a> |
| Choose how closely an agent is accompanied. | Plan and result; Plan, stopping points, result; Step by step | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-supervising-agent">11.4</a> |
| Decide on the future of a successful prototype. | Delete and build anew; Adopt single parts after a review; Leave as a personal tool | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-prototyping-throwaway">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Specification-Driven Development

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the level for a part of the system. | None, only a good ticket; Specification for the task; Specification kept with the code; Specification as the only source | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-as-source">12.1</a> |
| Decide on the number of stages for a feature. | Everything in one page; Specification and plan separately; All stages with gates | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-to-plan">12.2</a> |
| Choose the form of the rules. | Short sentences with numbers; Tables with examples; Executable scenarios | <a href="../chapters/ch12-specification-driven-development.md#sec-writing-specifications">12.3</a> |
| Decide how drift is found. | Rules linked with tests; Regular comparison by a model; Reading by the owner each quarter | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-code-aligned">12.4</a> |
| Decide whether a feature is specified. | Yes, before the work; Prototype first, then specify; No, ticket and tests are enough | <a href="../chapters/ch12-specification-driven-development.md#sec-limits-of-method">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Context Engineering for Codebases

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where a piece of knowledge belongs. | In the file that is always read; In a document with a reference; In a check or a script | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a> |
| Decide how knowledge from outside the repository is made available. | Bring it into the repository; Connect it through a tool; Name a person | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-documentation-agents">13.2</a> |
| Choose where to begin with improving the structure. | Unify names and terms; Introduce types at the boundaries; Divide modules | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-codebase-structure">13.3</a> |
| Choose the form for a recurring procedure. | Script with a clear name; Skill with script and instructions; Check in the pipeline | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context">13.4</a> |
| Decide on the reaction to a repeated mistake by agents. | Change the structure or a name; Add a check with a good message; Add a line of instruction | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Verification-First Development

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who creates the tests for a change. | Person writes the most important cases, agent supplements; Agent writes tests from the specification, person reads them; Agent writes tests after the code | <a href="../chapters/ch14-verification-first-development.md#sec-tests-before-generation">14.1</a> |
| Choose the first investment in feedback. | Fast tests for the most used module; Better messages; Runnable system with test data | <a href="../chapters/ch14-verification-first-development.md#sec-feedback-loops">14.2</a> |
| Choose the treatment of existing violations of a new rule. | Clean up everything and block; Freeze the list, only new ones block; Warn first, block on a date | <a href="../chapters/ch14-verification-first-development.md#sec-fitness-functions-static">14.3</a> |
| Choose the technique for a module with rules. | Examples in a table; Properties with generated data; Mutation testing on top | <a href="../chapters/ch14-verification-first-development.md#sec-property-mutation">14.4</a> |
| Decide on the evidence that a change needs. | Pipeline green; Tests by rule and a demonstration; In addition independent examination with hidden cases | <a href="../chapters/ch14-verification-first-development.md#sec-evidence-of-done">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Code Review and Ownership of Generated Code

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the first measure against a growing queue. | Limit size; Limit open changes; Classes of risk with automatic approval | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-agent-speed">15.1</a> |
| Decide how deeply a change is read. | Intention, tests, sample of lines; Intention, tests, design, risky places; Every line, with the author, two people | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-what-reviewers-check">15.2</a> |
| Decide on the role of a reviewing agent. | Advises before the human review; Blocks at defined findings; Approves alone | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-automated-review">15.3</a> |
| Decide about a new dependency that an agent proposes. | Reject, write it ourselves; Accept after a check; Existing library in the house | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated">15.4</a> |
| Decide what happens with a module that nobody understands. | Learn it together, then continue; Replace it by a smaller one; Leave it, with tests and a warning | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Architecture Work with Agents

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how thoroughly options are examined. | Comparison on half a page; Scenarios and a small trial; Trial with real load and an outside view | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-exploring-options">16.1</a> |
| Decide what a record is written for. | Hard to reverse, several teams affected; Deviation from custom in one repository; Simple and reversible | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> |
| Decide on the source of a diagram. | Maintained model with views; Generated from code or traces; Sketch for a conversation | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-diagrams-documentation">16.3</a> |
| Choose the form of the review. | Agent examines the plan, person looks at anomalies; Meeting with scenarios, prepared by an agent; Outside review | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews">16.4</a> |
| Decide on the role of an agent in a decision. | Collects, contradicts, documents; Recommends with reasons; Decides within limits | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decisions-stay-human">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Guarding the Architecture Against Generated Code

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where to look first. | Dependencies between modules; Duplication and volume; Files that change together | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-generated-code-erosion">17.1</a> |
| Choose the strictness at the introduction of a rule. | Block at once, all violations removed; Block new ones, list the old ones; Report only | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| Decide on a duplicate that was found. | Bring together; Leave and note; Delete one | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-duplication-dead-code">17.3</a> |
| Choose the reaction to a change that worsens the structure. | Block; Report in the review; Observe the trend | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline">17.4</a> |
| Choose the means against a recurring violation. | Make the right way easier; Rule with an instructive message; Change the boundary | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guiding-agents-design">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Modernizing Legacy Systems with Agents

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the depth of understanding before a change. | Map of the modules and interfaces; Rules confirmed by the business; Only behaviour, recorded | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-understanding-legacy-code">18.1</a> |
| Choose the source of the expected results. | Recorded from operation; Generated inputs, answers from the old system; Written with the business | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-characterization-tests">18.2</a> |
| Choose the means for a mass change. | Transformation by a tool; Agent for each unit; By hand | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-batch-migrations">18.3</a> |
| Choose the way for a part of the old system. | Leave and shield; Translate in slices; Redesign in slices; Drop | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-incremental-replacement">18.4</a> |
| Decide whether a modernization should begin now. | Begin with a slice; Prepare: facade, recording, knowledge; Leave it | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-legacy-economics-limits">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: The Developer Platform for Agents

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the place where agents run. | On the computer with restrictions; Local container; Remote platform | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a> |
| Choose how an agent receives a permission. | Included in the environment; Through the broker, checked by rule; By a person for each case | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials">19.2</a> |
| Decide on a new connection for agents. | Include centrally; Allow for one team, limited in time; Reject and name an alternative | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-tools-internal-knowledge">19.3</a> |
| Decide on a package that an agent requests. | Admit automatically; Examine by a person; Write it yourselves | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-supply-chain-agents">19.4</a> |
| Decide on how much of a run is stored. | Metadata only; Commands and tools without file contents; Everything, short period | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Multi-Agent Development Workflows

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a task is divided. | One agent, one after another; Common part, then parallel; Fully parallel | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-agents-parallel">20.1</a> |
| Decide whether an additional role is introduced. | None, one agent; Helper for searching; Independent reviewer | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-specialized-roles">20.2</a> |
| Choose how changes are brought together. | Merge directly when green; Merge queue; Planned order over repositories | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-branches-merges-integration">20.3</a> |
| Decide how independently a background agent acts. | Reports only; Proposes, limited number; Merges by itself with checks | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| Decide what to do when the results pile up. | Fewer agents; Better evidence, smaller changes; Automatic merging for a class | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-practical-limits">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Measuring Impact and Economics

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the method for a statement about impact. | Randomly assigned tasks; Comparison before and after with a control group; Survey and samples | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-what-to-measure">21.1</a> |
| Choose the small set of figures for a team. | Lead time and change failure rate; Plus stages and rework; Plus structure and experience | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics">21.2</a> |
| Decide on the way of asking the team. | Short survey each quarter; Conversation in the retrospective; Questions directly after a task | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-developer-experience">21.3</a> |
| Decide what a budget increase must be justified with. | Rough threshold calculation; Cost per change over two quarters; Trial with a control group | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change">21.4</a> |
| Decide what happens when somebody wants to use a figure as a target. | Refuse and offer the question behind it; Goal for a team with a counterpart; Threshold as an alarm | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-misuse-metrics">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Teams, Skills and Careers

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide on the area of a team whose output has increased. | Same area, more depth; Larger area; Fewer people | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a> |
| Decide what is trained first. | Judging and reviewing; Specifying; Finding causes | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skills-needed">22.2</a> |
| Decide on the use of agents while learning. | Without, for selected exercises; As a tutor: questions and hints; As a builder, with an explanation afterwards | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers">22.3</a> |
| Decide how a skill is preserved. | Everyday use, reserved for people; Regular exercise; Give up on purpose | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skill-loss">22.4</a> |
| Decide on the next open position. | Beginner; Experienced in the subject; Nobody, use the gained time | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-hiring-careers">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Adopting and Evolving the Practice

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide on the size of the next step. | One team, one new practice; Several teams, proven practice; Whole area | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adoption-stages">23.1</a> |
| Decide what follows from a pilot. | Continue and pass on; Repeat with changes; Stop and publish | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-pilots-communities">23.2</a> |
| Decide how a rule develops. | Loosen for a class; Keep; Replace by technology | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-evolving-policies">23.3</a> |
| Decide on a new model version. | Switch for everybody; Switch for one type of task; Stay, examine later | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-tool-model-change">23.4</a> |
| Decide how to deal with a new direction. | Observe; Try; Prepare | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) →
