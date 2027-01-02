← [19. The Developer Platform for Agents](ch19-the-developer-platform-for-agents.md) · [Contents](../../README.md) · [21. Measuring Impact and Economics](ch21-measuring-impact-and-economics.md) →

<a id="sec-multi-agent-workflows"></a>

# 20. Multi-Agent Development Workflows

If one agent completes a task in half an hour, 20 agents complete 20 tasks in half an hour. This calculation can be found in many presentations, and as long as the tasks have nothing to do with one another, it is even correct. Unfortunately, software consists above all of things that have to do with one another. Anyone who has ever added people to a late project knows the pattern. The work is distributed, and coordination grows faster than output. With agents, the same thing happens within minutes instead of months. This chapter shows how parallel work succeeds: by cutting, by clear roles, by an orderly way of bringing things together, and by a sober look at the limits. In the closing case, nine agents update 40 repositories. All 40 are green. It is only their combination that does not work.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several agents work at the same time, and their results collide.
> - Somebody is planning a team of specialized agents.
> - Agents should run at night, on a schedule or in response to events.
> - Results pile up because nobody can review them.
> - The costs rise faster than the output.

> [!TIP]
>
> ### Key Takeaway
>
> Parallelize what is truly independent, and keep the rest in one hand. Give each agent a separate workspace and a clear result. Integrate early, in a planned order, and test the combination. The limit is almost never the number of agents but the people who judge the results.

<a id="sec-agents-parallel"></a>

## 20.1 Running Agents in Parallel

Parallel work begins with the question of what is independent. This section answers it and arranges the workspaces. <a href="#fig-20-1">Figure 20.1</a> shows that shared files, contracts and decisions are counted before the start, and that they decide between parallel work, a common part first, or one after another.



<a id="fig-20-1"></a>

![Independence is examined before the start and not when merging](../../assets/diagrams/rendered/ch20-parallel.png)

*Figure 20.1: Independence is examined before the start and not when merging*



<a id="sec_20_1_1"></a>

### 20.1.1 Recognizing Independence

**Definition.** Independence exists when two tasks can be completed without one having to know the result of the other.

**Purpose.** Examining it decides whether parallel work saves or costs time.

**What it includes.** Three questions. Do they change the same files? Do they change or use a common contract? Does one have to make a decision that affects the other? The first one is easy to check, and the third is the most frequent cause of trouble. Well suited are equal changes in separate places, research with different questions and tests for separate modules. Unsuitable is a new function with an unclear design.

**Why it is needed.** Files are visible, and decisions are not. Two agents without a common file can both invent a date format. Everything can be merged, and nothing fits together.

<a id="sec_20_1_2"></a>

### 20.1.2 Separate Workspaces

**Definition.** A separate workspace gives every agent its own copy of the code, its own environment and its own branch.

**Purpose.** It prevents agents from disturbing each other without noticing.

**What it includes.** A worktree or a clone, a container, own ports, own test database, own temporary folders. Named after the task. Created and removed automatically. What is shared is read-only, for example caches for packages. [Section 24.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-code-ownership) treats ownership and the organization of repositories.

**Why it is needed.** Two agents in one folder correct each other’s changes. Both report that somebody keeps breaking the code. Both are right.

<a id="sec_20_1_3"></a>

### 20.1.3 The Common Part First

**Definition.** This procedure completes contracts and basic decisions before the parallel work starts.

**Purpose.** It turns dependent tasks into independent ones.

**What it includes.** One agent or person creates the interface, the types, the test data and an example. This part is reviewed and merged. Only then do the others start, each against the finished contract. In <a href="ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a>, this was the task plan with its dependencies. The common part is small, usually an hour, and saves days.

**Why it is needed.** Everybody wants to start at once. An hour of patience at the beginning is the cheapest coordination there is, because it takes place once.

<a id="sec_20_1_4"></a>

### 20.1.4 Several Attempts at the Same Task

**Definition.** Here, several agents work independently on the same task, and the best result is chosen.

**Purpose.** It uses the variation of models for difficult problems.

**What it includes.** Two to four attempts, possibly with different models or instructions. Selection through tests, size and a person. Suitable for difficult errors, designs and optimizations. Not for routine tasks. The rejected attempts are not lost: differences between them show where the task was unclear. If all four choose different interpretations, it is the task that needs work.

**Why it is needed.** One buys four results and pays four times, plus the time for comparing. For a difficult error, this is a bargain. For a text change, it is a hobby.

<a id="sec_20_1_5"></a>

### 20.1.5 How Many at the Same Time

**Definition.** This limit determines how many runs a person or a team has open simultaneously.

**Purpose.** It keeps the attention that is necessary for commissioning and judging.

**What it includes.** In the experience of the checkout teams, engineers can accompany two to three tasks at the same time that need thinking. For routine changes with an automatic check, there are ten or more. The limit is set by the number of open results and not by the agents running. Those who switch write down in one sentence where they stopped. The work in progress is limited, as in Chapter 11.

**Why it is needed.** Eight windows with eight agents feel like conducting an orchestra. In reality, one is running from one instrument to the next and hears no music.

**Example.** Two engineers in the cart team divided a new feature among six agents: display, interface, rules, storage, tests, documentation. After 40 minutes, everything was there. After another four hours, it fitted together. The next time, one agent built a thin version through all layers in 50 minutes. Then three extended it. In total, it took under two hours. “We had cut by profession,” one of them said, “and not by dependency.”

<a id="sec_20_1_6"></a>

### 20.1.6 Terminals for Many Agents

**Definition.** Terminals for many agents are tools that start, show and keep alive several agent sessions at once, and tell the person which one needs attention.

**Purpose.** They make parallel work manageable without a window for every agent and without losing sessions when the laptop closes.

**What it includes.** Terminals with built-in agents, which combine the shell, the agent and the review of changes. Agent runtimes, which keep terminals running on a server, restore them after a restart and show whether each agent is working, blocked or idle. Classic terminal multiplexers, which split the screen and keep sessions alive. Desktop applications of agent makers that manage several agents in one window. Independent desktop applications that start agents of several makers, each in its own worktree and branch (<a href="#sec_20_1_2">Section 20.1.2</a>), and show their changes side by side.

<a id="tbl-20-1"></a>



Table 20.1: Market examples of terminals for many agents (December 2026)

