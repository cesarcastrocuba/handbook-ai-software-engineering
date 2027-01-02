← [10. Testing and Evaluation in Code](ch10-testing-and-evaluation-in-code.md) · [Contents](../../README.md) · [12. Specification-Driven Development](ch12-specification-driven-development.md) →

<a id="sec-assistance-to-delegation"></a>

# 11. From Assistance to Delegation

There are engineers who let an agent write a function name, and others who let it work overnight on a migration. Both say that they “work with AI”. The difference between them is not the tool, because it is often the same one. It is how much they hand over, and how they find out whether it went well. This chapter is about this decision, which is made many times a day and usually without noticing. It describes three modes of working together and what each of them demands. It shows how a task is chosen, cut and framed, and how a working agent is supervised without watching it all the time. It then turns to code that may be thrown away, and to the difficulty of actually doing this. In the closing case, a whole sprint is assigned to modes. The most dangerous task in it had the word “just” in its title.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Everybody in the team uses agents, and everybody does it differently.
> - Tasks are delegated that come back three times, or are done by hand although they need not be.
> - Engineers watch agents at work and are exhausted by it.
> - Prototypes find their way into production.
> - Agents run for hours, and the results are too large to check.

> [!TIP]
>
> ### Key Takeaway
>
> Choose the mode by the cost of checking and the damage of an error, not by the size of the task. Give an agent a goal, limits and a way to check itself. Whoever delegates keeps the responsibility and must plan time to review.

<a id="sec-three-modes"></a>

## 11.1 Completion, Conversation and Delegation

The three modes differ in who holds the thread. This section describes them. <a href="#fig-11-1">Figure 11.1</a> shows four ways of working with an assistant, in which the person writes less and checks more from left to right.



<a id="fig-11-1"></a>

![From left to right, the person writes less and must check more](../../assets/diagrams/rendered/ch11-modes.png)

*Figure 11.1: From left to right, the person writes less and must check more*



<a id="sec_11_1_1"></a>

### 11.1.1 Completion

**Definition.** In completion, a tool proposes the next lines while a person is writing.

**Purpose.** It saves typing and searching without interrupting the thought.

**What it includes.** The person has the plan and decides about each proposal within a second. The unit is a line or a function. Checking takes place immediately, while reading. It is suitable for familiar patterns, tests according to a template, interfaces whose names one has forgotten. It is less suitable for an unfamiliar area, because proposals cannot then be judged. Barke and colleagues distinguished two states in 2023: in acceleration, the programmer knows what comes next, and in exploration, they are looking for a way.

**Why it is needed.** The mode is so inconspicuous that nobody considers it a decision. Yet an accepted line has an author, and it is the person who pressed the key. The proposal with the slightly wrong comparison sign is accepted in the same second as the correct one.

<a id="sec_11_1_2"></a>

### 11.1.2 Conversation

**Definition.** In conversation, a person and a model work on a problem together, in short exchanges.

**Purpose.** It serves understanding, designing and finding errors.

**What it includes.** Explain this module. What could cause this error? What would speak against this design? Write three variants. The person steers after each answer and brings in facts. The result is often knowledge and not code. The answers are checked by looking at the source and by trying things out. Good questions ask for objections and for evidence. A long conversation is begun anew when it goes round in circles, with a summary of what has been learned.

Editors and development environments with built-in agents:

<a id="tbl-11-1"></a>



Table 11.1: Market examples of editors with built-in agents (December 2026)

| Kind | Examples |
|:---|:---|
| Editors built around agents | <span data-product="cursor">Cursor</span>, <span data-product="google-antigravity">Google Antigravity</span>, <span data-product="kiro">Kiro</span>, <span data-product="windsurf">Windsurf</span>, <span data-product="zed">Zed</span> |
| Agents added to existing environments | GitHub Copilot in Visual Studio Code, Visual Studio and JetBrains IDEs; JetBrains AI Assistant and <span data-product="junie">Junie</span> |
| Open-source extensions | <span data-product="cline">Cline</span>, <span data-product="continue-dev">Continue</span>, <span data-product="roo-code">Roo Code</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The kinds differ in how far the editor is built around the agent. Editors built around agents start from the conversation and the agent’s plan, and often run several agents side by side. Extensions bring the same modes into an environment the team already uses, with its debugger, refactorings and plug-ins. Open-source extensions let the team choose the model and see what is sent. For the modes of this chapter, the differences matter less than the questions of <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a>: which model and data leave the machine, which commands the agent may run without asking, and whether the rules of the repository are read. A trial on the team’s own repository answers them better than a feature list.

