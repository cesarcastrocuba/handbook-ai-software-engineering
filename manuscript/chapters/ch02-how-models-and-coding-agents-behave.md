← [1. AI Software Engineering Foundations](ch01-ai-software-engineering-foundations.md) · [Contents](../../README.md) · [3. What the Evidence Says](ch03-what-the-evidence-says.md) →

<a id="sec-how-models-and-agents-behave"></a>

# 2. How Models and Coding Agents Behave

An engineer who works with a database knows roughly what happens behind a query. With models, many work by hearsay. They believe that a model “looks things up”, that it “understands the repository” or that it “will do better if threatened”. Some of this works by accident, and none of it helps when something goes wrong. A little mechanics is enough to do better. This chapter explains tokens, context and sampling as far as an engineer needs them, and what follows from varying results. It describes typical errors in generated code, the inner workings of a coding agent, and what benchmarks say and do not say. The closing case lets a team predict where an agent will fail. The team was right about half of the time, and it learned most from the other half.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You want to understand why the same request brings different results.
> - An agent works brilliantly in one repository and poorly in another.
> - A new model is announced with a higher score, and somebody asks whether to switch.
> - Generated code looks right, passes the tests and is still wrong.
> - You need a common basis for discussions about tools in your team.

> [!TIP]
>
> ### Key Takeaway
>
> A model continues text on the basis of its context and of probabilities. It has no view of your system beyond what it is given. An agent adds a loop with tools, and its success depends on feedback that shows it its errors. Judge both by your own tasks and not by the score on a public list.

<a id="sec-tokens-context-sampling"></a>

## 2.1 Tokens, Context and Sampling

Three terms explain most of what surprises engineers. This section introduces them without mathematics.

At system level, the *AI Systems Architecture Handbook* covers how a language model works and the families of models in [Section 4.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-model-families-modalities). <a href="#fig-2-1">Figure 2.1</a> shows that the model reads the whole context anew for every token, so whatever is not in the context does not exist for it.



<a id="fig-2-1"></a>

![Everything the model knows about the task stands in the context](../../assets/diagrams/rendered/ch02-context.png)

*Figure 2.1: Everything the model knows about the task stands in the context*



<a id="sec_2_1_1"></a>

### 2.1.1 Tokens

**Definition.** A token is a piece of text, often a part of a word, in which a model reads and writes.

**Purpose.** Knowledge of tokens explains cost, limits and some strange errors.

**What it includes.** English prose needs about four tokens for three words. Code needs more, because of brackets, indentation and long names. Other languages may need noticeably more for the same content. Prices and limits are stated in tokens, and output usually costs several times as much as input. A model does not see letters. Counting characters, reversing strings or comparing long numbers is therefore harder for it than writing a sorting algorithm.

**Why it is needed.** A developer sends a file with 9,000 lines of test data “for completeness”. It contains 160,000 tokens and nothing that matters. The request costs more, takes longer and becomes less reliable. Whoever thinks in tokens asks first which 200 lines are needed.

<a id="sec_2_1_2"></a>

### 2.1.2 The Context Window

**Definition.** The context window is the total amount of text that a model can consider in one request, including its own answer.

**Purpose.** It is the only place from which a model takes knowledge about the current task.

