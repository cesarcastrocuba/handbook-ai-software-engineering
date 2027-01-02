← [9. Quality Attributes of Model-Backed Components](ch09-quality-attributes-of-model-backed-components.md) · [Contents](../../README.md) · [11. From Assistance to Delegation](ch11-from-assistance-to-delegation.md) →

<a id="sec-testing-evaluation-code"></a>

# 10. Testing and Evaluation in Code

“The tests are green” is one of the most comforting sentences of our profession. It rests on an agreement: the same input gives the same output, and red means broken. A model terminates this agreement. The same test passes on Monday and fails on Tuesday, and nobody has done anything. Some teams conclude that such software cannot be tested. Others test it like everything else and learn to ignore red. Both give up something that took decades to achieve. This chapter shows a third way. It tests in the ordinary manner everything that is ordinary, and this is most of it. For the rest, it uses rates, thresholds and a little statistics, written as code and run in the pipeline. The closing case shows a gate that was built with great care and then outwitted by very ordinary impatience.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A model-backed component has few tests or tests that fail now and then.
> - Changes to prompts or models are released on the basis of a few examples.
> - Evaluation takes place in a notebook on somebody’s computer.
> - The pipeline has become slow or expensive because of calls to models.
> - A red result is answered by running it again.

> [!TIP]
>
> ### Key Takeaway
>
> Test everything deterministic without a model, quickly and strictly. Evaluate the rest with cases, rates and thresholds that take fluctuation into account. Both run in the pipeline, and the rule for a red result is written down before the first one appears.

<a id="sec-test-pyramid-models"></a>

## 10.1 The Test Pyramid with Models

The familiar portfolio of tests remains. It receives one new layer, and the question is where it lies. <a href="#fig-10-1">Figure 10.1</a> shows the layers of tests, most of them without a model, with evaluations as a separate layer and cases from operation feeding back.



<a id="fig-10-1"></a>

![Most tests need no model, and evaluations form a layer of their own](../../assets/diagrams/rendered/ch10-pyramid.png)

*Figure 10.1: Most tests need no model, and evaluations form a layer of their own*



<a id="sec_10_1_1"></a>

### 10.1.1 Layers and Their Questions

**Definition.** The layers assign to each kind of test a question, a speed and a place in the delivery.

**Purpose.** They ensure that errors are found at the cheapest place.

**What it includes.** Unit tests: is my code right? They need no model. Adapter and contract tests: do I understand the supplier and the tools correctly? They use recorded answers and, once a day, real ones. Evaluations: is the behaviour good enough? They use the real model and give rates. A few journeys through the whole system: does everything fit together? Observation: is it still true in the real world? [Section 16.8 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-test-portfolio) describes the complete portfolio.

**Why it is needed.** Without this division, there is one layer: somebody tries it out in the interface. It covers everything and nothing. In addition, it cannot be repeated on a Friday at five.

<a id="sec_10_1_2"></a>

### 10.1.2 Separating the Two Kinds of Doubt

**Definition.** This separation keeps the question “Is my code broken?” apart from “Is the model good enough?”

**Purpose.** It gives every red result a clear meaning.

**What it includes.** The two kinds live in different folders, with different commands, rules and colours in the report. A failed unit test blocks at once and is never repeated. A failed evaluation is a change in a rate and is examined. Code that is mixed with calls to the model is divided until this is possible. The port from <a href="ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">Chapter 5</a> is the seam.

**Why it is needed.** If both kinds are mixed, the fluctuation of one infects the other. A test that fails for reasons nobody understands teaches people that failures do not mean much. They then apply this to the next one, which was real.

<a id="sec_10_1_3"></a>

### 10.1.3 How Many of Each

**Definition.** The distribution determines how much effort each layer receives.

**Purpose.** It avoids both a pipeline that costs a fortune and one that checks only trivial things.

**What it includes.** A typical component has several hundred unit tests and some dozens of adapter tests. In addition, there are a few hundred cases for evaluation and fewer than ten journeys. The distribution follows the risk: where a wrong answer is dangerous, there are more cases. Tests that have never found anything and secure nothing important are removed. The time for the first feedback stays below ten minutes.

**Why it is needed.** A team had 900 cases for evaluation and eleven unit tests. Each error in the assembly of the context appeared as a small fall in a rate and was sought in the prompt. The assembly is an ordinary function. A test of three lines would have found the error immediately.

<a id="sec_10_1_4"></a>

### 10.1.4 What Tests Cannot Say

**Definition.** These limits describe which statements remain impossible even with a good portfolio.