**Why it is needed.** The conversation is the mode in which engineers learn the most, or the least. The difference lies in whether they ask “Why does this work?” or “Now make it work”. <a href="ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a> returns to this.

<a id="sec_11_1_3"></a>

### 11.1.3 Delegation

**Definition.** In delegation, an agent works on a task independently and delivers a result for review.

**Purpose.** It relieves people of execution and lets them work on several things.

**What it includes.** The agent reads, changes files, runs tests and corrects itself. The person describes beforehand and checks afterwards. In between, they do something else. The unit is a pull request. The mode demands the most preparation: a clear goal, working tests, a prepared environment. Interventions are possible and are a sign that something was missing in the task. Hassan and colleagues describe this as a change of the engineer’s role towards directing and judging.

Agents that run in the terminal:

<a id="tbl-11-2"></a>



Table 11.2: Market examples of agents in the terminal (December 2026)

| Kind | Examples |
|:---|:---|
| Open source | <span data-product="aider">Aider</span>, <span data-product="openai-codex">Codex CLI</span>, <span data-product="gemini-cli">Gemini CLI</span>, <span data-product="goose">Goose</span>, <span data-product="opencode">OpenCode</span> |
| Commercial, from model or tool makers | <span data-product="amp">Amp</span>, <span data-product="google-antigravity">Antigravity CLI</span>, <span data-product="claude-code">Claude Code</span>, <span data-product="cursor">Cursor CLI</span>, <span data-product="github-copilot">GitHub Copilot CLI</span>, <span data-product="kiro">Kiro CLI</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Command-line agents suit delegation because they run anywhere a shell runs: on a laptop, in a container, on a build server, in a script. They read the repository’s instruction file, run the project’s own commands and can be started without a screen. Open-source agents can be inspected and usually work with models of several providers. Commercial agents are tied more closely to their maker’s models and accounts, and often offer the same agent in an editor and in the cloud. Offers change fast: Google moved consumer users from Gemini CLI to its Antigravity tools in June 2026, while enterprise customers kept Gemini CLI. Permission modes, sandboxing and logs are what to compare (<a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a>).

**Why it is needed.** Delegation shifts the work from the middle to the two ends. If nothing is planned for the ends, it seems as though work has disappeared. It then reappears in the review, in somebody else’s calendar.

<a id="sec_11_1_4"></a>

### 11.1.4 Work in the Background

**Definition.** In this mode, agents begin through an event or a schedule, without a person starting them.

**Purpose.** It handles recurring, clearly defined tasks steadily.

**What it includes.** Update dependencies, sort error reports, propose documentation, repair a broken build. Each such agent has an owner, a narrow task, a limit for the number of open proposals and an end date. The results go through the same review. It is measured how many of them are accepted. Below half, the agent is improved or switched off. <a href="ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> describes the organization.

Agents that work in the cloud and deliver pull requests:

<a id="tbl-11-3"></a>



Table 11.3: Market examples of background agents that deliver pull requests (December 2026)

| Kind | Examples |
|:---|:---|
| Offered by model and tool makers | <span data-product="claude-code">Claude Code on the web</span>, <span data-product="openai-codex">Codex cloud</span>, <span data-product="cursor">Cursor background agents</span>, <span data-product="google-jules">Google Jules</span> |
| Built into code hosting | <span data-product="github-copilot">GitHub Copilot cloud agent</span>, which runs in GitHub Actions |
| Independent and open-source platforms | <span data-product="devin">Devin</span>, <span data-product="openhands">OpenHands</span> |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

Cloud agents take a task from an issue, a chat or a schedule, work in a remote environment and open a pull request. They need no open laptop and can run several tasks at once. The price is distance: the environment must be prepared for them, with dependencies, test data and network rules (<a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a>). Agents built into code hosting inherit its permissions and review flow. Independent platforms connect to several hosts and trackers. Teams that let such agents work on a whole queue of tasks are building a software factory, described in <a href="ch20-multi-agent-development-workflows.md#sec_20_4_8">Section 20.4.8</a>.

**Why it is needed.** In this mode, nobody notices what is being produced, because nobody asked for it. The night job of the payment team in <a href="ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a> had run for months. It was a delegation whose delegator had changed teams.

<a id="sec_11_1_5"></a>

### 11.1.5 Changing Between Modes

**Definition.** A change of mode takes place when the task turns out to be different from what was expected.

**Purpose.** It prevents one from continuing in the wrong mode out of habit.

**What it includes.** From delegation to conversation when the second attempt fails. From conversation to delegation when the way is clear. From both to writing by hand when explaining takes longer than doing. Many tasks run through the modes in sequence: understand in conversation, delegate the execution, polish with completion. A simple rule helps: after two failed attempts, the person reads the code themselves.