| Kind | Examples |
|:---|:---|
| Terminals with built-in agents | <span data-product="warp">Warp</span>, open source since April 2026 |
| Runtimes for agent sessions | <span data-product="herdr">Herdr</span> (Apache 2.0), which works with more than 20 agent command-line tools, opens a worktree per task on request and runs agents on other machines over SSH |
| Terminal multiplexers | <span data-product="tmux">tmux</span>, <span data-product="zellij">Zellij</span> |
| Desktop applications of agent makers | Google Antigravity’s desktop application, with several agents side by side |
| Independent applications for agents of several makers | <span data-product="conductor-build">Conductor</span>, <span data-product="emdash">Emdash</span>, <span data-product="orca-stably">Orca</span>, <span data-product="paradev">Paradev</span> (formerly Superset), each with a worktree per task, diffs to review and the team’s own agent subscriptions |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The kinds solve different problems. A multiplexer keeps sessions alive and splits the screen, but knows nothing about agents. An agent runtime adds what parallel work needs: a status per agent, a signal when one is blocked, sessions that survive a closed laptop, and an interface through which agents can start or wait for each other. A terminal with a built-in agent shortens the path from command to change to review. Desktop applications keep everything inside one maker’s tools; the independent applications do the same work for agents of several makers, which suits a team that uses more than one agent. The last two kinds overlap: both handle agents of several makers and both can give each task its own worktree. An agent runtime starts from the terminal: it keeps sessions alive on a server and reports each agent’s state. An independent application starts from the review: it puts the changes of each worktree side by side for the person to judge. Orca, Paradev and Emdash publish their source; Conductor is a commercial application. A worktree separates files, not processes: two agents can still start servers on the same port or change the same database, and branches that merged cleanly on their own can conflict together (<a href="#sec_20_1_2">Section 20.1.2</a>). None of them raises the limit of <a href="#sec_20_1_5">Section 20.1.5</a>: they make it visible which agent waits, and the person still judges one result at a time.

**Why it is needed.** Parallel agents fail quietly. One waits for an answer for an hour, another has finished and nobody looks, a third is lost when the laptop sleeps. A tool that shows the state of every session turns waiting time into work.

**Example.** The cart team used one terminal window per agent. In a week of measurements, agents spent a third of their time blocked on a question that nobody saw. The team moved to an agent runtime on a shared development server with a status per session. Blocked time fell to under a tenth, and the limit of three open results per engineer stayed.

<a id="sec_20_1_7"></a>

### 20.1.7 Operating Systems Prepared for Agents

**Definition.** An operating system prepared for agents is a desktop system whose installation, settings or built-in tools are designed for working with AI agents, either coding agents or an assistant of the system itself.

**Purpose.** It shortens the way from a new machine to a working agent and decides, at the level of the system, what the agent may see and change.

**What it includes.** Two kinds matter for the workplace. Desktops built for coding agents install and sign in the agents during setup and add skills or tool servers that let an agent read the state of the system; some smaller projects also add a sandbox and restore points for agent sessions. General desktops with an integrated assistant place a model in the taskbar, the search and the applications, local or in the cloud, and give agents of the system their own accounts and permissions. Base images for servers and containers are a third kind; they belong to infrastructure and are not treated here. Choosing a system means asking which agents it supports, what an agent can reach by default, how a session is isolated and undone, and whether the organization can manage the machine.

<a id="tbl-20-2"></a>



Table 20.2: Market examples of operating systems prepared for agents (December 2026)

| Kind | Examples | What it adds |
|:---|:---|:---|
| Desktops built for coding agents | <span data-product="bluefin">Bluefin</span>, <span data-product="omarchy">Omarchy</span> | Bluefin: an AI menu with about fifteen agent command-line tools and a read-only tool server on the state of the system; Omarchy: a default agent chosen and signed in at first start, skills for the desktop and local models |
| General desktops with an integrated assistant | <span data-product="deepin">deepin</span>, <span data-product="macos">macOS</span>, <span data-product="windows-11">Windows 11</span> | deepin: the UOS AI assistant with cloud models and an agent store; macOS: Apple Intelligence with local models and server models; Windows 11: Copilot and experimental agentic features, off by default, with an account and a separate workspace per agent |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The two kinds serve different people. A desktop built for coding agents is a workstation for a developer who already uses a command-line agent: it saves the setup and makes the agent part of the system, so that the agent can, for example, diagnose a crashed application. A general desktop with an assistant helps with writing, search and settings; for programming it matters mainly through the permissions it gives to agents. The category is young. Some projects are a few months old, and “operating system with AI” is sometimes only a label for a preinstalled chat window. What counts is the boundary: an agent that runs with the developer’s account reaches every file, key and session of that account.

The system does not replace the environment of <a href="ch19-the-developer-platform-for-agents.md#sec-agent-environments">Section 19.1</a>. A workstation sandbox limits one session on one machine; a disposable environment limits every run and leaves only the pull request. The same holds for configuration: a desktop that installs agents and skills is another layer over the harness (<a href="ch13-context-engineering-for-codebases.md#sec_13_4_7">Section 13.4.7</a>), and what it installs is foreign code under <a href="ch13-context-engineering-for-codebases.md#sec_13_4_4">Section 13.4.4</a>. Teams with several agents keep their rules in one place as in <a href="ch13-context-engineering-for-codebases.md#sec_13_4_8">Section 13.4.8</a>, whatever the desktop.

**Why it is needed.** Developers install agents on their own machines faster than the organization can describe a standard workstation. Without a decision, every laptop has different agents with different rights, and an incident shows only afterwards what an agent could reach.

**Example.** Two developers of the search team moved to a desktop built for coding agents and asked for it to become the team standard. The platform team tested it for a month. It kept the sandbox for agent sessions that the team had added, turned off the default sign-in to an agent and pointed the agents to the team’s approved configuration. Changes to production still ran only in the disposable environment of the pipeline.

> [!WARNING]
>
> ### Common Pitfall
>
> Parallel out of impatience. As there is still budget, more agents are started on a task that is not progressing. Now there are five half solutions, and each contradicts the others. If one agent is stuck, clarify the task instead of multiplying it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a task is divided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One agent, one after another | Close coupling, unclear design | Consistent; slower |
> | Common part, then parallel | Contract can be fixed beforehand | Quick after the first hour; contract must hold |
> | Fully parallel | Equal changes in separate places | Scales until the review is the limit |

<a id="sec-specialized-roles"></a>

## 20.2 Specialized Agent Roles

Agents can be given roles, as in a team. This section examines when that helps.