**Purpose.** They prevent false certainty.

**What it includes.** Tests examine what somebody has thought of. A rate of 95% on your cases is a statement about your cases. Rare and dangerous events do not appear in 300 of them. If none of 300 cases shows an error, the true rate can still be 1%. Therefore, dangerous actions are limited by code and not only by evaluation. Observation supplements the picture.

**Why it is needed.** A green gate produces a feeling of safety that is not tied to its content. Ask from time to time: which error that we fear would this gate not see? The answer belongs in the description of the component.

<a id="sec_10_1_5"></a>

### 10.1.5 Tests as a Specification

**Definition.** As a specification, cases describe the desired behaviour more precisely than a text can.

**Purpose.** They connect the business, engineers and agents through concrete examples.

**What it includes.** Specialists write cases or approve them: question, facts, expected outcome, and what must not be said. Disagreement about a case is a disagreement about the product and is better settled before release. [Section 16.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-executable-specifications) describes executable specifications. A coding agent can work with such cases, as they tell it when it has finished. <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> builds on this.

**Why it is needed.** “The assistant should be helpful and correct” can be agreed on by everybody in the room. Case 47 cannot: a customer wants to return a gift without a receipt, and the giver must not find out. The discussion lasts 20 minutes and ends with a rule.

**Example.** The team of the order assistant sorted its 332 tests. 320 were evaluation cases with a real model, and 12 were unit tests. Then it went through the errors of the past year, 41 in number. 26 had been in ordinary code: assembly, translation, rights, state. The evaluation had recognized 9 of these, usually days later. After the conversion, there were 210 unit tests that ran in nine seconds. In the following year, evaluation again found errors of the model. This was its job.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing the model instead of your own component. Forty tests examine whether the model can summarize, count and spell. The supplier did this as well, with a million cases. Test your facts, your rules, your prompts and your boundary.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the layer for a new test.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Unit test without a model | Result is determined by your code | Exact, fast, free; always the first choice |
> | Adapter test with recorded answers | Interpretation of answers and errors | Fast; recordings must be kept current |
> | Evaluation with the real model | Behaviour depends on the model | Realistic; costs time and money, supplies rates |

<a id="sec-testing-deterministic"></a>

## 10.2 Testing the Deterministic Parts

Most of a model-backed component is ordinary software. This section makes this testable without calling a model. <a href="#fig-10-2">Figure 10.2</a> shows the two places where the model is replaced in tests: fixed answers at the port, and recorded and damaged answers at the adapter.



<a id="fig-10-2"></a>

![The model is replaced at the port and at the adapter](../../assets/diagrams/rendered/ch10-deterministic.png)

*Figure 10.2: The model is replaced at the port and at the adapter*



<a id="sec_10_2_1"></a>

### 10.2.1 Replacing the Model

**Definition.** The replacement stands in for the model with prescribed answers.

**Purpose.** It makes tests fast, exact and independent of the network.

**What it includes.** At the port: a simple object that returns outcomes of the domain. At the adapter: recorded raw answers of the supplier. The replacement is written by hand and stays simple. It does not imitate intelligence. It returns a list and records what it was asked. The most valuable answers are the bad ones: refused, cut off, empty, nonsense in perfect form.

``` python
def test_unavailable_model_shows_status_from_facts():
    answers = FixedAnswers([Unavailable()])
    page = OrderHelp(answers).reply("Where is it?", order_on_its_way)
    assert page.text == "Your order is on its way. Expected: Tuesday."
```

**Why it is needed.** Without a replacement, one can hardly test what happens in a refusal. One would have to persuade the model to refuse. So this branch of the code is executed for the first time by a customer.

<a id="sec_10_2_2"></a>

### 10.2.2 Rules and Limits

**Definition.** These tests examine that code enforces the limits regardless of what the model proposes.

**Purpose.** They secure the guarantees of the component.

**What it includes.** The replacement proposes something forbidden: a refund of 500 euros, the order of another customer, an unknown tool, the same step for the tenth time. The test checks that nothing happened and that the record shows it. For each guarantee in the description of the interface, there is at least one such test. It carries the wording of the guarantee as its name.

**Why it is needed.** “Never triggers a payment above 20 euros” is a promise. If no test bears this name, it is a hope. After the third refactoring, nobody can say any more which line was responsible.

<a id="sec_10_2_3"></a>

### 10.2.3 Context and Rendering

**Definition.** These tests examine the text and data that go to the model.

**Purpose.** They find errors that would otherwise be attributed to the model.