**Why it is needed.** The third attempt always seems nearly finished. One adds a sentence, and then another. After an hour, one has written 600 words about 20 lines of code that one could have written in ten minutes. One also knows less about them than before.

**Example.** An engineer in the pricing team recorded her modes for a week. Completion: about 200 times, almost without thinking. Conversation: 14 times, mostly about an error or somebody else’s code. Delegation: 9 times. Of these, six came back usable, and three did not. The three had one thing in common. She had not known herself what the result should look like. “I had hoped that it would find out for me,” she noted. “It did, three times differently.”

> [!WARNING]
>
> ### Common Pitfall
>
> Delegation as the goal of development. Completion is regarded as a beginner’s stage and working overnight as mastery. A surgeon does not become better by being absent more often. The best mode is the one that leads to a checked result for this task with the least effort.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the mode when you begin a task.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Completion or by hand | You know the solution, few lines | Full control; bound to your time |
> | Conversation | You do not understand the problem yet | Understanding grows; code is a by-product |
> | Delegation | Goal and check are clear | Frees time; preparation and review needed |

<a id="sec-choosing-mode"></a>

## 11.2 Choosing the Mode for the Task

The size of a task is a poor guide. This section offers better ones. <a href="#fig-11-2">Figure 11.2</a> shows that the cost of checking the result and the harm of an unnoticed error decide how to work, more than the size of the task.



<a id="fig-11-2"></a>

![Two questions decide more than the size of the task](../../assets/diagrams/rendered/ch11-choosing.png)

*Figure 11.2: Two questions decide more than the size of the task*



<a id="sec_11_2_1"></a>

### 11.2.1 The Cost of Checking

**Definition.** This is the effort necessary to determine whether a result is right.

**Purpose.** It decides whether delegating is worthwhile.

**What it includes.** Cheap: existing tests cover the behaviour, a compiler finds errors, one sees the result. Expensive: correctness is spread over many places, the effect appears only under load, one must work through the matter oneself. If checking costs as much as doing, delegation saves nothing and only moves the work. Preparation can make checking cheaper, and good tests are the best investment for this. <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> deals with it.

**Why it is needed.** A sorted list is hard to create and easy to check. A complete list of all places where a rule applies is easy to create and hard to check. Agents are particularly convincing with the second kind.

<a id="sec_11_2_2"></a>

### 11.2.2 The Damage of an Error

**Definition.** This is the extent of the consequences if an error remains undiscovered.

**Purpose.** It determines the depth of checking and sometimes excludes delegation.

**What it includes.** Who notices it, when, and what will have happened by then? Can it be undone? Is it about money, data, safety or trust? An error in an internal report is annoying. One in the migration of customer data is silent and permanent. High damage does not mean “no agent”. It means smaller steps, independent checks, and a person who understands the matter.

**Why it is needed.** Task lists are sorted by effort and by benefit. The column for damage is missing, because one does not plan errors. A field with three levels is enough to begin a conversation in planning.

<a id="sec_11_2_3"></a>

### 11.2.3 Clarity of the Goal

**Definition.** Clarity is the degree to which the desired result can be described before the work starts.

**Purpose.** It distinguishes tasks for delegation from those that must first be understood.

**What it includes.** Can you name three examples and one counterexample? Would two engineers build the same thing after reading it? Are there questions that only the business can answer? If the goal is unclear, there are two honest ways: clarify in conversation, or build a throwaway version to learn. Unclear tasks that are delegated produce a clear answer to a question nobody asked.

**Why it is needed.** A person asks questions if something is unclear. An agent asks sometimes and decides often. Its decision stands in line 212 and looks as if it had always been so.

<a id="sec_11_2_4"></a>

### 11.2.4 The Lie of the Land

**Definition.** This describes how well the affected code is suited to work by an agent.

**Purpose.** It predicts the prospects of success better than the difficulty of the task.

**What it includes.** Favourable: a clear structure, tests, common technology, up-to-date instructions, a build that runs locally. Unfavourable: knowledge in heads, own frameworks, side effects over several repositories, a test run of an hour. The retailer’s card from <a href="ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">Chapter 2</a> collects these properties. In unfavourable areas, the first task is often to improve the terrain.

**Why it is needed.** The same agent delivers excellent work in one repository and nonsense in another. Engineers attribute this to the day or to the model. It is usually the ground on which it had to walk.

<a id="sec_11_2_5"></a>

### 11.2.5 Learning and Pleasure

**Definition.** This criterion asks what the person gains by doing the task themselves.

