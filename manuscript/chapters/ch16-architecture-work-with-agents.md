← [15. Code Review and Ownership of Generated Code](ch15-code-review-and-ownership-of-generated-code.md) · [Contents](../../README.md) · [17. Guarding the Architecture Against Generated Code](ch17-guarding-the-architecture-against-generated-code.md) →

<a id="sec-architecture-work-agents"></a>

# 16. Architecture Work with Agents

An architect asks a model for three options for a cache and receives three within a minute. They are neatly compared in a table with ticks and crosses. In the past, this took a week. Is the decision now better? It is faster, that much is certain. The week, however, contained something that did not appear in the result: the conversation with operations, the look at the real load, and the quiet doubt on Thursday evening. This chapter asks which parts of architectural work agents improve and which they merely make faster. They are excellent partners for exploring, contradicting and documenting. They are treacherous where a sentence sounds like knowledge and is a guess. The chapter treats options, records, diagrams and reviews. It ends with the decisions that remain with people. The closing case contains a very precise number. It had one decimal place and no origin.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Options are compared by a model, and the result seems surprisingly clear.
> - Decision records are being created faster than anybody reads them.
> - Diagrams and documents no longer agree with the system.
> - Architecture reviews are prepared by agents.
> - Nobody can say who made a decision and on what basis.

> [!TIP]
>
> ### Key Takeaway
>
> Use agents to widen the choice, to argue against you and to keep documents true. Every number in a decision needs an origin that somebody can look up. People weigh the options, sign the decision and live with its consequences.

<a id="sec-exploring-options"></a>

## 16.1 Exploring Options with Agents

Good decisions begin with more than one possibility. This section uses agents to extend the search. <a href="#fig-16-1">Figure 16.1</a> shows the agent widening the options, including doing nothing, the evidence narrowing them, and a person deciding.



<a id="fig-16-1"></a>

![The agent widens, evidence narrows, and a person decides](../../assets/diagrams/rendered/ch16-options.png)

*Figure 16.1: The agent widens, evidence narrows, and a person decides*



<a id="sec_16_1_1"></a>

### 16.1.1 Describing the Problem First

**Definition.** This step records the situation, the required qualities and the limits before options are requested.

**Purpose.** It prevents an answer to a question that nobody has.