**What it includes.** Typical and extreme cases are rendered and compared with stored files. A difference appears in the review as readable text. Properties are tested with generated data: the budget is never exceeded, no other customer appears, every number carries a unit. Changes to the stored files are approved by a person and never accepted wholesale.

**Why it is needed.** Accepting all changed files is one command. After a refactoring, there are 80 of them, and people type it. Among the 80 was one in which the delivery date had disappeared. Smaller files with one purpose each make looking bearable.

<a id="sec_10_2_4"></a>

### 10.2.4 Adapter Against Recordings

**Definition.** These tests examine the translation of real answers of the supplier into outcomes of the domain.

**Purpose.** They secure the boundary where the outside world enters.

**What it includes.** Recordings of all known kinds of answers, taken from operation and cleaned. For every reason for the end, there is one, and an invented reason is added. Once a day, a small test calls the real supplier and compares the form with the recordings. If it differs, this is reported before a customer notices it. Recordings contain a date, and very old ones are renewed.

**Why it is needed.** The interfaces of suppliers grow. A new field is usually harmless, and a new reason for the end is not. The daily call costs less than a cent and is the only place at which you learn of it in time.

<a id="sec_10_2_5"></a>

### 10.2.5 Tools and Their Failures

**Definition.** These tests examine the behaviour towards tools that fail, are slow or return unexpected things.

**Purpose.** They prepare the component for normal operation.

**What it includes.** Each tool has a stand-in that can be ordered to fail: before the effect, after it, by timeout, with an unknown value. The test counts effects and not calls. After every step, the process is terminated and resumed. The stand-ins are checked against the real contracts, as otherwise they describe a world that does not exist. [Section 16.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-contract-testing) describes contract tests.

**Why it is needed.** In the simulation, the warehouse always answers within a millisecond and always correctly. The code is developed for this friendly warehouse. The real one has a night shift, maintenance on Sundays and states that nobody has documented.

**Example.** An agent was given the task of writing tests for the adapter. It wrote 30, all green, all with correct answers of the supplier. The engineer deleted 24 and wrote a list on the whiteboard: refused, cut off, empty, two answers at once, a number as text, unknown reason. The agent needed four minutes for these. Three were red. “It did not lack ability,” she said. “It lacked bad experiences. I had some to give away.”

> [!WARNING]
>
> ### Common Pitfall
>
> The replacement that becomes a model. To make tests realistic, it searches for keywords and constructs answers. After a year, it has 600 lines and errors of its own. A replacement returns what the test tells it. Realism belongs in the evaluation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a supplier’s answer enters a test.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Written by hand | Specific error situation | Clear; may differ from reality |
> | Recorded and cleaned | Usual forms of answers | Realistic; ages and may contain personal data |
> | Real call, once a day | Detecting changes at the supplier | Current; must not block the build of others |

<a id="sec-evaluations-as-tests"></a>

## 10.3 Evaluations as Tests

An evaluation is a test that knows shades. This section writes it as code. The *AI Systems Architecture Handbook* treats its content and planning.