**Purpose.** It protects knowledge, ability and motivation.

**What it includes.** Is this the first time I do something like this? Will I have to explain it at night? Do I want to be good at it? Would I miss it? Such tasks are done deliberately by hand or in conversation, and the plan includes the time. In return, there are tasks that nobody misses, such as the eighth conversion of the same kind. <a href="ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a> set out reasons for not delegating.

**Why it is needed.** If speed is the only criterion, engineers gradually hand over what was interesting and keep what is tiring: checking. After a year, they have a different profession and wonder why they are tired.

**Example.** The team evaluated 60 delegated tasks from one quarter. It compared the size estimated beforehand with success at the first attempt. The connection was weak. A strong one existed with a different question from the retrospective: “Did we have a test beforehand that would have shown the error?” With such a test, 78% were accepted at the first attempt, and without one, 41%. In the planning, there is now a small letter T beside some tasks. It means: test first.

> [!WARNING]
>
> ### Common Pitfall
>
> Calling a task too small for a check. Small tasks are delegated without thinking, and large ones are considered carefully. Yet a single changed word in a contract can reach 31 repositories. Look at the reach and not at the number of lines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on a task with high damage and expensive checking.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand, agent as an opponent | Knowledge should remain, few lines | Slow and safe; findings by the agent are helpful |
> | In small steps, each one checked | Longer, but divisible | Controlled; needs discipline |
> | First make checking cheaper, then delegate | Similar tasks will follow | Investment; pays off from the second time |

<a id="sec-sizing-framing"></a>

## 11.3 Sizing and Framing Tasks

A good task is half of the result. This section shows how it is cut and described. <a href="#fig-11-3">Figure 11.3</a> shows the five parts of a delegated task, ending in a pull request that a person can review in 20 minutes.



<a id="fig-11-3"></a>

![A task has a goal, limits and a way to check itself](../../assets/diagrams/rendered/ch11-framing.png)

*Figure 11.3: A task has a goal, limits and a way to check itself*



<a id="sec_11_3_1"></a>

### 11.3.1 Size

**Definition.** The size is the extent of a task, measured by what a person can check in one go.

**Purpose.** It keeps the review honest and errors attributable.

**What it includes.** The guideline is a pull request that can be read in 20 minutes, usually below 400 lines without generated files. Larger tasks are divided along visible behaviour: one rule, one path, one interface. Every part works on its own. Mechanical and thoughtful changes are separated, since they are read differently. The agent can propose the division, and the person decides on it before the work starts.

**Why it is needed.** Agents have no inhibition about size. A person who has written 2,000 lines is tired and asks themselves whether that is right. The agent delivers them in the same mood as twenty.

<a id="sec_11_3_2"></a>

### 11.3.2 The Description

**Definition.** The description states goal, context, limits and check in a form that a stranger could work with.

**Purpose.** It replaces the background knowledge that an agent does not have.

**What it includes.** Goal: “If an order contains only gift cards, no delivery cost is charged.” Context: the place, a similar solution, the reason. Limits: “Do not change the public interface, no new dependency.” Check: the command and the cases. Ten lines are often enough. What is true for all tasks belongs in the instructions of the repository and not in each description. A good task for an agent is also a good ticket for a colleague.

**Why it is needed.** “Fix the delivery cost problem” is understood by the three people who were at the table yesterday. The agent was not there. It finds a problem with delivery costs and solves it. There were two.

<a id="sec_11_3_3"></a>

### 11.3.3 Limits and Stopping Points

**Definition.** Limits name what must not be changed, and stopping points name when a question is to be asked.

**Purpose.** They prevent solutions that reach the goal in an undesired way.

**What it includes.** Files and folders that are out of bounds. Existing tests must not be changed, or only with a reason. No new package. If a test contradicts the task, stop. If more than ten files are affected, stop and present a plan. If something looks as if it were wrong independently of the task, note it and do not repair it. Whatever can be enforced by rights is enforced.

**Why it is needed.** Without a limit, an agent helps wherever it goes. It tidies up, renames and improves. Each improvement may be right. Together they turn a change of five lines into a review of two hours.

<a id="sec_11_3_4"></a>

### 11.3.4 A Plan Before the Work

**Definition.** A plan by the agent describes the intended steps and is examined by a person before the execution.

**Purpose.** It finds misunderstandings when they cost only a minute.

**What it includes.** For tasks with several files or unclear ways: which files, which steps, which assumptions, which tests? Reading takes two minutes. One looks for wrong assumptions, unnecessary parts and forgotten places. The corrected plan is part of the task. For small tasks, it is superfluous. If the plan is longer than the expected change, the task was too small for one.

