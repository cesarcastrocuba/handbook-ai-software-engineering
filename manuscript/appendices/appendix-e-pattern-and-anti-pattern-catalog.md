← [Appendix D — AI Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons and the conditions.

**Using the catalogue.** Start from the problem and not from the name. Each pattern has a price, often in time or in an additional part to maintain. Use the anti-patterns as questions in a retrospective: “Are we doing this?” Almost every team does several of them, including those that work well.

<a id="sec_e_1"></a>

## E.1 Patterns for Components with a Model

<a id="tbl-e-1"></a>



Table E.1: Patterns for patterns for components with a model

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Port in the language of the domain | The supplier’s library spreads through the code | A separate interface with a few operations, one adapter each | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_2_1">5.2.1</a> |
| Outcomes as types | Callers forget that a model can refuse or be missing | Each possible result is a type the compiler asks about | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_4_3">5.4.3</a> |
| Rules in code | A limit depends on obedience | The model understands, the code decides | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_3_1">5.3.1</a>, <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_3_2">5.3.2</a> |
| Path without a model | An outage of the supplier stops the business | A simple, tested alternative that still helps | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_4_4">5.4.4</a> |
| Shadow | A new version is released on hope | It runs beside the old one without effect, and both are compared | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_5_4">5.5.4</a> |
| Bundle | Prompt, model and schema are combined at random | One number for everything that determines behaviour | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_1_2">6.1.2</a> |
| Builder with types | Context is glued together from strings | A function with types, budget and priorities | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_3_1">6.3.1</a>, <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_3_2">6.3.2</a> |
| Room for not knowing | A schema forces an invented answer | An explicit value for “unclear” | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_1_3">7.1.3</a> |
| Grounding against sources | Numbers and names in the output are wrong | Code compares them with the real data | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_4">7.2.4</a> |
| Invented value in circulation | Nobody notices when unknown values are lost | A test sends one through the whole chain every day | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-tools-order-status">7.6</a> |



<a id="sec_e_2"></a>

## E.2 Patterns for Runtime, Quality and Tests

<a id="tbl-e-2"></a>



Table E.2: Patterns for patterns for runtime, quality and tests

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Tools by state | The order of steps is only requested | A table in code says what is permitted when | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_1_3">8.1.3</a> |
| Intention before effect | A crash leaves an unknown result | Store what will be done, then do it | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_2_2">8.2.2</a> |
| Idempotency key | Repetition causes a second effect | The receiver recognizes the same action | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_4_2">8.4.2</a> |
| Limits for the whole process | Loops run without end | Steps, time and money, including repetitions | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_5_1">8.5.1</a> |
| Common deadline | Each layer waits for its own time | The remaining time is passed on with the call | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_1">9.3.1</a> |
| One place for retries | Attempts multiply through the layers | A single layer repeats, once | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_2">9.3.2</a> |
| Localized dependence on the model | Every change of model reaches everything | Peculiarities stay in the adapter and the bundle | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_4_1">9.4.1</a> |
| Case from an error | The same error returns | Each confirmed error becomes a case | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_5_4">9.5.4</a> |
| Recordings of the adapter | Tests need the real supplier | Stored real answers, renewed regularly | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_2_4">10.2.4</a> |
| Repetition with a rule | A red gate is repeated until it is green | Results of all runs are added up | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_5_2">10.5.2</a> |



<a id="sec_e_3"></a>

## E.3 Patterns for Work with Agents

<a id="tbl-e-3"></a>



Table E.3: Patterns for patterns for work with agents

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Mode by checking and damage | Delegation follows habit | Two questions decide how closely a person steers | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a> |
| Stopping points | An agent continues although the assumption is wrong | The task names situations in which it returns | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_3_3">11.3.3</a> |
| Fresh start | A run goes round in circles | Stop, improve the task and begin again | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_4_4">11.4.4</a> |
| Specification first | The code decides open questions | Rules and examples that the business can read | <a href="../chapters/ch12-specification-driven-development.md#sec_12_1_2">12.1.2</a>, <a href="../chapters/ch12-specification-driven-development.md#sec-writing-specifications">12.3</a> |
| List of assumptions | Gaps are filled silently | The agent hands in what it assumed, and people approve it | <a href="../chapters/ch12-specification-driven-development.md#sec-specifying-click-collect">12.6</a> |
| Short instructions | Long files are ignored | What a mistake has proved necessary, and nothing else | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a>, <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |
| Good example nearby | Agents copy what they find | One exemplary implementation, named in the file | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_3_3">13.3.3</a> |
| Skill on demand | Everything is always in the context | Procedures that are loaded for their task | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context">13.4</a> |
| Seen to fail | A test passes for the wrong reason | Each new test is red once before the code exists | <a href="../chapters/ch14-verification-first-development.md#sec_14_1_3">14.1.3</a> |
| Messages that teach | Agents wander after a failure | What is wrong, why, and how instead | <a href="../chapters/ch14-verification-first-development.md#sec_14_2_2">14.2.2</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_2">17.2.2</a> |
| Hidden cases | The code learns the visible tests | Some cases are never shown to the author | <a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">14.6</a> |



<a id="sec_e_4"></a>

## E.4 Patterns for Review and Architecture

<a id="tbl-e-4"></a>



Table E.4: Patterns for patterns for review and architecture

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Classes of risk | Attention is spread evenly | Green, yellow and red, by effect | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_4">15.1.4</a> |
| Limit for open work | Unread changes pile up | A maximum of open results per team | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_3">15.1.3</a> |
| Tests before code | Weakened checks are overlooked | Changed and deleted tests are read first | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_2_2">15.2.2</a> |
| Explanation as a condition | Nobody understands what was merged | Somebody can explain it, without the agent | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_5_4">15.5.4</a> |
| The agent as an opponent | A favourite is confirmed | Its task is to find reasons against | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_1_4">16.1.4</a> |
| Marked origin | Invented numbers become facts | Measured, source or assumed beside each number | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_2_2">16.2.2</a> |
| Executable boundary | Architecture exists on paper | A rule in the pipeline for each important boundary | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_1">17.2.1</a> |
| Exception with an expiry | Exceptions become the rule | Reason, owner and date, or the build fails | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_4">17.2.4</a> |
| Easy path | The wrong way is shorter | Templates and commands for common tasks | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_5_1">17.5.1</a> |
| Net from the old system | The tests repeat the misunderstanding | Recorded behaviour as the expectation | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-characterization-tests">18.2</a> |
| Slices behind a facade | A single switch carries all the risk | One use at a time, with a way back | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_4_1">18.4.1</a>, <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_4_2">18.4.2</a> |



<a id="sec_e_5"></a>

## E.5 Patterns for Platform, Teams and Evolution

<a id="tbl-e-5"></a>



Table E.5: Patterns for patterns for platform, teams and evolution

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Disposable environment | An error on a laptop has no boundary | A fresh environment for each run | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a> |
| Broker instead of secrets | Agents can read credentials | An intermediary adds them outside the environment | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_3">19.2.3</a> |
| Failing closed | Protection disappears during a disturbance | Without the register, there are no packages | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Common part first | Parallel agents invent the same thing differently | Interfaces and names are merged before the division | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_1_3">20.1.3</a> |
| Waves along the graph | Compatible parts do not fit together | Shared modules first, then their users | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_4">20.3.4</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">20.6</a> |
| Expiry for background agents | They run although nobody needs them | An owner and an end date for each | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_5">20.4.5</a> |
| Figure with a counterpart | A single number is optimized | Two figures that restrain each other | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_1_4">21.1.4</a> |
| Two who can explain | Knowledge leaves with one person | At least two people for each module | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a>, <a href="../chapters/ch22-teams-skills-and-careers.md#sec-growing-engineers">22.6</a> |
| Exercise without tools | Skills disappear unnoticed | Real cases, regularly, without assistance | <a href="../chapters/ch22-teams-skills-and-careers.md#sec_22_4_3">22.4.3</a> |
| Conditions for the next stage | A date decides about readiness | A team proceeds when it can show something | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_1_2">23.1.2</a> |
| Pinned versions | Behaviour changes overnight | Exact versions and a deliberate change | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_1">23.4.1</a> |
| Own tasks as a yardstick | Announcements decide about tools | The same private tasks for each candidate | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_2">23.4.2</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| One word for everything | A steering group reports “AI adoption of 80%”. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents">1.1</a> |
| Craft as nostalgia | Some engineers conclude that nothing has changed and that agents are a fashion. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-stays-the-same">1.2</a> |
| Everything new, everything at once | A team introduces agents, a new method and a new architecture in the same quarter, “since everything is changing anyway”. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-changes">1.3</a> |
| Faster into the queue | A team celebrates that agents deliver twelve pull requests a day. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-lifecycle">1.4</a> |
| The architect as a prompt author | An architect writes long instructions for agents and believes that the architecture is thereby secured. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-roles-of-engineer-and-architect">1.5</a> |
| The model as a person | “It is being lazy today” and “it does not want to” describe feelings where there are probabilities and a context. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-tokens-context-sampling">2.1</a> |
| The demonstration effect | A feature is shown to management and works perfectly, as it did in the twenty rehearsals with the same sentence. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-nondeterminism-consequences">2.2</a> |
| Reviewing generated code like handwritten code | Reviewers look for typing errors, forgotten cases and odd names, and find none. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-failure-modes-generated-code">2.3</a> |
| The biggest model for a poor environment | The agent fails, and the team buys a more expensive one. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-coding-agents-work">2.4</a> |
| Tuning to one’s own set | A team improves its instructions until all 48 tasks succeed. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">2.5</a> |
| Averages of studies | Somebody takes six results and calculates the mean: 21%. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-reading-productivity-studies">3.1</a> |
| The gain is spent before it exists | A budget assumes 30% more output from January, so two positions are not filled. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-speed">3.2</a> |
| Quality measured by feeling | In a survey, 59% of respondents say that AI improves their code. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-quality-and-security">3.3</a> |
| The league table of teams | Someone compares the teams by use of AI and by pull requests. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-delivery-and-teams">3.4</a> |
| The pilot that cannot fail | Selected people, selected tasks, support by the supplier, and the date of the general introduction is already fixed. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-building-local-evidence">3.5</a> |
| Principles that nobody could reject | “We use AI responsibly, transparently and for the benefit of people.” | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-principles-ai-engineering">4.1</a> |
| A stance as protection for its authors | The text says that “employees are responsible for compliance with all applicable regulations”. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">4.2</a> |
| Signing without reading | A field “I have understood this change” is introduced, and everybody ticks it. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-accountability-generated-work">4.3</a> |
| Trust in the word “enterprise” | A tool has an enterprise plan, therefore everything may be entered. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-data-licences-confidentiality">4.4</a> |
| The list of pride | Teams keep what they enjoy or what they are known for, and call it critical. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-what-not-to-delegate">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Designing Model-Backed Software

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–10

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Catching everything | A single `except` turns every failure into “Please try again later”. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-unreliable-dependency">5.1</a> |
| The port with holes | The interface is clean, and it has an optional parameter `options: dict` “for special cases”. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a> |
| The rule in both places | To be safe, a limit stands in the code and in the prompt. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-domain-logic-outside">5.3</a> |
| The shell as a second model | The output of a model is checked by another model, and the output of the check decides alone. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-deterministic-shells">5.4</a> |
| Collecting patterns | A component receives a router, two extractors, a shadow and a judge, because all of them are in the catalogue. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-design-patterns-models">5.5</a> |
| The folder of versions by name. `prompt-v2-final-new.txt` lies beside `prompt-v2-final.txt`, and the code reads a third one | The repository already keeps the history. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">6.1</a> |
| The prompt as an apology | “Please try to be as accurate as possible, and do not make mistakes.” | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-structure">6.2</a> |
| Everything into the context | The window is large, therefore the whole customer history goes in. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-assembling-context">6.3</a> |
| Optimizing on the evaluation set | The same 100 cases are used for improving and for proving. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-optimization">6.4</a> |
| Approval because of the total number | “The value is unchanged, therefore harmless.” | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-reviewing-prompts">6.5</a> |
| The schema as a questionnaire | Because it costs nothing, 35 fields are requested “in case we need them”. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-schemas-output">7.1</a> |
| Validation as an exception to be avoided | A test fails because a value is unknown. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-validation-repair">7.2</a> |
| The tool that can do everything. `run_query(sql)` is powerful, flexible and written in ten minutes | It hands over rights, rules, performance and protection against injection to a model. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools">7.3</a> |
| A server because it is modern | Three tools used by one application are moved behind a protocol. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers">7.4</a> |
| The version number as an alibi | The interface is called `v3`, and in it, meanings change every month, because “nobody has to change anything”. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-versioning-tool-contracts">7.5</a> |
| The loop with twenty tools and one sentence as control | “Only refund if the return has been checked.” | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-loop-code">8.1</a> |
| Storing at the end | The process writes its state when everything has succeeded. | <a href="../chapters/ch08-agent-runtime-design.md#sec-state-checkpoints">8.2</a> |
| One powerful identity for the agent | It may do everything that any customer could need, for every customer. | <a href="../chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions">8.3</a> |
| Repetition as the cure for everything | A framework repeats failed steps “automatically, for reliability”. | <a href="../chapters/ch08-agent-runtime-design.md#sec-retries-idempotency">8.4</a> |
| Raising the limit | Processes reach it, users complain, and it is doubled. | <a href="../chapters/ch08-agent-runtime-design.md#sec-budgets-termination">8.5</a> |
| Measuring in the office | The development machine stands near the data centre, the order has two items, and it is ten in the morning. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-latency-streaming">9.1</a> |
| Saving at the wrong end | The model is replaced by a cheaper one. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-cost-tactics">9.2</a> |
| The invisible fallback | The second model takes over silently, and everything looks fine. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-availability-fallback">9.3</a> |
| Neutrality as an end in itself | To be able to use any model, only what all of them have in common is used. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-modifiability-model-change">9.4</a> |
| Recording everything | Complete contexts and answers are stored, “for later analysis”. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-observability-in-code">9.5</a> |
| Testing the model instead of your own component | Forty tests examine whether the model can summarize, count and spell. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-test-pyramid-models">10.1</a> |
| The replacement that becomes a model | To make tests realistic, it searches for keywords and constructs answers. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-deterministic">10.2</a> |
| One number for everything | Correctness, tone, length and safety flow into a score of 87.4. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">10.3</a> |
| The gate in advisory mode | It runs, reports red and blocks nothing, “until it is stable”. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci">10.4</a> |
| Excluding flaky cases | A list called `skip_flaky` receives an entry each week. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-flakiness-cost-data">10.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Agentic Development Methods

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 11–15

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Delegation as the goal of development | Completion is regarded as a beginner’s stage and working overnight as mastery. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-three-modes">11.1</a> |
| Calling a task too small for a check | Small tasks are delegated without thinking, and large ones are considered carefully. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a> |
| The description as a novel | After bad experiences, tasks grow to three pages with every conceivable exception. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-sizing-framing">11.3</a> |
| Trust that grows with habit | After 20 good results, the 21st is only skimmed. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-supervising-agent">11.4</a> |
| The demonstration to the board | The prototype is presented, everybody is impressed, and somebody asks, “When can we have it?” | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-prototyping-throwaway">11.5</a> |
| The specification as an afterthought | The code exists, and an agent writes a specification from it, because the process demands one. | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-as-source">12.1</a> |
| Paper as progress | A tool creates a specification, a plan, a data model, research notes and a task list, together 60 pages for a filter in a list. | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-to-plan">12.2</a> |
| The specification that describes the solution | “A table `pickup_slots` with a foreign key is created.” | <a href="../chapters/ch12-specification-driven-development.md#sec-writing-specifications">12.3</a> |
| Synchronizing by machine in both directions | A tool changes the text when the code changes, so that both always agree. | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-code-aligned">12.4</a> |
| The method as a measure against distrust | After a failed project, everything must be specified and approved. | <a href="../chapters/ch12-specification-driven-development.md#sec-limits-of-method">12.5</a> |
| The file as a wish list | “Be careful, write maintainable code, think step by step, follow best practices.” | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a> |
| Writing separate documentation for agents | There is a folder for people and one for machines, and they say different things. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-documentation-agents">13.2</a> |
| Rebuilding the code for the current tool | Files are cut to 200 lines and enriched with summaries for machines, because a blog recommended it. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-codebase-structure">13.3</a> |
| Collecting skills | The team installs 60 of them, since they “cost nothing until they are needed”. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context">13.4</a> |
| The file that only grows | Adding needs one person, and deleting needs courage. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |
| Coverage as a goal | The rule demands 90%, and an agent delivers 90% overnight. | <a href="../chapters/ch14-verification-first-development.md#sec-tests-before-generation">14.1</a> |
| More loops instead of better signals | The agent may try 50 times with a check that says “failed”. | <a href="../chapters/ch14-verification-first-development.md#sec-feedback-loops">14.2</a> |
| Rules that are easy to measure instead of important ones | The pipeline demands a comment for each function and a maximum of 30 lines. | <a href="../chapters/ch14-verification-first-development.md#sec-fitness-functions-static">14.3</a> |
| The property that repeats the code | The test calculates the discount with the same formula as the function and compares. | <a href="../chapters/ch14-verification-first-development.md#sec-property-mutation">14.4</a> |
| The definition with 25 points | All are ticked, since otherwise the merge does not work. | <a href="../chapters/ch14-verification-first-development.md#sec-evidence-of-done">14.5</a> |
| Accelerating approval instead of reading | To clear the queue, one approval is considered enough where there used to be two, and reminders are sent after an hour. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-agent-speed">15.1</a> |
| Comments on taste | Reviewers name variables, move brackets and discuss comments, because this can be done without understanding. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-what-reviewers-check">15.2</a> |
| Approval by a machine as a second signature | The rule requires two reviewers, and one of them is now an agent. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-automated-review">15.3</a> |
| Taking a green scanner as proof of security | Scanners find patterns. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated">15.4</a> |
| Generated explanations as a substitute | A document describes each module, written by an agent, perfect and up to date. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension">15.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Guarding the Architecture

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 16–19

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| The confirmed favourite | The question is, “Why is the event-driven approach the best one for us?” | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-exploring-options">16.1</a> |
| Records on demand | Before the audit, an agent produces 40 decision records overnight, with dates from the past. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> |
| The atlas nobody asked for | Overnight, 120 pages of documentation are created, with a diagram for each class. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-diagrams-documentation">16.3</a> |
| The review by the machine as an approval | “The architecture agent has no objections” stands in the minutes. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews">16.4</a> |
| The decision by not contradicting | The agent recommends, the meeting nods, and the record is written. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decisions-stay-human">16.5</a> |
| Blaming the agent | “The AI is ruining our code.” | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-generated-code-erosion">17.1</a> |
| Forty rules at once | Everything that was ever in a guideline becomes a check. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| Bringing everything together | A tool reports 300 duplicates, and an agent builds a common function with eleven parameters from them. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-duplication-dead-code">17.3</a> |
| The board of green lights. 25 key figures for the architecture are calculated, and all are green because the limits were set accordingly | Nobody can say which one would turn red if something bad happened. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline">17.4</a> |
| The architect as a gatekeeper | Every plan passes over one desk. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guiding-agents-design">17.5</a> |
| The beautiful documentation of the old | Three months and 400 pages later, every function of the old system is described, but nothing has been replaced. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-understanding-legacy-code">18.1</a> |
| The net made from the new | An agent translates a function and then writes the tests for the translation. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-characterization-tests">18.2</a> |
| The number as a goal | “We have 90% migrated by Friday.” | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-batch-migrations">18.3</a> |
| The new system with the old weekend | After a year in parallel, there is a grand switch, with 60 people and pizza. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-incremental-replacement">18.4</a> |
| The rewrite in a month | A provider or an enthusiastic colleague shows the generated new system. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-legacy-economics-limits">18.5</a> |
| The sandbox with an open wall | The agent runs in a container, for safety. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a> |
| The approving click | The agent asks before each command, and that is meant to be the security. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials">19.2</a> |
| Sixty tools for everything | The catalogue is complete, and every agent gets everything. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-tools-internal-knowledge">19.3</a> |
| The register that nobody can use | Every new package takes three weeks. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-supply-chain-agents">19.4</a> |
| Surveillance of people under the label of observing agents | The dashboards show who starts how many runs and at what time. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Teams, Measurement and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Parallel out of impatience | As there is still budget, more agents are started on a task that is not progressing. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-agents-parallel">20.1</a> |
| The company as a simulation | Agents receive titles, hold meetings and write minutes. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-specialized-roles">20.2</a> |
| The great integration on Friday | All week, agents work on 25 branches. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-branches-merges-integration">20.3</a> |
| The productive night | In the morning, 60 pull requests are waiting, and the dashboard shows a record. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| Agents as a measure of ambition | “Each engineer orchestrates twenty agents” becomes the target for the year. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-practical-limits">20.5</a> |
| The figure that is there | The tool of the provider supplies “accepted suggestions: 31%” and “hours saved: 4,200”. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-what-to-measure">21.1</a> |
| The average over everything | The average lead time has improved. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics">21.2</a> |
| Satisfaction as proof of benefit | “92% would not like to do without it” is a reason to look closer and not a result. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-developer-experience">21.3</a> |
| Return on investment by multiplication | Hours saved according to a survey, times the hourly rate, times all engineers, times 220 days. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change">21.4</a> |
| Introducing a dashboard only to look | The dashboard is introduced for learning. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-misuse-metrics">21.5</a> |
| Reduce first, then learn | In expectation of the productivity, a third of the positions is cut. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a> |
| The expert for prompts as a profession | A position is created for somebody who formulates requests for everybody. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skills-needed">22.2</a> |
| The beginner as an operator | Junior people receive the agents, and experienced ones receive the reviews. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers">22.3</a> |
| The hero without a net | One person in the team “still understands how it works”. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skill-loss">22.4</a> |
| Only seniors now | “We hire only experienced people, and they work with agents.” | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-hiring-careers">22.5</a> |
| The roll-out by e-mail | On Monday, 320 engineers receive a licence and a link. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adoption-stages">23.1</a> |
| The centre of excellence | Eight people in a department know everything about AI and write guidelines for the others. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-pilots-communities">23.2</a> |
| The rule for all eternity | In the first month, somebody decides that agents may not touch any database scripts. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-evolving-policies">23.3</a> |
| The eternal test phase | Each new tool is tried out for two weeks by half of the team. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-tool-model-change">23.4</a> |
| The strategy based on a forecast | “In 18 months, agents will do everything, so we no longer invest in tests.” | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-emerging-directions">23.5</a> |



<a id="sec_e_11"></a>

## E.11 Using the Catalogue in Practice

**Choose by failure.** Take the last ten corrections of generated code, or the last five incidents. Look for the pattern that would have prevented each of them. Two or three will appear several times, and these are the ones to introduce.

**Prefer enforcement.** Many patterns say the same thing in different words. A condition is moved from a text to a place where it takes effect. If a pattern seems not to work, check whether it was introduced as a sentence.

**Introduce them one at a time.** Three new patterns in the same month cannot be evaluated. After six weeks, ask what has become better and what the pattern costs.

**Ask how it could be satisfied without its purpose.** Several failures of the reference scenario arose from good patterns that were followed to the letter (<a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-stopping-erosion">Section 17.6</a>). The question takes five minutes, and an agent likes to help with it.

**Remove what is no longer needed.** Some patterns compensate for weaknesses of today’s tools. Examine them after each larger change of model (<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_4">Section 23.4.4</a>). Those that make thinking and checking easier will remain.

**Extend it.** A team that keeps its own list with its own examples will use it. A list from a book is only the beginning.

---

← [Appendix D — AI Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