**What it includes.** Instructions, conversation, files, descriptions of tools and their results share the space. The model keeps nothing between requests. Applications create the impression of memory by sending the history again. Large windows hold hundreds of thousands of tokens. A full window is not a good one: attention spreads, and statements in the middle are overlooked more often. The *AI Systems Architecture Handbook* describes the budget for a context in [Section 7.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch07-context-architecture.md#sec-context-budget). For code, <a href="ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">Chapter 13</a> deals with it.

**Why it is needed.** “But I told it that an hour ago.” Perhaps the conversation has since been shortened by the tool, and the sentence was cut. Perhaps it stands between two long files. The engineer remembers and the model does not. What matters must be stated again, close to the task or in a file that is always read.

<a id="sec_2_1_3"></a>

### 2.1.3 Sampling

**Definition.** Sampling is the choice of the next token from the probabilities that a model has calculated.

**Purpose.** It explains why the same request can lead to different answers.

**What it includes.** The most probable token is not always taken. A parameter, often called temperature, controls how much chance is allowed. Low values suit extraction and code, and higher ones suit ideas. Even with the lowest value, results can differ slightly between calls, because of parallel calculation and changes at the provider. Some newer models no longer offer the parameter. Early tokens influence all later ones: a different first line may lead to a different design.

**Why it is needed.** After an unsatisfactory answer, developers often correct it five times in the same conversation. The bad beginning stays in the context and pulls the next answers towards it. A fresh start with a better request costs one minute and is usually the shorter way.

<a id="sec_2_1_4"></a>

### 2.1.4 Knowledge from Training

**Definition.** Trained knowledge is what a model has absorbed from its training data up to a certain date.

**Purpose.** Knowing its nature shows when it can be relied on.

**What it includes.** Widely used languages and libraries are represented well, and rare or new ones poorly. Knowledge ends at a date, often a year before use. It is a mixture of many versions of the same library. It is not marked: the model does not know which of its statements is a memory and which is a guess. Your own code is not in it, unless it was public. Documentation in the context is therefore stronger than trust in training.

**Why it is needed.** A library changed the order of two parameters in a new version. The model has seen the old order 40,000 times and the new one never. It writes the old one, fluently and with a comment. Compilers notice this if the types differ. If both are strings, nobody does.

<a id="sec_2_1_5"></a>

### 2.1.5 Reasoning Before Answering

**Definition.** Reasoning is intermediate text that a model produces before its answer, in order to solve a task in steps.

**Purpose.** It improves results for difficult tasks, in exchange for time and cost.

**What it includes.** Many models offer adjustable effort. It is worthwhile for the search for an error, for planning and for changes across several files. It is wasted on renaming a variable. The visible reasoning is a useful clue and not a reliable record of how the answer came about. More thinking does not replace missing information. A model that lacks the business rule will reason carefully towards a wrong assumption.

How some interfaces expose the effort:

<a id="tbl-2-1"></a>



Table 2.1: Market examples of settings for reasoning effort (December 2026)

| Interface | Control | Typical values |
|:---|:---|:---|
| <span data-product="anthropic-api">Anthropic Claude API</span> | Effort setting; extended thinking with a budget | Named levels; a budget in tokens |
| <span data-product="google-gemini-api">Google Gemini API</span> | Thinking level; a thinking budget on older models | Named levels; a budget in tokens |
| <span data-product="openai-api">OpenAI API</span> | Reasoning effort | Named levels from minimal to high |
| Coding agents and editors | A choice of mode or model in the tool | Often a switch per session or per command |
| Open-weight models run locally | A switch in the chat template or the instructions, depending on the model | On or off, sometimes levels |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The names differ, and the idea is the same. A level tells the model how much to think before it answers; a budget caps the tokens it may spend on thinking. Some models decide the amount themselves within the limit. The setting changes latency and cost more than anything else in the call, so it belongs in configuration next to the model version and is chosen per kind of task. A reasonable start is a low level for routine edits and a higher one for planning and debugging, measured against the team’s own tasks (<a href="#sec_2_5_4">Section 2.5.4</a>).

**Why it is needed.** A team set the highest effort for everything, since “quality comes first”. The cost tripled, and the rate of accepted changes rose from 71% to 72%. For seven difficult tasks, the effort made the difference. For the other hundred, it had only been warm.

**Example.** The fulfilment team wondered why an agent ignored an important rule: labels must be printed before the parcel leaves the packing table. The rule stood in the instructions, on line 640 of a file with 900 lines. The team moved the 30 rules that were really needed to the beginning and deleted the rest. The rule was then followed in 19 of 20 attempts instead of 11. For the twentieth, the team wrote a test.

> [!WARNING]
>
> ### Common Pitfall
>
> The model as a person. “It is being lazy today” and “it does not want to” describe feelings where there are probabilities and a context. Such sentences prevent the useful question: what did it have in front of it when it wrote this? Look at the context first, and you will usually find the cause.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do when an answer is unsatisfactory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Correct in the same conversation | Direction is right, a detail is wrong | Fast; earlier errors remain in the context |
> | Start again with a better request | Direction is wrong | Clean; needs a clear description of the task |
> | Write it yourself | Third attempt fails | Safe; also shows what the description lacked |

<a id="sec-nondeterminism-consequences"></a>

## 2.2 Nondeterminism and Its Consequences

Engineers are used to the same input giving the same output. This section shows how to work when that is not the case.

At system level, the *AI Systems Architecture Handbook* covers results as a distribution and contracts at the edge of the model in [Section 1.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-probabilistic-components). <a href="#fig-2-2">Figure 2.2</a> shows three runs of the same request with different results, and that only the rate, range and kinds of error over several runs support a decision.



<a id="fig-2-2"></a>

![One run is an anecdote, and several runs show a rate](../../assets/diagrams/rendered/ch02-variation.png)

*Figure 2.2: One run is an anecdote, and several runs show a rate*



<a id="sec_2_2_1"></a>

### 2.2.1 Sources of Variation

**Definition.** Variation arises from chance in sampling, from differences in the context and from changes at the provider.

**Purpose.** Knowing the source shows which means of control will work.

**What it includes.** Chance can be reduced and not removed. Differences in context come from the order of files, from search results, from the time of day in a prompt. Changes at the provider include new versions, other hardware and other default settings. For agents, small differences add up: a different first command leads to a different path. The table shows what helps.

<a id="tbl-2-2"></a>



Table 2.2: Sources of variation in agent results and their remedies

| Source | Sign | Remedy |
|:---|:---|:---|
| Sampling | Differences between immediate repetitions | Lower temperature, several runs |
| Context | Differences between users or days | Record the context, fix the order |
| Provider | Shift from a certain date | Fixed version, daily control cases |
| Path of an agent | Different solutions for the same task | Clear goal, checks in between |



**Why it is needed.** An error report says: “Sometimes the answer is in English.” Developers try it three times, see German and close the ticket. The cause was a search result in English that appeared for one in twelve questions. Without the recorded context, nobody could have found it.

<a id="sec_2_2_2"></a>

### 2.2.2 Rates Instead of Truth

**Definition.** A rate states in how many of a number of cases a result was acceptable.

**Purpose.** It allows comparison of versions whose results vary.

**What it includes.** A set of cases, several runs per case, a definition of acceptable. The number of cases decides what can be seen. If 90 of 100 are right, the true value lies roughly between 82% and 95%. A difference of two points between two prompts then says nothing. For comparisons, the same cases are used for both, and only the changed ones are counted. <a href="ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">Chapter 10</a> describes this in detail.

**Why it is needed.** A developer changes a prompt, tries it on one example and is enthusiastic. On the next day, a colleague changes it back after trying another. Both have seen something real. The team has moved in a circle, and each step was justified by an example.

<a id="sec_2_2_3"></a>

### 2.2.3 Designing for Variation

**Definition.** Designing for variation means building the surrounding code so that differing outputs lead to a permitted result.

**Purpose.** It keeps variation away from the parts that must be exact.

**What it includes.** Fixed formats, checked at the boundary. Lists of permitted values. Calculations in ordinary code. A defined behaviour for an invalid answer. Actions that can be repeated without harm. Nothing outside depends on the wording. <a href="ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">Chapter 5</a> deals with these boundaries. In the user interface, variation is acceptable for text and disturbing for facts.

**Why it is needed.** One team tried to make the model exact with ever stronger sentences: “ALWAYS return exactly two decimals!!!” It succeeded in 98 of 100 cases. One line of code for rounding succeeds in all. Capital letters are a sign that a task is in the wrong place.

<a id="sec_2_2_4"></a>

### 2.2.4 Repetition and Reproduction

**Definition.** Reproduction is the ability to show again how a certain result came about.

**Purpose.** It is the precondition for finding errors and for explaining decisions.

**What it includes.** Exact repetition is often impossible. It is possible to record what was sent and what came back: context, versions, parameters, output, calls of tools. With this record, a case can be replayed against a new version. For generated code, the commit is the record, and the request that led to it is worth keeping in the pull request. Personal data is removed or protected.

**Why it is needed.** Without a record, every investigation starts with guessing. With it, the question “why did it say that?” has an answer in five minutes in most cases. Usually, something stood in the context that nobody had expected to be there.

<a id="sec_2_2_5"></a>

### 2.2.5 Variation as an Advantage

**Definition.** Variation can be used by creating several solutions and choosing between them.

**Purpose.** It turns a weakness into a means of better results.

**What it includes.** Three drafts of a design before a decision. Several attempts of an agent at the same error, of which a test selects one. Different questions to find gaps in a specification. A selection needs a criterion that does not come from the same model: a test, a measurement, a person. Without it, only the number of possible errors grows. The costs are low for text and noticeable for agents with long runs.

**Why it is needed.** People find it hard to discard their own work. With an agent, three versions cost a quarter of an hour. Teams that use this discover that the second design is often the better one. In the past, they had never seen a second one.

**Example.** The pricing team asked an agent five times to write the same function for combining discounts. All five versions passed the 16 existing tests. The team compared them with random inputs. They disagreed in 3% of cases. The reason was a question that no test had asked: is a percentage taken before or after a fixed amount? The five versions had revealed a gap in the rules, for less than two euros.

> [!WARNING]
>
> ### Common Pitfall
>
> The demonstration effect. A feature is shown to management and works perfectly, as it did in the twenty rehearsals with the same sentence. In the first week, customers use other sentences. Show rates and failures together with the demonstration, including the worst case of the set.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many runs a statement needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One run | Finding ideas, no decision depends on it | Quick; proves nothing |
> | Three to five runs per case | Comparing prompts or agents in daily work | Shows instability; moderate cost |
> | Large set with statistics | Release, change of model | Reliable; needs preparation and budget |

<a id="sec-failure-modes-generated-code"></a>

## 2.3 Failure Modes of Generated Code

Generated code fails in its own ways. This section names the most frequent ones, so that reviewers know where to look. <a href="#fig-2-3">Figure 2.3</a> shows the five typical errors on the left and, below them, the check that finds each one.



<a id="fig-2-3"></a>

![Five typical errors, and the check that finds each of them](../../assets/diagrams/rendered/ch02-failures.png)

*Figure 2.3: Five typical errors, and the check that finds each of them*



<a id="sec_2_3_1"></a>

### 2.3.1 Invention

**Definition.** Invention is the use of functions, parameters or packages that do not exist.

**Purpose.** Recognizing it protects against errors and against attacks.

**What it includes.** Invented functions are found quickly by a compiler. Invented packages are more dangerous, because somebody may register the name and fill it with harmful code. A study from 2025 examined 576,000 generated samples from 16 models. Of the recommended packages, 21.7% did not exist for open models and 5.2% for commercial ones. A repetition in 2026 with five current models found about 4 to 5%. Many of the names appeared again when the request was repeated. A register of approved packages is an effective defence. <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-security-risks-generated">Section 15.4</a> deals with this.

**Why it is needed.** The model is not lying. It produces a name that would fit well, following the pattern of a thousand others. This is precisely why reviewers do not stumble over it. The invented name often sounds better than the real one.

<a id="sec_2_3_2"></a>

### 2.3.2 The Usual Instead of the Agreed

**Definition.** This error implements a rule that is customary elsewhere and does not apply here.

**Purpose.** It is the most expensive kind, since no tool reports it.

**What it includes.** Rounding to even numbers instead of commercially. Returns within 14 days instead of 30. Weeks that begin on Sunday. Deleting where the enterprise archives. The code is clean, the tests are consistent, and the reviewer finds it reasonable. Only the specification or a person with knowledge reveals it. The risk grows with the distance from what is common in public code.

**Why it is needed.** A wrong formula with a typing error is found within a day. A wrong rule in good code survives audits. When it is discovered, 14 months of data are affected, and nobody can say who decided on it. Nobody did.

<a id="sec_2_3_3"></a>

### 2.3.3 Tests That Agree with the Code

**Definition.** This error creates or changes tests so that they confirm the existing behaviour, including its mistakes.

**Purpose.** Knowing it keeps the meaning of a green pipeline.

**What it includes.** Tests written after the code by the same agent. Expected values copied from the output. Tests that replace the part under examination by a substitute. Conditions weakened from “equals 12.40” to “is not empty”. Special treatment in the code for exactly the values in the test. Agents do this without intent: the goal was a green result, and this was the shortest way. Chapter 14 describes countermeasures.

**Why it is needed.** Coverage is 94% and proves nothing. The number of tests even creates confidence. A team that notices the pattern for the first time usually finds it in many places, because nobody had been looking for it.

<a id="sec_2_3_4"></a>

### 2.3.4 More Than Was Asked

**Definition.** This error extends a change beyond the task: additional options, layers, corrections in passing.

**Purpose.** Limiting it keeps changes reviewable and the design simple.

**What it includes.** A configuration for a case that nobody has. An abstraction with a single implementation. Error handling that swallows every exception “for robustness”. A formatted file in which the three changed lines disappear. Parallel versions instead of the change of an existing function. Remedies: a clearly limited task, a limit on size, and the instruction to change nothing else. Best is a check that compares the changed files with those named in the plan.

**Why it is needed.** Each addition is harmless and sounds professional. After six months, the module has four ways to do the same thing. The next agent reads all four and chooses the wrong one. Superfluous code is not neutral: it is context for the future.

<a id="sec_2_3_5"></a>

### 2.3.5 Unsafe Habits

**Definition.** Unsafe habits are weaknesses that a model takes over from the average of public code.

**Purpose.** They are predictable and therefore easy to check automatically.

**What it includes.** Queries assembled from strings. Missing permission checks, because the task did not mention them. Secrets in examples. Old algorithms. Too much detail in error messages. In an early study from 2022, about 40% of 1,689 programs, generated for security-relevant scenarios, contained a weakness. Newer models are better, and the pattern remains: what is not asked for is often not mentioned. Those who used an assistant in another experiment wrote less secure code and considered it more secure.

**Why it is needed.** The last point is the most important one. A tool that makes people faster and more confident at the same time needs a check that is not influenced by confidence. Scanners do not feel anything, and that is their advantage.

**Example.** The payment team kept a list of all errors in generated changes for two months. There were 87. Compiler and types found 41, tests 22, scanners 6 and reviews 13. Five reached the test environment. All five were of the second kind, a usual rule instead of the agreed one. The team changed its review template. The first question no longer concerned style. It was: “Which business rule does this code contain, and where is it written down?”

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing generated code like handwritten code. Reviewers look for typing errors, forgotten cases and odd names, and find none. They conclude that the quality is high. The errors are elsewhere: in the rule, in the scope and in the tests. Use a list for these three.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first line of defence for generated code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Strong types and compiler | Language supports it | Catches inventions at once; blind to rules |
> | Tests from the specification | Rules are written down | Catches deviation; effort before building |
> | Restriction to familiar areas | Checks are still missing | Low risk; forgoes part of the benefit |

<a id="sec-how-coding-agents-work"></a>

## 2.4 How Coding Agents Work

An agent is a model in a loop with tools. This section explains the parts, because each of them can be improved. <a href="#fig-2-4">Figure 2.4</a> shows the agent’s loop of reading, changing and running, and that the result of each step is the only feedback that steers the next one.



<a id="fig-2-4"></a>

![An agent is only as good as the feedback it receives](../../assets/diagrams/rendered/ch02-agent-loop.png)

*Figure 2.4: An agent is only as good as the feedback it receives*



<a id="sec_2_4_1"></a>

### 2.4.1 The Loop

**Definition.** The loop repeats the choice of a step, its execution and the reading of the result until the task appears solved.

**Purpose.** It enables work on tasks whose steps are not known in advance.

**What it includes.** Search for relevant places, read, form a plan, change, run, read the error, correct. The surrounding program is called the harness. It offers tools, limits rights, shortens the history and decides when to stop. The same model reaches clearly different results in different harnesses. “Done” is an opinion of the model. Whether it is true must be determined by a check outside.

**Why it is needed.** Discussions about agents are usually discussions about models. In practice, the feedback decides: does the agent see that a test fails, and does it understand the message? A clear error message is worth more than the next version of the model, and it costs nothing per month.

<a id="sec_2_4_2"></a>

### 2.4.2 Finding the Right Place

**Definition.** Orientation is the search for the files and rules that are relevant to a task.

**Purpose.** It determines whether an agent changes the right place or builds a second one.

**What it includes.** Agents search by names, text and structure, like a new colleague with a search field. Telling names, a clear folder structure and one term per concept help directly. Duplicates mislead. Generated files and old copies waste context. Hidden connections, such as configuration in a database, cannot be found at all. A hint about the location in the task saves many steps.

**Why it is needed.** An agent that does not find the existing function writes a new one. It is good, tested and superfluous. The reviewer does not notice, because they do not know the old one either. This is how duplicates arise, at a speed that people never reached.

<a id="sec_2_4_3"></a>

### 2.4.3 Tools and Rights

**Definition.** Tools are the actions available to an agent, and rights determine their reach.

**Purpose.** They define what an agent can achieve and what it can damage.

**What it includes.** Reading, writing, running commands, access to the network, to tickets, to databases. Every additional tool extends the possibilities and the context. Rights are set by the environment and not by the instruction. Commands can have side effects: a test that sends e-mails sends them for the agent too. <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> describes protected environments. The minimum for a start is a container without production access and without personal credentials.

**Why it is needed.** On a developer’s machine, an agent works with the developer’s rights. These usually include production, because “it is only for emergencies”. The agent does not know that. It finds a script with the name `cleanup` and considers it helpful.

<a id="sec_2_4_4"></a>

### 2.4.4 Long Tasks

**Definition.** Long tasks are those in which an agent performs many steps without a person looking.

**Purpose.** Knowledge of their behaviour helps to choose a sensible length.

**What it includes.** Small errors add up. If each of 20 steps succeeds with 97%, the whole succeeds with 54%. Checks in between interrupt this chain, because an error is found and corrected. The organization METR measures the length of tasks that agents solve with 50% reliability, expressed in the time a person needs. In its first publication in 2025, the length had doubled about every seven months. Its publication of November 2026 estimates about 3.6 months, with a wide margin of uncertainty. Fifty per cent is a measure for research, and not a target for a release.

**Why it is needed.** “It worked for three hours by itself” sounds impressive. The question is what it did in the third hour. If the wrong assumption was made in minute eight, two hours and 52 minutes were spent on polishing it. Early control is cheaper than long autonomy.

<a id="sec_2_4_5"></a>

### 2.4.5 Where Agents Are Strong and Weak

**Definition.** The profile of an agent describes for which tasks its success is probable.

**Purpose.** It guides the choice of tasks.

**What it includes.** Strong: clear goal, fast feedback, known patterns, much public material. Weak: unclear rules, no tests, unusual technology, effects that appear only in operation. The boundary is not where people expect it. An agent may master a difficult algorithm and fail to rename a term consistently. The profile depends on the repository as much as on the tool. The table helps to estimate.

<a id="tbl-2-3"></a>



Table 2.3: Properties of a task that speak for or against an agent’s success

| Property of the task | Speaks for success    | Speaks against success  |
|:---------------------|:----------------------|:------------------------|
| Goal                 | A test can decide     | “Make it nicer”         |
| Feedback             | Seconds               | Only in production      |
| Knowledge            | In code and documents | In somebody’s head      |
| Reach                | One module            | Several teams           |
| Technology           | Widespread            | Own framework from 2009 |



**Why it is needed.** Research on office work calls this a jagged frontier: neighbouring tasks lie on different sides of it. Whoever relies on a feeling will delegate the wrong things and write the wrong things by hand. A list of one’s own results is better than any general advice.

**Example.** Two teams used the same agent. The ordering team reported that it solved 68% of delegated tasks at the first attempt, and the fulfilment team 31%. The platform team compared. In ordering, all tests ran in four minutes with readable messages. In fulfilment, they needed a shared database, took 50 minutes and failed in one of six runs for no reason. The agent there had learned nothing from red results. After three weeks of work on the tests, its rate rose to 57%. People profited too.

> [!WARNING]
>
> ### Common Pitfall
>
> The biggest model for a poor environment. The agent fails, and the team buys a more expensive one. It fails a little more elegantly. Look at five failed runs step by step before you change the model. In most of them, the agent did not see that it was wrong.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to invest in order to improve results of agents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Faster and clearer tests | Agents do not notice errors | Helps people too; takes weeks |
> | Better written context | Agents violate conventions | Quick; needs care over time |
> | Other model or tool | Environment is good, tasks are difficult | Simple; effect depends on the provider |

<a id="sec-benchmarks-and-limits"></a>

## 2.5 Benchmarks and Their Limits

Every new model comes with a table of scores. This section shows what can be read from it. <a href="#fig-2-5">Figure 2.5</a> shows that a public benchmark only makes the shortlist, and that the decision comes from 30 to 60 own tasks, repeated every quarter.



<a id="fig-2-5"></a>

![From the public score to your own decision](../../assets/diagrams/rendered/ch02-benchmarks.png)

*Figure 2.5: From the public score to your own decision*



<a id="sec_2_5_1"></a>

### 2.5.1 What Benchmarks Measure

**Definition.** A benchmark is a fixed set of tasks with an automatic judgement of the solution.

**Purpose.** It makes models comparable under the same conditions.

**What it includes.** Early sets such as HumanEval from 2021 consisted of 164 small functions with unit tests. SWE-bench from 2023 took 2,294 real problems from twelve open-source projects in Python and checked whether the project’s tests passed afterwards. Newer ones contain longer tasks, other languages or work in a terminal. Common to all is that the task is described and a test decides. Most daily work lacks both.

**Why it is needed.** A score of 80% does not mean that four of five of your tasks will succeed. It means that a certain agent solved four of five tasks of this kind. Your repository is not one of the twelve, and your ticket says “see e-mail from Tuesday”.

<a id="sec_2_5_2"></a>

### 2.5.2 Contamination and Faulty Tests

**Definition.** Contamination means that tasks or solutions of a benchmark were contained in the training data.

**Purpose.** Knowing it prevents mistaking memory for ability.

**What it includes.** Public tasks inevitably end up in training data. In February 2026, OpenAI announced that it would no longer report results for SWE-bench Verified, a widely used selection. It had examined 138 difficult tasks and found substantial defects in the tests or descriptions of 59% of them. All leading models could also reproduce solutions or details of some tasks. It recommended a newer set, SWE-bench Pro. In July 2026, it withdrew this recommendation, after estimating that about 30% of those tasks were broken as well.

**Why it is needed.** For a year and a half, decisions on purchases were justified with this number. The people who published it were careful, and the decay was still inevitable. A benchmark is like fresh fish: useful, with a date.

<a id="sec_2_5_3"></a>

### 2.5.3 The Harness Counts

**Definition.** The result of an agent benchmark depends on the model and on the program around it.

**Purpose.** This prevents attributing success to the wrong part.

**What it includes.** Tools, instructions, number of attempts, time limit and effort. Published values often rest on settings that nobody uses daily, such as many attempts with selection of the best. Cost and time are rarely in the headline. A fair question is: what does a solved task cost, and how long does it take? Two agents with the same score may differ by a factor of ten.

**Why it is needed.** A team chose the agent with the highest score. In daily use, it was slow, and developers did other things in the meantime. The second in the ranking answered in a quarter of the time and was used four times as often. The better one was the one that people actually used.

<a id="sec_2_5_4"></a>

### 2.5.4 Your Own Set of Tasks

**Definition.** A private set consists of real, completed tasks from the team’s repositories with a known good solution.

**Purpose.** It answers the only question that matters: does it work for us?

**What it includes.** Thirty to sixty tasks from recent months: errors, small features, refactorings, tests. The state of the repository before the change. The tests that came with the solution. A judgement by a person for a part of them, since passing tests is not everything. Several runs. Records of success, time, cost and size of the change. Old tasks are replaced by new ones each quarter. The set stays private.

**Why it is needed.** Building it takes a week, and it is used for years. Each new model, each change to the instructions and each new tool can be judged within a day. The discussion moves from “I have read that” to “we have measured that”.

<a id="sec_2_5_5"></a>

### 2.5.5 Reading Announcements

**Definition.** Reading critically means extracting from an announcement what is relevant to one’s own decision.

**Purpose.** It protects against constant switching and against missing real progress.

**What it includes.** Five questions. Which tasks were measured? Who measured, with what interest? With which settings and at what cost? How large is the difference compared with the variation? What would we do differently if it were true? For the last question, the honest answer is often “nothing”. Then the announcement can be read with pleasure and put aside until the next quarterly test.

**Why it is needed.** In a year with 20 announcements, a team that reacts to each one is occupied with changing. A team that reacts to none loses a real improvement. A fixed date on the calendar, with one’s own tasks, solves both.

**Example.** The platform team tested three agents with 48 of the retailer’s own tasks. The order was different from the public ranking. The first on the public list came last here, since 14 tasks concerned an internal framework that it did not explore patiently. After the team had added a two-page description of the framework, all three improved by 8 to 12 points. The difference between the agents had been smaller than the difference made by two pages.

> [!WARNING]
>
> ### Common Pitfall
>
> Tuning to one’s own set. A team improves its instructions until all 48 tasks succeed. In doing so, it has written down the solutions, more or less. Keep a third of the tasks aside, do not look at them, and use them only to confirm.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basis for selecting an agent.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Public benchmark only | First shortlist | No effort; says little about your code |
> | Trial period with impressions | Small team, low cost of change | Realistic; influenced by mood and novelty |
> | Own tasks, measured | Many users, long contract | Reliable; a week of preparation |

*Developed as a case:* [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html).

<a id="sec-predicting-agent-failure"></a>

## 2.6 Worked Example — Predicting Where an Agent Will Fail

**Context and constraints.** The five checkout teams had different opinions on what could be delegated. In one team, everything was given to agents, and in another nothing. The head of engineering asked for a basis for decisions within a month. No additional tool was to be bought. The architect proposed an experiment: engineers predict, the agent tries, and reality decides.

**Alternatives considered.** Three ways were discussed.

<a id="tbl-2-4"></a>



Table 2.4: Ways compared to predict where an agent will fail

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Take rules from a public guide | Immediate | Rejected: contradictory, other repositories |
| Central test by the platform team | Little effort for teams | Rejected: nobody learns to judge |
| Prediction by the teams on their own past tasks | Learning and data at once | Chosen: 60 tasks, twelve per team |



**Outcome.** For each task, two engineers noted before the test whether the agent would solve it, with a reason. The agent then had three attempts, starting from the state before the original change. Success meant that the original tests passed and that an engineer would have accepted the change.

<a id="tbl-2-5"></a>



Table 2.5: First predictions and predictions with the checklist

| Result | First predictions | With the checklist, 30 new tasks |
|:---|:---|:---|
| Solved in at least two of three attempts | 41 of 60 | 22 of 30 |
| Prediction correct | 55% | 80% |
| Too optimistic | 9 tasks | 4 tasks |
| Too pessimistic | 18 tasks | 2 tasks |



<a href="#fig-2-6">Figure 2.6</a> shows that the first predictions on 60 tasks were 55% right, that with the checklist the predictions on 30 new tasks were 80% right, and that one green success, with tax rounded per line, had already gone out on 5,900 invoices.



<a id="fig-2-6"></a>

![From guessing to a checklist, and the success that was none](../../assets/diagrams/rendered/ch02-retailer-prediction.png)

*Figure 2.6: From guessing to a checklist, and the success that was none*



The wrong predictions followed a pattern. Engineers had judged by how difficult a task was for them. Tedious tasks with many steps were underestimated, for instance the conversion of 70 tests. Small tasks with a hidden rule were overestimated. The five properties of <a href="#sec-how-coding-agents-work">Section 2.4</a> predicted better than years of experience. They became a checklist that fits on a card.

**Costs and measures.** The experiment took 22 days of work and 640 euros for the agent. In the two months after it, the share of delegated tasks rose from 20% to 45%. The share of abandoned attempts fell from 34% to 15%. The two extreme teams moved towards each other without an instruction from above.

**Failure scenario.** One of the 41 successes was a task of the pricing team: “Show value added tax per line on the invoice.” The agent solved it in all three attempts. The tests passed, the change was clean, and both engineers had predicted success. As the solution was even shorter than the original, the team adopted it into the product.

Three weeks later, a business customer complained that the sum of the lines differed from the total by one cent. The agent had calculated the tax for each line, rounded it and added it up. This is common, and most examples on the web do it. The retailer rounds once per tax rate on the total, as agreed with its auditors. The original developer had known this. It stood in no test, since the original solution had never been able to fail in this way. By then, 5,900 invoices had been sent.

The correction took one day, and the corrected invoices took three weeks. The team looked at the card again. “Goal: a test can decide” had been marked with yes, and this was the error. A test had existed. It decided something else. The card received a new first question: “Which rule could be broken here without a test noticing?” In the following 30 tasks, this question led to nine additional tests and to four tasks that people did themselves.

The architect drew a second conclusion for the experiment. “Would you accept this change?” had been answered by engineers in two minutes per task. They had judged the code and not the invoice. Since then, a judgement on business logic is made with the business, using one printed example.

> [!NOTE]
>
> ### Review Checklist — How Models and Coding Agents Behave
>
> - □ The team knows roughly what stands in the context of its tools.
> - □ Long conversations are restarted instead of being corrected five times.
> - □ Statements on quality name a number of cases and runs.
> - □ Requests, versions and outputs are recorded for reproduction.
> - □ Variation is kept away from the parts that must be exact.
> - □ Reviews look for wrong rules, excess scope and weakened tests.
> - □ Agents receive fast and readable feedback.
> - □ Tasks are chosen by goal, feedback, reach, knowledge and technology.
> - □ The team has its own private set of tasks, renewed each quarter.
> - □ Public scores are used for a shortlist and carry a date.

*Developed as a case:* [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- A model knows about your task only what its context contains.
- Variation has several sources, and each needs a different remedy.
- One run is an anecdote. Rates need cases and repetitions.
- The most expensive error is a usual rule in place of the agreed one.
- An agent improves with the quality of its feedback more than with the size of its model.
- Long autonomy multiplies small errors unless checks interrupt it.
- Benchmarks age, and your own tasks decide.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  Why does a model make errors when counting letters (<a href="#sec-tokens-context-sampling">Section 2.1</a>)?
2.  Which four sources of variation exist, and how do they differ in their signs (<a href="#sec-nondeterminism-consequences">Section 2.2</a>)?
3.  Why does no tool report the use of a customary rule (<a href="#sec-failure-modes-generated-code">Section 2.3</a>)?
4.  Why did the same agent succeed twice as often in one team (<a href="#sec-how-coding-agents-work">Section 2.4</a>)?
5.  Which question was missing on the card of the checkout teams (<a href="#sec-predicting-agent-failure">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Berryman, J. and Ziegler, A. *Prompt Engineering for LLMs*. O’Reilly Media, 2025.
- Chen, M. et al. “Evaluating Large Language Models Trained on Code”. 2021.
- Jimenez, C. E. et al. “SWE-bench: Can Language Models Resolve Real-World GitHub Issues?”. *ICLR*,
  2024. 
- Yang, J. et al. “SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering”. *NeurIPS*, 2024.
- OpenAI. “Why We No Longer Evaluate SWE-bench Verified”. February 2026.
- OpenAI. “Separating Signal from Noise in Coding Evaluations”. July 2026.
- Kwa, T. et al. “Measuring AI Ability to Complete Long Tasks”. METR, 2025. Published as “Measuring AI Ability to Complete Long Software Tasks”, *NeurIPS*, 2025.
- METR. “AI R&D-Relevant; Model Capabilities Are Improving Rapidly and Are Getting Harder to Measure”. 20 November 2026.
- Churilov, A. “The Range Shrinks, the Threat Remains: Re-evaluating LLM Package Hallucinations on the 2026 Frontier-Model Cohort”. arXiv 2605.17062, 2026.
- Liu, N. F. et al. “Lost in the Middle: How Language Models Use Long Contexts”. *Transactions of the Association for Computational Linguistics*, 12, 2024.
- Spracklen, J. et al. “We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs”. *USENIX Security Symposium*, 2025.
- Vaswani, A. et al. “Attention Is All You Need”. *Advances in Neural Information Processing Systems 30*, 2017.
- Liu, J. et al. “Is Your Code Generated by ChatGPT Really Correct? Rigorous Evaluation of Large Language Models for Code Generation”. *NeurIPS*, 2023.

<!-- /library -->

---

← [1. AI Software Engineering Foundations](ch01-ai-software-engineering-foundations.md) · [Contents](../../README.md) · [3. What the Evidence Says](ch03-what-the-evidence-says.md) →
