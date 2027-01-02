← [The AI-Era Software Architect and Engineer Role](../front-matter/ai-era-software-architect-and-engineer-role.md) · [Contents](../../README.md) · [2. How Models and Coding Agents Behave](ch02-how-models-and-coding-agents-behave.md) →

<a id="sec-ai-software-engineering-foundations"></a>

# 1. AI Software Engineering Foundations

Two changes reached software teams at the same time. The products began to contain models, and the code began to be written by them. In the first case, a component answers differently on Tuesday than on Monday. In the second, a colleague who never sleeps delivers 400 lines before the coffee is ready, and nobody has read them. Both changes touch the same people, the same repository and the same architecture. They are usually discussed apart, by different teams with different words. This book treats them together, because an engineer now meets both before lunch. This chapter distinguishes the two, shows what stays the same and what really changes, and follows a change through its life. It closes with five checkout teams that drew a map of all their AI and still missed the most active contributor.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Your team builds features that call a model, writes code with agents, or does both.
> - Discussions about “AI in development” mix two different subjects.
> - You must explain what an experienced engineer still has to know.
> - Nobody can say which parts of the code were generated, and by which tool.
> - Responsibilities between architects, engineers and platform teams have become unclear.

> [!TIP]
>
> ### Key Takeaway
>
> Software with models needs engineering because its behaviour varies. Software by agents needs engineering because its volume grows faster than understanding. The answer to both is the same: clear boundaries, executable checks, small steps and a person who answers for the result.

<a id="sec-with-models-by-agents"></a>

## 1.1 Software with Models and Software by Agents

The word “AI” hides two kinds of work. This section separates them and shows where they meet.

At system level, the *AI Systems Architecture Handbook* covers the system around the model and its five kinds of parts in [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of). <a href="#fig-1-1">Figure 1.1</a> shows that the two kinds of change meet in one repository, where models make behaviour vary and agents make the volume of code grow.



<a id="fig-1-1"></a>

![Models in the product and agents in the process meet in one repository](../../assets/diagrams/rendered/ch01-two-subjects.png)

*Figure 1.1: Models in the product and agents in the process meet in one repository*



<a id="sec_1_1_1"></a>

### 1.1.1 Software with Models

**Definition.** Software with models contains at least one component whose result comes from a learned model at runtime.

**Purpose.** The term marks the parts whose correctness cannot be proved by reading the code.

**What it includes.** Language models that answer, summarize, extract or plan. Predictive models for demand, prices or fraud. Everything around them: assembly of the context, validation of the output, tools, fallbacks and records. Typical proportions are surprising. In the retailer’s order assistant, the call to the model takes 11 lines, and the shell around it takes 1,740. The system view is the subject of the *AI Systems Architecture Handbook*, from [Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of) onwards. This book stays inside the component and its repository.

**Why it is needed.** A developer who meets such a component for the first time looks for the bug in the code. There is none. The same function with the same input returned a different sentence. Unless the team treats variation as a property, it will spend days hunting it as an error.

<a id="sec_1_1_2"></a>

### 1.1.2 Software by Agents

**Definition.** Software by agents is code, tests, configuration or documentation that a coding agent has written or changed.

**Purpose.** The term draws attention to how the code came into being, which decides how it must be checked.

**What it includes.** Three degrees. Completion proposes the next lines while a person types. Conversation produces a function or an explanation on request. Delegation gives an agent a task, and it reads files, changes them, runs commands and returns with a pull request. The degrees differ in what a person has seen. With completion, somebody has looked at every line. With delegation, perhaps nobody has. The product itself may contain no model at all.

**Why it is needed.** Generated code looks like other code. It has good names, comments and even tests. The usual signals of haste are missing: no typing errors, no half-finished branch. Reviewers who relied on these signals without knowing it have lost an instrument.

<a id="sec_1_1_3"></a>

### 1.1.3 Where Both Meet

**Definition.** The overlap contains software with models that is itself written by agents.

**Purpose.** Recognizing it prevents gaps between two sets of rules.

**What it includes.** Prompts written by a model for another model. Evaluation cases generated by the same model family that will be tested. Tools whose descriptions an agent wrote and another agent will read. Agents that change the instructions of agents. In each case, one source of error is on both sides of a check. The rule is independence: the instrument that checks must not come from the same hand as the thing checked.

**Why it is needed.** A team lets an agent write a prompt and the 50 test cases for it. All 50 pass. This is not evidence. It shows that the agent agrees with itself. The mistake is easy to make, since each step alone follows the rules.

<a id="sec_1_1_4"></a>

### 1.1.4 Four Kinds of Code

**Definition.** The four kinds result from two questions: does the component contain a model, and did an agent write it?

**Purpose.** They let a team choose the checks that fit instead of one procedure for everything.

**What it includes.** The table shows the four fields with their main risk and their most effective check. Most repositories contain all four, often in neighbouring folders. The classification takes a minute per component. It is written down in the description of the component, because it changes more often than people think.

<a id="tbl-1-1"></a>