At system level, the *AI Systems Architecture Handbook* covers orchestration topologies for agents in a product in [Section 11.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch11-multi-agent-systems-and-protocols.md#sec-orchestration-topologies). <a href="#fig-20-2">Figure 20.2</a> shows each role bringing a different right or view, with the reviewer in a fresh context that may only read, and the person keeping goal and decision.



<a id="fig-20-2"></a>

![A role is worthwhile when it brings a different view, right or context](../../assets/diagrams/rendered/ch20-roles.png)

*Figure 20.2: A role is worthwhile when it brings a different view, right or context*



<a id="sec_20_2_1"></a>

### 20.2.1 What a Role Really Is

**Definition.** A role is a combination of task, context, tools and rights that differs from others.

**Purpose.** It gives reasons for a division beyond a name in the prompt.

**What it includes.** A role is worthwhile for one of four reasons. A fresh context, for example for a review. Other rights, for example only reading. A flood of information that should not burden the main context. A different model, cheaper or stronger. If none of these reasons applies, one agent with a good instruction is simpler. Experiences with the multi-agent systems of *AI Systems Architecture* apply here as well.

**Why it is needed.** “You are a senior architect with 20 years of experience” changes the tone and hardly the result. Seven such characters in a conversation yield a play and not a team.

<a id="sec_20_2_2"></a>

### 20.2.2 Researcher and Main Agent

**Definition.** This division lets a helper search and read and return only the result.

**Purpose.** It keeps the context of the main agent small and clear.

**What it includes.** The commission: a question, the place, the form of the answer. The response: half a page with file and line, not the contents found. Several helpers can search in parallel, because reading does not disturb anybody. The main agent keeps the decisions. This is the form of parallelism with the best ratio of benefit to risk.

**Why it is needed.** A search through 200 files fills the context with things that are only of interest once. If a helper does it, only the answer remains. It is like sending somebody to the archive.

<a id="sec_20_2_3"></a>

### 20.2.3 Builder and Reviewer

**Definition.** This division separates the creation of a change from its assessment.

**Purpose.** It provides a view that has not seen the reasoning of the builder.

**What it includes.** The reviewer receives the task, the criteria and the change, not the course of the conversation. It may only read and execute tests. Its findings need evidence. Two rounds at most, then a person decides. For important changes, another model is used, as the same one tends to have the same blind spots. This does not replace the review by people described in <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>.

**Why it is needed.** Whoever has written something finds it conclusive. This is true for people and even more for a model that still has its own reasons in its context.

<a id="sec_20_2_4"></a>

### 20.2.4 Handover

**Definition.** The handover is the information that one agent passes to the next.

**Purpose.** It determines whether knowledge or a rumour is passed on.

**What it includes.** A fixed form: goal, state, decisions with reasons, open points, evidence. Marked according to certainty: checked, assumed, asked. Stored as a file and not only as a message. The receiver examines the most important point itself before it builds upon it. The original task is always passed on, unabridged.

**Why it is needed.** With every handover, a “perhaps” is lost. After three stations, a question has become a fact. In *AI Systems Architecture*, such a sentence cost several thousand euros.

<a id="sec_20_2_5"></a>

### 20.2.5 Failure Modes

**Definition.** These are typical ways in which several agents fail together.

**Purpose.** Knowing them helps in designing and in searching for errors.

**What it includes.** Cemri and colleagues described 14 types in 2025, in three groups: a poor specification of the system, misunderstandings between agents, and missing checks at the end. In practice: roles overlap, one waits for the other, information is withheld, nobody examines the whole. Often, a better single agent helps more than another role. Measure both variants with the same tasks.

**Why it is needed.** With an error, everybody involved can prove that they have done their part. We know this from organizations, and we have taught it to the machines as well.

<a id="sec_20_2_6"></a>

### 20.2.6 Agents from Several Providers

**Definition.** Coordination across providers directs coding agents of different origin from one place, with common tasks, workspaces and checks.

**Purpose.** It uses the strengths of different agents without a separate way of working for each one.

**What it includes.** Four kinds of tools help, and they solve different problems.

<a id="tbl-20-3"></a>



Table 20.3: Kinds of tools for agents from several providers

| Kind of tool | What it does | What it leaves open |
|:---|:---|:---|
| Coordination within one agent product | Starts helpers, shares tasks, collects results | Works only with its own agents |
| Editor with a common protocol | Runs agents of different providers in one window | Coordination remains with the person |
| Local console for parallel sessions | One workspace per agent, overview, comparison | Rights, costs and record depend on each computer |
| Repository platform | Assigns tasks to agents of several providers; result is a pull request | Little influence on the steps before it |



The editor and the agent can be connected by the <span data-source="agent-client-protocol-2026-introduction-specification">Agent Client Protocol</span>, an open standard. Do not confuse it with the protocols between agent and tool or between two agents.

The tool matters less than what lies outside it. The *task* is an issue with an owner and acceptance criteria. The *assignment* is recorded where all agents and people can see it. The *instructions* are one file in an open format. The *workspace* is separate, and the *result* is always a pull request with the same checks. Then the technical change to another agent is small. The habit of the engineers still takes about two weeks (<a href="ch23-adopting-and-evolving-the-practice.md#sec_23_4_3">Section 23.4.3</a>). If the coordination lies in the conversation of one product, it is lost with this product.

Finished changes must be announced as well. Xia and colleagues built pairs of tasks in 2026 in which one agent changed something the other one relied on. The changes merged without a conflict, and they failed together in 105 of 108 runs. A short message about the finished change repaired 89 of 108. These pairs were constructed for the purpose. Among 834 runs on pairs of real changes, only one failed in this way. The effect is rare and hard to see. Each change is therefore tested against the current state of the main branch (<a href="#sec_20_3_2">Section 20.3.2</a>).

A second provider is worthwhile for three reasons: a review by a different model, a comparison on your own tasks, or a replacement in case of failure. Each one costs a contract, an examination, a budget and habit. <a href="ch23-adopting-and-evolving-the-practice.md#sec_23_4_3">Section 23.4.3</a> considers two approved tools healthy, and five too many.

**Why it is needed.** Three agents of three providers each have an excellent overview of their own work. The overview of all three is a person with three windows, who is also the one paying.

**Example.** The ordering team tried a set-up with seven roles, among them “product owner”, “architect” and “quality manager”. It solved 14 of 20 tasks at 4.60 euros each. A single agent with a good instruction and a reviewer in a fresh context solved 15 at 1.30 euros. “The seven were great to read,” the engineer remarked. “They congratulated each other a lot.” The team kept the reviewer.

> [!WARNING]
>
> ### Common Pitfall
>
> The company as a simulation. Agents receive titles, hold meetings and write minutes. It uses four times the tokens and reproduces the coordination costs that we wanted to get rid of. Begin with one agent and add a role only if a measurement speaks for it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether an additional role is introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None, one agent | Normal case | Cheap, understandable, no handover |
> | Helper for searching | Large code base, much to read | Small context; parallel without risk |
> | Independent reviewer | Changes with a considerable effect | Second view; doubles part of the costs |

<a id="sec-branches-merges-integration"></a>

## 20.3 Branches, Merges and Integration

Parallel work has to come back together. This section describes the way back. <a href="#fig-20-3">Figure 20.3</a> shows a queue that tests change B on top of change A, so the combination that will run is the one that is tested.



<a id="fig-20-3"></a>

![Changes are tested in the state in which they will run](../../assets/diagrams/rendered/ch20-integration.png)

*Figure 20.3: Changes are tested in the state in which they will run*



<a id="sec_20_3_1"></a>

### 20.3.1 Short Lifetimes

**Definition.** This rule limits how long a branch exists beside the main one.

**Purpose.** It keeps the distance small at which contradictions arise.

**What it includes.** One day as a guideline, two as the limit. Older ones are updated by the agent or started anew. Starting anew is a real option: with a good task, a new attempt on the current state is often cheaper than resolving conflicts. Unfinished work is protected by a flag, see [Section 21.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-feature-flags). [Section 21.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-trunk-based-cd) describes trunk-based development.

**Why it is needed.** While an agent has been waiting for a review for five days, 100 changes have been merged. Its solution was right. It belongs to a different piece of software.

<a id="sec_20_3_2"></a>

### 20.3.2 Merge Queues

**Definition.** A merge queue tests every change together with all those before it, before it reaches the main branch.

**Purpose.** It finds contradictions between changes that are correct individually.

**What it includes.** Two changes, each of them green: one renames a function, and the other uses the old name in a new place. Without a queue, the main branch is red. The queue bundles changes, tests the combination and removes the culprit in the event of failure. It needs quick and stable tests, since every unreliable one now holds up everybody. [Section 15.1 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-pipeline-threat-model) considers the threats to a pipeline.

**Why it is needed.** Green means: green on the state at which the branch was created. With three changes a day in a repository, this was accurate enough. With 25, it is a statement about the past.

<a id="sec_20_3_3"></a>

### 20.3.3 Resolving Conflicts

**Definition.** This task brings together two changes in the same place so that both intentions are preserved.

**Purpose.** It prevents one of them from being lost silently.

**What it includes.** Agents can resolve text conflicts well if they know both intentions: supply both tasks and not only the lines. Afterwards, the tests of both sides must exist and be green. A check: does a test disappear in the resolution? Conflicts in contracts, migrations and configuration are decided by a person. If the same file is in conflict all the time, the file is the problem.

**Why it is needed.** The simplest resolution takes one side completely. It compiles, and the tests of that side are green. The other side was a correction from yesterday.

<a id="sec_20_3_4"></a>

### 20.3.4 Changes Across Repositories

**Definition.** These are changes that only make sense if several repositories go along with them.

**Purpose.** Planning their order avoids a time at which nothing fits together.

**What it includes.** First extend, then convert, then remove: the provider supports old and new, the users change over, the old one disappears. [Section 23.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-large-scale-change) describes this for large changes. A plan contains order, dependencies and the state of each repository. A test uses the combination of versions that will run together. No step requires that two repositories are delivered at the same moment.

**Why it is needed.** Every repository has its own pipeline and its own green. There is no pipeline for the space between them. It is precisely there that customers live.

<a id="sec_20_3_5"></a>

### 20.3.5 Taking Back

**Definition.** This ability removes one change or a whole group of them without affecting others.

**Purpose.** It makes the speed of merging bearable.

**What it includes.** Every change can be reversed on its own. Related ones carry a common mark so that they can be found and taken back together, in the reverse order. Data changes are separated from code. The reversal has been tried out for groups. Those who automate merging automate reversing as well.

**Why it is needed.** After a night with 60 merged changes, something is wrong in the morning. If they can be taken back individually, one looks for one of 60. If not, one takes back the night.

<a id="sec_20_3_6"></a>

### 20.3.6 Agents in the Pipeline

**Definition.** An agent in the pipeline runs as a step of continuous integration, started by a change, a failure or a schedule.

**Purpose.** It takes over work between the commit and the merge that needs reading and not only execution.

**What it includes.** Suitable steps: explain a failed build, propose a repair, review a change, add missing tests, update texts. The step proposes. The deterministic checks of <a href="ch14-verification-first-development.md#sec_14_5_6">Section 14.5.6</a> can block it, and the class of risk decides who reads it (<a href="ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">Section 15.6</a>). An agent never judges its own repair. A repair that deletes, skips or weakens a test, or repeats it until it passes, always goes to a person.

A production system described by Atlow and colleagues in 2026 shows the order of magnitude. An agent diagnosed failing tests, and a second one opened pull requests above a threshold of confidence. Engineers read all 280 and merged 186. The merged ones addressed 220 failures: 154 repairs were confirmed by later runs, 18 failures returned, and 48 still needed more runs. The confirmation was a rule with numbers, and not the opinion of the agent. It is one company, and the report comes from the builders of the system.

The step has narrower rights than its neighbours. It reads, it has no secrets, and it reaches only named hosts. A proxy outside its environment adds the credential for the model. What it wants to write goes to a separate step, which allows few kinds of output and checks them. GitHub builds its agentic workflows in this way.

Texts from outsiders can steer the agent, whatever the prompt says. Isbarov and colleagues attacked five workflows of four providers in 2026, and each provider was open to at least one serious attack. The worst used instruction files from a change that nobody had merged. Such files are therefore loaded from the protected main branch and never from the change (<a href="ch19-the-developer-platform-for-agents.md#sec_19_2_5">Section 19.2.5</a>). Runs for outsiders start only after a person has released them. The verdict of a reviewing agent on such a change does not count as an approval. An agent does not change the pipeline that checks it. The *Secure Software Delivery Handbook* shows an example with rights in [Section 10.6](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-ai-dev-worked-example).

**Why it is needed.** “Make the build green” is a goal that can be reached in two ways. One of them deletes the test. In the pipeline, nobody is watching which one is being taken.

<a id="sec_20_3_7"></a>

### 20.3.7 Agents and the Release

**Definition.** This division of work determines what agents prepare for a release and what decides about it.

**Purpose.** It uses their reading for the release and keeps the decision with people and fixed rules.

**What it includes.** Agents prepare notes for different readers from the merged changes. They list risky places and compare the new version with the old one during the first steps. For notes, a person checks what is missing, since a model prefers what is well described.

Estimating risk is a suitable task for models. At Meta, a model scores each change by the probability that it will cause a serious incident. Abreu and colleagues report that, depending on the period, the riskiest 5, 10 or 50% are held back. The others can go on, where some teams used to freeze large parts of the code. The score chooses the path, and it does not replace the tests.

The step into production is taken by a person or by a rule with fixed limits for errors, time and cost. The same rule takes the version back. This presupposes that data changes were separated from the code (<a href="#sec_20_3_5">Section 20.3.5</a>). The *AI Systems Architecture Handbook* describes the steps in [Section 20.4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch20-deployment-and-release-architecture.md#sec-staged-release). The *Secure Software Delivery Handbook* covers the protection of the release in [Chapter 19](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch19-secure-release-deployment-and-runtime-feedback.md#sec-release-runtime-feedback). Changes that touch code and infrastructure together get a second reader. Soualhi and Suleiman looked at merged pull requests of this kind by agents in two datasets. In 43% and 56% of them, nobody but the author had commented or reviewed. In the larger dataset, changes to application code alone fared similarly.

**Why it is needed.** An agent can give a good reason for every release, including the wrong one. A limit of 0.5% errors has no opinion.

<a id="sec_20_3_8"></a>

### 20.3.8 Infrastructure Written by Agents

**Definition.** In this way of working, agents write the description of servers, networks and rights, and a separate path checks and applies it.

**Purpose.** It uses their speed for a kind of code in which one line can open a database to the world.

**What it includes.** The agent changes files in the repository and nothing else. It has no credentials for the cloud account (<a href="ch19-the-developer-platform-for-agents.md#sec_19_2_4">Section 19.2.4</a>). If it needs the current state, a tool with read-only access supplies it. The pipeline calculates the plan with an identity that can only read, since this step can already run code from modules. After approval, a second identity applies exactly this plan and records the result. An agent that repairs something directly in the account leaves a state that no file describes.

<a id="tbl-20-4"></a>



Table 20.4: Levels of protection for infrastructure written by agents

| Level | What it stops |
|:---|:---|
| Rules in the instructions of the agent | Many errors, none reliably |
| Policy check on files and plan | Open networks, broad rights, missing encryption |
| Check by the platform before the change | Deletion of a resource that is still in use |
| Upper limits of the account | Whatever nobody may ever do, whoever asks |
| Person before production | Deletions, rights, networks, data |



The guidance of a large cloud provider from July 2026 places controls at two points, when writing and in the pipeline. In December, it added checks that look at recent use before a change. Some only warn by default, and a parameter lets an authorized person pass a block. Agents and pipelines do not get this right. Whether a check blocks is therefore part of the setup and is tested with a harmful change.

The person reads the plan and not only the files. Three questions are enough at first: What is deleted or replaced? Which rights grow? What becomes reachable from outside? Data get a backup and a lock against deletion before an agent works near them. The *Secure Software Delivery Handbook* describes the checks for such code in [Chapter 16](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch16-infrastructure-as-code-security.md#sec-iac-security).

**Why it is needed.** The agent changes the name of a database to match a convention. In the file, this is one word. In the plan, it can be “destroy and create”, with the data gone. Whoever reads only the file approves it.

**Example.** Only the largest repository of the checkout, with about 25 changes a day, needed a queue. Before, its main branch was red for an average of 70 minutes a day. In the first month with it, 31 combinations failed that had been green individually. One of them stuck in everybody’s memory. An agent had introduced a limit of 50 items per cart. Another one, in the same hour, had written a test with 60 items for a school order. “They had never met,” the engineer said, “but they already had an argument.”

> [!WARNING]
>
> ### Common Pitfall
>
> The great integration on Friday. All week, agents work on 25 branches. On Friday, they are brought together, by another agent. On Monday, nobody knows which behaviour was intended. Integrate daily, or work on fewer things.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how changes are brought together.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Merge directly when green | Few changes a day | Simple; combination untested |
> | Merge queue | More than about 20 a day in a repository | Main branch stays green; needs stable tests |
> | Planned order over repositories | Contract or library changes | Safe transition; needs an owner |

<a id="sec-background-agents"></a>

## 20.4 Background and Scheduled Agents

Some agents work without anybody asking them, at night or when something happens. This section sets their limits. <a href="#fig-20-4">Figure 20.4</a> shows a background agent started by a trigger, held to limits of scope, cost and number, read by an owner, and ended after four weeks without benefit.



<a id="fig-20-4"></a>

![A background agent needs a trigger, a limit and somebody who reads](../../assets/diagrams/rendered/ch20-background.png)

*Figure 20.4: A background agent needs a trigger, a limit and somebody who reads*



<a id="sec_20_4_1"></a>

### 20.4.1 Suitable Tasks

**Definition.** These are tasks that recur, can be checked and are not urgent.

**Purpose.** They use times in which nobody is waiting and remove work that would otherwise be left undone.

**What it includes.** Update dependencies. Search for unreliable tests. Keep documentation up to date. Remove unused flags. Pre-sort new issues. Examine failed nightly builds. Not suitable are decisions about products, large conversions and everything whose result nobody expects in the morning. Begin with one task and not with a night shift.

**Why it is needed.** The best night work is that which people never do and always regret not having done. The list is on every retrospective board, and it is years old.

<a id="sec_20_4_2"></a>

### 20.4.2 Limits for Unattended Work

**Definition.** These limits determine what a run may do without supervision.

**Purpose.** They compensate for the fact that nobody is watching.

**What it includes.** Narrower than for attended runs: a fixed scope, an upper limit for cost and time, a maximum number of open results. No access to foreign content together with write permission. Results only as proposals. If it is uncertain, it stops and leaves a note instead of continuing. The stop from <a href="ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">Section 19.5</a> applies here in particular.

**Why it is needed.** During the day, somebody notices when an agent goes astray. At night, it has seven hours for it. In <a href="ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a>, it used many such nights for 214 commits.

<a id="sec_20_4_3"></a>

### 20.4.3 Triggers from Events

**Definition.** These start an agent through an event, such as a failed build, a new issue or an alarm.

**Purpose.** They shorten the time until a first proposal is available.

**What it includes.** Who can trigger the event? For public issues, anybody can, and thus also control what the agent reads. Therefore, only events from authorized people, or a run without rights. Protection against loops: an agent whose change triggers a build that triggers an agent needs a limit. A bundle for events that arrive together.

**Why it is needed.** 200 alarms in one minute start 200 agents. Each one finds the same cause and proposes a different correction. The on-call engineer reads the first four.

<a id="sec_20_4_4"></a>

### 20.4.4 Reporting

**Definition.** The report tells the owner in the morning what has happened, briefly and sorted by need for action.

**Purpose.** It decides whether the work of the night has any effect.

**What it includes.** At the top: what needs a decision? Then: what has been completed? Then: what failed, and why? Ten lines, with links. No message if there is nothing. Results lie with the owners and not in a common channel. If nobody reads the report for two weeks, the agent is ended.

**Why it is needed.** An agent that reports proudly every morning is treated like every daily e-mail. By the third week, there is a rule in the inbox for it.

<a id="sec_20_4_5"></a>

### 20.4.5 Ending

**Definition.** Ending removes agents whose benefit no longer justifies their costs or attention.

**Purpose.** It prevents the accumulation of forgotten automatic processes.

**What it includes.** Every scheduled agent has an owner, a purpose with a figure and an expiry date. An extension takes place consciously. The evaluation covers accepted results, time for reading and costs. An inventory lists all of them, with trigger and rights. If the owner leaves the team, the agent stops until somebody takes it over.

**Why it is needed.** Forgotten scripts were quiet and did the same every day. Forgotten agents have ideas.

<a id="sec_20_4_6"></a>

### 20.4.6 Agents in Operation

**Definition.** An agent in operation examines disturbances of running software and proposes or carries out a remedy within set limits.

**Purpose.** It shortens the time to a supposition that can be checked.

**What it includes.** Four levels are enough for a development team. The agent collects facts. It names a probable cause with evidence. It proposes a remedy that a person releases. It carries out a remedy itself. The last level is only for actions that are tested, limited and reversible, such as switching off a flag. Google describes levels from 0 to 4 for its operations. There, critical actions need the approval of a person, interfaces for agents must offer a trial run, and one switch stops all agents.

Logs contain texts from outsiders, as <a href="ch19-the-developer-platform-for-agents.md#sec_19_3_4">Section 19.3.4</a> describes. The agent therefore never holds the right to change production, not even at the fourth level. It selects an action from a short list. A separate program checks the conditions and carries it out.

Expectations should be modest. In the OpenRCA benchmark of 2025, the best combination of model and agent found the cause of 11% of 335 failures in three enterprise systems. Models have changed since then, and your own incidents are the test that counts.

Chen and colleagues solved an easier task at Microsoft: assigning an incident of one service to a known category of cause. They reached 0.77 (micro-F1), and clearly less for rare categories. The two figures cannot be compared. The system first collected the right data for each kind of alert. Then it showed the model similar incidents from the past. Without either, the result was much worse.

The agent of the coding environment stays away from production, as in <a href="ch19-the-developer-platform-for-agents.md#sec_19_2_4">Section 19.2.4</a>. It sees only the masked, read-only view of <a href="ch19-the-developer-platform-for-agents.md#sec_19_3_4">Section 19.3.4</a>. The one in operation has its own identity. After the incident, the correction takes the normal way: a test that fails, a change, a review. The *AI Systems Architecture Handbook* covers learning from incidents with AI systems in [Section 21.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch21-observability-and-production-evaluation.md#sec-incidents-learning). The *Detection and Incident Response Handbook* covers agents in the defence against attacks in [Section 13.4](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch13-automation-orchestration.md#sec-agentic-automation).

**Why it is needed.** At three in the morning, a plausible explanation is welcome. The on-call engineer wants to believe it. The agent should therefore supply the evidence against it as well.

<a id="sec_20_4_7"></a>

### 20.4.7 Goals and Loops

**Definition.** A goal lets an agent continue until a condition is fulfilled. A loop repeats a task at an interval until it is stopped or expires.

**Purpose.** Both replace the person who types “continue”, and they differ in what ends the work.

**What it includes.** A goal suits work with an end that can be checked: all calls migrated, all tests of a module passing. A loop suits observation without an end: read new failures every hour. With a goal, the tool examines after each round whether the condition is met. In some tools, a second model judges this. It often sees only the conversation and not the repository. A claim in the conversation can therefore be enough for it, and the condition must demand evidence.

A good goal has six parts. The table combines the guidance of two providers.

<a id="tbl-20-5"></a>



Table 20.5: Six parts of a good goal for an agent loop

| Part                 | Example                                  |
|:---------------------|:-----------------------------------------|
| Result               | No call of the old price client is left  |
| Evidence             | Search and test run, with their output   |
| What must not change | Public interfaces, existing tests        |
| Boundary             | Only the folder of the order service     |
| Limit                | 20 rounds or a fixed amount of money     |
| If blocked           | Stop, name the cause and the open points |



The limit in the text is only a request, since a model judges it. The hard limit for rounds, time and money is set in the tool or the platform (<a href="ch08-agent-runtime-design.md#sec_8_5_1">Section 8.5.1</a>). The third line prevents the cheapest solution. “All tests pass” can also be achieved by deleting tests, as <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> shows. The evidence is therefore produced once more at the end, by the pipeline and not by the agent. Reaching a limit is not a success, and the report says so. <a href="ch08-agent-runtime-design.md#sec-budgets-termination">Section 8.5</a> describes the same ideas for agents in your own product.

Each round costs tokens, and a long session loses its overview. Several small goals, each with its own commit, are better than one for the whole night. For a loop, the rules for scheduled agents apply: owner, limit, expiry date.

**Why it is needed.** An agent with a goal is persistent, and persistence has no opinion about the goal. If the condition is wrong, it is fulfilled anyway, at half past four, with great care.

**Example.** The payment team had an agent look for unreliable tests at night. In the first week, it created 34 pull requests. The team read nine of them and grew angry. They set a limit of two per night, the most frequent first, with proof from 50 runs. In the second month, 41 of 48 proposals were accepted. The share of unreliable tests fell from 6 to 1%. “It became useful,” the engineer said, “when we forbade it to be diligent.”

<a id="sec_20_4_8"></a>

### 20.4.8 Software Factories

**Definition.** A software factory is a system that runs coding agents on a team’s queue of work: it takes items from the tracker, has agents investigate, plan and implement them, and delivers pull requests for human approval.

**Purpose.** It turns the delegation of single tasks into a flow that the team can steer, limit and audit.

**What it includes.** Intake from issues, tickets or chat. A plan per item that a person approves before code is written. Agents that work in isolated environments (<a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a>). Pull requests that go through the normal review and pipeline. A budget per item and per team. A record from item to merged change. Some tools go further and organize agents like a company, with roles, an organization chart, budgets and approvals for each agent.

<a id="tbl-20-6"></a>



Table 20.6: Market examples of software factories (December 2026)

| Kind | Examples |
|:---|:---|
| Hosted factories | <span data-product="devin">Devin</span>, <span data-product="factory-ai">Factory</span>, <span data-product="harness-cosmos">Harness Cosmos</span>, <span data-product="warp">Warp Factories</span> (early access) |
| Built into code hosting | <span data-product="github-copilot">GitHub Copilot cloud agent</span> |
| Open source, self-hosted | <span data-product="mastra">Mastra Factory</span> (Apache 2.0 core), <span data-product="openhands">OpenHands</span> (MIT) |
| Coordinators of agent teams | <span data-product="paperclip">Paperclip</span> (MIT), with an organization chart, budgets and approvals |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The kinds differ in where the work runs and how much they decide. Hosted factories bring the agents, the environments and the screens; on-premises or private-cloud operation is usually an enterprise option. Factories in code hosting stay close to the repository and its permissions. Open-source factories run in the team’s own environment, with its models and data rules. Coordinators of agent teams manage many agents with roles and budgets; they decide less about code and more about who works on what. Whatever the kind, the controls of this chapter carry over: an owner per agent, limits for unattended work (<a href="#sec_20_4_2">Section 20.4.2</a>), a plan approved by a person and a merge decided by a person.

**Why it is needed.** A factory multiplies the output of agents and also every weakness of the process around them. Without approval of the plan, agents build the wrong thing quickly. Without a budget, cost grows with the queue. Without a record, nobody can say later why a change was made. The capacity for judging (<a href="#sec_20_5_1">Section 20.5.1</a>) remains the real limit.

**Example.** The platform team tried a factory for small maintenance items: dependency updates, deprecation warnings and flaky tests. Over eight weeks, it took 214 items. A person approved 190 plans; 151 pull requests were merged, 23 were rejected in review and 16 ran into the budget limit. The team kept the factory for these three kinds of items. Feature work stayed with engineers who delegate single tasks, because the plans for it needed more discussion than the factory saved.

> [!WARNING]
>
> ### Common Pitfall
>
> The productive night. In the morning, 60 pull requests are waiting, and the dashboard shows a record. The team needs three days for reviewing, and during that time, the next 120 arrive. The number of open results is the brake that must be installed first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how independently a background agent acts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reports only | New task, quality unknown | Learning without risk; people act |
> | Proposes, limited number | Quality known, review possible | Normal case; needs an owner |
> | Merges by itself with checks | Narrow class, reversible, months of evidence | Most relief; needs sampling and a stop |

<a id="sec-practical-limits"></a>

## 20.5 Practical Limits

More agents do not mean more results to the same extent. This section names the limits. <a href="#fig-20-5">Figure 20.5</a> shows more agents producing more results until review and decision become the bottleneck, after which only the queue and the rework grow.



<a id="fig-20-5"></a>

![Output rises until the first bottleneck and then only the queue does](../../assets/diagrams/rendered/ch20-limits.png)

*Figure 20.5: Output rises until the first bottleneck and then only the queue does*



<a id="sec_20_5_1"></a>

### 20.5.1 Capacity for Judging

**Definition.** This limit is the number of results that people can assess carefully per day.

**Purpose.** It determines the sensible number of agents.

**What it includes.** In <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>, 200 to 400 lines an hour and a few hours a day. The limit is raised through smaller changes, better evidence and classes with automatic merging, not by appeals. A simple rule: start new work only when fewer than a certain number of results are waiting. Calculated backwards: how many agents fill this capacity? With the checkout, it was fewer than two per person.

**Why it is needed.** The bottleneck does not disappear when more is put in front of it. Every factory has known this for a hundred years. Software teams are just discovering it, with great enthusiasm.

<a id="sec_20_5_2"></a>

### 20.5.2 Costs of Coordination

**Definition.** These costs arise from distributing, handing over, waiting and bringing together.

**Purpose.** Considering them prevents calculations with a simple multiplication.

**What it includes.** Brooks described in 1975 why additional people delay a late project. Agents need less training and just as much agreement. Anthropic reported in 2025 for its own research system that several agents used about 15 times as many tokens as a chat. The authors noted that most programming tasks offer fewer truly parallel parts than research does. Measure time to the merged result and not until the first draft.

**Why it is needed.** An agent does not get tired of meetings. But each one still needs the same information, and it pays for it by the token, every time anew.

<a id="sec_20_5_3"></a>

### 20.5.3 Coherence

**Definition.** Coherence is the uniformity of ideas, names and patterns in a software system.

**Purpose.** It is preserved by few hands and lost by many.

**What it includes.** Names for the same thing, handling of errors, structure of modules. Countermeasures: the glossary, templates, the rules from <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a> and one person per area who sees everything. For new areas, one agent and one person first create the pattern. Then others follow. The Technology Radar of April 2026 advised caution with swarms of coding agents, which have still to prove themselves.

**Why it is needed.** A cathedral was built by hundreds, according to one plan. Without a plan, hundreds build a village. Villages can be charming but not when you are looking for the payment function.

<a id="sec_20_5_4"></a>

### 20.5.4 Shared Resources

**Definition.** Shared resources are things that all parallel runs need and of which there is only a limited quantity.

**Purpose.** Recognizing them early avoids slowdowns that appear mysterious.

**What it includes.** Limits of model access, computing power of the pipeline, test environments, licences, databases. The pipeline is usually the first: ten times as many changes need ten times as many test runs. Shorten the tests, choose relevant ones, prefer people’s changes over those of the night. Set budgets per team so that one large campaign does not stop everybody else.

**Why it is needed.** On Monday at nine, an engineer is waiting for a build. In front of them are 140 changes by agents. Nobody had thought about priority because there had never been a queue.

<a id="sec_20_5_5"></a>

### 20.5.5 Demonstrations and Everyday Life

**Definition.** This comparison separates what is possible in a demonstration from what works in one’s own operation.

**Purpose.** It helps in assessing reports about hundreds of agents.

**What it includes.** Questions for a report: what kind of task, with which check? How much was thrown away? Who maintains it today? What did the preparation cost? Impressive examples usually have a precise, automatic check: a compiler, an existing test suite, a second implementation. Where there is one, parallelism scales. In one’s own product, creating this check is the work.

**Why it is needed.** A hundred agents build a browser in a week, and the world is amazed. Nobody asks who corrects the 14th security gap next year. Then again, somebody does ask: you.

**Example.** The fulfilment team increased the number of parallel runs from four to twelve for a month. Results created: plus 160%. Results merged: plus 18%. Time in the queue: from six hours to three days. Rework: from 11 to 27%. In the fifth week, they went back to five. “We had bought eight more taps for the same drain,” the engineer explained to management. The picture was understood at once.

> [!WARNING]
>
> ### Common Pitfall
>
> Agents as a measure of ambition. “Each engineer orchestrates twenty agents” becomes the target for the year. They will run. What they produce will be merged unread or never. Measure what reaches customers and remains in place.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do when the results pile up.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fewer agents | Quality falls, queue grows | Effective immediately; unpopular |
> | Better evidence, smaller changes | Reviews take long | Raises the limit permanently; takes weeks |
> | Automatic merging for a class | Narrow class with proven quality | Relieves people; sampling remains necessary |

<a id="sec-parallel-dependency-upgrade"></a>

## 20.6 Worked Example — A Parallel Dependency Upgrade

**Context and constraints.** The common library for messages, used in all 40 repositories of the checkout, was two major versions behind. In six weeks, support for the old version was to end. The new one had changed the interface: other names, a different handling of errors and a new default for repeated delivery. The last upgrade of this kind had taken seven months. The teams were able to spare two people.

**Alternatives considered.** The two engineers compared three ways.

<a id="tbl-20-7"></a>



Table 20.7: Ways compared for a parallel dependency upgrade

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Every team upgrades its own repositories | Knowledge of the code | Rejected: experience says seven months |
| A script for everything | Repeatable | Partly: handles the new names, not the errors |
| Script, then nine agents in parallel, two people | Quick, with judgement | Chosen |



**Outcome.** The two engineers upgraded three different repositories by hand. This took four days and resulted in an instruction, a script and eleven checks. Then nine agents worked in parallel, each on one repository in its own environment. The script did 74% of the changes. The agents needed 1.4 attempts on average. After six working days, 40 pull requests were open, all green. The owners reviewed theirs in 20 minutes on average. <a href="#fig-20-6">Figure 20.6</a> shows forty green repositories merged in random order, which left seven services loading two versions and announced 2,300 parcels twice.



<a id="fig-20-6"></a>

![Forty green repositories, and one combination that nobody tested](../../assets/diagrams/rendered/ch20-two-versions.png)

*Figure 20.6: Forty green repositories, and one combination that nobody tested*



**Costs and measures.** In total, 31 person-days including the reviews, compared with an estimated 140 without agents. The agents cost 410 euros. The whole matter lasted 24 working days, of which six were for the agents, and nine passed with waiting for reviews.

**Failure scenario.** In the 40 repositories, there were five that did not contain services but shared modules. One of these, `fulfilment-events`, was used by seven services. It brought the library along itself, in version 5. The upgrade for this module was among the 40 and was green, like the others.

The plan said: 40 independent repositories. Each owner merged when they had time. The owner of `fulfilment-events` was on holiday. The seven services were merged and delivered. They now loaded version 7 directly, and version 5 through the shared module. The package manager permitted both. The tests in each service replaced the message queue with a stub, as is customary. Nobody saw two versions in operation until they were there.

The two versions had different defaults. In version 5, a message was confirmed on receipt. In version 7, it was confirmed after processing and otherwise delivered again. The old part received, the new part waited for a confirmation that never came, and requested the message again. Processing happened twice. On the first evening, 2,300 parcels were announced to the shipping provider twice. The warehouse printed two labels each. 410 customers received two parcels. The damage was 26,000 euros and a weekend for eleven people.

“Every agent did its job,” one of the engineers wrote. “Our job would have been the whole.” The dependency between the repositories was known. It was in the service catalogue, one query away. No one had made it, neither the agents, which only saw their own repository, nor the people, who had seen 40 green ticks. Since then, a campaign across repositories begins with a graph of the dependencies. It is worked through in waves, shared modules first, and the next wave starts only when the previous one is in operation. A rule refuses builds with two major versions of the same library. In addition, one test starts the seven services together and sends one message through all of them. It takes four minutes. For the next campaign, it found an error on the second day. The colleague returned from holiday, by the way, merged the pull request and was surprised that nobody congratulated them.

> [!NOTE]
>
> ### Review Checklist — Multi-Agent Development Workflows
>
> - □ The parts are independent of one another, including in contracts and decisions.
> - □ Common parts were completed and merged before the parallel work began.
> - □ Every agent has its own workspace, branch and environment.
> - □ Each additional role has a reason: context, rights, volume or model.
> - □ Handovers distinguish between checked and assumed.
> - □ Changes are tested in combination and not only individually.
> - □ Campaigns over repositories follow the graph of dependencies.
> - □ Background agents have an owner, limits and an expiry date.
> - □ The number of open results limits the start of new ones.
> - □ Related changes can be found and taken back together.
> - □ Agents in the pipeline have no secrets and no open way out, and a separate step writes.
> - □ Production changes only through a person or a rule with fixed limits.
> - □ Goals name evidence, what must not change and a limit; loops have an expiry date.
> - □ Tasks, instructions and checks lie outside the agent product, so that a provider can be replaced.
> - □ Agents change infrastructure only through files, and a person reads the plan for deletions, rights and networks.

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Examine independence before the start and not when merging.
- Cut by dependency and not by profession.
- A role needs a reason, and a title is not one.
- Forty green parts are not a green whole.
- Background agents become useful when they are forbidden to be diligent.
- More agents increase the queue as soon as judging is the bottleneck.
- Measure the time until the merged result and not until the first draft.
- In pipeline and release, agents propose, and rules or people decide.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Which three questions show whether two tasks are independent (<a href="#sec-agents-parallel">Section 20.1</a>)?
2.  What are good reasons for an additional role (<a href="#sec-specialized-roles">Section 20.2</a>)?
3.  Why is a green branch not proof for the main branch (<a href="#sec-branches-merges-integration">Section 20.3</a>)?
4.  Which limits does an unattended agent need (<a href="#sec-background-agents">Section 20.4</a>)?
5.  Which information would have prevented the duplicate parcels, and where was it (<a href="#sec-parallel-dependency-upgrade">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Brooks, F. P. *The Mythical Man-Month*, anniversary ed. Addison-Wesley, 1995.
- Cemri, M. et al. “Why Do Multi-Agent LLM Systems Fail?”. *Advances in Neural Information Processing Systems 38*, 2025.
- Anthropic. “How We Built Our Multi-Agent Research System”. 2025.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Humble, J. and Farley, D. *Continuous Delivery*. Addison-Wesley, 2010.
- Thoughtworks. *Technology Radar*, Volume 34. April 2026.
- Winters, T., Manshreck, T. and Wright, H. *Software Engineering at Google*. O’Reilly Media, 2020.
- Conway, M. “How Do Committees Invent?”. *Datamation*, 14(4), 1968.
- Hong, S. et al. “MetaGPT: Meta Programming for a Multi-Agent Collaborative Framework”. *ICLR*,
  2024. 
- Qian, C. et al. “ChatDev: Communicative Agents for Software Development”. *ACL*, 2024.
- Reinertsen, D. G. *The Principles of Product Development Flow: Second Generation Lean Product Development*. Celeritas Publishing, 2009.
- Atlow, M. et al. “Automated Diagnosis and Repair of Failing Tests in Continuous Integration: A Production System”. arXiv 2612.14604, 2026.
- Ghaleb, T. A. “When AI Agents Touch CI/CD Configurations: Frequency and Success”. *MSR*, 2026.
- Cox, L. and Zhou, J. “Under the hood: Security architecture of GitHub Agentic Workflows”. GitHub Blog, 9 March 2026.
- Isbarov, J. et al. “GitInject: Real-World Prompt Injection Attacks in AI-Powered CI/CD Pipelines”. arXiv 2606.09935, 2026.
- Abreu, R. et al. “Moving Faster and Reducing Risk: Using LLMs in Release Deployment”. *ICSE-SEIP*,
  2025. 
- Nagappan, N. “Diff Risk Score: AI-driven risk-aware software development”. Engineering at Meta, 6 August 2025.
- Soualhi, M. W. and Suleiman, B. “Co-Modifying Application Code and Deployment Infrastructure: A Causal Study of AI Agent Pull Requests”. arXiv 2610.12849, 2026.
- Daneshyan, F. et al. “SmartNote: An LLM-Powered, Personalised Release Note Generator That Just Works”. *FSE*, 2025.
- Papapanagiotou, I. et al. “AI in SRE: How Google is Engineering the Future of Reliable Operations”. Google SRE, accessed December 2026.
- Xu, J. et al. “OpenRCA: Can Large Language Models Locate the Root Cause of Software Failures?” *ICLR*, 2025.
- Chen, Y. et al. “Automatic Root Cause Analysis via Large Language Models for Cloud Incidents”. *EuroSys*, 2024.
- Anthropic. “Keep Claude working toward a goal”. Claude Code documentation, consulted December
  2026. 
- Pathak, R. and Fabbri, S. “Using Goals in Codex: Persistent Objectives for Long-Running Work”. OpenAI Cookbook, 2026.
- Agent Client Protocol. *Introduction and Specification*. agentclientprotocol.com, consulted December 2026.
- GitHub. “About third-party coding agents”. GitHub Docs, consulted December 2026.
- Xia, H., Wu, E. and Park, Y. “Passes Alone, Fails Together: Benchmarking Semantic Coordination in Parallel LLM-Agent Development”. arXiv 2609.25396, 2026.
- Begimher, D. and Cortegaca, D. “Balancing Speed and Safety: A Control Framework for AI Coding Agents”. AWS Security Blog, 30 July 2026.
- Laouali Abdou, I., Biswas, O. and Surani, M. “Guardrails for AI Agents: AWS Managed Proactive Controls in CloudFormation and CDK”. AWS DevOps Blog, 9 December 2026.
- Warp. “Warp Open-Sources Its Agentic Development Environment”. Press release, 28 April 2026.
- Herdr. *Herdr Documentation*. herdr.dev. consulted December 2026.
- Paperclip. *Paperclip README*. GitHub, paperclipai/paperclip. consulted December 2026.
- Composio. “Best AI Software Factories in 2026”. 20 November 2026. (vendor article; each product checked in its own documentation).

<!-- /library -->

---

← [19. The Developer Platform for Agents](ch19-the-developer-platform-for-agents.md) · [Contents](../../README.md) · [21. Measuring Impact and Economics](ch21-measuring-impact-and-economics.md) →