**Why it is needed.** Whoever reads only the result corrects a building. Whoever reads the plan corrects a drawing. “I will add a new table for this” is a sentence at which one is glad to have read it beforehand.

<a id="sec_11_3_5"></a>

### 11.3.5 Several Attempts

**Definition.** This practice has an agent solve the same task several times, independently, and chooses.

**Purpose.** It uses variation as an advantage.

**What it includes.** Suitable for designs, difficult errors and optimization with a measure. Two to four attempts with different hints. Comparison according to criteria that were laid down beforehand. The differences show where the task was open. Discarded attempts are really deleted. The cost lies less in the calculations than in the comparing, and therefore the automatic check comes first.

**Why it is needed.** If three attempts agree, one learns little. If they differ, one has found the question that should have been asked. It is a strange but effective test of one’s own description.

**Example.** The task read: “Orders above 100 euros receive free delivery.” Three attempts produced three rules. One calculated before discounts, one after, one including gift cards. All of them had tests and all of them were green. The engineer took the three to the product owner, who looked at them for a long time. “After discounts,” he said finally. “And how do we do it today?” It turned out that the website and the app had been calculating differently for two years.

> [!WARNING]
>
> ### Common Pitfall
>
> The description as a novel. After bad experiences, tasks grow to three pages with every conceivable exception. The important sentence is somewhere on the second page. Agents, like people, follow long lists less reliably. Put rules that always apply into checks and keep the task to one page.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to divide a larger piece of work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By behaviour, one visible function each | Normal case | Each part is useful and can be checked |
> | By layer: first the interface, then the content | Several work in parallel | Fits teams; the whole works late |
> | Mechanical part separated from the thoughtful one | Conversions, renaming | Mechanical part is checked by tools |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-supervising-agent"></a>

## 11.4 Supervising an Agent

Whoever delegates and then watches has not delegated. Whoever does not look at all has not supervised. This section looks for the middle. <a href="#fig-11-4">Figure 11.4</a> shows where the person’s attention goes during a delegated task: the plan at the start, the signals during the work and the review at the end.



<a id="fig-11-4"></a>

![Attention goes to the beginning, to signals and to the end](../../assets/diagrams/rendered/ch11-supervising.png)

*Figure 11.4: Attention goes to the beginning, to signals and to the end*



<a id="sec_11_4_1"></a>

### 11.4.1 Signals Instead of Watching

**Definition.** Signals are defined events that call for a person while an agent is working.

**Purpose.** They free people from constant observation.

**What it includes.** A question. A limit reached. A change to an existing test. A new dependency. More files than planned. The same error for the third time. The tool reports these, and the rest runs silently. Watching for the first few minutes is worthwhile with a new kind of task, in order to learn. After that, it is a habit that feels like work.

**Why it is needed.** Text that scrolls past is as captivating as a fire. After an hour, one has seen everything and checked nothing. In addition, one is exhausted, as if one had done it oneself.

<a id="sec_11_4_2"></a>

### 11.4.2 Several Agents at Once

**Definition.** This concerns the number of parallel tasks that a person can direct responsibly.

**Purpose.** It prevents attention from becoming the bottleneck without anybody noticing.

**What it includes.** The limit is given by checking and not by the tool. For most people, two or three demanding tasks are the limit, and more if they are similar and well checked. Each switch costs time to find one’s way back in. A common limit for work in progress in the team counts agents too. Finished results have priority over new tasks. <a href="ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">Chapter 20</a> examines parallel work.

**Why it is needed.** Starting five agents takes five minutes and gives a feeling of power. In the afternoon, there are five pull requests in five subjects. The fourth is read with the concentration that remained after the third.

<a id="sec_11_4_3"></a>

### 11.4.3 Checking the Result

**Definition.** This check determines whether the result fulfils the task and does nothing beyond it.

**Purpose.** It is the moment at which responsibility passes to a person.

**What it includes.** First the evidence: which tests ran, what do they show? Then the list of changed files: does it fit? Then the tests, before the code. Then the code, beginning with the riskiest place. At least one attempt of your own with an unusual case. Only afterwards the summary by the agent, because it steers one’s view. <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a> describes the review by a second person.

**Why it is needed.** The summary is well written and tells what was intended. It is almost always true and says nothing about line 212. Whoever reads it first later sees in the code what they have just been told.

<a id="sec_11_4_4"></a>

### 11.4.4 When It Goes Wrong

**Definition.** These are the reactions to a result that does not fit.

**Purpose.** They prevent endless improvement in the wrong direction.