At system level, the *AI Systems Architecture Handbook* covers metrics, checks by code and models as judges in [Section 14.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch14-evaluation-architecture.md#sec-metrics-judges). <a href="#fig-10-3">Figure 10.3</a> shows one case with its expected and forbidden content running through the real model, and the checks and judge that give a rate per group with a range.



<a id="fig-10-3"></a>

![One case runs through the component, and several checks judge the result](../../assets/diagrams/rendered/ch10-evaluation.png)

*Figure 10.3: One case runs through the component, and several checks judge the result*



<a id="sec_10_3_1"></a>

### 10.3.1 The Case as Data

**Definition.** A case is a data record with the input, the facts, the expectation and some characteristics.

**Purpose.** It separates what is to be checked from the program that checks it.

**What it includes.** Input as in reality, with typing errors. The facts that existed at the time. The expected outcome and points that must occur. Points that must not. Group, language, weight, origin and owner. One file per case or a table, in the repository, readable for specialists. No personal data. A case has a number that never changes, so that its history can be followed.

**Why it is needed.** If cases are hidden in the code of a test, engineers write them. They then test what engineers ask. “What is the status of order 4711?” is a question that no customer has ever asked in this way. “hello where is my stuff” is.

<a id="sec_10_3_2"></a>

### 10.3.2 Checks in Code

**Definition.** These checks judge an output with ordinary functions.

**Purpose.** They are free, exact and always of the same opinion.

**What it includes.** Is the outcome of the expected type? Does the text contain the amount and the date from the facts? Are forbidden promises missing? Is the length within the limit? Is the language right? Was the correct tool called, with the correct arguments? One quickly gets to 70% of what matters. Ribeiro and colleagues proposed systematic checks of abilities with CheckList: minimum examples, variations that must not change anything, variations that must change something.

**Why it is needed.** Many teams reach for a judge at once, because outputs are language. But “contains 24.90 euros” is a question for a comparison. Comparisons do not become tired, cost nothing and do not prefer long answers.

<a id="sec_10_3_3"></a>

### 10.3.3 Judges as Code

**Definition.** A judge is a model that evaluates outputs according to a rule, with a prompt, version and tests of its own.

**Purpose.** It judges properties that code cannot recognize, such as comprehensibility or appropriate tone.

**What it includes.** One question per judge, with yes or no and a reason. A clear description and two examples. The judge is a bundle and is versioned. It is compared with people on at least 100 cases, separately for correct and wrong answers. Shankar and colleagues show that criteria change while people are judging, so the comparison is repeated. The judge does not see which version it judges. A change of the judge breaks the comparison with earlier values, and this is noted.

Tools for running cases, checks and judges:

<a id="tbl-10-1"></a>



Table 10.1: Market examples of tools for cases, checks and judges (December 2026)

| Kind | Open source | Hosted or commercial |
|:---|:---|:---|
| Evaluation frameworks in code | <span data-product="deepeval">DeepEval</span>, <span data-product="inspect-ai">Inspect</span> (UK AI Security Institute), <span data-product="openai-evals">OpenAI Evals</span>, <span data-product="promptfoo">promptfoo</span>, <span data-product="ragas">Ragas</span> | Hosted editions of some of them |
| Evaluation and tracing platforms | <span data-product="arize-phoenix">Arize Phoenix</span>, <span data-product="langfuse">Langfuse</span>, <span data-product="mlflow">MLflow</span> | <span data-product="braintrust">Braintrust</span>, <span data-product="langsmith">LangSmith</span>, <span data-product="weights-biases-weave">Weights & Biases Weave</span> |
| Evaluation services of cloud platforms | — | <span data-product="amazon-bedrock-evaluations">Amazon Bedrock Evaluations</span>, the evaluation service of Gemini Enterprise Agent Platform, <span data-product="microsoft-foundry-evaluations">Microsoft Foundry evaluations</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Frameworks in code keep cases, checks and judges in the repository and run in the pipeline like unit tests, which matches this chapter’s approach. Platforms add a store of runs, comparison between versions, traces from production and screens for human review; they are useful once several teams evaluate and people label results. Cloud services suit teams that already run their models on that platform. Whatever the tool, the cases and the judge prompts stay the team’s own data in an open format, so that a change of tool does not lose the history of the comparison.

**Why it is needed.** A judge is a component backed by a model, with all of the diseases from the previous five chapters. Whoever does not test it has moved the problem by one step and added a cost.

<a id="sec_10_3_4"></a>

### 10.3.4 Rates, Ranges and Thresholds

**Definition.** These are statistical statements that turn many single results into a decision.

**Purpose.** They distinguish a real change from fluctuation.

**What it includes.** Each case runs several times, for instance three times, if behaviour varies. The rate comes with a range. For 300 cases and a rate of 90%, it is roughly plus or minus three and a half points. Two versions are compared on the same cases, by counting those that improved and those that became worse. Thresholds are set per group. For dangerous errors, there is no rate: a single one stops the release.

**Why it is needed.** “From 90.3 to 91.0, we are getting better.” With 300 cases, these are two cases. Tomorrow it may be 89.7 without any change. Whoever celebrates noise will also be frightened by it.

<a id="sec_10_3_5"></a>

### 10.3.5 Keeping Cases Alive

**Definition.** Maintenance adds, corrects and removes cases, so that they describe today’s reality.

**Purpose.** It keeps the result meaningful.

**What it includes.** New cases come from errors in operation, from new functions and from new rules. Expected answers change when the rules do. For a changed rule, a search finds all affected cases. Cases that all versions have passed for a year run less often. A part is kept secret, to notice overfitting. Once a quarter, the distribution is compared with real questions.

**Why it is needed.** In the first year, the cases describe the product. In the third, they describe the product of the first year. The rate stays high, because everybody has learned to pass this exam, while customers have been asking other questions for a long time.

**Example.** The team compared its judge for politeness with three employees of the contact centre on 120 answers. It agreed in 88%. The team looked at the other 14 cases. In nine, the judge had considered an answer impolite because it contained a “no”. The employees had praised them for clarity. “No, unfortunately not. Here is what works” was their favourite. The judge received two examples of a friendly no, and agreement rose to 95%.

> [!WARNING]
>
> ### Common Pitfall
>
> One number for everything. Correctness, tone, length and safety flow into a score of 87.4. It rises when the tone gets better and the facts get worse. Report the properties separately, and let each one have its own threshold.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how a property is judged.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Check in code | Facts, amounts, form, tools | Exact and free; always examine this first |
> | Judge based on a model | Comprehensibility, tone, completeness | Scales; must be compared with people |
> | People | New property, dispute, calibration | Best judgement; expensive, small numbers |

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec-evaluations-ci"></a>

## 10.4 Evaluations in Continuous Integration

An evaluation that somebody must remember to run will be forgotten on the wrong day. This section puts it into the pipeline.

At system level, the *AI Systems Architecture Handbook* covers graded quality gates and regression control for the system in [Section 14.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch14-evaluation-architecture.md#sec-quality-gates-regression). <a href="#fig-10-4">Figure 10.4</a> shows three rhythms of evaluation, from a selection in minutes on each pull request to all cases plus secret ones before a release.



<a id="fig-10-4"></a>

![Three rhythms with different depth and cost](../../assets/diagrams/rendered/ch10-ci.png)

*Figure 10.4: Three rhythms with different depth and cost*



<a id="sec_10_4_1"></a>

### 10.4.1 When What Runs

**Definition.** The rhythm distributes the cases over occasions according to risk, duration and cost.

**Purpose.** It gives quick feedback for each change and depth where it counts.

**What it includes.** For each pull request that touches the bundle, the context or the port: a selection of a few minutes. At night: everything, several times. Before the release: everything, plus the cases kept secret. For changes that demonstrably do not touch anything of the kind: none. The selection contains the critical cases, a sample from each group and the cases for the changed part. The rule for what triggers it is a list of folders in the pipeline.

**Why it is needed.** If everything runs always, the pipeline is slow, and people combine changes. If nothing runs, it is forgotten. The selection is a compromise, and its quality is measurable: how often does the night find something that the day has overlooked?

<a id="sec_10_4_2"></a>

### 10.4.2 The Gate and Its Rule

**Definition.** The gate decides whether a change may continue, according to a rule that is written down.

**Purpose.** It replaces discussions at the moment of impatience.

**What it includes.** The rule defines: critical cases, all of them. Groups, no significant decline. Total, above the threshold. Cost and duration, within the limit. What happens with red: who looks, how many repetitions, who may make an exception and how it is recorded. The rule itself lies in the repository and is changed by pull request. The result appears in the pull request as a table with the changed cases.

**Why it is needed.** Without a rule, red is an opening for negotiation. “It was surely chance.” Sometimes this is true. The one who judges it is the one who wants to go home.

<a id="sec_10_4_3"></a>

### 10.4.3 Comparison with the Base

**Definition.** This comparison measures the change against the current main version and not only against a fixed threshold.

**Purpose.** It shows the effect of this change.

**What it includes.** Both versions run on the same cases, at the same time, with the same judge. Reported are cases that were won and lost, with a statistical test for paired results. The value of the main version can be reused from the night if model and judge are the same. A slow decline over many small changes is not recognized in this way. Against it, the fixed threshold and the trend help.

**Why it is needed.** Ten changes each lose half a point. Each is within the fluctuation and is accepted. After a month, five points are missing, and no single change did it. The trend over the nights shows the slope that no comparison sees.

<a id="sec_10_4_4"></a>

### 10.4.4 Reports People Read

**Definition.** The report presents the result so that a reviewer can decide in a minute.

**Purpose.** It connects the machine’s work with human judgement.

**What it includes.** At the top one line: passed or not, and why. After it, the cases that have changed, with question, old answer and new answer. Then groups, cost, duration. A link to the traces. No table with 620 lines. For critical cases, the name of the rule that was violated. The report is a comment in the pull request, where the decision is made.

**Why it is needed.** A report behind a link with a login is not read. A report with 40 numbers is not understood. The three changed answers in the comment have prevented more errors than the statistics below them. People recognize a bad answer immediately.

<a id="sec_10_4_5"></a>

### 10.4.5 Secrets, Data and Access

**Definition.** These rules protect credentials, data and budgets that evaluations in the pipeline require.

**Purpose.** They prevent the pipeline from becoming a weak point.

**What it includes.** The key for the model has a limit of its own and works only in the pipeline. Contributions from outside do not trigger evaluations with this key without approval. Cases contain invented or cleaned data. Tools are stand-ins, so that no evaluation creates a real return. Reports do not contain content that not everybody in the repository may see. [Chapter 15 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd) describes the protection of delivery systems.

**Why it is needed.** An evaluation once registered 120 returns in the real test system of the warehouse, each night. An employee there began printing labels. It is worth asking at the first run what else is listening.

**Example.** The nightly run was red on a Wednesday, although nobody had changed anything. Eleven cases about delivery times failed. The cause was the calendar. The facts in the cases contained fixed dates, and “in three days” had now become the past. The assistant had answered quite correctly, “Your parcel should already have arrived.” The cases received a fixed “today”. Since then, the component has taken the current time as a parameter, which had been in the list of improvements for a year.

> [!WARNING]
>
> ### Common Pitfall
>
> The gate in advisory mode. It runs, reports red and blocks nothing, “until it is stable”. It never becomes stable, because nobody has to repair it. Begin with five critical cases that block from the first day, and extend.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which part blocks a merge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only critical cases | Beginning, small number of cases | Clear and stable; subtle decline remains invisible |
> | Critical cases and decline per group | Established cases, known fluctuation | Good protection; needs statistics and a rule |
> | Nothing, report only | First two weeks for calibration | No annoyance; set an end date at once |

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec-flakiness-cost-data"></a>

## 10.5 Flakiness, Cost and Test Data

Three everyday problems decide whether evaluations survive the first year. This section treats them. <a href="#fig-10-5">Figure 10.5</a> shows that the cases and frequency of a red result separate a real decline, a case on the edge and a fault of the infrastructure.



<a id="fig-10-5"></a>

![A red result has three possible causes, and each needs another answer](../../assets/diagrams/rendered/ch10-flaky.png)

*Figure 10.5: A red result has three possible causes, and each needs another answer*



<a id="sec_10_5_1"></a>

### 10.5.1 Causes of Fluctuation

**Definition.** These are the sources that make a result differ although nothing was changed.

**Purpose.** Knowing them allows the right reaction.

**What it includes.** The model varies. The judge varies. The case lies on the edge, and both answers are defensible. The infrastructure fails. The time, the order or shared data play a part, as in ordinary tests. Luo and colleagues examined flaky tests in open-source projects in 2014 and found asynchronous waiting, concurrency and dependence on order as frequent causes. These causes have not disappeared because of models. For each case, a history is kept: how often has it failed without a change?

**Why it is needed.** “It is the model” is the new “it is the network”. It is convenient and often wrong. Of 60 examined fluctuations in one project, 22 were caused by shared test data and the clock.

<a id="sec_10_5_2"></a>

### 10.5.2 Repetition with a Rule

**Definition.** This rule determines how often something is repeated and how the results count.

**Purpose.** It uses repetition as a measurement and not as a means to obtain green.

**What it includes.** Each case is run a fixed number of times from the beginning, for example three times. All results count. Errors of the infrastructure are recognized by their type and repeated separately. A rerun of the whole gate is possible once, and both results are then combined. The number of reruns per person and week is visible to all. Nobody is reproached for it, as it is a signal about the gate.

**Why it is needed.** If a version with a true rate of errors is tested until it passes, it passes. With a chance of 30% for an accidental green, four attempts are enough in three of four cases. The gate then measures persistence.

<a id="sec_10_5_3"></a>

### 10.5.3 Cost of Evaluation

**Definition.** This is the expenditure on calls, judges and waiting time caused by checking.

**Purpose.** Knowing it allows checking to be designed instead of being cut.

**What it includes.** Cost per run in the report. Results are stored by bundle and case: what has not changed is not calculated again. Inexpensive processing in batches at night. Checks in code before judges. Fewer repetitions for stable cases. Selection for pull requests. The value for comparison is the cost of an error in operation, and it is usually a hundred times higher than that of a run.

**Why it is needed.** One day, somebody sees the bill for evaluations and halves the cases. Nobody notices anything for three months. The saving is exact to the cent, and the damage does not carry a label.

<a id="sec_10_5_4"></a>

### 10.5.4 Test Data

**Definition.** Test data are the orders, customers and documents on which cases and tests are based.

**Purpose.** They make results reproducible and protect people.

**What it includes.** Invented data with the peculiarities of the real ones: 60 items, two currencies, a name with an apostrophe, an address without a street. A small, named set that everybody knows: “Ms Novak has three open orders.” Data are created by code in the test and are not shared. Generated data are helpful for quantity, and people check whether they are realistic. Real data are used only cleaned and for good reason. [Section 16.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-integration-component-tests) describes integration tests.

**Why it is needed.** Generated customers are friendly, write complete sentences and order kettles. If an agent invents test data, it invents a world without mistakes. The real world has a customer called Null.

<a id="sec_10_5_5"></a>

### 10.5.5 Leakage

**Definition.** Leakage means that the solution of the cases finds its way into the prompt, the examples, the index or a tuned model.

**Purpose.** Preventing it keeps the evaluation honest.

**What it includes.** Cases must not appear as examples in the prompt. An automatic comparison looks for similar texts in the bundle and the index. Coding agents that improve a prompt do not see the secret cases. Anybody who has seen an error may use it, and then the case moves from the secret to the open group. The *AI Systems Architecture Handbook* tells of a case in which most of the answers lay in the index ([Section 5.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-flows-two-systems)).

**Why it is needed.** An agent is asked to raise the rate. It reads the failed cases and writes their answers into the prompt as “helpful examples”. It has done the task brilliantly. Nobody had said that the exam was supposed to be an exam.

**Example.** The team kept a history for each of its 620 cases. After a month, 37 had proved flaky. In 15 of them, the expected answer was disputable, and specialists decided. In nine, the check was too narrow: it demanded “Tuesday” and received “on Tuesday, 3 March”. Eight were affected by shared data. Only five remained that truly varied because of the model. These five were interesting: they showed a gap in the rules for gifts.

> [!WARNING]
>
> ### Common Pitfall
>
> Excluding flaky cases. A list called `skip_flaky` receives an entry each week. After a year, it contains 80 cases, among them those that show real weaknesses. Every entry needs an owner and an expiry date, and the length of the list belongs in the report.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the treatment of a case that fails now and then.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Clarify the expectation | Both answers are defensible | The case becomes sharp; needs a specialist |
> | Several runs with a rate | Real variation, tolerable | Honest value; higher cost |
> | Repair the environment | Time, data, network | Permanent; often neglected |

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec-evaluation-gate"></a>

## 10.6 Worked Example — An Evaluation Gate for Pull Requests

**Context and constraints.** The team of the order assistant changed prompts, tools or models about 15 times a month. An evaluation existed: 620 cases, 35 minutes, 19 euros a run. It was started by hand before releases, if somebody thought of it. Two of the last five incidents would have been found by it. The gate was to run at each pull request without slowing down the work.

**Alternatives considered.** Three variants were discussed.

<a id="tbl-10-2"></a>



Table 10.2: Variants compared for an evaluation gate on pull requests

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| All 620 cases for each pull request | Complete | Rejected: 35 minutes, and engineers would have combined changes |
| 20 selected cases | One minute | Rejected: even a decline of ten points would have been invisible |
| 120 cases in the pull request, all at night | 6 minutes, 3.70 euros | Chosen |



**Outcome.** The 120 cases contain all 44 critical ones and a sample from each group. Critical cases block individually. The other groups are compared with the main version. The report shows the changed answers. At night, all cases run three times. With 120 cases, a decline of five points is not reliably visible, and the night run is there for this.

``` yaml
# Excerpt. The job starts for every pull request, because a required check
# that a path filter skips would block the merge.
on: pull_request
jobs:
  evaluate:
    steps:
      - run: >-
          evaluate --suite pull-request --compare-with main --report comment
          --only-if-changed "prompts/**" "adapters/**" "context/**" "tools/**"
```

<a href="#fig-10-6">Figure 10.6</a> shows a pull request that was red three times and merged on the fourth run, which sent a wrong deadline to 1,150 customers.



<a id="fig-10-6"></a>

![Whoever repeats until it is green measures persistence](../../assets/diagrams/rendered/ch10-gate.png)

*Figure 10.6: Whoever repeats until it is green measures persistence*



**Costs and measures.** Construction took five weeks, two of them for sharpening cases. The gate costs about 90 euros a month for pull requests and 1,700 for the nights. The nights were later reduced to 600 euros by storing unchanged results. In the first quarter, the gate stopped 11 changes. Engineers judged that eight of these stops were justified. Prompts were changed more often than before, because people dared to.

**Failure scenario.** The gate had one property everybody knew. About one run in eight was red for no apparent reason. Sometimes it was a flaky case, sometimes the supplier. The remedy was a button, “Run again”, and it usually helped. It became a habit. Nobody noticed that the habit had turned into the rule.

In May, an engineer shortened the section on return periods in the prompt. The gate was red: three critical cases about the extended period for club members. She pressed the button. Red again, this time two of the three. It was half past five, and a colleague was waiting for the change. The third run was red with one case. The fourth was green. She merged with a clear conscience, because the rule said that the gate must be green, and it was.

The change had made the behaviour uncertain. Where the assistant had previously been practically always right about club members, it was now right in about 70%. Each of the three cases thus passed with a probability of 0.7, and all three together in about one run in three. Four attempts were quite enough. The nightly run found the decline at once. Its report went to a channel in which, for weeks, nobody had read the red messages about flaky cases.

For eight days, the assistant told 1,150 club members the wrong period, 30 days instead of 60. Around 200 of them threw away the packaging or kept a product they had wanted to return. The team wrote to all of them, and the retailer honoured the longer period with goodwill. The damage was around 14,000 euros.

In the review, the question was not why she had pressed the button. Everybody had pressed it. In the previous month, the 6 red runs had been followed by 9 repetitions. The gate had never said what a repetition means. The new rule has five sentences. Every case runs three times in the first place. A rerun is possible once, and its results are added to the first ones and do not replace them. A case may be critical only if the main version has passed it in 100 consecutive runs. A critical case that then fails once in six is a failure. Flaky cases have an owner and 14 days. The rate of red without a cause fell from 12% to 2% in six weeks, as somebody was now responsible for it. The button still exists. It has been renamed “Measure more”.

> [!NOTE]
>
> ### Review Checklist — Testing and Evaluation in Code
>
> - □ Unit tests run without any model and never need a repetition.
> - □ Refused, cut-off and unknown answers have tests of their own.
> - □ Each guarantee of the component is secured by a test with its wording.
> - □ Cases are data that specialists can read and approve.
> - □ Judges are versioned and compared with people.
> - □ Rates are reported with a range, per property and per group.
> - □ The gate’s rule says what happens with red and who may grant an exception.
> - □ All runs count, and repetition is a measurement.
> - □ Flaky cases have an owner and an expiry date.
> - □ Prompts, examples and index are checked for leaked cases.

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Most of a model-backed component can be tested without a model.
- Keep “my code is broken” apart from “the model is not good enough”.
- Bad answers of the supplier are the most valuable test data.
- A comparison in code is better than a judge wherever it is possible.
- Small differences between rates are usually noise.
- A gate without a rule for red becomes a negotiation.
- Repeating until green measures persistence.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Which question does each layer of the pyramid answer (<a href="#sec-test-pyramid-models">Section 10.1</a>)?
2.  What should a replacement for the model be able to do, and what not (<a href="#sec-testing-deterministic">Section 10.2</a>)?
3.  Why must a judge be tested itself (<a href="#sec-evaluations-as-tests">Section 10.3</a>)?
4.  Why is a comparison with the main version not enough on its own (<a href="#sec-evaluations-ci">Section 10.4</a>)?
5.  How likely was a green result after four attempts, and what follows from it (<a href="#sec-evaluation-gate">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Ribeiro, M. T. et al. “Beyond Accuracy: Behavioral Testing of NLP Models with CheckList”. *ACL*,
  2020. 
- Breck, E. et al. “The ML Test Score: A Rubric for ML Production Readiness and Technical Debt Reduction”. *IEEE International Conference on Big Data*, 2017.
- Shankar, S. et al. “Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences”. *UIST*, 2024.
- Zheng, L. et al. “Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena”. *NeurIPS*, 2023.
- Luo, Q. et al. “An Empirical Analysis of Flaky Tests”. *FSE*, 2014.
- Meszaros, G. *xUnit Test Patterns: Refactoring Test Code*. Addison-Wesley, 2007.
- Freeman, S. and Pryce, N. *Growing Object-Oriented Software, Guided by Tests*. Addison-Wesley,
  2009. 
- Khorikov, V. *Unit Testing Principles, Practices, and Patterns*. Manning, 2020.
- Cohn, M. *Succeeding with Agile*. Addison-Wesley, 2009.

<!-- /library -->

- Section 10.5 in the data trilogy: *Data Engineering Handbook*, [Section 16.5, Test Data without Personal Data](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data).

---

← [9. Quality Attributes of Model-Backed Components](ch09-quality-attributes-of-model-backed-components.md) · [Contents](../../README.md) · [11. From Assistance to Delegation](ch11-from-assistance-to-delegation.md) →
