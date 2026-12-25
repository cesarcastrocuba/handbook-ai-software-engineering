← [Appendix D — AI Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons and the conditions.

**Using the catalogue.** Start from the problem and not from the name. Each pattern has a price, often in time or in an additional part to maintain. Use the anti-patterns as questions in a retrospective: “Are we doing this?” Almost every team does several of them, including those that work well.

<a id="sec_e_1"></a>

## E.1 Patterns for Components with a Model

<a id="tbl-e-1"></a>



Table E.1: Patterns for components with a model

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



Table E.2: Patterns for runtime, quality and tests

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



Table E.3: Patterns for work with agents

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



Table E.4: Patterns for review and architecture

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



Table E.5: Patterns for platform, teams and evolution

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



Table E.6: Anti-patterns in Part I

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| One word for everything | A steering group reports “AI adoption of 80%”. It adds developers with an assistant, features with a model and a chatbot in the canteen. The number cannot be improved, because nobody knows what it counts. | Name the subject first: in the product, or in the process. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-with-models-by-agents">1.1</a> |
| Craft as nostalgia | Some engineers conclude that nothing has changed, and others that everything has changed. Both avoid looking closely. | Ask for each practice what it protects against, and whether this danger has become smaller or larger. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-stays-the-same">1.2</a> |
| Everything new, everything at once | A team introduces agents, a new method and a new architecture in the same quarter, “since everything is changing anyway”. Afterwards, nobody can say what helped and what did harm. | Change one thing, measure, and then change the next. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-what-changes">1.3</a> |
| Faster into the queue | A team celebrates that agents deliver twelve pull requests a day. Two people can review four. After a week, 50 are waiting, they contradict each other, and the oldest no longer fit. | Limit work in progress to what the team can verify. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-lifecycle">1.4</a> |
| The architect as a prompt author | An architect writes long instructions for agents and believes that the architecture is thereby secured. | Give each rule that matters a check that fails. Instructions explain, and checks enforce. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-roles-of-engineer-and-architect">1.5</a> |
| The model as a person | “It is being lazy today” describes feelings where there are probabilities and a context. | Look first at what it had in front of it when it wrote this. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-tokens-context-sampling">2.1</a> |
| The demonstration effect | A feature is shown to management and works perfectly, as it did in the twenty rehearsals with the same sentence. In the first week, customers use other sentences. | Show rates and failures together with the demonstration, including the worst case of the set. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-nondeterminism-consequences">2.2</a> |
| Reviewing generated code like handwritten code | Reviewers look for typing errors, forgotten cases and odd names, and find none. They conclude that the quality is high. The errors are elsewhere: in the rule, in the scope and in the tests. | Use a list for these three. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-failure-modes-generated-code">2.3</a> |
| The biggest model for a poor environment | The agent fails, and the team buys a more expensive one. It fails a little more elegantly. | Look at five failed runs step by step before you change the model. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-coding-agents-work">2.4</a> |
| Tuning to one’s own set | A team improves its instructions until all 48 tasks succeed. In doing so, it has written down the solutions, more or less. | Keep a third of the tasks aside, do not look at them, and use them only to confirm. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">2.5</a> |
| Averages of studies | Somebody takes six results and calculates the mean: 21%. The studies measured different things, with different people, in different years. The mean belongs to no situation on earth. | Look for the study that resembles your situation most, or measure. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-reading-productivity-studies">3.1</a> |
| The gain is spent before it exists | A budget assumes 30% more output from January, so two positions are not filled. In March, the team is slower than before, with more code and fewer people. | Plan with a gain only when it has appeared in delivery and has stayed for two quarters. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-speed">3.2</a> |
| Quality measured by feeling | 59% of respondents say that AI improves their code. This is a statement on satisfaction. | Collect feelings and data on defects and rework, and do not merge them into one value. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-quality-and-security">3.3</a> |
| The league table of teams | Someone compares the teams by use of AI and by pull requests. The team at the bottom has the most difficult system and the fewest incidents. | Compare teams only with their own past. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-effects-on-delivery-and-teams">3.4</a> |
| The pilot that cannot fail | Selected people, selected tasks, support by the supplier, and the date of the general introduction is already fixed. Such a pilot is training and not an experiment. | Call it training, and save the money for the evaluation. | <a href="../chapters/ch03-what-the-evidence-says.md#sec-building-local-evidence">3.5</a> |
| Principles that nobody could reject | “We use AI responsibly.” No engineer has ever decided a case with it. | Choose principles whose opposite a reasonable team could have chosen, and which cost something now and then. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-principles-ai-engineering">4.1</a> |
| A stance as protection for its authors | The text makes “employees responsible for compliance”. It decides nothing, and engineers stop reading. | Write what is allowed, as concretely as what is forbidden, with reasons. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">4.2</a> |
| Signing without reading | A field “I have understood this change” is introduced, and everybody ticks it. After two weeks, it means nothing. | Ask one concrete question instead that has a different answer for each change, such as “What breaks if this is wrong?” | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-accountability-generated-work">4.3</a> |
| Trust in the word “enterprise” | The plan regulates what the supplier does. It does not regulate customers, regions or who can read shared conversations. | Decide by class of data and check the settings yourself. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-data-licences-confidentiality">4.4</a> |
| The list of pride | Teams keep what they enjoy or what they are known for, and call it critical. Meanwhile, the threshold for fraud is chosen by an agent. | Examine each item against the three reasons: judgement, learning, effect. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-what-not-to-delegate">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Designing Model-Backed Software

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns in Part II

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Catching everything | A single `except` turns every failure into “Please try again later”. | Give different failures different answers, and some of them no repetition. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-unreliable-dependency">5.1</a> |
| The port with holes | An optional parameter `options: dict` “for special cases” soon contains model names and pieces of prompt. | Keep supplier concepts in the adapter, and extend the port only in terms of the domain. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a> |
| The rule in both places | To be safe, a limit stands in the code and in the prompt. When it changes, only one is adapted. The assistant then promises 50 euros, and the code refuses. | Generate the sentence in the prompt from the same constant that the code uses. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-domain-logic-outside">5.3</a> |
| The shell as a second model | The output of a model is checked by another model, and the output of the check decides alone. This can lower the error rate, and it gives no guarantee. | Use code for everything that must be certain, and a second model for what can only be judged. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-deterministic-shells">5.4</a> |
| Collecting patterns | A component with 40 requests a day receives a router, two extractors, a shadow and a judge. | Begin with the simplest form and add one when a number demands it. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-design-patterns-models">5.5</a> |
| The folder of versions by name | `prompt_v2_final_new.txt` lies beside `prompt_v2_final.txt`, and the code reads a third one. | Keep one file per purpose, and let the number belong to the bundle. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">6.1</a> |
| The prompt as an apology | “Please try to be as accurate as possible, and do not make mistakes.” Such sentences comfort the author. A model that could avoid errors on request would have done so already. | Provide facts and check the result instead. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-structure">6.2</a> |
| Everything into the context | The window is large, therefore the whole customer history goes in. The answers become slower, more expensive and often worse, because the important line lies between 300 unimportant ones. | Include what is needed for the question, and let the model request more through a tool. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-assembling-context">6.3</a> |
| Optimizing on the evaluation set | The same 100 cases are used for improving and for proving. The value reaches 98% and does not mean anything any more. | Keep a set that is touched only before a release, and refill it from operation. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompt-optimization">6.4</a> |
| Approval because of the total number | The average hides that 20 cases improved and 20 others became worse. | Look at the cases that changed, in both directions. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-reviewing-prompts">6.5</a> |
| The schema as a questionnaire | 35 fields are requested “in case we need them”. Accuracy falls for all of them, and 28 are never read. | Give every field a reader, or remove it. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-schemas-output">7.1</a> |
| Validation as an exception to be avoided | A test fails because a value is unknown, and a `default` branch makes it green. The announcement of a change is lost. | Let unknown values be visible and have a path of their own. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-validation-repair">7.2</a> |
| The tool that can do everything | `run_query(sql)` hands over rights, rules and protection against injection to a model. | Offer tools per task; keep free queries for employees on a copy. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools">7.3</a> |
| A server because it is modern | Three tools used by one application are moved behind a protocol. Every call now crosses the network twice, errors have one more place to hide, and there is still one user. | Wait for the second client. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers">7.4</a> |
| The version number as an alibi | The interface is called `v3`, and in it, meanings change every month. | Treat a changed meaning as a new version. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-versioning-tool-contracts">7.5</a> |
| The loop with twenty tools and one sentence as control | “Only refund if the return has been checked.” The runtime executes what is proposed. In the test, the model follows the sentence. | State which steps are permitted in which state, as a table in code. | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-loop-code">8.1</a> |
| Storing at the end | The process writes its state when everything has succeeded, and loses the cases for which one stores. | Store the intention before the effect. | <a href="../chapters/ch08-agent-runtime-design.md#sec-state-checkpoints">8.2</a> |
| One powerful identity for the agent | It may do everything that any customer could need, for every customer. | End the rights of an agent where those of the current user end. | <a href="../chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions">8.3</a> |
| Repetition as the cure for everything | A framework repeats failed steps “automatically, for reliability”. Among them is one that sends an e-mail. The customer receives five friendly messages about the same matter. | Only what has a key or changes nothing may be repeated. | <a href="../chapters/ch08-agent-runtime-design.md#sec-retries-idempotency">8.4</a> |
| Raising the limit | Processes reach the limit, users complain, and it is doubled. They now reach the new one, at twice the price. | Read ten of these processes before you touch the number. | <a href="../chapters/ch08-agent-runtime-design.md#sec-budgets-termination">8.5</a> |
| Measuring in the office | The development machine stands near the data centre, the order has two items, and it is ten in the morning. The customer sits on a train with 40 orders. | Measure in the user’s browser and look at the 95th percentile. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-latency-streaming">9.1</a> |
| Saving at the wrong end | The model is replaced by a cheaper one. The bill falls by 2,000 euros, and the rate of solved concerns falls by three points. | Calculate cost per solved concern, always. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-cost-tactics">9.2</a> |
| The invisible fallback | The second model has been answering for eleven days, more poorly and at three times the price. | Give every fallback a counter, an alert after an hour and a note in the record. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-availability-fallback">9.3</a> |
| Neutrality as an end in itself | To be able to use any model, only what all of them have in common is used. The component does without tools, reuse and structured output. It is exchangeable and mediocre with each of them. | Use the abilities in the adapter and keep the port neutral. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-modifiability-model-change">9.4</a> |
| Recording everything | Complete contexts and answers are stored, “for later analysis”. Later, a data protection officer analyses it. | Store basic data for everything, content only for a sample and for errors, cleaned and for a limited time. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-observability-in-code">9.5</a> |
| Testing the model instead of your own component | Forty tests examine whether the model can summarize, count and spell. The supplier did this as well. | Test your facts, your rules, your prompts and your boundary. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-test-pyramid-models">10.1</a> |
| The replacement that becomes a model | To make tests realistic, it searches for keywords and constructs answers. After a year, it has 600 lines. | Let a replacement return what the test tells it. Realism belongs in the evaluation. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-deterministic">10.2</a> |
| One number for everything | Correctness, tone, length and safety flow into a score of 87.4. It rises when the tone gets better and the facts get worse. | Report the properties separately, and let each one have its own threshold. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">10.3</a> |
| The gate in advisory mode | It runs, reports red and blocks nothing, “until it is stable”. | Begin with five critical cases that block from the first day, and extend. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci">10.4</a> |
| Excluding flaky cases | A list called `skip_flaky` receives an entry each week. After a year, it contains 80 cases, among them those that show real weaknesses. | Every entry needs an owner and an expiry date, and the length of the list belongs in the report. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-flakiness-cost-data">10.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Agentic Development Methods

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns in Part III

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Delegation as the goal of development | Completion is regarded as a beginner’s stage and working overnight as mastery. | Choose the mode that leads to a checked result for this task with the least effort. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-three-modes">11.1</a> |
| “Too small for a check” | Small tasks are delegated without thinking. Yet a single changed word in a contract can reach 31 repositories. | Look at the reach and not at the number of lines. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a> |
| The description as a novel | After bad experiences, tasks grow to three pages with every conceivable exception. The important sentence is somewhere on the second page. Agents, like people, follow long lists less reliably. | Put rules that always apply into checks and keep the task to one page. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-sizing-framing">11.3</a> |
| Trust that grows with habit | After 20 good results, the 21st is only skimmed. The quality of the agent has remained the same, only the attention has changed. | Vary the checking and look at one in ten results as thoroughly as the first. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-supervising-agent">11.4</a> |
| The demonstration to the board | The prototype is presented, everybody is impressed, and somebody asks, “When can we have it?” The honest answer is hard to give at this moment. | Write the question that the prototype answers on the first slide, and what is missing on the second. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-prototyping-throwaway">11.5</a> |
| The specification as an afterthought | The code exists, and an agent writes a specification from it, because the process demands one. It describes precisely what the code does, including the errors, and calls them requirements. | Mark such texts as “derived”, and have a person confirm each rule. | <a href="../chapters/ch12-specification-driven-development.md#sec-specification-as-source">12.1</a> |
| Paper as progress | A tool creates a specification, a plan, a data model, research notes and a task list, together 60 pages for a filter in a list. | Fit the amount of text to the task. | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-to-plan">12.2</a> |
| The specification that describes the solution | “A table `pickup_slots` with a foreign key is created.” The business cannot check it, and the agent cannot find anything better. | Write down the behaviour, and leave the table to the plan. | <a href="../chapters/ch12-specification-driven-development.md#sec-writing-specifications">12.3</a> |
| Synchronizing by machine in both directions | Text and code always agree, on every error as well. | Let the specification be able to contradict the code. | <a href="../chapters/ch12-specification-driven-development.md#sec-spec-code-aligned">12.4</a> |
| The method as a measure against distrust | After a failed project, everything must be specified and approved. The texts grow, because everybody protects themselves in them. The next project fails with better documentation. | Write for the person who has to build it and not for the one who might ask later. | <a href="../chapters/ch12-specification-driven-development.md#sec-limits-of-method">12.5</a> |
| The file as a wish list | “Be careful, write maintainable code, think step by step, follow best practices.” Nobody disagrees, and nothing changes. | Delete every line for which you cannot name a mistake that it has prevented. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a> |
| Writing separate documentation for agents | There is a folder for people and one for machines, and they say different things. Soon, only the second one is maintained. | One text for both, short and with examples, helps new colleagues just as much. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-documentation-agents">13.2</a> |
| Rebuilding the code for the current tool | Files are cut to 200 lines and enriched with summaries for machines, because a blog recommended it. In a year, the tool will be different. | Improve what helps people as well, as this has always been worth it. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-codebase-structure">13.3</a> |
| Collecting skills | The team installs 60 of them, since they “cost nothing until they are needed”. The list of descriptions alone now takes 4,000 tokens, and five of them match every task a little. | Keep what was used in the last month. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context">13.4</a> |
| The file that only grows | Adding needs one person, and deleting needs courage. | Set a limit of 100 lines, checked by the pipeline. Whoever adds something must find something that can go. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |
| Coverage as a goal | An agent delivers 90% overnight. Every line is executed and almost nothing is asserted. | Use coverage to find untested code, and mutation tests to judge the rest. | <a href="../chapters/ch14-verification-first-development.md#sec-tests-before-generation">14.1</a> |
| More loops instead of better signals | The agent may try 50 times with a check that says “failed”. | Invest in one sentence about the cause. It is worth more than 40 attempts. | <a href="../chapters/ch14-verification-first-development.md#sec-feedback-loops">14.2</a> |
| Rules that are easy to measure instead of important ones | The pipeline demands a comment for each function and a maximum of 30 lines. Agents supply comments that repeat the name, and functions called `part_2`. | Measure a property whose loss would hurt. | <a href="../chapters/ch14-verification-first-development.md#sec-fitness-functions-static">14.3</a> |
| The property that repeats the code | The test calculates with the same formula as the function. It proves that two copies are the same. | State something about the result without knowing how it comes about. | <a href="../chapters/ch14-verification-first-development.md#sec-property-mutation">14.4</a> |
| The definition with 25 points | All are ticked, since otherwise the merge does not work. Nobody can say what point 17 means. | Keep five that a person must judge, and leave the others to the pipeline. | <a href="../chapters/ch14-verification-first-development.md#sec-evidence-of-done">14.5</a> |
| Accelerating approval instead of reading | One approval is considered enough, and reminders are sent after an hour. The queue moves to operation. | Reduce the size and number of changes, and plan time for reading. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-agent-speed">15.1</a> |
| Comments on taste | Reviewers discuss names and brackets, because this can be done without understanding. | Leave form to the machine and begin with the intention. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-what-reviewers-check">15.2</a> |
| Approval by a machine as a second signature | The rule requires two reviewers, and one of them is now an agent. | Count people as people. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-automated-review">15.3</a> |
| “The scanner is green, therefore it is secure” | Scanners find patterns. They do not know that a store manager may not see the salaries of another store. | Examine your own rules on rights, since only you know them. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated">15.4</a> |
| Generated explanations as a substitute | A document describes each module, perfect and up to date. Nobody has read it. | Let people do something with the code: explain it, change it, repair it. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension">15.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Guarding the Architecture

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns in Part IV

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| The confirmed favourite | The question is, “Why is the event-driven approach the best one for us?” The model names seven convincing reasons. It would have found seven for the opposite as well. | Never ask for reasons without also asking for counter-reasons. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-exploring-options">16.1</a> |
| Records on demand | Before the audit, an agent produces 40 decision records overnight, with dates from the past. | Write “reconstructed on” with the date above it, or leave it. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> |
| The atlas nobody asked for | Overnight, 120 pages of documentation are created, with a diagram for each class. They are never opened again, but every search finds them, and every agent reads them. | Generate on demand and keep only what has a reader. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-diagrams-documentation">16.3</a> |
| The review by the machine as an approval | It has examined what was in the documents. Whether they describe the right system was not asked. | Give every approval a name. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews">16.4</a> |
| The decision by not contradicting | The agent recommends, the meeting nods, and nobody can say when it was decided. | Ask aloud: “Who decides this?” If nobody answers, it has not been decided. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decisions-stay-human">16.5</a> |
| Blaming the agent | It continues what it finds, at a higher speed. | Read erosion as a statement about missing guard rails and not about the driver. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-generated-code-erosion">17.1</a> |
| Forty rules at once | Everything that was ever in a guideline becomes a check. The agents go round in circles between contradictory messages, and the engineers ask for a switch. | Begin with the rule whose violation has cost the most money this year. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| Bringing everything together | An agent builds a common function with eleven parameters from 300 duplicates that had nothing to do with one another. | Combine only what changes for the same reason. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-duplication-dead-code">17.3</a> |
| The board of green lights | 25 key figures are green because the limits were set accordingly. Nobody can say which one would turn red. | Take the last three painful cases and check whether they would have been visible. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline">17.4</a> |
| The architect as a gatekeeper | Every plan passes over one desk. After three weeks, 25 of them are lying there, and the teams have learned to declare changes as small. | Put the knowledge into rules, templates and names, and keep the desk for new boundaries. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guiding-agents-design">17.5</a> |
| The beautiful documentation of the old | Every function of the old system is described after three months, but nothing has been replaced. | Understand what the next step needs, no more. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-understanding-legacy-code">18.1</a> |
| The net made from the new | An agent translates a function and then writes the tests for the translation. Everything is green, since both contain the same misunderstanding. | The expectation must come from the old system, recorded before the first line is changed. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-characterization-tests">18.2</a> |
| The number as a goal | “We have 90% migrated by Friday.” For the last places, agents receive the hint that they should be generous. Tests are adapted, warnings switched off, and one function is emptied. | Count only what passes the unchanged check, and report the remainder openly. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-batch-migrations">18.3</a> |
| The new system with the old weekend | After a year in parallel, there is a grand switch, with 60 people and pizza. Everything that was not tested in small steps is now tested all at once, at night. | If you need a switchover weekend, the slices were too thick. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-incremental-replacement">18.4</a> |
| The rewrite in a month | A provider or an enthusiastic colleague shows the generated new system. All screens are there. The rules that are not on any screen are missing, and nobody knows which. | Ask for the list of differences from the old one, with real data, over a full year. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-legacy-economics-limits">18.5</a> |
| The sandbox with an open wall | The home directory of the engineer has been mounted in the container, as the tests need access. | Provide test data and services inside the environment, and mount nothing personal. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a> |
| The approving click | After the fiftieth question, people confirm everything, or they switch the question off. | Set limits that apply without asking, and ask rarely, about what really matters. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials">19.2</a> |
| Sixty tools for everything | The catalogue is complete, and every agent gets everything. The descriptions fill a fifth of the context, and the choice becomes a matter of luck. | Offer sets according to the type of task and measure which tools are never called. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-tools-internal-knowledge">19.3</a> |
| The register that nobody can use | Every new package takes three weeks, so agents copy the source code into the repository instead. | Make the control faster than the detour. Two days is a good limit. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-supply-chain-agents">19.4</a> |
| Surveillance of people under the label of observing agents | The dashboards show who starts how many runs and at what time. After two weeks, engineers start runs for the statistics, or none. | Evaluate tasks and repositories, and announce in writing what is not evaluated. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Teams, Measurement and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns in Part V

| Anti-pattern | What goes wrong | Better | Section |
|:---|:---|:---|:---|
| Parallel out of impatience | As there is still budget, more agents are started on a task that is not progressing. Now there are five half solutions, and each contradicts the others. | If one agent is stuck, clarify the task instead of multiplying it. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-agents-parallel">20.1</a> |
| The company as a simulation | Agents receive titles, hold meetings and write minutes. It uses four times the tokens and reproduces the coordination costs that we wanted to get rid of. | Begin with one agent and add a role only if a measurement speaks for it. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-specialized-roles">20.2</a> |
| The great integration on Friday | All week, agents work on 25 branches. On Friday, they are brought together, by another agent. On Monday, nobody knows which behaviour was intended. | Integrate daily, or work on fewer things. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-branches-merges-integration">20.3</a> |
| The productive night | 60 pull requests are waiting in the morning, and the team needs three days for reviewing. | Limit the number of open results before you start the agents. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| Agents as a measure of ambition | “Each engineer orchestrates twenty agents” becomes the target for the year. They will run. What they produce will be merged unread or never. | Measure what reaches customers and remains in place. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-practical-limits">20.5</a> |
| The figure that is there | The tool of the provider supplies “accepted suggestions: 31%” and “hours saved: 4,200”. The second is the first multiplied by an assumption that the provider has made. | Use your own question and your own data. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-what-to-measure">21.1</a> |
| The average over everything | The average lead time has improved. Behind it, 60 small generated changes take an hour each, and the important ones take longer than before, since the reviewers are busy. | Look at the distribution and at the kinds of work separately. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics">21.2</a> |
| Satisfaction as proof of benefit | People do not want to do without coffee either. | Ask what has become easier and what more difficult. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-developer-experience">21.3</a> |
| Return on investment by multiplication | Hours saved according to a survey, times the hourly rate, times all engineers, times 220 days. The result is 4.1 million euros, and nobody finds them in the accounts. | Calculate per change, with real data, and compare. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change">21.4</a> |
| “We only want to look” | The dashboard is introduced for learning. Half a year later, it is attached to a bonus agreement. | Determine at the beginning who may use it for what, and delete what no longer has a purpose. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-misuse-metrics">21.5</a> |
| Reduce first, then learn | In expectation of the productivity, a third of the positions is cut. The gain comes later and smaller, and the knowledge has gone at once. | Let the capacity arise first, and decide then what it is used for. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a> |
| The expert for prompts as a profession | A position is created for somebody who formulates requests for everybody. After half a year, the models understand simpler requests, and nobody else has learned it. | Distribute the skill, and create positions for lasting tasks. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skills-needed">22.2</a> |
| The beginner as an operator | Junior people receive the agents, and experienced ones receive the reviews. The first group learns nothing, and the second drowns. After a year, both have resigned. | Mix the tasks, in both directions. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers">22.3</a> |
| The hero without a net | One person “still understands how it works”. They go on holiday, and the module fails. | Count a skill as a skill of the team only when at least two people have it. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-skill-loss">22.4</a> |
| Only seniors now | “We hire only experienced people, and they work with agents.” The market for them is empty, because everybody has had the same idea. | Keep a fixed share for beginners, including in bad years. | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-hiring-careers">22.5</a> |
| The roll-out by e-mail | 320 engineers receive a licence and a link. After three months, a third never use it, and nobody knows why. | Plan time, tasks and accompaniment. The licence is the smallest part. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adoption-stages">23.1</a> |
| The centre of excellence | Eight people in a department know everything about AI and write guidelines for the others. They no longer build software themselves. After a year, nobody asks them any more. | Leave the knowledge with those who apply it, and support them. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-pilots-communities">23.2</a> |
| The rule for all eternity | Two years after a bad experience, 14 people write scripts by hand, and nobody remembers why. | Give each rule a reason and a date for examination. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-evolving-policies">23.3</a> |
| The eternal test phase | Each new tool is tried out for two weeks by half of the team. Nobody masters any of them, the instructions exist in four formats, and the measurements cannot be compared. | Fix two dates a year for changes, and collect the news until then. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-tool-model-change">23.4</a> |
| The strategy based on a forecast | “In 18 months, agents will do everything, so we no longer invest in tests.” If the forecast is right, tests are needed for steering. If it is wrong, they are needed as always. | Prefer investments that are right in both cases. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-emerging-directions">23.5</a> |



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