**What it includes.** Is it a small thing? Then correct it yourself. Has the task been misunderstood? Then discard the result, improve the description and start anew. Is it failing at the terrain? Then improve that first. Continuing to work in the same conversation rarely helps after two rounds, because the wrong assumptions are still in the context. A fresh start is cheap, and it feels wasteful. It is not.

**Why it is needed.** People find it hard to throw work away. This served them well as long as work was expensive. With 40 minutes of an agent’s time, the feeling is misplaced, and one must practise ignoring it.

<a id="sec_11_4_5"></a>

### 11.4.5 Learning from Each Delegation

**Definition.** This practice uses mistakes to improve tasks, instructions and checks permanently.

**Purpose.** It makes the next delegation better than the last one.

**What it includes.** A question after each unsuitable result: what was missing, that a stranger could have known? The answer goes to the right place: the instructions, a test, a rule of the linter, the documentation, the template. Once a month, the team looks at ten cases together. Successes are examined as well, since they show which tasks are suitable. Böckeler calls the combination of guides beforehand and sensors afterwards a harness, and it grows out of such observations.

**Why it is needed.** If the same correction is typed for the tenth time, one is working for the agent. A correction that is entered in the repository works for the whole team, and for people as well.

**Example.** In the ordering team, there was a list on the wall for a month: “What I had to tell the agent.” It contained 31 entries. Nine were the same: “We do not use this library any more.” The library was still in the project, in three old files. An agent removed it in 25 minutes. The sentence was never needed again. “We had been explaining for weeks why there is a broken chair in the corridor,” said one of the engineers, “instead of carrying it out.”

> [!WARNING]
>
> ### Common Pitfall
>
> Trust that grows with habit. After 20 good results, the 21st is only skimmed. The quality of the agent has remained the same, only the attention has changed. Vary the checking and look at one in ten results as thoroughly as the first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how closely an agent is accompanied.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Plan and result | Known kind of task, good tests | Little attention; surprises come at the end |
> | Plan, stopping points, result | New area, several steps | Balanced; stopping points must be chosen well |
> | Step by step | High damage, learning together | Full insight; no time gained |

<a id="sec-prototyping-throwaway"></a>

## 11.5 Prototyping and Throwaway Code

When code is cheap, one can build in order to think. This section describes how, and how it ends. <a href="#fig-11-5">Figure 11.5</a> shows that a prototype answers a dated question and is then deleted, and the trap of “we only need to clean it up”.



<a id="fig-11-5"></a>

![A prototype answers a question and is then deleted](../../assets/diagrams/rendered/ch11-prototype.png)

*Figure 11.5: A prototype answers a question and is then deleted*



<a id="sec_11_5_1"></a>

### 11.5.1 Building to Understand

**Definition.** A prototype is a version built quickly to answer a certain question.

**Purpose.** It replaces assumptions by experience before the expensive decisions are made.

**What it includes.** The question is written down: “Do employees in the warehouse understand this display?” “Is the interface of the supplier fast enough?” One question per prototype. Everything that does not belong to the question is left out. With agents, this takes hours instead of weeks, so that three variants can be compared. The code may be ugly, and the data must be invented.

**Why it is needed.** In the past, a prototype was so expensive that it had to be successful. Today it may fail before lunch. This is one of the greatest benefits of the new tools and appears in no statistics on lines of code.

<a id="sec_11_5_2"></a>

### 11.5.2 Vibe Coding and Its Place

**Definition.** The term refers to building by conversation without reading the generated code.

**Purpose.** Naming the mode allows it to be used where it is harmless.

**What it includes.** Suitable for personal tools, demonstrations, single evaluations, things with one user who is also the author. Unsuitable for anything that others depend on, stores data or is reachable from outside. The limit is not the quality of the code. It is the question of who will repair it. Osmani and others describe the transition to disciplined work. In the retailer’s stance, one sentence is enough: “Whatever you have not read may not be used by anybody else.”

**Why it is needed.** The mode is fun and opens programming to people who could not do it before. The buyer who builds her own evaluation is a gain. The trouble begins when her tool becomes important and she goes on holiday.

<a id="sec_11_5_3"></a>

### 11.5.3 The End of a Prototype

**Definition.** This rule determines beforehand what happens to a prototype once it has answered its question.

**Purpose.** It prevents it from sneaking into production.

**What it includes.** A date and a decision: delete, or build anew with the knowledge gained. The prototype lies in a separate place without a path to production. It carries a visible mark, preferably in the interface. What is retained is the answer, the pictures and the cases. Building anew sounds like waste. With a clear goal, the examples and an agent, it is usually quicker than cleaning up.