**What it includes.** What is the problem, with numbers? Which quality scenarios apply, see [Section 3.1 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch03-quality-attribute-tactics.md#sec-scenarios-to-tactics)? Which limits are fixed: budget, skills, dates, existing systems? What has already been tried? The agent is asked to query the description before it proposes anything. Half of the benefit often arises here, because one notices that the load has never been measured.

**Why it is needed.** “Which cache should we use?” already contains the decision that a cache is needed. A model answers the question that is asked, and it does so with pleasure.

<a id="sec_16_1_2"></a>

### 16.1.2 Widening the Choice

**Definition.** Widening is the collection of possibilities beyond the first idea.

**Purpose.** It counteracts the habit of always choosing what is familiar.

**What it includes.** Ask for five options that differ in principle, including one without new technology and one that nobody would like. Ask what another industry would do. Let several runs work independently and compare. Dhar and colleagues found in 2024 that models propose relevant architectural decisions without reaching the quality of people. For widening, this is enough. The selection takes place afterwards.

**Why it is needed.** Models suggest what is widespread. The first three options resemble the first three hits of a search. Only the request for the unusual leads further, and there, nonsense and good ideas lie close together.

<a id="sec_16_1_3"></a>

### 16.1.3 Evidence Instead of Opinion

**Definition.** This principle demands that properties of an option are proved by measurement, trial or a named source.

**Purpose.** It separates knowledge from what sounds like it.

**What it includes.** Measure your own load. Build a trial of the two best options, which agents have made a matter of hours. Read the documentation of the version used. Ask somebody who operates it. Every statement in the comparison receives a mark: measured, source, estimated. General statements by a model, such as “scales well”, are not adopted.

**Why it is needed.** A model has read ten thousand comparisons and none about your load. It fills in the table as such tables are usually filled in. The ticks are the average of the internet.

<a id="sec_16_1_4"></a>

### 16.1.4 The Agent as an Opponent

**Definition.** In this role, an agent looks for reasons against the preferred option.

**Purpose.** It provides contradiction that is often missing in teams.

**What it includes.** “Assume that this decision has failed after two years. Write the report.” “Which assumption, if it is wrong, overturns everything?” “How would the operations team argue?” The objections are sorted: known, new, irrelevant. New ones are examined. The role is made explicit, since models otherwise tend to agree with whoever is asking.

**Why it is needed.** In a team, contradiction costs something, especially towards the person who presents the idea. An agent has no career. Its objections are free of charge and occasionally painful in just the right way.

<a id="sec_16_1_5"></a>

### 16.1.5 Scenarios as a Measure

**Definition.** This procedure evaluates options against concrete situations and not against general properties.

**Purpose.** It makes the comparison verifiable.

**What it includes.** Four to six scenarios: “On the busiest day, 4,000 price requests a second, 95% in under 50 milliseconds.” “One node fails.” “A price is wrong and must be corrected within a minute.” For each option, it is described what happens. [Chapter 6 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch06-architecture-evaluation.md#sec_ch_6) treats evaluation with scenarios. The agent plays through the scenarios and marks where it had to assume something. The assumptions are the actual result.

**Why it is needed.** Tables with “performance: high” for all three options help nobody. “Within a minute” separates the options at one stroke, because one of them needs ten.

**Example.** The fulfilment team was looking for a queue for label printing. The agent suggested five options. The fourth was “Print directly and repeat if it fails, no queue”. The team laughed and then calculated. 300 labels an hour, one printer, one retry. The fourth option was built in an afternoon. “It is still in operation,” the lead engineer remarked two years later. “The queue would have been my favourite.”

> [!WARNING]
>
> ### Common Pitfall
>
> The confirmed favourite. The question is, “Why is the event-driven approach the best one for us?” The model names seven convincing reasons. It would have found seven for the opposite as well. Never ask for reasons without also asking for counter-reasons.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how thoroughly options are examined.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Comparison on half a page | Reversible, limited to one module | An hour; error can be corrected |
> | Scenarios and a small trial | Several modules affected, uncertain properties | Two to three days; assumptions become visible |
> | Trial with real load and an outside view | Expensive to reverse, years of effect | Two weeks; the cheapest part of the whole |

<a id="sec-decision-records-agents"></a>

## 16.2 Decision Records and Agents

A record explains to a future colleague why something is as it is. This section keeps it honest when an agent writes along. <a href="#fig-16-2">Figure 16.2</a> shows that each claim in the agent’s draft is marked as measured, sourced or assumed before a person signs the record.



<a id="fig-16-2"></a>

![The record separates what is known from what is assumed](../../assets/diagrams/rendered/ch16-record.png)

*Figure 16.2: The record separates what is known from what is assumed*



<a id="sec_16_2_1"></a>

### 16.2.1 Drafts from Material

**Definition.** An agent drafts a record from existing material: notes, results of trials, comments in pull requests.

**Purpose.** It lowers the effort that prevents records from being written.

**What it includes.** The material is supplied, and the format is fixed, such as MADR 4.0.0. The agent is instructed to include nothing that is not in the material and to list gaps. The result is a draft of one page. The author corrects the reasons, because only they know what tipped the scales. Nygard’s original idea from 2011 was a short text of one or two pages for future developers. It has aged well.

**Why it is needed.** The strongest reason against records was always “no time”. This has gone. What is left is the danger that a well-formulated text appears about a decision nobody has made.

<a id="sec_16_2_2"></a>

### 16.2.2 Marking the Origin of Claims

**Definition.** This marking gives every fact in the record its origin.

**Purpose.** It allows a reader to assess and check statements.

**What it includes.** Three marks: measured (where, when), source (which), assumed (by whom). Numbers without a mark are not permitted, and a script finds them. “Latency 12 ms (measured, trial of 3 May, see folder)”. “Cost around 400 euros a month (assumed, list price)”. Assumptions with great influence receive a date for checking.

**Why it is needed.** In a text, a measured value and an invented one look the same. People used to be the origin, and one could ask them. A model does not know any more, in the next moment, how it arrived at the number.

<a id="sec_16_2_3"></a>

### 16.2.3 The Real Reason

**Definition.** This is what actually tipped the scales, including if it is not technical.

**Purpose.** It allows the decision to be reassessed later.

**What it includes.** “Two of our engineers know this product.” “The licence is already paid for.” “We wanted to be ready before the peak season.” Such sentences are missing from generated records. They do not appear in the material, and they sound less noble. They are the most valuable for the reader in two years. If the reason no longer applies, the decision is open again.

**Why it is needed.** Generated reasons are always good ones: scalability, maintainability, flexibility. With them, one can justify any decision in the world. This is how one recognizes them.

<a id="sec_16_2_4"></a>

### 16.2.4 Rejected Options

**Definition.** This part records which alternatives were examined and why they were discarded.

**Purpose.** It prevents the same discussion from being repeated by people and agents.

**What it includes.** For each option, one or two sentences with the decisive reason, and under which circumstance it would become interesting again. Only options that were really considered. An agent likes to add two weak ones, so that the chosen one shines. A new agent, for its part, will propose the rejected option as soon as it reads the problem, unless it finds this section.

**Why it is needed.** The record is read by two audiences. One wants to understand, and the other wants to act. For the second, “Do not use X, because Y” is the most useful sentence in the text.

<a id="sec_16_2_5"></a>

### 16.2.5 Records as Context

**Definition.** This use makes decisions available to agents working on the code.

**Purpose.** It lets decisions take effect instead of only documenting them.

**What it includes.** The folder lies in the repository. An overview lists number, title and status, so that the relevant one can be found. The instructions refer to it. Superseded records are marked, with a reference to their successor. If a decision can be checked, a rule for the pipeline is created, and the record names it. [Section 22.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md#sec-decision-records) treats records in the repository, and <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a> treats rules.

**Why it is needed.** Before, records were written for an audit and forgotten. Now there is a reader who actually opens them before each change. This is a new and somewhat unfamiliar honour.

**Example.** The ordering team had an agent draft records from the pull requests of two years. It delivered 34. The team read them in two sessions. Twelve were good and only needed the real reason. Nine described things nobody had decided. “Were we ever asked about this?” one engineer said about a library for dates. It had simply been there at some point. For these nine, the team decided retrospectively: seven were confirmed and two were removed from the code.

> [!WARNING]
>
> ### Common Pitfall
>
> Records on demand. Before the audit, an agent produces 40 decision records overnight, with dates from the past. This is not documentation. It is forgery with good spelling. Write “reconstructed on …” above it, or leave it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what a record is written for.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hard to reverse, several teams affected | Always | One page with options and origin of claims |
> | Deviation from custom in one repository | When agents and newcomers will stumble over it | Half a page or a comment in the code |
> | Simple and reversible | Not at all | The pull request is enough |

<a id="sec-diagrams-documentation"></a>

## 16.3 Diagrams and Documentation

Drawing used to be work, and therefore diagrams were old. This section takes advantage of the fact that this has changed.

At system level, the *AI Systems Architecture Handbook* covers technical documentation generated from the pipeline in [Section 22.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch22-system-governance-and-evidence.md#sec-technical-documentation). <a href="#fig-16-3">Figure 16.3</a> shows the structure extracted from the code compared with the intended architecture, and that a difference corrects one of the two.



<a id="fig-16-3"></a>

![The code says what is, the model says what should be](../../assets/diagrams/rendered/ch16-diagrams.png)

*Figure 16.3: The code says what is, the model says what should be*



<a id="sec_16_3_1"></a>

### 16.3.1 Diagrams as Text

**Definition.** Diagrams as text describe elements and relations in a language from which images are created.

**Purpose.** They can be versioned, compared, reviewed and changed by agents.

**What it includes.** One model with several views, for example according to C4, see [Section 22.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md#sec-diagrams-c4). The text lies beside the code. A change to the architecture and one to the diagram stand in the same pull request. An agent can read, extend and check the text. Images that were drawn by hand remain possible for conversations and are photographed or thrown away.

Agents now draw as well as write. Skills and tool servers let a coding agent produce a diagram from a description or from the code, check its layout and hand over an editable file.

<a id="tbl-16-1"></a>



Table 16.1: Market examples of diagram languages and tools for agents (December 2026)

| Kind | Examples | What it adds |
|:---|:---|:---|
| Diagram languages that agents write | <span data-product="d2-lang">D2</span>, <span data-product="mermaid">Mermaid</span>, <span data-product="plantuml">PlantUML</span>, <span data-product="structurizr">Structurizr</span> | Text in the repository, reviewed like code, one model with several views |
| Diagram skills and tool servers for agents | <span data-product="archify">Archify</span>, draw.io (official tool server and plugins) | Archify: a skill that turns a description or a codebase into a checked diagram as one HTML file, with exports; draw.io: diagrams opened or written as editable files from Mermaid, PlantUML or its own format |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

A skill produces a picture quickly, and the picture looks finished. Its layout can be checked by the tool; its content cannot. Archify states this on its own page: it validates structure and layout, not the truth of each claim. A diagram drawn by an agent is therefore a draft, compared with the code as in <a href="#sec_16_3_2">Section 16.3.2</a> before anybody relies on it.

**Why it is needed.** An image in a presentation is a dead end. Nobody can correct it, and an agent reads from it whatever it sees. A text of 30 lines can be corrected by anybody who can write.

<a id="sec_16_3_2"></a>

### 16.3.2 Extracting from Code

**Definition.** Extraction creates a picture of the actual structure from code, configuration or traces.

**Purpose.** It shows what is, independently of what was planned.

**What it includes.** Deterministic tools supply dependencies, calls and contracts. An agent summarizes, names and groups. The two are kept apart, since the first is certain and the second is an interpretation. Completeness is examined: does the diagram show the nightly export, too? Traces from operation find connections that are not visible in the code.

**Why it is needed.** “Draw the architecture of this repository” yields a beautiful picture within a minute. It shows what the names suggest. The connection through the shared database is not in any name.

<a id="sec_16_3_3"></a>

### 16.3.3 Comparing Intention and Reality

**Definition.** This comparison contrasts the intended architecture with the extracted one.

**Purpose.** It makes differences visible while they are still small.

**What it includes.** The model says that pricing does not know payment. The extraction finds one call. Which of the two is right? Both can be corrected, and it must be decided. The comparison runs weekly or with each change. Where the intention can be expressed as a rule, it becomes one, as described in <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a>.

**Why it is needed.** Documentation that is generated from the code always agrees with it. It is up to date and says nothing about whether the state is good. The value lies in the difference between two sources.

<a id="sec_16_3_4"></a>

### 16.3.4 Texts for Readers

**Definition.** This task creates different descriptions of the same system for different readers.

**Purpose.** It answers their questions instead of explaining everything to all.

**What it includes.** For new colleagues: an entry in 15 minutes. For operations: what fails and what then? For the business: what can it do? For agents: a map with rules. Agents write these texts from the model and the records, and a person from the audience reads them. Each has a reason for existence and an owner. What nobody reads is no longer produced.

**Why it is needed.** Text has become cheap and reading has not. A team that generates documentation for everything has the same problem as one without any, only with more pages.

<a id="sec_16_3_5"></a>

### 16.3.5 Checking Documents

**Definition.** This check compares statements in documents with the code, the operation and each other.

**Purpose.** It finds what is outdated before somebody relies on it.

**What it includes.** Named services, ports, owners and links are checked by a script. An agent reads for contradictions and reports the place in both sources. Examples are executed. Questions from the support channel show gaps. Once a quarter, half a day is spent on the findings. [Section 22.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md#sec-generated-docs) describes tested documentation.

**Why it is needed.** The most dangerous document is the good one from last year. It convinces by its care, and it leads the on-call engineer to a server that has not existed since May.

<a id="sec_16_3_6"></a>

### 16.3.6 Documentation in the Same Pull Request

**Definition.** This rule requires that a change of behaviour and the texts that describe it arrive in the same pull request.

**Purpose.** It prevents documents from becoming outdated on the day of the change.

**What it includes.** The task for the agent names the texts that belong to the module. A map in the repository connects folders with documents. A check in the pipeline warns when code has changed and none of its texts have. The author then updates the text or states why it remains valid. The owner of the document approves the content, and not only the owner of the code. Texts that change together with code take the class of the code (<a href="ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">Section 15.6</a>). Instruction files for agents never count as mere texts. Texts are marked as generated or written, so that nobody corrects a generated page by hand.

The rule has two halves: the text is changed, and somebody reads it. De Michele and Tantithamthavorn examined 29,669 pull requests by agents. In 63% of them, code changed without a change in the documentation. Not every one of these needed a new text, and the study has no comparison with people. Yamasaki and colleagues looked at documentation that agents did write. Only 4% of the files were changed by both agents and people. Where a person edited a file after an agent, most of the agent’s text usually remained. The authors do not take this as proof of quality. They ask how closely anybody had read it.

**Why it is needed.** An agent that changes the code reads the old description first. If it is wrong, the next change is wrong as well, and politely explained.

**Example.** For the checkout, an agent extracted the dependencies between the services from the traces of a week. The diagram was compared with that of the architect. 38 of 41 connections agreed. Two were missing in the architect’s picture, both of them nightly exports. One existed only in the picture: the direct connection from the cart to the warehouse, which had been switched off two years previously. “I have explained this arrow to at least ten people,” the architect said. “Quite convincingly.”

<a id="sec_16_3_7"></a>

### 16.3.7 Generated Wikis and Documentation Platforms

**Definition.** Generated wikis are documentation that a model writes from a repository and renews after changes; documentation platforms are services on which a team publishes the texts it writes, also for agents.

**Purpose.** The first give a quick entry into code nobody has explained; the second make the team’s own texts easy to find for people and agents.

**What it includes.** A wiki generator reads the code, writes pages per module, draws diagrams and answers questions in a chat that cites files. A documentation platform hosts the written texts with versions and search, and adds what agents need: a Markdown version of each page, an index file `llms.txt` and a tool server through which an agent asks the documentation. Static site generators that a team runs itself do the same without a service; the *Solutions Architecture Handbook* compares them in [Section 5.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md#sec_5_3).

<a id="tbl-16-2"></a>



Table 16.2: Market examples of generated wikis and documentation platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Wikis generated from a repository | <span data-product="google-code-wiki">Code Wiki</span> (Google), <span data-product="deepwiki">DeepWiki</span> (Cognition), <span data-product="deepwiki-open">DeepWiki-Open</span> | Pages, diagrams and a chat written by a model; public repositories free, private ones through the provider’s paid product or, for DeepWiki-Open, run in house |
| Documentation platforms ready for agents | <span data-product="fern">Fern</span>, <span data-product="gitbook">GitBook</span>, <span data-product="mintlify">Mintlify</span>, <span data-product="readme-com">ReadMe</span> | Texts written by the team, published with Markdown pages, an `llms.txt` index and a tool server for agents |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The two kinds answer different questions. A generated wiki explains what the code does; it cannot know why, and it states guesses in the same confident tone as facts. It is renewed when the code changes, but it is only as right as the model’s reading. DeepWiki comes from the maker of the Devin agent; Code Wiki announced a way to run on private repositories locally. For private code, the question is where the code is read and kept: a hosted generator receives the whole repository. A documentation platform publishes what people wrote and reviewed, and its features for agents make that text the context agents read first. A sound combination uses a generated wiki for orientation in unknown code and keeps decisions, contracts and procedures in written, reviewed texts.

**Why it is needed.** Agents read whatever documentation they find. A generated page that is wrong spreads its error to every agent that reads it, with a citation that makes it look checked.

**Example.** A new team took over the old loyalty service. A generated wiki gave them the structure in an afternoon. It described the points calculation correctly and the expiry of points wrongly: it inferred a rule from a function that a feature flag had switched off for two years. The team kept the wiki for orientation, wrote the expiry rule in the service’s own documentation and marked the wiki as generated in the repository’s index.

> [!WARNING]
>
> ### Common Pitfall
>
> The atlas nobody asked for. Overnight, 120 pages of documentation are created, with a diagram for each class. They are never opened again, but every search finds them, and every agent reads them. Generate on demand and keep only what has a reader.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the source of a diagram.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Maintained model with views | Intended architecture, long-lived | Meaningful; needs care with each change |
> | Generated from code or traces | Actual state, dependencies | Always current; shows details without intention |
> | Sketch for a conversation | A meeting, an idea | Quick; thrown away afterwards |

<a id="sec-architecture-reviews"></a>

## 16.4 Architecture Reviews with AI

A review examines whether an architecture achieves its goals. This section uses agents to prepare it and people to conduct it.

At enterprise level, the *Enterprise AI Governance Handbook* covers when an architecture review of an AI system is needed in [Section 20.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-reviews). <a href="#fig-16-4">Figure 16.4</a> shows the agent finding gaps, contradictions and questions, so the people can spend their time on scenarios, risks and trade-offs.



<a id="fig-16-4"></a>

![Preparation by agents leaves the people time for the difficult questions](../../assets/diagrams/rendered/ch16-arch-review.png)

*Figure 16.4: Preparation by agents leaves the people time for the difficult questions*



<a id="sec_16_4_1"></a>

### 16.4.1 Preparation

**Definition.** Preparation has an agent read the documents and draw up questions before people meet.

**Purpose.** It uses the common time for assessment instead of for reading aloud.

**What it includes.** Is everything there? Do documents contradict each other or the code? Which qualities have no number? Which risks from the catalogue are not mentioned? The agent supplies a list with references. The authors answer in writing before the meeting. Two thirds of the questions disappear in this way. The remaining ones are the agenda.

**Why it is needed.** In many reviews, the first hour passes with explaining the diagram. In the last ten minutes, somebody asks the important question. An agent that has read everything can turn this order round.

<a id="sec_16_4_2"></a>

### 16.4.2 Checking Against Standards

**Definition.** This check compares a design with the rules, patterns and guidelines of the organization.

**Purpose.** It finds known problems consistently and without fatigue.

**What it includes.** The guidelines exist as text with numbers. The agent examines each one and names the evidence or its absence. It distinguishes “fulfilled”, “violated” and “not recognizable”. The third is the most frequent one and must be permitted. Whatever can be checked in code belongs in the pipeline and not in a meeting. [Section 3.7 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch03-quality-attribute-tactics.md#sec-fitness-functions) and [Section 4.7 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch04-architecture-governance.md#sec_4_7) describe fitness functions.

**Why it is needed.** A person checks 60 guidelines conscientiously up to number 20. An agent examines all 60 equally. If it may not say “not recognizable”, it finds evidence for each, some of it invented.

<a id="sec_16_4_3"></a>

### 16.4.3 Scenarios with People

**Definition.** This is the core of the review, in which those involved play through concrete situations.

**Purpose.** It reveals conflicts between goals that no document names.

**What it includes.** Participants: development, operations, security and the business. Four to six scenarios, prioritized together. For each one: how does the system react, what is sensitive, what is traded for what? Agents may take notes and research facts. The discussion is conducted by people, because the result is also a common understanding. [Section 6.2 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch06-architecture-evaluation.md#sec_6_2) describes methods.

**Why it is needed.** The most important finding of a review is often a facial expression. Operations hear “restart takes 20 minutes” and look at each other. An agent notes down the sentence.

<a id="sec_16_4_4"></a>

### 16.4.4 Continuous Instead of Once

**Definition.** This form examines the architecture in small portions with every important change.

**Purpose.** It replaces the large appointment that comes too late.

**What it includes.** For plans of larger features, an agent examines the effect on the architecture and calls for a person if something is noticeable. Once a month, an hour for the collected remarks. Once a year, a thorough review with scenarios. The threshold for “noticeable” is set together: new dependency, new data store, new external connection, change of a contract.

**Why it is needed.** At the annual review, everything that matters has already been built. The findings are correct and expensive. With agents, twice as much is built in the same period.

<a id="sec_16_4_5"></a>

### 16.4.5 Dealing with Findings

**Definition.** This part turns results into decisions with an owner and a date.

**Purpose.** It prevents the review from ending as a document.

**What it includes.** Each finding: risk, consequence, proposal, person, date. At most ten, sorted by damage. Accepted risks are called that and signed. Repeated kinds of finding lead to a check or a template. After three months, somebody asks what has become of them. Generated lists of 80 remarks are reduced before the meeting and not in it.

**Why it is needed.** 80 findings paralyse a team. It repairs the 20 easy ones and reports 25% done. The one that mattered is number 34 and is called “clarify behaviour if the price service fails”.

**Example.** Before the review of the new payment connection, an agent read 90 pages and three repositories. It delivered 41 questions. The team answered 29 in writing and crossed out seven. Five remained for the meeting. One was: “The document says that a payment is confirmed at most once. In the code, I find no place that ensures this.” In the room, it became silent. The person who had written the sentence had relied on the provider, and the provider on them.

> [!WARNING]
>
> ### Common Pitfall
>
> The review by the machine as an approval. “The architecture agent has no objections” stands in the minutes. It has examined what was in the documents. The question of whether the documents describe the right system was not asked by anybody. Approval needs a name.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of the review.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Agent examines the plan, person looks at anomalies | Normal features | Continuous and cheap; finds the known |
> | Meeting with scenarios, prepared by an agent | New system, high damage, several teams | Half a day; common understanding |
> | Outside review | Great risk, blind spots are likely | Expensive; brings in an outside view |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-decisions-stay-human"></a>

## 16.5 Decisions That Stay Human

Some decisions could be made by a model, and quite well. This section explains why they are nevertheless not handed over.

At enterprise level, the *Enterprise AI Governance Handbook* covers where AI helps architects and how their role changes in [Section 20.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch20-architecture-governance-for-ai.md#sec-ai-architecture-practice). <a href="#fig-16-5">Figure 16.5</a> shows the three reasons a decision stays with people: values against each other, consequences for years and knowledge that is not written down.



<a id="fig-16-5"></a>

![A decision needs somebody who can carry its consequences](../../assets/diagrams/rendered/ch16-human.png)

*Figure 16.5: A decision needs somebody who can carry its consequences*



<a id="sec_16_5_1"></a>

### 16.5.1 Weighing Values

**Definition.** Weighing decides which quality yields to another one when both cannot be had.

**Purpose.** It expresses what an organization considers important.

**What it includes.** Consistent or available? Cheap or independent? Early or complete? A model can describe the consequences of both sides. The weights come from people who know the business and answer for it. An honest record names what was given up. [Section 1.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch01-software-architecture-foundations.md#sec-trade-off-analysis) treats trade-off analysis.

**Why it is needed.** If one asks a model for a recommendation, it weighs silently, according to the average of what it has read. The recommendation contains values, and nobody has chosen them.

<a id="sec_16_5_2"></a>

### 16.5.2 Bearing Consequences

**Definition.** This criterion ties the decision to those who will live with the result.

**Purpose.** It creates care and learning.

**What it includes.** Those who decide on a database are called when it fails. Those who choose a service see its bill. Whoever has once spent a night with their own decision decides differently afterwards. This memory is part of experience, and an agent does not have it. Therefore, the team that operates the system decides, with advice from others. [Section 24.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-facilitating-decisions) describes decisions in teams.

**Why it is needed.** A recommendation without consequences is cheap, whether it is from a consultant or a model. Both can be brilliant. The question is who will be there in the third year.

<a id="sec_16_5_3"></a>

### 16.5.3 Unwritten Knowledge

**Definition.** This is knowledge about people, history and circumstances that is not contained in any document.

**Purpose.** It explains why the same decision is right here and wrong elsewhere.

**What it includes.** The supplier will be sold next year. The operations team is exhausted. The last project of this kind left scars. The department says yes and means maybe. Such things decide architectures more often than throughput does. They can be mentioned partly to a model, and partly not, for good reasons. Whoever leaves them out must know that they have been left out.

**Why it is needed.** An outsider with perfect technical knowledge gives a perfect technical answer. Architects are paid for the remainder.

<a id="sec_16_5_4"></a>

### 16.5.4 Keeping the Ability

**Definition.** This task ensures that people remain capable of making and judging such decisions.

**Purpose.** It protects the condition for all other parts of the chapter.

**What it includes.** First your own proposal, on paper, then the question to the agent. Young engineers write records themselves and defend them. The team looks back at old decisions once a quarter: what did we expect, and what happened? Trials are carried out by the people who decide. <a href="ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a> treats this for teams.

**Why it is needed.** Judgement is formed through decisions whose consequences one experiences. If agents provide the options, the comparison and the reasoning, there is nothing left except agreeing. Nobody has ever learned architecture by agreeing.

<a id="sec_16_5_5"></a>

### 16.5.5 A Clear Signature

**Definition.** The signature names the person who made the decision, and on what basis.

**Purpose.** It makes accountability visible to later readers.

**What it includes.** The record states: decided by, advised by, supported by which tool. The person can explain the decision without the document. They are asked when it is to be changed. If they leave, somebody takes over. In organizations with audits, this is an obligation. In all others, it is a courtesy to the future.

**Why it is needed.** “The team has decided” can mean anything, including that nobody has. With a name, people read once more before they sign. This last reading has prevented more errors than all templates.

**Example.** The architect and an agent received the same task: should the checkout get a common database for carts and orders? The agent recommended separation, with six good reasons. The architect chose the common one, for one reason: the two teams would be merged in the spring, and nobody was supposed to know this yet. In the record, it later read: “Reason at the time of the decision: planned merger of the teams.” It was the best reason of all seven, and it was not in any document.

> [!WARNING]
>
> ### Common Pitfall
>
> The decision by not contradicting. The agent recommends, the meeting nods, and the record is written. In retrospect, nobody can say when it was decided. Ask the question aloud: “Who decides this?” If nobody answers, it has not yet been decided.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the role of an agent in a decision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Collects, contradicts, documents | Every important decision | Broader basis; responsibility stays clear |
> | Recommends with reasons | Known kinds, reversible | Quick; a person confirms with their name |
> | Decides within limits | Details inside a module | No delay; limits stand in rules and tests |

<a id="sec-deciding-pricing-cache"></a>

## 16.6 Worked Example — Deciding the Pricing Cache

**Context and constraints.** The pricing service answered 1,300 requests a second on normal days, and 4,000 at peak times. For the summer sale, 7,000 were expected. 95% of the answers had to arrive within 50 milliseconds, and a wrong price had to be corrected everywhere within a minute. The database was at 78% of its capacity at the previous peak. The sale was three months away. The architect was to make a decision with the team.

**Alternatives considered.** An agent collected eight options, and the team kept four.

<a id="tbl-16-3"></a>



Table 16.3: Options compared for the pricing cache

| Option | Correction of a price | Load on the database | Assessment |
|:---|:---|:---|:---|
| Larger database only | Immediately | Remains high | Simple, limit reached again next year |
| Cache in each instance, expiry 60 s | Up to 60 s | Low | Simplest; old and new prices side by side |
| Shared cache with deletion on change | About 1 s | Low | One more system to operate |
| Prices delivered as events, kept in memory | About 1 s | Very low | Largest conversion, not in three months |



**Outcome.** The team chose the shared cache with deletion on change. In a failure, the instances fall back on the database, with a limit on the number of requests. The record had one page and a table. An agent had drafted it from the notes of two meetings. The architect signed it. <a href="#fig-16-6">Figure 16.6</a> shows a hit rate of 97.4% invented in a draft, signed into a record, and falling to 81% on a sale day.



<a id="fig-16-6"></a>

![A precise number went from a draft to a contract without anybody measuring it](../../assets/diagrams/rendered/ch16-invented-number.png)

*Figure 16.6: A precise number went from a draft to a contract without anybody measuring it*



**Costs and measures.** The conversion took four weeks. The cache costs 380 euros a month. On normal days, the 95th percentile fell from 41 to 12 milliseconds, and the correction of a price takes two seconds. After the incident, a load test was carried out with real requests, which took three days. It should have been the first step.

**Failure scenario.** In the record, there was a sentence: “Measurements with production traffic show a hit rate of 97.4%, which reduces the load on the database by a factor of 38.” It was convincing. It had a decimal place. The factor matched the rate exactly.

Nobody had measured anything. In the notes of the second meeting, it read: “Hit rate should be high, most requests are for the same products.” From this, the agent had made a complete sentence, as is customary in such documents. In good decision records, there is a measurement at this place. The architect had read the draft in the evening. She had corrected two reasons and signed. She remembered later that the number had pleased her.

Three weeks after the cache had gone live, a colleague in the platform team was looking for savings. He found the record, calculated with a factor of 38 and reduced the database to a quarter of its size. He mentioned it in the pull request, with a link to the record. It was approved. Everything went well for a month.

On the first day of the sale, the customers did not look for the same products. They looked at everything. Many prices had been changed at the same time, so that the cache had been emptied for precisely these products. The hit rate was 81%. This meant that the database received 19% of 6,800 requests a second, about 1,300. It was as many as on a normal day without a cache. For the smaller database, it was too much. For 50 minutes, a third of the pages showed “Price currently not available”. The estimated loss of turnover was 210,000 euros.

The colleague had done everything right. He had relied on a signed document. In the review, the architect said, “I signed a number without knowing where it came from. That is my error and not the agent’s.” The team introduced two things. In every record, each number bears its origin, and the pipeline rejects those without one. And the sentence “This has not been measured” is now considered a mark of quality. In the following record, it occurred four times. The first question in the meeting was what it would cost to measure it. For three of the four, the answer was half a day.

> [!NOTE]
>
> ### Review Checklist — Architecture Work with Agents
>
> - □ The problem, qualities and limits were described before options were requested.
> - □ Doing nothing and a solution without new technology are among the options.
> - □ Every number carries its origin: measured, source or assumed.
> - □ Influential assumptions have a date for checking.
> - □ An agent was asked for reasons against the preferred option.
> - □ The record names the reason that really tipped the scales.
> - □ Options were compared by scenarios with numbers.
> - □ Intended and actual architecture are compared regularly.
> - □ Changed behaviour and its description arrive in the same pull request.
> - □ Findings of reviews have an owner and a date.
> - □ A named person decided and can explain it without the document.

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Agents widen the choice, and evidence narrows it.
- A question that contains the solution receives a friendly confirmation.
- A measured and an invented number look the same in a text.
- Generated reasons are always good, so look for the real one.
- The value of documentation lies in the difference between intention and reality.
- Recommendations contain values, even if nobody has chosen them.
- “This has not been measured” is one of the most useful sentences in a decision.
- A program can check that a text changed with the code, and only its owner can say if it is right.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  Why should the problem be described before options are requested (<a href="#sec-exploring-options">Section 16.1</a>)?
2.  Which three marks can a claim in a record carry (<a href="#sec-decision-records-agents">Section 16.2</a>)?
3.  Why is documentation that is generated from code not sufficient (<a href="#sec-diagrams-documentation">Section 16.3</a>)?
4.  What should be prepared by agents in a review, and what should not (<a href="#sec-architecture-reviews">Section 16.4</a>)?
5.  At which points could the invented number have been noticed (<a href="#sec-deciding-pricing-cache">Section 16.6</a>)?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- Nygard, M. “Documenting Architecture Decisions”. Cognitect blog, 2011.
- MADR contributors. *Markdown Architectural Decision Records (MADR)*, version 4.0.0.
- Richards, M. and Ford, N. *Fundamentals of Software Architecture*, 2nd ed. O’Reilly Media, 2025.
- Bass, L., Clements, P. and Kazman, R. *Software Architecture in Practice*, 4th ed. Addison-Wesley,
  2021. 
- Dhar, R., Vaidhyanathan, K. and Varma, V. “Can LLMs Generate Architectural Design Decisions? An Exploratory Empirical Study”. arXiv 2403.01709, 2024.
- Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023.
- Ford, N., Richards, M., Sadalage, P. and Dehghani, Z. *Software Architecture: The Hard Parts*. O’Reilly Media, 2021.
- Keeling, M. *Design It! From Programmer to Software Architect*. Pragmatic Bookshelf, 2017.
- Tyree, J. and Akerman, A. “Architecture Decisions: Demystifying Architecture”. *IEEE Software*,
  2005. 
- Brown, S. *The C4 Model for Visualising Software Architecture*. c4model.com.
- De Michele, W. and Tantithamthavorn, K. “Documentation Drift in AI-Generated Pull Requests”. arXiv 2610.27381, 2026.
- Yamasaki, K. et al. “Who Writes the Docs in SE 3.0? Agent vs. Human Documentation Pull Requests”. *MSR*, 2026.

<!-- /library -->

---

← [15. Code Review and Ownership of Generated Code](ch15-code-review-and-ownership-of-generated-code.md) · [Contents](../../README.md) · [17. Guarding the Architecture Against Generated Code](ch17-guarding-the-architecture-against-generated-code.md) →