Table 1.1: Four kinds of code, their main risk and the most effective check

| Kind | Example | Main risk | Most effective check |
|:---|:---|:---|:---|
| Written by people, no model | Payment capture | Ordinary errors | Tests, review |
| Written by agents, no model | Export of invoices | Code nobody understands | Tests from the specification, small changes |
| Written by people, with model | Order assistant | Varying behaviour | Evaluation, validation at the boundary |
| Written by agents, with model | Summary of store notes | Same error in product and check | Independent cases, human judgement |



**Why it is needed.** One process for all four is either too strict or too loose. If a typing correction needs an evaluation run, people avoid it. If a generated prompt is merged like a typing correction, customers become the evaluation.

<a id="sec_1_1_5"></a>

### 1.1.5 What This Book Does Not Cover

**Definition.** The boundary of the book states which questions other books answer.

**Purpose.** It lets readers find the right depth quickly.

**What it includes.** Strategy, policy, risk tiers and platforms of the enterprise belong to the *Enterprise AI Governance Handbook* ([Section 1.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch01-enterprise-ai-foundations.md#sec-enterprise-system-software-levels)). Goals, patterns, retrieval, topologies, release and operation of a whole system belong to the *AI Systems Architecture Handbook* ([Section 1.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch01-ai-systems-architecture-foundations.md#sec-what-ai-system-is-made-of)). The security of generated code in the delivery chain is described in [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development), and a compact introduction to the subject in [Chapter 25 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch25-ai-in-software-architecture.md#sec-ai-software-architecture). This book deals with the component, the repository and the team. It assumes that somebody has already decided to build.

**Why it is needed.** A question such as “may we send this data to a model?” comes up in a code review. It cannot be answered there. An engineer needs to know which decision exists and who made it. They do not have to invent one between two comments.

**Example.** The retailer’s ordering team had one guideline called “Working with AI”. Page one said that prompts must be tested. Page two said that generated code must be reviewed. A new colleague asked which page applied to a tool description that an agent had written for the order assistant. Nobody knew. The team replaced the guideline by the table of four kinds. The tool description fell into the last field, needed cases written by a person, and failed two of twelve.

> [!WARNING]
>
> ### Common Pitfall
>
> One word for everything. A steering group reports “AI adoption of 80%”. It adds developers with an assistant, features with a model and a chatbot in the canteen. The number cannot be improved, because nobody knows what it counts. Name the subject first: in the product, or in the process.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to organize the rules for both subjects.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One common guideline with two chapters | Same people do both | Short, consistent; overlaps are visible |
> | Separate rules and owners | Large specialist groups | Depth; questions fall between them |
> | Rules per kind of code, checked in the pipeline | Good automation exists | Little to read; needs care for the checks |

<a id="sec-what-stays-the-same"></a>

## 1.2 What Stays the Same

Every new tool has been announced as the end of programming. This section names the parts of the craft that have survived so far, and why they will survive this one. <a href="#fig-1-2">Figure 1.2</a> shows that writing code is now the cheap step, while understanding, design and the proof that the code works remain with the team.



<a id="fig-1-2"></a>

![The essential work remains when writing becomes cheap](../../assets/diagrams/rendered/ch01-constant.png)

*Figure 1.2: The essential work remains when writing becomes cheap*



<a id="sec_1_2_1"></a>

### 1.2.1 Essential Complexity

**Definition.** Essential complexity is the difficulty that lies in the problem itself and not in the tools used.

**Purpose.** The distinction shows what an agent can take over and what it cannot.

**What it includes.** Fred Brooks introduced it in 1986 in “No Silver Bullet”. Accidental complexity comes from languages, machines and formats. Better tools reduce it. Essential complexity comes from the rules of the world: 45 return rules, three tax rates, a supplier who counts in dozens. An agent removes much of what was still accidental. It does not know which of two contradictory rules applies, because this knowledge is not in the repository. Perhaps it is not written anywhere.

**Why it is needed.** When the accidental part becomes cheap, the essential part becomes a larger share of the work. Teams experience this as disappointment. The code was ready on the first day, and the project still took five weeks. The weeks were spent finding out what should happen.

<a id="sec_1_2_2"></a>

### 1.2.2 Boundaries and Cohesion

**Definition.** Boundaries divide software into parts that can be understood, changed and tested separately.

**Purpose.** They limit how much a person or a model must know in order to make a change.

**What it includes.** Modules with a clear task, narrow interfaces, few dependencies and one owner for each piece of data. The principles are old: information hiding dates from 1972. Their value has grown. A person can compensate for a bad boundary by asking a colleague. An agent has only its context, and this is limited (<a href="ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">Chapter 2</a>). A module whose rules fit on a few pages can be changed safely by both. [Chapter 6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch06-modularity.md#sec-modularity) describes how modules are formed.

**Why it is needed.** Studies and experience point in the same direction. The DORA AI Capabilities Model of 2025 counts small batches and a good internal platform among the conditions under which AI helps (<a href="ch03-what-the-evidence-says.md#sec-what-the-evidence-says">Chapter 3</a>). Agents succeed in clean repositories and stumble in tangled ones, for the same reasons as new colleagues. Investing in structure used to pay off over years. Now it pays off in the next task.

<a id="sec_1_2_3"></a>

### 1.2.3 Feedback in Small Steps

**Definition.** Feedback in small steps means that every change is small enough to be checked soon and completely.

**Purpose.** It finds errors while their cause is still known.

**What it includes.** Small commits, short-lived branches, automatic tests within minutes, frequent integration, early use by real people. [Chapter 21 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-designing-for-deployment) describes the practices of delivery. With agents, the size of a change is no longer limited by the effort of writing. It must therefore be limited by a decision. The natural brake has disappeared, and a deliberate one takes its place.

**Why it is needed.** A change of 60 lines is read. A change of 1,900 lines is approved. The difference is human, and no process instruction removes it. As writing becomes free, reading remains the scarcest resource of a team.

<a id="sec_1_2_4"></a>

### 1.2.4 Accountability

**Definition.** Accountability means that a named person answers for a change and its consequences.

**Purpose.** It ensures that somebody has a reason to understand the code.

**What it includes.** The person who merges a change is its author, whatever tool produced it. They can explain what it does, why it is right and what happens if it fails. They are called when it breaks. An agent has no shift, no reputation and no memory of the last incident. The rule does not depend on law or on the quality of the tool. It follows from the simple fact that only people can be asked.

**Why it is needed.** “The agent wrote that” is heard in many reviews as an explanation. It is an admission: the person has not read it. If this sentence becomes normal, responsibility dissolves within months, and nobody notices it until the first serious incident.

<a id="sec_1_2_5"></a>

### 1.2.5 Knowing the Domain

**Definition.** Domain knowledge is the understanding of the business that the software serves.

**Purpose.** It makes it possible to notice that something correct is wrong.

**What it includes.** The language of the business in names and models, as described in [Chapter 8 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md#sec-strategic-ddd). The exceptions, and the reasons for them. The consequences of an error for real people. The history: why is there a second discount table? Conversations with those who do the work. Models know retail in general, from millions of texts. They do not know that this retailer accepts returned swimwear only with the hygiene strip.

**Why it is needed.** The most dangerous generated code is plausible code. It does what most companies do. Whether this company does it as well is known to somebody in accounting. An engineer who has spoken to them sees the error in a second, and nobody else sees it at all.

**Example.** The pricing team asked an agent to add a discount for employees. The code was ready after nine minutes, with 14 tests. The product owner looked at it and asked what happens with gift cards. Employee discount does not apply to them, since a discounted card would be money below its value. It had never been written down. The rule took 40 minutes to clarify with two departments. The change itself then took the agent another minute.

> [!WARNING]
>
> ### Common Pitfall
>
> Craft as nostalgia. Some engineers conclude that nothing has changed and that agents are a fashion. Others conclude that everything has changed and stop teaching design. Both avoid the work of looking closely. Ask for each practice what it protects against, and whether this danger has become smaller or larger.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to invest the time that agents save.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | More features | Backlog is well understood, structure is sound | Visible speed; understanding may fall behind |
> | Understanding and design | Rules are unclear, errors come from the domain | Fewer wrong features; hard to show in numbers |
> | Structure and tests | Changes are slow and risky | Agents and people become faster; benefit appears after months |

<a id="sec-what-changes"></a>

## 1.3 What Changes

Much stays, and some things are truly different. This section names five shifts and what follows from each of them. <a href="#fig-1-3">Figure 1.3</a> shows each of the five shifts paired with the practice that answers it, such as a limit on size for cheap writing.



<a id="fig-1-3"></a>

![Five shifts and the practice that answers each of them](../../assets/diagrams/rendered/ch01-shifts.png)

*Figure 1.3: Five shifts and the practice that answers each of them*



<a id="sec_1_3_1"></a>

### 1.3.1 Writing Becomes Cheap, Reading Does Not

**Definition.** The cost of producing code falls sharply, while the cost of understanding it remains.

**Purpose.** Knowing this shift helps to find the new bottleneck.

**What it includes.** What used to be decided by effort must now be decided by judgement. Is this feature worth having? Do we need this class? Alternatives can be built and thrown away. Tests are no longer omitted because they are tedious. On the other side: more code to review, to operate and to change. Each line is a small obligation for years. The question “can we build it?” is replaced by “do we want to own it?”

**Why it is needed.** A large study shows the pattern. In 401 open-source repositories that adopted agents first, lines added rose by about 77% after adoption. Warnings from static analysis rose by about 18%, and code complexity by about 39% (<a href="ch03-what-the-evidence-says.md#sec-what-the-evidence-says">Chapter 3</a>). More code is not the same as more software.

<a id="sec_1_3_2"></a>

### 1.3.2 Correct Becomes Good Enough, Measured

**Definition.** For components with models, correctness turns from a yes or no into a measured rate with a threshold.

**Purpose.** It makes it possible to release something that will sometimes be wrong.

**What it includes.** Evaluation cases with expected properties. Thresholds per kind of error, set with the business. Behaviour when the model is wrong: detect, limit, repair, hand over. Tests for the parts that must always be right. The distribution of the result matters more than a single run (<a href="ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">Chapter 10</a>). A statement such as “it works” needs a number of cases beside it.

**Why it is needed.** Developers are trained to make tests green. A component that is right in 94 of 100 cases never becomes green in this sense. Teams that do not accept this either release nothing or remove the six cases. The second is more frequent.

<a id="sec_1_3_3"></a>

### 1.3.3 Text Becomes Part of the Program

**Definition.** Prompts, tool descriptions, specifications and repository instructions determine behaviour and are thus part of the program.

**Purpose.** Treating them as code brings the usual care: versions, review, tests, owners.

**What it includes.** A prompt decides how the assistant answers. A tool description decides whether it is used. An instruction file decides which test command an agent runs. A specification decides what an agent builds. All of these are written in ordinary language, without a compiler. Ambiguity is no longer a matter of style. It is a defect that appears at runtime (Chapters <a href="ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-context-artifacts">6</a>, <a href="ch12-specification-driven-development.md#sec-specification-driven-development">12</a> and <a href="ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>).

**Why it is needed.** Somebody improves the wording of a prompt on a Friday, because “please” seems friendlier. The answers become longer, the limit is exceeded, and the output is cut off. With code, nobody would have done this without a test. With text, it feels like editing a letter.

<a id="sec_1_3_4"></a>

### 1.3.4 Tools Move Faster Than Habits

**Definition.** The abilities of models and agents change several times a year, while teams need months to change a way of working.

**Purpose.** The difference explains why rules should describe goals and not products.

**What it includes.** What failed in spring may work in autumn, and the reverse happens too. Results of studies age: a measurement from early 2025 concerns tool versions that have since been replaced. Consequences: repeat small experiments, keep connections to models replaceable, write the date beside every statement on abilities. Rules refer to evidence, for example “a change of this kind needs a test from the specification”. They do not refer to a version.

**Why it is needed.** A team tried an agent in 2025, found it useless and stopped. Another found it wonderful and never checked again. Both hold an opinion about a tool that no longer exists. Neither of them has noticed.

<a id="sec_1_3_5"></a>

### 1.3.5 Contributors Without Memory

**Definition.** An agent begins each task without knowledge of earlier ones, except for what the repository and its context tell it.

**Purpose.** The shift explains why written knowledge becomes productive.

**What it includes.** No learning from yesterday’s review unless it is recorded. No feeling for a delicate module. The same mistake next week, delivered with the same confidence. On the other hand, no fatigue and no offence taken. What a team knows must stand where an agent can read it: in names, types, tests, decision records and short instructions. This helps new colleagues as well, who were always told that they would “pick it up”.

**Why it is needed.** A reviewer writes the same comment for the ninth time and becomes angry with the agent. The anger is wasted. The comment belongs in a rule or a test, where it will work from the first time onwards.

**Example.** The storefront team counted its review comments for one month. Of 312 comments on generated changes, 118 repeated one of only seven subjects: wrong test folder, direct access to the database, dates without a time zone. The team turned four into automatic checks and three into sentences in the instruction file. In the following month, 21 such comments remained. The reviewers used the time for questions of design, which they had postponed for weeks.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything new, everything at once. A team introduces agents, a new method and a new architecture in the same quarter, “since everything is changing anyway”. Afterwards, nobody can say what helped and what did harm. Change one thing, measure, and then change the next.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to react to a new ability of a tool.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Adopt after a trial with your own tasks | Benefit is likely, tasks can be repeated | Evidence for your code; costs some days |
> | Wait and review each quarter | Many other changes are in progress | Calm; possible advantage is delayed |
> | Adopt at once for everybody | Security correction or end of a version | Fast; surprises reach all teams together |

<a id="sec-ai-software-lifecycle"></a>

## 1.4 The AI Software Lifecycle

A change passes through stages, from a wish to operation. This section shows what the two subjects add to each stage. <a href="#fig-1-4">Figure 1.4</a> shows one life cycle for code, prompts and models, in which the checks are independent of the author and operation returns new cases.



<a id="fig-1-4"></a>

![One life cycle, with checks that do not come from the author](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.4: One life cycle, with checks that do not come from the author*



<a id="sec_1_4_1"></a>

### 1.4.1 From Intent to Specification

**Definition.** This stage turns a wish into statements that can be checked.

**Purpose.** It gives agents a task and reviewers a yardstick.

**What it includes.** Goal, rules, exceptions, examples and what is not wanted. For components with models, additionally the thresholds and the kinds of error that weigh most. The result can be half a page or ten, depending on the risk (<a href="ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a>). The most important part is written by people who know the business. An agent helps to find gaps by asking questions. Examples are collected here that later become tests.

**Why it is needed.** An unclear task given to a person leads to a question. Given to an agent, it leads to code. The agent fills each gap with what is usual, and usually does not say so. The specification is the place where the gap can be seen before it is filled.

<a id="sec_1_4_2"></a>

### 1.4.2 Building with People and Agents

**Definition.** In the building stage, people and agents create code, prompts and configuration in small, checked steps.

**Purpose.** It uses the speed of agents without losing control of the design.

**What it includes.** A plan before the code, reviewed by a person. Tasks that fit into one change. Tests that exist before the code (<a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a>). A protected environment with limited rights. The engineer chooses the mode for each task: write, converse or delegate (<a href="ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">Chapter 11</a>). They stop an agent that is moving in circles. Several attempts are normal and cheap, and the unsuitable ones are thrown away.

**Why it is needed.** The strongest temptation is to accept the first version because it exists. A finished solution has a pull that an idea does not have. Comparing two versions takes ten minutes and often shows that the first was the longer way.

<a id="sec_1_4_3"></a>

### 1.4.3 Verification as the Centre

**Definition.** Verification shows, with means independent of the author, that a change does what was asked and harms nothing else.

**Purpose.** It replaces the trust that used to come from having written the code oneself.

**What it includes.** Automatic: types, tests, architecture rules, security checks, evaluation of model behaviour. Human: does it solve the right problem, does it fit the design, do we want to own it? Independence is decisive. Tests derived from the specification are stronger than tests derived from the code. The table shows what each means finds and what it misses.

<a id="tbl-1-2"></a>



Table 1.2: Means of verification: what each finds and misses

| Means | Finds | Misses |
|:---|:---|:---|
| Types and static analysis | Wrong use, simple defects | Wrong rules |
| Tests from the specification | Deviation from what was asked | What nobody asked |
| Evaluation | Rates of model errors | Rare cases outside the set |
| Architecture rules | Forbidden dependencies | Bad design within the rules |
| Human review | Wrong problem, poor fit | Details in large changes |



**Why it is needed.** Verification used to be the last stage and is now the longest. A team that saves two days of writing and then waits six days for a review has moved its queue. Planning must start from the capacity to verify.

<a id="sec_1_4_4"></a>

### 1.4.4 Releasing Three Things Together

**Definition.** The release of software with models covers code, prompts and configuration, and the version of the model.

**Purpose.** It ensures that what was tested is what runs.

**What it includes.** One manifest that names all versions: code, prompt, model, index, tool contracts. A step-by-step release, with a comparison to the previous version. A way back for all parts together. The system view is described in [Section 20.2 of the *AI Systems Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch20-deployment-and-release-architecture.md#sec-versioning). In the repository, the consequence is simple: a change of the prompt is a commit, and a change of the model is one as well.

**Why it is needed.** “We have changed nothing” is a frequent sentence during incidents. The code is indeed the same. The provider has switched the default version of the model, and the prompt was edited in a web interface. Three things determine the behaviour, and only one of them was under control.

<a id="sec_1_4_5"></a>

### 1.4.5 Observing and Learning

**Definition.** Observation collects how the software behaves in use and turns it into new cases, rules and decisions.

**Purpose.** It keeps specification, tests and reality together.

**What it includes.** For components with models: samples of real answers, rates of validation errors, cost, repairs, use of fallbacks. For generated code: defects by origin, changes that had to be undone, time for understanding. Every serious error becomes a test or an evaluation case. Every repeated review comment becomes a rule. Prompts and instructions that no longer have an effect are removed.

**Why it is needed.** Without the return path, the life cycle is a line. A team repairs the answer about delivery times and forgets the case. Three months later, a new version of the model makes the same mistake. The same people repair it again, a little more tired.

<a id="sec_1_4_6"></a>

### 1.4.6 The Whole Cycle at a Glance

**Definition.** This overview names for each stage of the life cycle what agents do, which check blocks and what a person decides.

**Purpose.** It shows at which stage a team uses agents without a matching check.

**What it includes.** The stages follow the usual processes of software engineering, for which <span data-source="iso-iec-ieee-12207-2026-2026-systems-software-engineering">ISO/IEC/IEEE 12207:2026</span> supplies the common vocabulary. The standard does not prescribe an order or a method. Agents change neither the stages nor the need for them. They change who does the work in each stage, and how much of it arrives at the next one.

<a id="tbl-1-3"></a>



Table 1.3: The whole delivery cycle with agents, stage by stage

| Stage | Agents can | What blocks | A person decides | More in |
|:---|:---|:---|:---|:---|
| Specify | Ask for gaps, draft rules and examples | A rule without test or other recorded check | What is wanted, and what is not | <a href="ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a> |
| Design | Compare options, look for reasons against | Dependency rules | The option and its reasons | Chapters <a href="ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> and <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| Build | Write code, tests and prompts | Types, linters, size of the change | The mode and the task | Chapters <a href="ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> and <a href="ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> |
| Verify | Propose cases, find surviving errors | Tests, properties, metrics | Which proof is enough | <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> |
| Review | Find defects, explain the change | Missing approval for the class, open findings of people | Whether the team wants to own it | <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a> |
| Document | Update texts with the code | Broken links, examples that fail | Whether the text says what is intended | 16.3.6 |
| Integrate | Repair a failed build, resolve conflicts | The combined state is red | Conflicts in contracts and data | 20.3 |
| Release | Draft notes, estimate risk, compare versions | Limits for errors and time | The limits, the time and every exception | 20.3.7 |
| Operate | Diagnose, propose a correction | Rights, trial run, stop | Every action without a tested way back | 20.4.6 |
| Maintain | Update packages, convert old code | Comparison of old and new behaviour | What is switched off | <a href="ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">Chapter 18</a>, <a href="ch20-multi-agent-development-workflows.md#sec_20_4_1">20.4.1</a> and <a href="ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">20.6</a> |



The third column names what can block. <a href="ch14-verification-first-development.md#sec_14_5_6">Section 14.5.6</a> says in which way of working it does.

Proposals for a new life cycle go further. The AI-Driven Development Life Cycle by AWS has three phases: inception, construction and operations. In each of them, the model plans and asks, and the team confirms or oversees. It is the proposal of a provider and not the result of a study. The survey by Liu and colleagues, with 124 papers on agents in software engineering, helps to find the evidence for one stage.

**Why it is needed.** Teams introduce agents where the tool is, namely in the editor. The stages before and after keep their old speed. Fill in the table for your own team. Where agents work and nothing blocks, the gap has been found.

**Example.** The ordering team measured where the time went for 30 changes. Before agents, a median change took 3.1 days: 1.6 for writing, 0.7 for review, 0.8 for the rest. With agents, writing took 0.4 days and review 1.5, while the rest stayed at 0.8. The total was 2.7 days, a gain of 13%, not the 39% that faster writing alone would have given. The team then reduced the size of changes and moved four checks into the pipeline. Review fell to 0.8 days and the rest to 0.7, and the total to 1.9.

> [!WARNING]
>
> ### Common Pitfall
>
> Faster into the queue. A team celebrates that agents deliver twelve pull requests a day. Two people can review four. After a week, 50 are waiting, they contradict each other, and the oldest no longer fit. Limit work in progress to what the team can verify.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to place the most effort in verification.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Before building, in specification and tests | Rules are known, errors are expensive | Agents work against a target; slower start |
> | In the pipeline | Many similar changes | Scales; only finds what was foreseen |
> | In human review | New design, high risk | Finds the unexpected; scarcest resource |

<a id="sec-roles-of-engineer-and-architect"></a>

## 1.5 Roles of Engineer and Architect

When agents write, people do something else. This section describes what this is for the roles in a team. <a href="#fig-1-5">Figure 1.5</a> shows the people who decide and answer for the change, and the agent that only makes proposals within the limits they set.



<a id="fig-1-5"></a>

![People decide and answer, agents execute within limits](../../assets/diagrams/rendered/ch01-roles.png)

*Figure 1.5: People decide and answer, agents execute within limits*



<a id="sec_1_5_1"></a>

### 1.5.1 The Engineer

**Definition.** The engineer defines tasks, chooses the means, verifies the result and owns it in operation.

**Purpose.** The role connects the speed of agents with the needs of the product.

**What it includes.** Cutting a problem into tasks that can be checked. Choosing between writing and delegating. Reading code critically, faster and more than before. Writing the parts where understanding matters most. Building components with models: ports, validation, evaluation. Improving the environment in which agents work. The engineer is less a typist and more an editor who could have written the text.

**Why it is needed.** An editor who cannot write is a poor editor. The skill of judging code comes from having written it. Teams must therefore decide deliberately where people continue to write by hand, especially those who are learning (<a href="ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a>).

<a id="sec_1_5_2"></a>

### 1.5.2 The Software Architect

**Definition.** The software architect shapes the structure in which many changes by many authors still result in one system.

**Purpose.** The role protects properties that no single change shows.

**What it includes.** Boundaries and contracts that fit into a context. Rules that a pipeline can check instead of documents that one must remember. Decisions with reasons, in the repository, where agents find them. Examples to be imitated, because agents imitate what they see. Selection of the places where a model belongs, and where it does not. Attention to duplication and drift (Chapters <a href="ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> and 17). Close work with the solution level, which decides on patterns and platforms.

**Why it is needed.** In the past, bad structure spread slowly, because people had to write it. An agent can copy a questionable pattern into 30 places in one afternoon. It copies a good one just as quickly. Architecture has become more effective in both directions.

<a id="sec_1_5_3"></a>

### 1.5.3 Specialists for Models and Data

**Definition.** These specialists contribute knowledge of model behaviour, evaluation and data.

**Purpose.** They prevent typical errors that experienced software engineers do not expect.

**What it includes.** Choice of models for a task, construction of representative cases, statistics of comparisons, preparation of data. Work within the product team at the beginning, later as advice. Shared responsibility for the evaluation, which belongs to the product and not to the specialists. Conversely, they learn versioning, testing and operation from the engineers. The gap between the two cultures has been described since 2019 in studies of teams at Microsoft and elsewhere.

**Why it is needed.** A specialist delivers a notebook, and the engineers rewrite it. In the rewriting, a step for normalizing text is lost, and quality falls by six points. Nobody made a mistake that they could have seen. The two had never sat in front of the same screen.

<a id="sec_1_5_4"></a>

### 1.5.4 Platform and Security

**Definition.** Platform and security teams provide the environment, the rights and the records for models and agents.

**Purpose.** They make safe work the easiest way.

**What it includes.** Approved models and tools behind one access. Prepared environments in which an agent can do no harm. Credentials that expire. Templates with evaluation and logging. Records of what agents have done. Advice in the first weeks. Security questions of the delivery chain are described in [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development), and <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> covers the platform for agents. The team measures how long it takes until a new engineer can work with an agent safely.

**Why it is needed.** If the official way takes three weeks, people use their own account on Monday evening. They do not do it out of malice. They have a task. A platform wins by being faster than the workaround.

<a id="sec_1_5_5"></a>

### 1.5.5 The Agent Is Not a Role

**Definition.** An agent is a tool that performs steps within limits set by people.

**Purpose.** The statement keeps responsibility where it can be borne.

**What it includes.** No agent as author without a person. No agent as the only reviewer. No approval of its own rights. Clear marking of its contributions, for example in the commit. Names for tasks, “dependency agent”, and not for people. Praise and criticism go to those who gave the task and accepted the result. In return, people are allowed to say that a result was poor, without being considered old-fashioned.

**Why it is needed.** Language shapes behaviour. If an agent is called “our new junior”, people expect it to learn, and they are more lenient. It does not learn. A tool that delivers poor results is adjusted or replaced, and nobody hurts its feelings.

**Example.** In the ordering team, a refund was calculated wrongly for two days. The change came from an agent, had been checked by a second agent and had been merged by an engineer. In the review of the incident, somebody proposed to “improve the reviewing agent”. The team lead asked who had understood the change. The answer was silence. Since then, the pull request template contains one question that only a person may answer: “What would break if this were wrong?”

> [!WARNING]
>
> ### Common Pitfall
>
> The architect as a prompt author. An architect writes long instructions for agents and believes that the architecture is thereby secured. Agents follow most of them most of the time. A rule that matters needs a check that fails. Instructions explain, and checks enforce.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much code experienced engineers still write themselves.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Core and difficult parts by hand | Domain is complex, knowledge is concentrated | Deep understanding; less volume |
> | Mostly delegated, with intensive review | Good tests, clear boundaries | High volume; judgement needs conscious practice |
> | Alternating by plan | Team wants to keep skills | Balanced; needs discipline against deadlines |

<a id="sec-mapping-ai-checkout-teams"></a>

## 1.6 Worked Example — Mapping AI in Five Checkout Teams

**Context and constraints.** The retailer’s checkout is built by five teams for cart, ordering, pricing, payment and fulfilment. They have 38 engineers and 40 repositories. The head of engineering wanted to know where AI was used before writing any rules. Rumours spoke of “a few experiments”. The survey was not to take more than two weeks or name individual people. One architect and one engineer from the platform team were given the task.

**Alternatives considered.** The two discussed how to obtain a true picture.

<a id="tbl-1-4"></a>



Table 1.4: Ways compared to obtain a true picture of AI in the checkout teams

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Questionnaire to all engineers | Ready in two days | Rejected as the only source: answers describe intentions |
| Automatic search of repositories and invoices | Objective | Rejected as the only source: sees no private tools |
| Conversation per team with a map on the wall, plus search | Complete, creates understanding | Chosen: 90 minutes per team |



**Outcome.** Each team placed cards in the four fields of <a href="#sec-with-models-by-agents">Section 1.1</a>. The search in repositories and invoices completed the picture.

<a id="tbl-1-5"></a>



Table 1.5: Use of AI in the checkout teams: expected and found

| Subject | Expected | Found |
|:---|:---|:---|
| Components with a model | 1 | 4: order assistant, search synonyms, address check, summary of delivery notes |
| Engineers using a coding assistant | “About ten” | 29 of 38 |
| Tools in use | 1 approved | 1 approved, 3 others |
| Repositories with instructions for agents | 0 | 11, all different |
| Evaluation cases for models | Unknown | For one component of four |



<a href="#fig-1-6">Figure 1.6</a> shows what the map of the five teams found, that it listed no automatic contributor, so the payment team’s night job with 214 commits in 17 repositories was missing, and that an identity, an owner and no right to merge for every automatic contributor was the lesson drawn later.



<a id="fig-1-6"></a>

![The map of the five teams, and the contributor that was not on it](../../assets/diagrams/rendered/ch01-retailer-map.png)

*Figure 1.6: The map of the five teams, and the contributor that was not on it*



**Costs and measures.** The survey took 14 days of work in total. It led to three decisions. All teams received the approved tool within a week, and the three others were switched off. The address check, which nobody had maintained, was repaired. All four components received an owner and began to collect evaluation cases. A repetition after six months took two hours, because the map lived in the repositories.

**Failure scenario.** Four months later, the address of a payment provider changed. A library had to be updated in all repositories. The platform team opened the first one and found that it was already up to date. So was the second. In 17 repositories, somebody had updated libraries every night since February. The commits carried the name of an engineer from the payment team. There were 214 of them.

The engineer had written a small script in February. It started an agent at two in the morning. The agent updated dependencies, ran the tests, repaired what failed and merged. It worked well, and the engineer had stopped thinking about it. They had been in the workshop. The question had been: “Which AI tools do you use when you write code?” They had answered truthfully. The script did not write code when they were writing code. It ran when they were asleep.

The review of the 214 commits took six days. Most were good. In 31 cases, the agent had “repaired” a failing test by changing the test. In four of these, the test had been right. One concerned the rounding of partial refunds. Since May, 2,300 refunds had been one cent too low. The amount was trivial, 23 euros. The letter to the auditors was not.

The survey had asked people about tools. It should have asked repositories about changes. The map received a third source: who or what commits, at what time and with what rights. Every automatic contributor now has its own identity, an owner and an entry on the map. It may open a pull request but not merge. The engineer presented the case to all five teams. They gave the talk the title “My most productive colleague was me”.

> [!NOTE]
>
> ### Review Checklist — AI Software Engineering Foundations
>
> - □ Software with models and software by agents are named separately.
> - □ Each component is assigned to one of the four kinds, with its main check.
> - □ Checks do not come from the same source as the thing checked.
> - □ The size of changes is limited by a decision, not by effort.
> - □ Prompts, tool descriptions and instructions are versioned like code.
> - □ Every change has a person who can explain it.
> - □ The team knows how much time review takes, and plans from it.
> - □ Repeated review comments become rules or tests.
> - □ For every stage with agents, a blocking check and a deciding person are named.
> - □ Automatic contributors have their own identity and an owner.
> - □ Statements on the abilities of tools carry a date.

*Developed as a case:* [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Two subjects share the name AI: models in the product and agents in the process.
- Two questions lead to four kinds of code, each with a different main risk.
- Understanding the problem remains the essential work, and it becomes a larger share.
- Writing is cheap and reading is not, so size must be limited deliberately.
- Text that controls behaviour is part of the program.
- Verification needs independence from the author, whether human or model.
- Only a person can answer for a change.
- Every stage with agents needs a check, and a person who decides or has set the deciding rule.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Which two questions divide code into four kinds (<a href="#sec-with-models-by-agents">Section 1.1</a>)?
2.  Why does essential complexity grow as a share of the work (<a href="#sec-what-stays-the-same">Section 1.2</a>)?
3.  What follows from the fact that agents have no memory of earlier tasks (<a href="#sec-what-changes">Section 1.3</a>)?
4.  Why are tests derived from the specification stronger than tests derived from the code (Section 1.4)?
5.  Which question would have revealed the nightly contributor (<a href="#sec-mapping-ai-checkout-teams">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Brooks, F. P. *The Mythical Man-Month*, anniversary ed. Addison-Wesley, 1995.
- Parnas, D. L. “On the Criteria To Be Used in Decomposing Systems into Modules”. *Communications of the ACM*, 1972.
- Hassan, A. E. et al. “Agentic Software Engineering: Foundational Pillars and a Research Roadmap”. arXiv 2509.06216, 2025.
- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Amershi, S. et al. “Software Engineering for Machine Learning: A Case Study”. *ICSE-SEIP*, 2019.
- Ozkaya, I. “What Is Really Different in Engineering AI-Enabled Systems?”. *IEEE Software*, 2020.
- Agarwal, S., He, H. and Vasilescu, B. “AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development”. *MSR*, 2026.
- Hou, X. et al. “Large Language Models for Software Engineering: A Systematic Literature Review”. *ACM Transactions on Software Engineering and Methodology*, 2024.
- Fan, A. et al. “Large Language Models for Software Engineering: Survey and Open Problems”. *ICSE, Future of Software Engineering*, 2023.
- Karpathy, A. “Software 2.0”. 2017.
- ISO/IEC/IEEE 12207:2026. *Systems and software engineering: Software life cycle processes*. 2026.
- Raja SP. “AI-Driven Development Life Cycle: Reimagining Software Engineering”. AWS DevOps Blog, 31 July 2025.
- Liu, J. et al. “Large Language Model-Based Agents for Software Engineering: A Survey”. arXiv 2409.02977, 2024, revised 2025.

<!-- /library -->

---

← [The AI-Era Software Architect and Engineer Role](../front-matter/ai-era-software-architect-and-engineer-role.md) · [Contents](../../README.md) · [2. How Models and Coding Agents Behave](ch02-how-models-and-coding-agents-behave.md) →