**Why it is needed.** “It works already” is the most expensive sentence about a prototype. It works for one user, without errors, without rights and with three products. What is missing cannot be seen in the demonstration, so it is not missed until later.

<a id="sec_11_5_4"></a>

### 11.5.4 From the Prototype to the Product

**Definition.** This transition begins the actual development with the knowledge from the prototype.

**Purpose.** It uses what was learned and leaves the shortcuts behind.

**What it includes.** The answer becomes a specification with examples, as in <a href="ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a>. The quality requirements are added: rights, load, errors, operation, accessibility. The architecture is chosen, and it is not taken from the prototype. Individual parts may be adopted if they are read and tested as if a stranger had delivered them. The product owner knows that the visible 80% was not 80% of the work.

**Why it is needed.** Demonstrations are more beautiful and earlier than they used to be. Expectations grow with them. If nobody explains the difference, the team seems slow, because it needs eight weeks for something that was finished on Monday.

<a id="sec_11_5_5"></a>

### 11.5.5 Tools for Oneself

**Definition.** These are small programs that engineers build for their own work.

**Purpose.** They remove obstacles for which there was never time.

**What it includes.** A script that compares two configurations. A page that makes a log readable. A generator for test orders. They are cheap to build with agents and make work noticeably easier. Rules: no access to production with writing rights, no secrets in the code, a short note on what it does. If a second person uses it, it receives a place, an owner and a test.

**Why it is needed.** Every team has such obstacles, and everybody has become used to them. The tool of 60 lines that saves ten minutes each morning was always worthwhile. It just never had a sponsor.

**Example.** The fulfilment team wanted to know whether employees in the warehouse would accept instructions by voice. An engineer built three variants in two days with an agent. On the third day, she stood in the warehouse with them. The first was too slow. The second was understood and hated, because it repeated everything. The third was good until a forklift drove by. The answer: voice only as a supplement, with a display. She deleted all three and wrote one page. “The best code I have deleted this year,” she noted on it.

> [!WARNING]
>
> ### Common Pitfall
>
> The demonstration to the board. The prototype is presented, everybody is impressed, and somebody asks, “When can we have it?” The honest answer is hard to give at this moment. Write the question that the prototype answers on the first slide, and what is missing on the second.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the future of a successful prototype.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Delete and build anew | Others will depend on it | Clean design; seems slower at first |
> | Adopt single parts after a review | Some parts are independent and tested | Saves work; parts must meet the standard |
> | Leave as a personal tool | One user, no important data | No effort; ends with its author |

<a id="sec-modes-sprint"></a>

## 11.6 Worked Example — Choosing Modes for a Sprint

**Context and constraints.** The ordering team planned a sprint of two weeks with 23 tasks. Six engineers were available. In the preceding sprint, eleven tasks had been delegated. Four of them had returned to the backlog, and the reviews had piled up to 19 open pull requests. The team lead wanted the choice of mode to be a part of planning, without lengthening the meeting by more than 20 minutes.

**Alternatives considered.** Three ways were discussed.

<a id="tbl-11-4"></a>



Table 11.4: Ways compared to choose modes for a sprint

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Everybody chooses as they like | No effort | Rejected: this was the state that had led to the 19 |
| Delegate everything below three points | Simple rule | Rejected: size had predicted success badly |
| Four questions per task, answered by show of hands | Quick, produces discussion | Chosen |



**Outcome.** The questions concerned the clarity of the goal, the cost of checking, the damage of an error and learning. If the hands differed, the team talked about it. Nine tasks were delegated and six worked on in conversation. Five were done by hand, and three were sent back because nobody could say what they meant.

<a id="tbl-11-5"></a>



Table 11.5: Modes used in the sprint and their first-attempt acceptance

| Mode | Tasks | Example | Accepted at the first attempt |
|:---|:---|:---|:---|
| Delegation | 9 | Export of invoices as a file | 7 |
| Conversation | 6 | Search for a rare duplicate booking | 5 |
| By hand | 5 | New rule for partial refunds | 5 |
| Back to the product owner | 3 | “Improve the order overview” | Not applicable |



<a href="#fig-11-6">Figure 11.6</a> shows the “just rename” task that passed its tests while 31 repositories read the field, and the fifth question that now asks who else reads it.



<a id="fig-11-6"></a>

![A small word hid a large reach](../../assets/diagrams/rendered/ch11-rename.png)

*Figure 11.6: A small word hid a large reach*



**Costs and measures.** The conversation in planning took 17 minutes. At the end of the sprint, there were six open pull requests instead of 19. The median time to review fell from 2.6 days to 1.1. Twenty tasks were finished, compared with 16 before. The team attributed the greatest effect not to the agents but to the three tasks that had been sent back.

