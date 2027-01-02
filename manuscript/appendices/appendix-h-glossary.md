← [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

Terms are listed alphabetically, followed by the acronyms. The last column points to the section that defines or discusses each term. General terms of software architecture, such as cohesion or event, are explained in the *Software Architecture Handbook*. Terms for the design of AI systems, such as retrieval or guardrail, belong to the *AI Systems Architecture Handbook*. Terms of enterprise practice, such as mandate or risk tier, belong to the *Enterprise AI Governance Handbook*.

The definitions describe how this book uses a term. Suppliers often use the same words differently, above all for agents, harnesses and skills. Ask for the meaning before you compare tools.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms used in this handbook

| Term | Meaning | Defined in |
|:---|:---|:---|
| Adapter | The component that translates between a port and one supplier or technology. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_2_2">5.2.2</a> |
| Agent Client Protocol | An open standard that connects coding agents of different providers with editors. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_2_6">20.2.6</a> |
| Agent identity | A technical identity of an agent, separate from the person who commissioned the run. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_1">19.2.1</a> |
| Agent in operation | An agent that examines disturbances of running software and proposes or carries out a remedy within limits. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_6">20.4.6</a> |
| Agent in the pipeline | An agent that runs as a step of continuous integration and proposes, while checks can block and the merge follows the class of risk. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_6">20.3.6</a> |
| Agent runtime | A tool that keeps agent sessions running on a server, restores them and shows whether each agent is working, blocked or idle. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_1_6">20.1.6</a> |
| AGENTS.md | An open format for a file with instructions for coding agents in a repository. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a> |
| Amplifier | The finding that AI strengthens existing strengths and weaknesses of an organization. | <a href="../chapters/ch03-what-the-evidence-says.md#sec_3_4_2">3.4.2</a> |
| Answerability | The duty of a person to explain a change and to bear its consequences. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec_4_1_1">4.1.1</a> |
| Assumption list | The statements an agent has added where its task was silent, handed in for approval. | <a href="../chapters/ch12-specification-driven-development.md#sec-specifying-click-collect">12.6</a> |
| Automation bias | The tendency to follow a proposal of a machine without examining it. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_3_5">15.3.5</a>, <a href="../chapters/ch22-teams-skills-and-careers.md#sec_22_4_1">22.4.1</a> |
| Background agent | An agent that starts by schedule or event and works without a waiting person. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_1_4">11.1.4</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| Baseline | The state before a change, measured in the same way as the state after it. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_1_3">21.1.3</a> |
| Benchmark contamination | The presence of the tasks of a benchmark in the training data of a model. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_5_2">2.5.2</a> |
| Broker for credentials | An intermediary that adds a credential to a request, so that the agent never sees it. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_3">19.2.3</a> |
| Bundle | Prompt, model version, parameters, schema and tools that are versioned and released together. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_1_2">6.1.2</a> |
| Characterization | Recording what a system does today, right or wrong, as an expectation for changes. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_2_1">18.2.1</a> |
| Checkpoint | The stored state of a process from which it can continue after an interruption. | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_2_2">8.2.2</a> |
| Circuit breaker | A switch that stops calls to a failing dependency for a while. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_3">9.3.3</a> |
| Class of effect | The division of tools into reading, changing and irreversible ones. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_3_4">7.3.4</a> |
| Class of risk | The division of code changes by possible damage, with matching proof and attention. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_4">15.1.4</a> |
| Coding agent | A program that reads and changes code, runs commands and uses the results in a loop. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_4_1">2.4.1</a> |
| Cognitive debt | The gap between the code of a team and what its members understand of it. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_5_2">15.5.2</a> |
| Common deadline | One point in time for a whole operation, passed on through all layers. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_1">9.3.1</a> |
| Compensation | An opposite action that reverses a completed step. | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_4_4">8.4.4</a> |
| Completion (mode) | Working with suggestions that a person accepts or rejects while writing. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_1_1">11.1.1</a> |
| Context | Everything a model receives for one call. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_1_2">2.1.2</a> |
| Context builder | Code that assembles the context from typed facts, within a budget. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_3_1">6.3.1</a> |
| Context engineering for a codebase | The care for what agents find, read and are told in a repository. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> |
| Contract test | A test that checks whether both sides of an interface have the same understanding. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_5_3">7.5.3</a> |
| Cost per lasting change | All costs of development in a period, divided by the changes that are still in place later. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change">21.4</a> |
| Counterpart | A second figure that gets worse when the first is improved at its expense. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_1_4">21.1.4</a> |
| CRAP score | A measure of a function that combines its complexity with its coverage by tests. | <a href="../chapters/ch14-verification-first-development.md#sec_14_3_6">14.3.6</a> |
| Critical case | An evaluation case of which a single failure blocks the release. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_4_2">10.4.2</a> |
| Definition of done | The conditions under which a change counts as complete, for people and agents alike. | <a href="../chapters/ch14-verification-first-development.md#sec_14_5_1">14.5.1</a> |
| Delegation (mode) | Handing over a complete task whose result is checked afterwards. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_1_3">11.1.3</a> |
| Dependency graph | The directed picture of which component uses which, and the basis for the order of changes. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_4">20.3.4</a> |
| Deterministic shell | Ordinary code around a model that prepares its input and checks its output. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-deterministic-shells">5.4</a> |
| Documentation drift | Code that has changed while the text describing it has not. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_3_6">16.3.6</a> |
| Drift between text and code | A specification or instruction that no longer describes what the code does. | <a href="../chapters/ch12-specification-driven-development.md#sec_12_4_3">12.4.3</a> |
| Erosion | The gradual loss of a structure through individually sensible changes. | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-generated-code-erosion">17.1</a> |
| Essential complexity | The difficulty that lies in the problem itself and that no tool removes. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec_1_2_1">1.2.1</a> |
| Evaluation | The measurement of the behaviour of a model-backed component with cases and rates. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">10.3</a> |
| Evaluation gate | A rule in the pipeline that blocks a change when evaluation results fall below thresholds. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_4_2">10.4.2</a> |
| Facade | A layer in front of an old system behind which parts can be replaced. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_4_1">18.4.1</a> |
| Failing closed | Refusing the operation when a protection is not available. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Architecture fitness function | An automated check of an architectural property. | <a href="../chapters/ch14-verification-first-development.md#sec_14_3_1">14.3.1</a> |
| Flaky test | A test with changing results for the same code. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_5_1">10.5.1</a> |
| Formal verification | A mathematical proof, checked by a machine, that code fulfils a formal specification for all inputs. | <a href="../chapters/ch14-verification-first-development.md#sec_14_4_7">14.4.7</a> |
| Fuzzing | Feeding a program with many unexpected and broken inputs to find crashes and violated limits. | <a href="../chapters/ch14-verification-first-development.md#sec_14_4_6">14.4.6</a> |
| Goal (for an agent) | A condition with evidence and limits, towards which an agent continues to work without a prompt for each round. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_7">20.4.7</a> |
| Goodhart’s law | A measure that becomes a target ceases to be a good measure. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_5_1">21.5.1</a> |
| Grounding | The comparison of statements in an output with the data on which they should rest. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_4">7.2.4</a> |
| Harness | Everything around a model that turns it into a working agent, such as loop, tools, context and checks. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_5_3">2.5.3</a> |
| Hidden cases | Expectations that are applied to the result and not shown to the author. | <a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">14.6</a> |
| Hook | A program that runs at a fixed event in the work of an agent and can refuse the step. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_4_6">13.4.6</a> |
| Idempotency key | An identifier by which a receiver recognizes the repetition of the same action. | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_4_2">8.4.2</a> |
| Indirect prompt injection | Instructions for a model that are hidden in content it reads. | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_4_5">15.4.5</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_4_3">19.4.3</a> |
| Model judge | A model that evaluates outputs by stated criteria. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_3_3">10.3.3</a> |
| Lead time | The time from the commissioning of a change until it is in use. DORA measures a shorter part, from commit to production. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics">21.2</a> |
| Loop (scheduled) | The repetition of a task at an interval until it is stopped or expires. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_7">20.4.7</a> |
| Merge queue | A mechanism that tests changes in the order and combination in which they will be merged. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_2">20.3.2</a> |
| Metamodel | The elements of a practice and the relations between them. | <a href="appendix-c-reference-models-and-viewpoints.md#sec_c_1">C.1</a> |
| Metric gate | A check that stops a change when a measured property of the code crosses an agreed limit. | <a href="../chapters/ch14-verification-first-development.md#sec_14_3_6">14.3.6</a> |
| Micro virtual machine | A small virtual machine with its own kernel that starts in a fraction of a second; used to isolate single agent runs. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_1_1">19.1.1</a> |
| Mode of work | The way in which a person and an agent share a task. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-three-modes">11.1</a> |
| Model-backed component | A component whose behaviour depends partly on a model. | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec_1_1_1">1.1.1</a>, <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a> |
| Mutation testing | Introducing small errors into code to see whether the tests notice them. | <a href="../chapters/ch14-verification-first-development.md#sec_14_4_3">14.4.3</a> |
| Orchestrator | A main agent that divides a task and combines the results of others. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_2_2">20.2.2</a> |
| Package hallucination | A dependency that a model invents and that an attacker may register. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_3_5">2.3.5</a>, <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_4_2">15.4.2</a> |
| Parallel comparison | Shadow operation during a replacement: old and new run side by side, and their results are compared. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_5_4">5.5.4</a>, <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_2_5">18.2.5</a> |
| Pinned version | An exact version of a model or tool that changes only by a deliberate decision. | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_4_2">9.4.2</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_1">23.4.1</a> |
| Plugin | A package that installs several extensions of a coding agent together, with a version. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_4_6">13.4.6</a> |
| Port | An interface in the language of the domain, behind which a supplier or technology can be exchanged. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_2_1">5.2.1</a> |
| Prompt | The instructions and materials that are given to a model in text. | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-context-artifacts">6</a> |
| Property-based testing | Testing general statements with many generated inputs. | <a href="../chapters/ch14-verification-first-development.md#sec_14_4_1">14.4.1</a> |
| Provenance of claims | The marking of a statement as measured, taken from a source or assumed. | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_2_2">16.2.2</a> |
| Reasoning | Intermediate text that a model produces before its answer. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_1_5">2.1.5</a> |
| Replacement for a model | A simple object in tests that returns prepared answers and failures. | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_2_1">10.2.1</a> |
| Rework | The share of code that is changed again shortly after it was written. | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_2_4">21.2.4</a> |
| Risk score of a change | An estimate of the probability that a change will cause an incident, used to choose its path. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_7">20.3.7</a> |
| Run | One execution of an agent for one task, with its own environment and record. | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_5_1">19.5.1</a> |
| Runtime of an agent | The code that runs the loop, stores the state and enforces limits. | <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-loop-code">8.1</a> |
| Sampling | The random choice of the next token according to calculated probabilities. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_1_3">2.1.3</a> |
| Sandbox | An isolated environment that limits what executed code can reach. | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_3_2">8.3.2</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_1_1">19.1.1</a> |
| Shadow operation | A new version that receives real inputs without its output taking effect. | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_5_4">5.5.4</a> |
| Skill | A described procedure that an agent loads when a task requires it. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-skills-reusable-context">13.4</a> |
| Slice | One use of an old system that is completely replaced and switched over. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_4_2">18.4.2</a> |
| Software factory | A system that runs coding agents on a team’s queue of work, from item to pull request, with human approval of plan and merge. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_8">20.4.8</a> |
| Spec-anchored | A level at which the specification stays in the repository and is changed together with the code. | <a href="../chapters/ch12-specification-driven-development.md#sec_12_1_3">12.1.3</a> |
| Spec-as-source | A level at which people edit only the specification and the code is generated from it. | <a href="../chapters/ch12-specification-driven-development.md#sec_12_1_4">12.1.4</a> |
| Spec-first | A level at which a specification is written before a task and serves only this task. | <a href="../chapters/ch12-specification-driven-development.md#sec_12_1_2">12.1.2</a> |
| Specification | A description of intended behaviour that can be violated by an implementation. | <a href="../chapters/ch12-specification-driven-development.md#sec_12_1_1">12.1.1</a> |
| Stage of adoption | One of four stages, from assistants for individuals to parallel and scheduled agents. | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_1_1">23.1.1</a> |
| Stance | A short set of rules, with reasons, by which engineers use AI. | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">4.2</a> |
| Stopping point | A situation, named in the task, in which an agent returns with a question. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_3_3">11.3.3</a> |
| Structured output | An output of a model in a form that is defined by a schema. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_1_1">7.1.1</a> |
| Temporary line | An instruction with a date and a condition for its removal. | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-agents-md-works">13.6</a> |
| Time horizon | The length of tasks, in human time, that a model solves with a stated probability. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">2.5</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_5_1">23.5.1</a> |
| Token | The unit of text in which models read, write and are billed. | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec_2_1_1">2.1.1</a> |
| Tool | A function that a model can propose and that code executes. | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools">7.3</a> |
| Unreached branch | A part of old code that no recording has used, treated as “not yet seen”. | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_2_3">18.2.3</a>, <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-migrating-pricing-module">18.6</a> |
| Verification-first development | Deciding how a result will be proved before it is created. | <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| Vibe coding | Creating software by description without reading the code. | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_5_2">11.5.2</a> |
| Wave | A group of teams or repositories that changes at the same time, after conditions are met. | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">20.6</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-twelve-month-plan">23.6</a> |



<!-- /library -->

<a id="sec_h_2"></a>

## H.2 Acronyms

<!-- library:glossary acronyms -->

<a id="tbl-h-2"></a>



Table H.2: Acronyms used in this handbook

| Acronym | Meaning | See |
|:---|:---|:---|
| ADR | Architecture decision record | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> |
| API | Application programming interface | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_3_1">7.3.1</a> |
| ASVS | Application Security Verification Standard | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_8">15.8</a> |
| CI | Continuous integration | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-ci">10.4</a> |
| DORA | A research programme on software delivery at Google Cloud | <a href="../chapters/ch03-what-the-evidence-says.md#sec_3_4_1">3.4.1</a>, <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_2_1">21.2.1</a> |
| EARS | Easy Approach to Requirements Syntax | <a href="../chapters/ch12-specification-driven-development.md#sec_12_3_1">12.3.1</a> |
| JSON | JavaScript Object Notation | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_1_1">7.1.1</a> |
| LLM | Large language model | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-tokens-context-sampling">2.1</a> |
| MADR | Markdown Architectural Decision Records | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">16.2</a> |
| MCP | Model Context Protocol | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-building-mcp-servers">7.4</a> |
| METR | An independent organization that evaluates AI systems | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-benchmarks-and-limits">2.5</a>, <a href="../chapters/ch03-what-the-evidence-says.md#sec_3_2_3">3.2.3</a> |
| ML | Machine learning | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec_1_5_3">1.5.3</a> |
| NIST | National Institute of Standards and Technology, United States | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec_4_8">4.8</a> |
| OWASP | Open Worldwide Application Security Project | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_8">7.8</a> |
| SLSA | Supply-chain Levels for Software Artifacts | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_8">19.8</a> |
| SPACE | Satisfaction, performance, activity, communication and collaboration, efficiency | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_3_1">21.3.1</a> |
| SQL | Structured Query Language | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_3_1">7.3.1</a> |
| SSDF | Secure Software Development Framework | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec_4_8">4.8</a> |



<!-- /library -->

---

← [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
