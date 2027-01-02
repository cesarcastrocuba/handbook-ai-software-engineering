← [8. Agent Runtime Design](ch08-agent-runtime-design.md) · [Contents](../../README.md) · [10. Testing and Evaluation in Code](ch10-testing-and-evaluation-in-code.md) →

<a id="sec-quality-attributes-model-backed"></a>

# 9. Quality Attributes of Model-Backed Components

A component with a model can be correct and still be useless. It answers after eleven seconds. It costs more than the process it was meant to relieve. It fails when the supplier has a bad afternoon. It cannot be changed, because nobody knows what would then change with it. These properties are not created by the model. They are created by the code around it, and for each of them there are tactics: small, named design decisions with a known effect and a known price. [Chapter 3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch03-quality-attribute-tactics.md#sec-quality-attribute-tactics) introduces tactics in general. This chapter shows what becomes of them when the dependency behind them is slow, expensive and talkative. It ends with an assistant that had been protected against failures so carefully that the protection caused the greatest one of all.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Users wait, stop waiting or complain about the wait.
> - The bill for models grows faster than the use.
> - Failures of a supplier become failures of your product.
> - Nobody dares to change the model, although a better one exists.
> - There are thousands of calls a day and no answer to simple questions about them.

> [!TIP]
>
> ### Key Takeaway
>
> State each quality as a number with a scenario, choose few tactics and measure their effect. Tactics influence one another: what helps availability can multiply cost and load. Give each protection exactly one place in the code.

<a id="sec-latency-streaming"></a>

## 9.1 Latency and Streaming Tactics

The time a user waits consists of parts, and the model is only one of them. This section takes the time apart.

At system level, the *AI Systems Architecture Handbook* covers streaming, caching and batching in the system in [Section 17.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch17-performance-latency-and-capacity.md#sec-streaming-caching-batching). <a href="#fig-9-1">Figure 9.1</a> shows the waiting time as a sum of parts, with the facts loaded in parallel and the first word shown before the remaining text.



<a id="fig-9-1"></a>

![The waiting time is a sum, and each part has its own tactic](../../assets/diagrams/rendered/ch09-latency.png)

*Figure 9.1: The waiting time is a sum, and each part has its own tactic*



<a id="sec_9_1_1"></a>

### 9.1.1 Where the Time Goes

**Definition.** The breakdown measures each part of the response time separately, from the click to the usable answer.

**Purpose.** It shows which tactic can help at all.

**What it includes.** Loading of facts. Network and queue at the supplier. Time to the first word, which grows with the length of the context. Time per further word, which grows with the length of the answer. Checks afterwards. Several rounds with tools multiply everything. Values are given as percentiles, such as the 50th and the 95th. An average hides the customers who gave up. [Section 19.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch19-performance-concurrency.md#sec-latency-throughput) describes latency and its distribution.

**Why it is needed.** Teams change the model because the answer takes six seconds. The breakdown shows 2.4 seconds for three queries in sequence that could run at the same time. The cheapest second is often lying in your own code.

<a id="sec_9_1_2"></a>

### 9.1.2 Doing Less

**Definition.** These tactics shorten the work: less text in, less text out, fewer rounds.

**Purpose.** They have the greatest effect and also reduce cost.

**What it includes.** Ask for a short answer and limit its length, with room so that nothing is cut off. Remove what the model does not need. Combine several tools into one that serves the task. Request only the fields that somebody reads. Use a smaller model for simple steps. Omit the model wherever a rule suffices. Extended thinking is switched on for difficult steps and not for all.

**Why it is needed.** The output is the slowest part, because it is created word by word. Halving the length nearly halves the time for writing the text. The users also prefer the short answer, which nobody had asked them.

<a id="sec_9_1_3"></a>

### 9.1.3 Parallel and in Advance

**Definition.** These tactics execute independent work at the same time or before it is needed.

**Purpose.** They shorten the longest path without changing the content.

**What it includes.** Load facts in parallel. Run a check at the same time as the answer and discard the answer if the check fails. Begin loading the order as soon as the chat opens. Calculate summaries at night. Keep the stable beginning of the context identical, so that the supplier reuses it. Work done in advance costs money even when it is not needed, and the hit rate decides whether it pays.

**Why it is needed.** Between the opening of the window and the first question, 12 seconds pass on average. During this time, nothing happened. Now the order is loaded, and the first answer comes a second sooner, without any new technology.

<a id="sec_9_1_4"></a>

### 9.1.4 Streaming

**Definition.** Streaming shows the answer while it is being generated.

**Purpose.** It shortens the perceived waiting time.

**What it includes.** The first word after one second feels faster than a complete answer after four. Streaming conflicts with checks: what the user has already read cannot be taken back. Solutions: check facts beforehand, release sentence by sentence after a check, or stream only harmless parts. For structured outputs that a program reads, streaming brings little. Interruption by the user must really end the call, otherwise the unread rest is paid for.

**Why it is needed.** A text that appears and then disappears because a check has failed destroys trust more thoroughly than a slow one. Decide on the check first and on streaming afterwards.

<a id="sec_9_1_5"></a>

### 9.1.5 Behaviour While Waiting

**Definition.** This behaviour tells the user what is happening and what they can do in the meantime.

**Purpose.** It makes unavoidable time bearable.

**What it includes.** Honest intermediate states: “I am looking at your order.” Results that are ready appear first, such as the order itself. For long tasks, the end is announced by a message, and the user may leave. A limit after which the alternative is offered. No artificial typing. The states come from the runtime and not from the model.

**Why it is needed.** Two seconds without a sign seem broken, and eight seconds with a visible step seem thorough. The difference is ten lines of code. It does not replace the tactics above, which it is occasionally asked to do.

**Example.** The order assistant needed 5.8 seconds at the 95th percentile, with a promise of four. The team listed the parts: 1.6 facts, 0.7 queue, 0.9 first word, 2.3 text, 0.3 checks. Parallel loading saved 1.1 seconds. A limit from 180 to 90 words saved another 1.0, and users rated the shorter answers higher. The result was 3.7 seconds. The proposal to change the model, worth three weeks, was no longer on the table.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring in the office. The development machine stands near the data centre, the order has two items, and it is ten in the morning. The customer sits on a train with 40 orders. Measure in the user’s browser and look at the 95th percentile.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first tactic against long waiting times.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shorten the output | Text generation dominates | Quick success; content must be prioritized |
> | Load in parallel and in advance | Own queries dominate | No change in behaviour; more load |
> | Smaller model for this step | Model dominates, task is simple | Faster and cheaper; evaluation necessary |

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec-cost-tactics"></a>

## 9.2 Cost Tactics in Code

Each call has a price, and it is decided in the code. This section shows where.

At system level, the *AI Systems Architecture Handbook* covers the order of the levers for cost in [Section 18.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch18-cost-architecture.md#sec-design-levers-cost).

<a href="#fig-9-2">Figure 9.2</a> shows that the number of calls, the input and output per call and the price decide the cost per solved concern, which is then compared with its value.



<a id="fig-9-2"></a>

![Cost arises in the design, and the bill only reports it](../../assets/diagrams/rendered/ch09-cost.png)

*Figure 9.2: Cost arises in the design, and the bill only reports it*



<a id="sec_9_2_1"></a>

### 9.2.1 Cost as a Property of the Code

**Definition.** This view treats the cost of a call as a measurable property, like running time.

**Purpose.** It makes cost visible before the invoice arrives.

**What it includes.** Each call records its input, reused input and output and converts them into money. The costs are assigned to a function, a version and an operation. A test in the pipeline shows the change in cost of a pull request: “+0.8 cents per conversation”. The unit is a useful result, such as a solved concern, and not the call. Cheap answers that solve nothing are expensive.

**Why it is needed.** The bill arrives once a month and contains one number. With it, nobody can find the pull request from the ninth that added three examples to the prompt. With a line in the review, somebody would have asked.

<a id="sec_9_2_2"></a>

### 9.2.2 Reusing the Beginning

**Definition.** This tactic arranges the context so that suppliers can reuse an identical beginning at a reduced price.

**Purpose.** It lowers cost and time to the first word without changing the content.

**What it includes.** Stable parts first, variable ones last. The beginning must be identical to the last character. Timestamps, random numbers, a changing order of tools and unsorted lists break the match. The rate of reuse is measured. A sudden fall is an error in the code, usually from today. Suppliers differ in minimum length and duration, and the adapter knows the rules.

**Why it is needed.** The rate fell from 82% to 3%, and the bill for the day tripled. The cause was a set whose elements have a different order each time the program starts. The answers were flawless, so nobody complained but finance.

<a id="sec_9_2_3"></a>

### 9.2.3 The Right Size for the Task

**Definition.** This tactic uses the smallest model that reaches the threshold for each step.

**Purpose.** It pays for ability only where it is needed.

**What it includes.** Classification, extraction and rewording are often solved by small models. Difficult reasoning is not. A router distributes, or the small model begins and the large one takes over in cases of doubt. The second way is worthwhile only if doubt is recognized reliably. The comparison refers to cost per correct result, including the repeated attempts. [Section 19.7 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_19_7) treats the economics.

**Why it is needed.** Development begins with the largest model, for good reasons: it shows whether the task can be solved. The step back to a smaller one is on every list and is never urgent. A date in the plan helps.

<a id="sec_9_2_4"></a>

### 9.2.4 Caching Answers

**Definition.** Caching returns a stored answer for the same or a similar question.

**Purpose.** It saves calls for questions that are repeated often.

**What it includes.** Identical input is unproblematic if the facts are part of the key: the same question about another order is a different one. Similar questions are delicate, since “Can I return it?” and “Can I return it opened?” are very similar. Permitted for general information, never for personal answers. Expiry follows the source. The *AI Systems Architecture Handbook* tells of a cache on Christmas Eve in [Section 17.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch17-performance-latency-and-capacity.md#sec-two-second-first-response). [Section 10.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-caching) describes caching in general.

**Why it is needed.** A hit rate of 30% sounds like 30% less cost. The hits are the short and cheap questions. The saving in money was 6%, and in return, there was a new class of errors. Calculate before building.

<a id="sec_9_2_5"></a>

### 9.2.5 Limits in the Code

**Definition.** Limits prevent single users, processes or errors from causing unlimited cost.

**Purpose.** They turn a possible surprise into a message.

**What it includes.** Per call: length of input and output. Per process: the budget from <a href="ch08-agent-runtime-design.md#sec-agent-runtime-design">Chapter 8</a>. Per user and day. Per function and day, with an alert at 70% and a defined behaviour at 100%. A public form without a limit invites strangers to use the model at your expense. The limits are configuration and can be changed without a release.

**Why it is needed.** A forgotten loop in a test environment ran from Friday to Monday. It cost as much as the product did in a quarter. The production had limits. Nobody had thought of the test environment, because “only tests run there”.

**Example.** The summary of delivery notes cost 1,900 euros a month. An engineer broke down the amount in an afternoon. 38% was for examples in the prompt, which no longer had an effect with the current model. 22% was for a repetition that ran for every note with a missing signature, although it could not help. 11% was for notes that had already been summarized. After three small pull requests, the bill was 550 euros. The proposal for a cheaper supplier would have saved 400.

> [!WARNING]
>
> ### Common Pitfall
>
> Saving at the wrong end. The model is replaced by a cheaper one. The bill falls by 2,000 euros, and the rate of solved concerns falls by three points. Each unsolved concern is a call for 3.80 euros in the contact centre. Calculate cost per solved concern, always.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first measure against rising costs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shorten input and output | Prompt has grown, output is long | Quick, also faster; needs evaluation |
> | Fix reuse of the beginning | Long stable part, many calls | Large effect without change in behaviour |
> | Smaller model for clear steps | Classification, extraction | Permanent effect; two models to maintain |

<a id="sec-availability-fallback"></a>

## 9.3 Availability and Fallback Tactics

The supplier will fail. It is only unknown when. This section describes what the user notices of it.

At system level, the *AI Systems Architecture Handbook* covers the safe state, levels of operation and the stop switch in [Section 15.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch15-safety-and-guardrail-architecture.md#sec-degradation-kill-switches). It also covers provider failure and the second model in [Section 19.2 of the *AI Systems Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch19-reliability-and-resilience.md#sec-provider-failure-fallback).

<a href="#fig-9-3">Figure 9.3</a> shows one guard that owns timeout, retry and circuit breaker, and the way out through a second model or no model at all.



<a id="fig-9-3"></a>

![One place decides on retries, and every way out ends in something useful](../../assets/diagrams/rendered/ch09-availability.png)

*Figure 9.3: One place decides on retries, and every way out ends in something useful*



<a id="sec_9_3_1"></a>

### 9.3.1 Timeouts and a Common Deadline

**Definition.** A deadline is the point in time by which the user needs an answer, and it is passed on to all calls.

**Purpose.** It prevents parts from working on something that nobody is waiting for any more.

**What it includes.** The deadline applies to the whole operation, for instance eight seconds where the goal is four. Every part receives what remains. A retry takes place only if enough time is left. With streaming, there are two limits: until the first word and between two words. Calls whose deadline has passed are ended at the supplier as well. [Section 15.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-timeouts-retries-breakers) describes the basis.

**Why it is needed.** Each layer has a timeout of ten seconds, and each considers this moderate. Three layers in sequence make thirty. The user left after eight, and the system is still working on the answer with great care.

<a id="sec_9_3_2"></a>

### 9.3.2 One Place for Retries

**Definition.** This rule assigns the repetition of failed calls to exactly one layer.

**Purpose.** It prevents multiplication.

**What it includes.** The libraries of suppliers often repeat by default, usually twice. The gateway does so as well. The component does too. Choose one place, usually the one that knows the deadline, and switch off the others explicitly. In an overload, a repetition is added load, therefore only a small share of calls may be repetitions, such as 10%. Above it, no more are made.

**Why it is needed.** Protective measures are added by different people at different times, each of them for a good reason. Nobody sees all of them. The number of attempts is the product and not the sum, and one sees it only on the bad day.

<a id="sec_9_3_3"></a>

### 9.3.3 Circuit Breaker and Fallback

**Definition.** A circuit breaker stops calls to a disturbed service for a short time and leads directly to the alternative.

**Purpose.** It relieves the service and spares the user the wait.

**What it includes.** It opens at a rate of errors or of slow answers. After some seconds, it lets single calls through. The alternative is chosen by function: a second model, a simple answer from facts, a person. A second model has its own prompt, its own cases and a quota that suffices for everything. It receives a small share of the traffic continuously, so that one knows that it works. It is better if it does not lie with the same supplier.

**Why it is needed.** The quota of the second model was applied for in the spring, for the load of the spring. In a failure in December, all traffic goes there. After 40 seconds, the second one is overloaded too, and now both are gone.

<a id="sec_9_3_4"></a>

### 9.3.4 Graceful Degradation

**Definition.** Graceful degradation reduces the function in steps instead of losing it completely.

**Purpose.** It retains the most important benefit for as long as possible.

**What it includes.** The steps are defined beforehand. Example: full answer, answer without tools, status from the database with a fixed sentence, form. Each has a trigger and a message. Important functions come before convenient ones: the status of an order before product advice. Load can also be shed deliberately, by switching off background tasks. The steps are switches that people can use as well.

**Why it is needed.** In a disturbance, nobody has time to consider which function is dispensable. The list is a quiet afternoon’s work. It is worth more than a further nine in the availability of the supplier.

<a id="sec_9_3_5"></a>

### 9.3.5 Practice

**Definition.** Practice deliberately triggers failures in order to see whether the tactics work.

**Purpose.** It finds errors in the protection before the emergency does.

**What it includes.** In the test: the supplier does not answer, answers slowly, answers with a limit, breaks off in the middle. In operation, with an announcement and a small share: block the main model for ten minutes. Count what is really sent: how many calls result from one question? What does the user see? How long until recovery? After recovery, one watches whether a wave of delayed work arrives.

**Why it is needed.** Code for failures is executed most rarely and at the most important moment. Every month without practice, the probability grows that it has been broken by some change in passing.

**Example.** Once a month, on a Tuesday at eleven, the ordering team blocks the main model for 5% of the questions. In the first exercise, the second model answered in English, whatever the customer’s language. In the second one, everything was right. In the third, the form led to a page that marketing had moved the week before. “We have practised nine times and found something in five,” the lead engineer reported. “I will stop when we have found nothing for a year.”

> [!WARNING]
>
> ### Common Pitfall
>
> The invisible fallback. The second model takes over silently, and everything looks fine. It has been answering for eleven days, more poorly and at three times the price. Every fallback has a counter, an alert after an hour and a note in the answer’s record.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the alternative for a function.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Second model at another supplier | Function needs language, high importance | Complete; two prompts and evaluations |
> | Answer from facts without a model | Question is standardized | Always available; less helpful |
> | Accept later or ask people | Nobody is waiting, or the matter is serious | Honest; needs a queue or staff |

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec-modifiability-model-change"></a>

## 9.4 Modifiability and Model Change

Models change faster than any other dependency. This section makes change a routine.

At enterprise level, the *Enterprise AI Governance Handbook* covers the multi-provider strategy of the platform in [Section 16.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-multi-provider-portability). At system level, the *AI Systems Architecture Handbook* covers replacing the model of a running system in [Section 23.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-replacing-model). <a href="#fig-9-4">Figure 9.4</a> shows a change of model handled as a release: all cases evaluated, the prompt adjusted, a shadow and a small share, and the old bundle ready.



<a id="fig-9-4"></a>

![A change of model is a release with its own evidence](../../assets/diagrams/rendered/ch09-model-change.png)

*Figure 9.4: A change of model is a release with its own evidence*



<a id="sec_9_4_1"></a>

### 9.4.1 Localizing What Depends on the Model

**Definition.** This tactic collects everything that depends on a certain model in one place.

**Purpose.** It keeps a change small.

**What it includes.** Name and version, parameters, prompt, limits for length, prices, peculiarities of the format. All of this is in the bundle and the adapter. Assumptions outside it are searched for: a test expects a certain wording, a report counts words, a timeout was set for the old model. [Section 3.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch03-quality-attribute-tactics.md#sec-modifiability-testability) describes tactics for modifiability. The list of places is created at the first change and becomes shorter with each further one.

**Why it is needed.** Hidden dependencies do not have the name of the model in them. They look like `max_length = 400`. Nobody finds them with a search, except the customer.

<a id="sec_9_4_2"></a>

### 9.4.2 Fixing Versions

**Definition.** Fixing a version determines the exact model, so that behaviour changes only through a decision.

**Purpose.** It separates changes by the supplier from your own.

**What it includes.** Exact names with a date or version, no aliases. Some suppliers offer only moving names. Then a daily test with a few dozen cases detects shifts. Chen, Zaharia and Zou showed in 2023 how clearly answers of the same service differed between March and June. Dates for the end of a version stand in a calendar with an owner. An end is known months in advance and surprises half of all teams.

**Why it is needed.** “Always the newest” sounds modern and means that somebody else decides about your release date. On this day, the cause of a disturbance is searched for in your own code, where nothing has changed.

<a id="sec_9_4_3"></a>

### 9.4.3 The Course of a Change

**Definition.** This is a fixed procedure for introducing a new model.

**Purpose.** It makes the effort predictable and the risk small.

**What it includes.** Evaluate without adjustment. Look at the differences by group and not only on average. Adjust the prompt, often by deleting. Compare length, duration and cost. Run in shadow operation, then with a small share, then for one function at a time. Keep the old bundle ready for some weeks. Write down what was learned. The *AI Systems Architecture Handbook* describes the effect on segments of users in [Section 23.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-changing-model).

**Why it is needed.** The first change is a project with a steering committee. The fifth is a checklist and three days. In between lies nothing but practice and the willingness to write the list.

<a id="sec_9_4_4"></a>

### 9.4.4 Evaluation as Enabler

**Definition.** Evaluation cases are the condition that allows changes to be made at all.

**Purpose.** They replace the feeling of whether something has become better.

**What it includes.** The cases run against the port and thus against every model. They cover the important segments and the known errors. Their number makes differences of the relevant size visible. A run takes minutes and costs a few euros, so that it is done without asking for permission. <a href="ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">Chapter 10</a> describes the construction. Without cases, there are only two strategies: never change, or change and listen.

**Why it is needed.** Teams without evaluation stay with their model until it is switched off. They then change under pressure of time, without a comparison. They pay twice: for the years with the older model and for the hurried week.

<a id="sec_9_4_5"></a>

### 9.4.5 Preparing for Better Models

**Definition.** This tactic designs components so that they benefit from progress.

**Purpose.** It avoids building aids that the next generation makes superfluous.

**What it includes.** Aids that make up for a weakness of the model are marked, such as splitting a task into five steps. At each change, it is examined whether they can be removed. Checks of facts, rights and limits are not such aids and remain. Knowledge about the business lasts. Tricks for getting around a model do not. The proportion between the two tells how the component will age.

**Why it is needed.** Half of the code of an early assistant consisted of workarounds. The new model needed none of them and performed worse with them than without. Nobody had written down which lines were workarounds, so removing them took longer than writing them.

**Example.** The retailer keeps a table of model changes. The first one of the order assistant took three weeks and caused two incidents. The second took two days plus a week in shadow operation. In the third, the comparison showed that the new model was better on average and 7 points worse for questions with several orders. An aid that numbered the orders for the old model confused the new one. Without it, the value was the best so far. The aid had carried a comment: “Remove when no longer needed.” It was the first time that anybody had followed such a comment.

> [!WARNING]
>
> ### Common Pitfall
>
> Neutrality as an end in itself. To be able to use any model, only what all of them have in common is used. The component does without tools, reuse and structured output. It is exchangeable and mediocre with each of them. Use the abilities in the adapter and keep the port neutral.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a new model is adopted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At every notable improvement | Evaluation is quick, function is important | Benefit early; regular effort |
> | On fixed dates, for instance each quarter | Several components | Plannable; benefit comes later |
> | Only when the old one ends | Stable, unimportant function | Little effort; change under time pressure |

<a id="sec-observability-in-code"></a>

## 9.5 Observability in Code

What the code does not record cannot be asked later. This section defines what belongs in every call.

At system level, the *AI Systems Architecture Handbook* covers traces, their fields and traces of agents in [Section 21.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-ai-traces). <a href="#fig-9-5">Figure 9.5</a> shows one trace identity joining the question, the loaded facts, the model call with its bundle and the reaction of the user.



<a id="fig-9-5"></a>

![One trace connects the user’s question with every call and its version](../../assets/diagrams/rendered/ch09-observability.png)

*Figure 9.5: One trace connects the user’s question with every call and its version*



<a id="sec_9_5_1"></a>

### 9.5.1 What Each Call Records

**Definition.** The basic data are a fixed set of details that is created with every call of a model.

**Purpose.** They allow almost all questions of operation to be answered.

**What it includes.** Bundle and model. Input, reused input and output in tokens. Time to the first word and in total. The reason for the end. Number of attempts. Outcome in terms of the domain. Results of the checks. The identity of the trace. OpenTelemetry defines names for this in its conventions for generative AI. These were still marked as in development in 2026, so the mapping lies in one place. [Section 20.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-instrumentation) describes instrumentation.

**Why it is needed.** The data are created in one place, the adapter, or in twenty. In the second case, the reason for the end is missing in three of them. These three are where the disturbance is.

<a id="sec_9_5_2"></a>

### 9.5.2 Traces Across Steps

**Definition.** A trace connects all steps of an operation, including tools, repetitions and sub-agents.

**Purpose.** It shows where time, cost and errors arise.

**What it includes.** Every step is a section with a beginning and an end. Tools pass the identity on to the services called. The steps of the model and those of ordinary software appear in the same view. From a complaint, one arrives at the trace with the number of the order. Limits of privacy and security apply to the content: references instead of texts, access only for those who need it, short periods of storage.

**Why it is needed.** Without a common trace, the team of the model sees a quick answer, and the team of the order service sees four slow queries. Both are right. The user waited for six seconds, and nobody has a picture of these six.

<a id="sec_9_5_3"></a>

### 9.5.3 Signals for Quality

**Definition.** Signals for quality are measurable signs in operation of whether answers were useful.

**Purpose.** They detect deterioration that technical values do not show.

**What it includes.** Renewed contact within three days. Transfer to a person. Abandonment. Corrections by the user. Rate of rejected outputs. Distribution of topics and languages. A daily sample that people or a checked judge evaluate. Thumbs up and down are weak, because few people press them, and mostly when they are annoyed. [Chapter 21 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch21-detection-response-ai.md#sec-detection-response-ai) treats the detection of attacks against such systems.

**Why it is needed.** All technical curves are green: quick, available, inexpensive. The assistant has been answering a question about the new returns policy wrongly for a week. Only the number of repeated contacts says so, and it stands in the dashboard of another department.

<a id="sec_9_5_4"></a>

### 9.5.4 From an Error to a Case

**Definition.** This path turns an observed error into an evaluation case with little effort.

**Purpose.** It ensures that the same error does not return unnoticed.

**What it includes.** In the view of the trace, there is a button: create case. It takes over the rendered context, the bundle and the answer, removes personal data and asks for the desired result. The case lands in a pull request. A target could be that a confirmed error becomes a case within two days. The number of cases created per month shows whether observation leads to anything.

**Why it is needed.** Errors are discussed in a chat, explained and forgotten. Half a year later, they are discussed again. Somebody remembers having heard about it, and the search in the chat begins.

<a id="sec_9_5_5"></a>

### 9.5.5 Alerts That Lead to Action

**Definition.** These alerts report a deviation for which there is a defined reaction.

**Purpose.** They protect attention.

**What it includes.** Few alerts: outcomes fall below a goal, cost per hour rises above a limit, fallback active for more than an hour. Others are unknown values in a contract and a collapse in the rate of reuse. Each has a short instruction. Fluctuations in quality are not a matter for the night. They belong in the daily overview, because nobody corrects a prompt sensibly at three in the morning. [Section 20.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch20-observability-operability.md#sec-component-slos) describes goals for components.

**Why it is needed.** A model produces variation, and every naive alert reacts to it. After three weeks, everybody has muted the channel. The one important message then arrives in good company.

**Example.** A customer complained that the assistant had promised her a refund of 200 euros. With the order number, the engineer found the trace in a minute. The answer was not from the assistant. It came from an employee who had taken over the conversation afterwards. The assistant’s part was correct, including the handover. “Before, we would have apologized and changed the prompt,” the engineer said. The conversation with the employee was a friendly one. They had been thinking of a different order.

> [!WARNING]
>
> ### Common Pitfall
>
> Recording everything. Complete contexts and answers are stored, “for later analysis”. Later, a data protection officer analyses it. Store basic data for everything, content only for a sample and for errors, cleaned and for a limited time.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much content is recorded.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only basic data and references | Sensitive data, high volume | Little risk; errors harder to reproduce |
> | Content for errors and a sample | Normal case | Good analysis; needs cleaning and periods |
> | Complete content in a protected area | Obligation to keep evidence | Complete; strict access and high responsibility |

<a id="sec-tactics-order-assistant"></a>

## 9.6 Worked Example — Tactics for the Order Assistant

**Context and constraints.** Before the second Christmas, the team wanted to prepare the order assistant for three times the load. Goals had been agreed with the business: an answer within four seconds for 95% of questions, 99.5% useful outcomes, five cents per solved concern at most. The quota at the supplier was limited. Six weeks were left until changes were frozen.

**Alternatives considered.** Three strategies competed.

<a id="tbl-9-1"></a>



Table 9.1: Strategies compared for the order assistant’s qualities

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Reserve more capacity at the supplier | No change to the code | Rejected as the only measure: expensive, does not help in failures |
| Protect every layer as well as possible | Everybody can begin at once | Chosen at first, and later regretted |
| Few tactics, each in one place, with an exercise | Effects can be explained | Chosen after the incident |



**Outcome.** The table shows the state after the revision. Each quality has one number, one or two tactics and one place in the code.

<a id="tbl-9-2"></a>



Table 9.2: Quality goals of the order assistant with tactic and place

| Quality | Goal | Tactic | Place |
|:---|:---|:---|:---|
| Latency | 4 s for 95% | Parallel loading, short answers | Builder, prompt |
| Cost | 5 cents per solved concern | Reuse of the beginning, router | Bundle, router |
| Availability | 99.5% useful outcomes | One retry, circuit breaker, facts without model | Guard in the adapter |
| Modifiability | Change in 3 days | Bundle, cases against the port | Adapter, pipeline |
| Observability | Trace in a minute | Basic data, common identity | Adapter |



<a href="#fig-9-6">Figure 9.6</a> shows how three layers with three attempts each turned one question into 27 calls that used up the quota, and the correction to one place with one retry.



<a id="fig-9-6"></a>

![Three careful layers turned one question into twenty-seven calls](../../assets/diagrams/rendered/ch09-retry-storm.png)

*Figure 9.6: Three careful layers turned one question into twenty-seven calls*



**Costs and measures.** In the end, 95% of questions were answered within 3.6 seconds. A solved concern cost 4.1 cents. On the strongest day, the assistant handled 61,000 questions with 99.6% useful outcomes, including an hour with a disturbed supplier. The work after the incident took nine days, and most of it consisted of removing things.

**Failure scenario.** Three weeks before the freeze, everything seemed ready. The platform team had equipped the gateway with retries, three attempts each. The ordering team had built three attempts into its runtime, with a fallback to a second model. The supplier’s library also tried three times. Nobody had asked for this. It was the default, and it stood on page 40 of the documentation. Each of these protections had been reviewed, tested and praised.

On a Thursday evening, the supplier became slow. It did not fail, it only answered after 12 seconds instead of one. The library gave up after ten and tried again. After three attempts, it reported an error to the gateway, which began anew. The runtime did the same above it. One question from one customer could turn into 27 calls. The supplier, slow because of high load, received many times the load from the retailer.

After four minutes, the quota was exhausted. The circuit breaker did not open, since it counted errors, and most calls had not come to an end yet. When the runtime finally switched to the second model, the wave went with it, as it had the same three layers. Its quota lasted for 50 seconds. The fixed answers from facts, the last way out, would have worked. They were never reached. The deadline of the customer had passed long before, but nobody had passed it on. For 35 minutes, 2,400 customers looked at three dots.

The address check failed too. It used the same quota. Orders could be placed only without a check, and 900 parcels were delayed. That evening’s calls cost 1,900 euros, for answers that nobody received.

“Each of us had done it right,” said the platform lead in the review. This was true, and it was the problem. Nobody had drawn the whole path and counted. The team now drew it on one page, with a number beside each layer. Two of the three layers lost their retries. The remaining one repeats once, only if there is time before the deadline, and never for more than 10% of calls. The breaker counts slowness as an error. Each function has its own share of the quota. A test in the pipeline contains a supplier that never answers. It asks one question and counts the calls that arrive. If there are more than two, the build is red.

> [!NOTE]
>
> ### Review Checklist — Quality Attributes of Model-Backed Components
>
> - □ Each quality has a number, a scenario and an owner.
> - □ The response time is broken down into parts and measured at the user.
> - □ One deadline applies to the whole operation and is passed on.
> - □ Retries happen in exactly one layer, and others are switched off explicitly.
> - □ A test counts how many calls one question can cause.
> - □ Fallbacks have their own quota, run regularly and raise an alert.
> - □ Cost is measured per solved concern and shown in the pull request.
> - □ Models are fixed to exact versions with an end date in the calendar.
> - □ Every call records bundle, tokens, times, reason for the end and outcome.
> - □ Failures of the supplier are practised monthly, including slowness.

*Developed as a case:* [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Qualities arise in the code around the model.
- The shortest way to speed is less output, and it is also the cheapest.
- Compare cost per solved concern and never cost per call.
- Retries in several layers multiply, and each layer looks careful by itself.
- Slowness is a failure that does not count as one unless you define it.
- Aids for a weak model should carry a mark, so that they can be removed.
- A tactic without an exercise is an assumption.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Into which parts can the response time be divided (<a href="#sec-latency-streaming">Section 9.1</a>)?
2.  Why can caching of similar questions be dangerous (<a href="#sec-cost-tactics">Section 9.2</a>)?
3.  Why does the number of attempts multiply (<a href="#sec-availability-fallback">Section 9.3</a>)?
4.  What makes a change of model a routine (<a href="#sec-modifiability-model-change">Section 9.4</a>)?
5.  Which three changes would have shortened the disturbance (<a href="#sec-tactics-order-assistant">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. 
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Richards, M. and Ford, N. *Fundamentals of Software Architecture*, 2nd ed. O’Reilly Media, 2025.
- Dean, J. and Barroso, L. A. “The Tail at Scale”. *Communications of the ACM*, 56(2), 2013.
- Brooker, M. “Timeouts, Retries, and Backoff with Jitter”. Amazon Builders’ Library.
- Chen, L., Zaharia, M. and Zou, J. “FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance”. arXiv 2305.05176, 2023.
- Chen, L., Zaharia, M. and Zou, J. “How Is ChatGPT’s Behavior Changing over Time?”. arXiv 2307.09009, 2023.
- OpenTelemetry. *Semantic Conventions for Generative AI Systems*. Cloud Native Computing Foundation, in development.
- Beyer, B. et al. *Site Reliability Engineering*, 2nd ed. O’Reilly, 2026.
- Beyer, B. et al. *The Site Reliability Workbook*. O’Reilly Media, 2018.
- Majors, C. et al. *Observability Engineering*, 2nd ed. O’Reilly, 2026.

<!-- /library -->

---

← [8. Agent Runtime Design](ch08-agent-runtime-design.md) · [Contents](../../README.md) · [10. Testing and Evaluation in Code](ch10-testing-and-evaluation-in-code.md) →