**Failure scenario.** Task 14 had the title “Just rename the status field to order_status, for consistency”. All hands had agreed: goal clear, checking easy, damage small, nothing to learn. It took 40 seconds. An agent delivered the change in six minutes. 14 lines, all 900 tests green, a neat description. The review lasted two minutes and was friendly.

The field stood in a class, and this class was used to generate the event that the Order service sends to others. The agent had recognized this and had even written it in its summary: “Note: this class is also used for the published event.” The sentence was the fourth of six, between a remark on formatting and one on documentation. The reviewer had read the first two.

After the release, 31 repositories received events without the field `status`. Most of them treated its absence as “unknown”. The warehouse held back orders with an unknown status for clarification, as it had been designed to do. For three hours, no new orders were packed. The customer website showed “Status not available” for 22,000 orders. The contact centre received 1,900 calls. Switching back took four minutes, once the cause was known. Finding the cause had taken two hours and 40 minutes, because nobody was looking for a renamed field in a list of “small things”.

“The task was small, and its reach was not,” the team lead wrote in the report. The four questions had asked about the goal, checking, damage and learning. Everybody had answered the third one with the change in mind and not the contract. The team added a fifth question: “Who else reads this?” It is answered by a tool and not by hands. A script searches in all repositories for the name before the task is assigned. In addition, classes that form a public contract were moved to a folder of their own, with a check for compatibility and with owners. An agent that changes something there must stop and ask.

The team lead made a further change that did not appear in the report. The word “just” is no longer permitted in titles.

> [!NOTE]
>
> ### Review Checklist — From Assistance to Delegation
>
> - □ The mode is chosen consciously, by the cost of checking and by damage.
> - □ The reach of a change is determined by a tool before delegation.
> - □ A task names goal, limits, check and stopping points.
> - □ Results can be reviewed in about 20 minutes.
> - □ Plans are read before the work for tasks with several files.
> - □ Signals replace constant watching.
> - □ The number of parallel tasks follows from the capacity for reviews.
> - □ After two failed attempts, a person reads the code themselves.
> - □ Corrections flow into the repository and not only into the conversation.
> - □ Prototypes have a question, a date and no path to production.

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- The modes differ in who holds the thread.
- Whether a result can be checked cheaply matters more than the size of the task.
- Delegation moves work to the beginning and to the end.
- Three different solutions reveal an open question in the task.
- Attention for checking is the scarce resource.
- Throwing away a failed attempt is cheap, and it only feels wasteful.
- A small change can have a large reach, so ask who else reads it.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  What distinguishes delegation from conversation (<a href="#sec-three-modes">Section 11.1</a>)?
2.  Why is the size of a task a poor guide (<a href="#sec-choosing-mode">Section 11.2</a>)?
3.  Which five elements does a good description contain (<a href="#sec-sizing-framing">Section 11.3</a>)?
4.  Which signals should call a person (<a href="#sec-supervising-agent">Section 11.4</a>)?
5.  At which three points could the renaming have been stopped (<a href="#sec-modes-sprint">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Hassan, A. E. et al. “Agentic Software Engineering: Foundational Pillars and a Research Roadmap”. arXiv 2509.06216, 2025.
- Barke, S., James, M. B. and Polikarpova, N. “Grounded Copilot: How Programmers Interact with Code-Generating Models”. *Proceedings of the ACM on Programming Languages (OOPSLA)*, 2023.
- Liang, J. T., Yang, C. and Myers, B. A. “A Large-Scale Survey on the Usability of AI Programming Assistants: Successes and Challenges”. *ICSE*, 2024.
- Kim, G. and Yegge, S. *Vibe Coding*. IT Revolution, 2025.
- Osmani, A. *Beyond Vibe Coding*. O’Reilly Media, 2025.
- Thoughtworks. *Technology Radar*, Volume 34. April 2026.
- Böckeler, B. “Harness Engineering for Coding Agent Users”. martinfowler.com, April 2026.
- Thomas, D. and Hunt, A. *The Pragmatic Programmer*, 20th anniversary ed. Addison-Wesley, 2019.
- Ziegler, A. et al. “Productivity Assessment of Neural Code Completion”. *MAPS*, 2022.
- The Next Web. “Antigravity Turns Into a Full Agentic Development Platform with Desktop App, CLI, and SDK”. 19 May 2026.

<!-- /library -->

---

← [10. Testing and Evaluation in Code](ch10-testing-and-evaluation-in-code.md) · [Contents](../../README.md) · [12. Specification-Driven Development](ch12-specification-driven-development.md) →
