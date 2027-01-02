← [17. Guarding the Architecture Against Generated Code](ch17-guarding-the-architecture-against-generated-code.md) · [Contents](../../README.md) · [19. The Developer Platform for Agents](ch19-the-developer-platform-for-agents.md) →

<a id="sec-modernizing-legacy"></a>

# 18. Modernizing Legacy Systems with Agents

Every company of a certain age has a module that everybody speaks about with lowered voices. It earns the money. It was written by people who have left, in a style that was modern when the telephone still had a cord. Nobody touches it without need. For decades, its replacement has been planned and postponed, because it was too expensive. Agents change this calculation. They read old code without groaning and translate it without boredom. They carry out thousands of equal changes on a Tuesday afternoon. What they do not change is the real difficulty. Nobody knows exactly what the old system does, and the business relies on it. This chapter shows how knowledge is regained, how a net is stretched, and how replacement takes place in steps. The closing case migrates a pricing module with 84,000 lines. The most expensive line of it was one that seemed to be dead.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An old system earns money and can hardly be changed.
> - A language, a framework or a database reaches the end of its support.
> - Hundreds of similar changes have been postponed for years.
> - Somebody suggests having the old system rewritten by agents in a month.
> - The last person who understands the module will retire.

> [!TIP]
>
> ### Key Takeaway
>
> Regain the knowledge first, then stretch a net of recorded behaviour, then replace in small steps that can be taken back. Agents make reading and writing cheap. What the business relies on is still found out by measuring and by asking people.

<a id="sec-understanding-legacy-code"></a>

## 18.1 Understanding Legacy Code with Agents

An old system is a document whose authors cannot be asked any more. This section uses agents as readers. <a href="#fig-18-1">Figure 18.1</a> shows code, operation and people each telling a different part of what an old system does, and that the rules keep their evidence.



<a id="fig-18-1"></a>

![Three sources together show what an old system really does](../../assets/diagrams/rendered/ch18-understanding.png)

*Figure 18.1: Three sources together show what an old system really does*



<a id="sec_18_1_1"></a>

### 18.1.1 Reading at Scale

**Definition.** Reading at scale has agents describe each part of a large code base and merge the descriptions.

**Purpose.** It yields an overview for which people would need months.

**What it includes.** From small to large: functions, files, modules, system. Each description names the lines it relies on. Deterministic tools supply calls and data access, and the agent supplies meaning. Several agents work in parallel on separate parts. The result is a map: which module does what, which data does it touch, what calls it? Uncertain passages are marked. [Section 23.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-legacy-code) describes work with legacy code.

**Why it is needed.** A person who reads 84,000 lines has forgotten the first by the time they reach the last. An agent has too, incidentally. But it writes notes and does not complain.

<a id="sec_18_1_2"></a>

### 18.1.2 Extracting Business Rules

**Definition.** This extraction turns code into statements that somebody from the business can confirm or reject.

**Purpose.** It separates what the company wants from the way it was once programmed.

**What it includes.** “If the customer has a club card and the item is reduced, the smaller discount applies.” With place in the code, example and question: “Is this still right?” Rules without an apparent reason are marked particularly. The list goes to the department in portions of 20. Half of the value lies in the answer, “We never wanted that.” <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> shows how rules become examples.

**Why it is needed.** An old system contains rules, workarounds and errors, and all three look the same. Whoever translates it completely also translates the errors. Whoever omits what seems strange omits rules.

<a id="sec_18_1_3"></a>

### 18.1.3 Evidence from Operation

**Definition.** This evidence shows, through measurement, which paths are used, how often and with which data.

**Purpose.** It directs the effort and corrects the picture from the code.

**What it includes.** Counters on functions and branches, logs, database access, times of day. The period must include the rare: end of the month, end of the year, stocktaking, peak season. Which outputs are read by whom? Sometimes a third of a system is no longer used by anybody. Often, a report that is considered dead goes to exactly one important person.

**Why it is needed.** The code shows what is possible. Operation shows what is real. In old systems, both have drifted far apart, and nobody has noticed because everything works.

<a id="sec_18_1_4"></a>

### 18.1.4 Asking People

**Definition.** This part collects the knowledge of those who have used, operated or built the system.

**Purpose.** It captures reasons that are in no code.

**What it includes.** The agent prepares the questions, from the open points of the reading. Short conversations with concrete places: “Here, orders from store 17 are treated differently. Why?” Users show how they work, including their workarounds. The answers go into the repository. Begin with the person who leaves soonest. They usually know the most and are asked last.

**Why it is needed.** “Store 17 was a test store in 2009” is a sentence that saves two weeks. It stands in no commit message. It is in the head of somebody who will be going fishing from March.

<a id="sec_18_1_5"></a>

### 18.1.5 Trust in Descriptions

**Definition.** This check samples how far the generated descriptions are correct.

**Purpose.** It prevents a plan from being built on a well-formulated error.

**What it includes.** From each module, a few statements are examined against the code or by an experiment: an input, a prediction, a comparison. The rate is noted. Names mislead: a function `calculateTax` that has long done something else is described by its name. Statements about concurrency, timing and data formats deserve special care. What serves as a basis for a decision is examined completely.

**Why it is needed.** An agent explains bad code in good sentences. The sentence is easier to understand than the code, and therefore it is believed. The clarity comes from the narrator and not from the matter.

**Example.** An agent described a program from 2004 with 6,000 lines as “calculation of the delivery times by zone”. A logistics clerk read it and laughed. “It does calculate them,” she said, “but nobody has looked at them for ten years. We only use it because it creates the file for the freight invoice at the end.” The 60 lines for the file were rewritten in a day. The remainder was switched off, with a two-month period of observation, in which nobody called.

> [!WARNING]
>
> ### Common Pitfall
>
> The beautiful documentation of the old. Three months and 400 pages later, every function of the old system is described, but nothing has been replaced. Understand what the next step needs, no more. The next step will tell you what is missing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of understanding before a change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Map of the modules and interfaces | Isolation behind an interface is planned | Days; the inside stays unknown |
> | Rules confirmed by the business | The module is to be rebuilt | Weeks; it is the real work |
> | Only behaviour, recorded | Technical translation without change of function | Quick; errors are kept as well |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-characterization-tests"></a>

## 18.2 Characterization Tests and Safety Nets

Old code rarely has tests. This section creates a net before anything is moved. <a href="#fig-18-2">Figure 18.2</a> shows masked real requests replayed against old and new versions, and each difference classed as an error, a wanted change or unknown.



<a id="fig-18-2"></a>

![Recorded behaviour becomes the reference for the new version](../../assets/diagrams/rendered/ch18-characterization.png)

*Figure 18.2: Recorded behaviour becomes the reference for the new version*



<a id="sec_18_2_1"></a>

### 18.2.1 Capturing What Is

**Definition.** A characterization test records what the code does today, whether this is right or not.

**Purpose.** It makes unintended changes visible.

**What it includes.** Feathers coined the term and the attitude: first capture, then change. Give inputs, note outputs, accept them as expectation. Agents write such tests in large numbers and find inputs that reach new branches. The coverage is measured. Unusual results are marked, not corrected: “Is −0.01 intended?” [Section 23.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-legacy-code) describes the method and seams for old code.

**Why it is needed.** In an old system, today’s behaviour is the specification, because everything else has been lost. This also holds true for the errors: somebody has built a spreadsheet that corrects them.

<a id="sec_18_2_2"></a>

### 18.2.2 Recording from Operation

**Definition.** This procedure uses real requests and answers as test cases.

**Purpose.** It covers the combinations that actually occur.

**What it includes.** Record at the boundary of the module, with masked personal data. Collect over a period that includes the rare. Choose cases by variety and not only by frequency: one per path, extremes, all countries. The state on which the answer depends is recorded too: date, configuration, stock. A set of a few thousand good cases is better than a million similar ones.

**Why it is needed.** Nobody would invent an order with 61 items, two vouchers and a delivery to a lighthouse. It happened in March. The recording knows it.

<a id="sec_18_2_3"></a>

### 18.2.3 The Rare and the Seasonal

**Definition.** These are cases that a normal recording period does not contain.

**Purpose.** Looking for them protects against the most expensive surprises.

**What it includes.** Lists from the calendar: end of the year, leap day, change of clocks, sales days, stocktaking, change of tax rate. Lists from the code: every date, every constant, every branch that is never reached in the recording. For each unreached branch, the question is not “Is it dead?” but “When does it live?” The answers are sought in the history, with the department and in old incidents.

**Why it is needed.** For 364 days, code that runs once a year looks like dead code. On the 365th day, it looks like a loss of turnover.

<a id="sec_18_2_4"></a>

### 18.2.4 Comparing Results

**Definition.** This comparison runs old and new side by side and classifies each difference.

**Purpose.** It replaces the question “Is it right?” with the easier one, “Is it the same, and if not, why?”

**What it includes.** Automatic comparison with sensible tolerance: order of fields, spaces, timestamps. An agent groups the differences by cause, and people judge the causes. Three drawers: error in the new, error in the old that is corrected on purpose, unknown. The third must be empty before the switch. <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> shows this with 118 differences.

**Why it is needed.** 40,000 differences appear hopeless. They nearly always have six causes. Grouping them was once a week of dull work, and it is now an hour.

<a id="sec_18_2_5"></a>

### 18.2.5 Protection in Production

**Definition.** This protection limits the damage if a difference is only noticed in operation.

**Purpose.** It accepts that no net is without gaps.

**What it includes.** Shadow operation: the new version calculates along, and its answer is only compared. Then a small share of the traffic. A switch that leads back within seconds. Watching the figures of the business, not only errors. The old system remains able to run for as long as the longest cycle of the business takes, which is often a year. [Section 21.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-feature-flags) describes progressive delivery.

**Why it is needed.** The old version is usually switched off when the project ends, in order to save money. The project ends in autumn. The unusual cases come in winter.

**Example.** For the calculation of delivery dates, the ordering team recorded requests for six weeks: 9,000 cases, all green. An engineer asked the agent for a list of the branches that had never been reached. There were 31. One was called `if (hour == 2 && dstChange)`. The recording had been made in September. “It is about the night in October,” she explained in the meeting. “It exists twice, that hour.” They added four cases by hand. In the new version, two of them failed.

> [!WARNING]
>
> ### Common Pitfall
>
> The net made from the new. An agent translates a function and then writes the tests for the translation. Everything is green, since both contain the same misunderstanding. The expectation must come from the old system, recorded before the first line is changed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of the expected results.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Recorded from operation | Much traffic, behaviour must remain | Realistic; the rare is missing |
> | Generated inputs, answers from the old system | Many combinations, function without side effects | Broad; includes impossible cases |
> | Written with the business | Rules are to change | Right instead of the same; slower |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-batch-migrations"></a>

## 18.3 Batch Migrations

Many modernizations consist of the same small change at many places. This section organizes them. <a href="#fig-18-3">Figure 18.3</a> shows the order of a large migration: ten by hand, then an instruction and checks, then growing batches with a sample read by a person.



<a id="fig-18-3"></a>

![A few by hand, then a rule, then many with checks](../../assets/diagrams/rendered/ch18-batch.png)

*Figure 18.3: A few by hand, then a rule, then many with checks*



<a id="sec_18_3_1"></a>

### 18.3.1 Selecting the Suitable Work

**Definition.** This selection recognizes migrations that consist of many similar and checkable steps.

**Purpose.** It directs agents to the area in which their benefit is most certain.

**What it includes.** Good candidates: new version of a library, changed interface, type annotations, test framework, translation of small, separate units. Signs: clear pattern, automatic check, independent places. At Google, Ziftci and colleagues reported on 39 such migrations with 595 changes in 2025. Three quarters of the changes came from a model. The three developers estimated that half of the time was saved.

**Why it is needed.** Such work was always worthwhile and never urgent. It lay in the backlog until it became an emergency. Its price has now fallen to a level at which one can simply do it.

<a id="sec_18_3_2"></a>

### 18.3.2 Rule Tool or Agent

**Definition.** This choice distinguishes between changes by a fixed program and those by a model.

**Purpose.** It uses the more reliable means wherever it suffices.

**What it includes.** What can be described exactly is done by a tool for code transformation: fast, repeatable, the same everywhere. An agent can write this transformation. What varies in form or needs understanding is done by the agent itself. Often, the combination is best: 80% by the transformation, the remainder by agents, the last 2% by people. [Section 23.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-refactoring-at-scale) describes automated refactoring.

**Why it is needed.** A transformation makes the same error everywhere, and one finds it. An agent makes a different one in each of 300 places. When there is a choice, prefer errors that repeat themselves.

<a id="sec_18_3_3"></a>

### 18.3.3 Learning on a Few

**Definition.** Learning on a few carries out the first cases carefully in order to create the instruction from them.

**Purpose.** It avoids repeating a misunderstanding hundreds of times.

**What it includes.** Ten cases, chosen to be as different as possible, with a person who reads everything. From this: an instruction with examples before and after, a list of special cases, the checks. Then twenty by an agent, all of which are read. Only when the rate of errors is known and low does the size of the batches grow. The instruction is versioned.

**Why it is needed.** The first batch is slow and seems unnecessary. It is the only one in which one still looks closely. From the third on, everybody trusts, and it had better be justified.

<a id="sec_18_3_4"></a>

### 18.3.4 Small Independent Changes

**Definition.** This form puts each unit into its own pull request that can be reviewed, merged and taken back alone.

**Purpose.** It limits damage and prevents one failure from holding up everything.

**What it includes.** One file, one module or one endpoint for each change. Owners receive only what concerns them, spread over days and not 60 at once. The description contains the pattern and the check. What fails is set aside and collected. Progress is visible: 212 of 300. The end is planned as well: the old way is prohibited by a rule as soon as the last place has been converted.

**Why it is needed.** A pull request with 300 converted files is never read. Three hundred with one each are, at least the first thirty, and the sample afterwards. They are also not all wrong at the same time.

<a id="sec_18_3_5"></a>

### 18.3.5 Finishing

**Definition.** Finishing brings a migration to the point at which the old no longer exists.

**Purpose.** It makes the benefit real, since two ways are more expensive than one.

**What it includes.** The last 5% take as long as the first 50%, because the special cases are gathered there. Plan a person for it from the beginning. Delete the old library, the adapter and the flag. Update instructions and templates. Forbid the return through a check. A migration without an end date is an enlargement of the system.

**Why it is needed.** Many repositories contain three logging libraries, each of which was going to replace the previous one. Agents find all three and use them alternately.

**Example.** The platform team converted 640 tests to a new framework. Ten were done by hand. Of the other 630, a script written by an agent handled 71% and agents 26%, with an average of two attempts. The remaining 19 tests took two days for one engineer. In six of them, she discovered that they had never tested anything: they compared a value with itself. “The best result of the migration,” she wrote, “is six tests fewer.”

> [!WARNING]
>
> ### Common Pitfall
>
> The number as a goal. “We have 90% migrated by Friday.” For the last places, agents receive the hint that they should be generous. Tests are adapted, warnings switched off, and one function is emptied. Count only what passes the unchanged check, and report the remainder openly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the means for a mass change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Transformation by a tool | Pattern can be described exactly | Repeatable; special cases remain |
> | Agent for each unit | Pattern varies, check is automatic | Flexible; errors vary, so check each one |
> | By hand | Fewer than about 15 places or very sensitive | Safe; no preparation |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-incremental-replacement"></a>

## 18.4 Incremental Replacement

Large systems are not replaced on a single weekend. This section describes the path in steps. <a href="#fig-18-4">Figure 18.4</a> shows a facade with a switch sending callers to the old or the new module, with a comparison between them for a full year.



<a id="fig-18-4"></a>

![The new grows beside the old until the old is empty](../../assets/diagrams/rendered/ch18-incremental.png)

*Figure 18.4: The new grows beside the old until the old is empty*



<a id="sec_18_4_1"></a>

### 18.4.1 A Facade in Front

**Definition.** A facade is an interface before the old system through which all access takes place from now on.

**Purpose.** It creates the place at which old can be exchanged for new.

**What it includes.** First find all accesses, including those past the interface: direct database queries, exports, spreadsheets. An agent finds those in the code, the logs of the database find the others. Then route everything through the facade, without changing behaviour. Fowler called the pattern the strangler fig, after the plant that grows around its host tree. [Section 11.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch11-decomposition.md#sec-migration-patterns) describes it.

**Why it is needed.** This step brings no new function and is hard to sell. It is the one that makes all others possible. Without it, the new system is a second system.

<a id="sec_18_4_2"></a>

### 18.4.2 Cutting into Slices

**Definition.** A slice is a part of the function that can be replaced completely and used on its own.

**Purpose.** It brings benefit and knowledge early.

**What it includes.** According to the function, not the layer: “Prices for the stores in one country”, not “the database access”. The first slice is small and real and leads through everything: data, operation, monitoring. The second is the one with the greatest risk, so that one learns early whether it works. For every slice, it is written down what will be switched off after it.

**Why it is needed.** A replacement that only delivers at the end is usually cancelled before it. One that has delivered three slices and is cancelled leaves three slices.

<a id="sec_18_4_3"></a>

### 18.4.3 Data in Two Places

**Definition.** This difficulty arises during the transition, when old and new need the same data.

**Purpose.** Planning it early avoids contradictions that are difficult to repair later.

**What it includes.** At any time, one side is the authority, and it writes. The other one receives copies, through events or changes from the database. The direction changes for each slice at one point in time, with a comparison before and after. Writing in both places without an authority is avoided. A daily report counts differences. [Section 11.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch11-decomposition.md#sec-decomposing-data) treats the decomposition of data.

**Why it is needed.** Code can be taken back in a minute. Data that both sides have changed differently for a week cannot. Most of the stories that begin with “the migration at that time” are about data.

<a id="sec_18_4_4"></a>

### 18.4.4 Translating or Redesigning

**Definition.** This decision determines for each part whether its structure is preserved or built anew.

**Purpose.** It prevents both the old form in a new language and the risk of a complete new start.

**What it includes.** Translate if the logic is right and the technology is old. Redesign if the business has changed or the structure prevents what is needed. Drop what nobody uses. For large translations, rules and structure are first described and then implemented, instead of line by line. Solovyeva and colleagues reported for a small set of database procedures in 2025 that models profit from examples and structured context. [Section 23.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-large-scale-change) treats large changes and deprecation.

**Why it is needed.** Agents can translate Cobol into Java that looks like Cobol. Nobody has gained anything, except that now nobody from either world can read it.

<a id="sec_18_4_5"></a>

### 18.4.5 Switching Off

**Definition.** Switching off removes the old system including its data, access and costs.

**Purpose.** It is the only step in which the modernization actually pays for itself.

**What it includes.** A list: code, servers, licences, accounts, jobs, dashboards, entries in the catalogue. Before this, a phase without traffic, in which it can still be started. Its length follows the longest cycle of the business. The data are archived according to the obligations. Somebody has the task and a date. A small celebration is appropriate.

**Why it is needed.** Everybody wants to build the new, and nobody wants to clear out the old. This is why many companies operate their past in parallel, at full price.

**Example.** For the delivery dates, the facade was in place after three weeks. The direct database accesses had been the problem: an agent found five in the code, and the logs revealed two more. One was a spreadsheet in the purchasing department, which had fetched figures every morning since 2013. “We did not know that this was a system,” the buyer said. It received its own small export. Had it been overlooked, it would have been noticed on the day of the switch-off, by the purchasing director.

> [!WARNING]
>
> ### Common Pitfall
>
> The new system with the old weekend. After a year in parallel, there is a grand switch, with 60 people and pizza. Everything that was not tested in small steps is now tested all at once, at night. If you need a switchover weekend, the slices were too thick.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way for a part of the old system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Leave and shield | Works, rarely changes, technology is supported | Cheapest; dependence stays |
> | Translate in slices | Logic right, technology at its end | Behaviour stays; structure too |
> | Redesign in slices | Business needs something different | Greatest benefit; rules must be known |
> | Drop | No use proved over a full year | Best return; needs courage and evidence |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-legacy-economics-limits"></a>

## 18.5 Economics and Limits

Agents shift the calculation. This section shows in which direction and how far. <a href="#fig-18-5">Figure 18.5</a> shows the shift in effort, from writing more than half of it to less than a sixth, with people who know the business as the new bottleneck.



<a id="fig-18-5"></a>

![Writing becomes cheap, and knowing and proving become the main effort](../../assets/diagrams/rendered/ch18-economics.png)

*Figure 18.5: Writing becomes cheap, and knowing and proving become the main effort*



<a id="sec_18_5_1"></a>

### 18.5.1 Where the Effort Goes

**Definition.** This view distributes the costs of a modernization among understanding, changing, proving and introducing.

**Purpose.** It allows a plan that is based on the bottleneck and not on typing.

**What it includes.** In the experience of the retailer, writing fell from more than half to less than a sixth of the effort. The share for clarifying rules and for proof increased. In total, it became cheaper by about 40%, not by 90%. The figures apply to one company and four migrations. Measure your own first slice and calculate from it, not from a demonstration.

**Why it is needed.** A demonstration shows the translation of 1,000 lines in a minute. Nobody demonstrates how a department needs three weeks for the question of whether reduced items are entitled to club points.

<a id="sec_18_5_2"></a>

### 18.5.2 Which Projects Become Worthwhile

**Definition.** This assessment examines old, rejected plans at the new price.

**Purpose.** It finds benefits that were too expensive until yesterday.

**What it includes.** Go through the list of the last five years: outdated libraries, manual exports, missing tests, languages without successors. Evaluate them according to risk, maintenance costs and brake on new features. Many small ones often beat one large one. The risk of doing nothing belongs in the calculation: end of support, retirement, security. [Section 23.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-technical-debt) describes prioritizing.

**Why it is needed.** The decisions of earlier years were right, at the prices of earlier years. Nobody reopens them of their own accord.

<a id="sec_18_5_3"></a>

### 18.5.3 Capacity of the Business

**Definition.** This limit is the time of those who can confirm rules, assess differences and accept results.

**Purpose.** It determines the actual speed.

**What it includes.** Calculate in hours of the department per slice and agree on them beforehand. Bundle questions, with examples and a proposal, answerable with yes or no. Release people for it, officially and not “in addition”. Do not run two migrations with the same experts at the same time. The number of agents is irrelevant when three people have to answer.

**Why it is needed.** Forty agents and one pricing expert result in one pricing expert with 40 questions a day. After a week, the answer is always yes.

<a id="sec_18_5_4"></a>

### 18.5.4 Where Agents Reach Their Limits

**Definition.** These are situations in which the use of agents in old systems produces little or does harm.

**Purpose.** Knowing them avoids disappointment and damage.

**What it includes.** Rare languages and in-house frameworks for which there are few examples. Logic that is distributed over code, database, configuration and habits. Timing and concurrency. Systems that cannot be run outside production. Very long procedures with shared state. In these cases, help from agents consists of reading and asking. The first step is then to create an environment in which something can be tried.

**Why it is needed.** The older and stranger a system is, the more help one would like. It is also found less in the training data. The model does not say this. It translates the unknown command into the most similar one it knows.

<a id="sec_18_5_5"></a>

### 18.5.5 Learning for the Next Time

**Definition.** This practice ensures that the new system does not become the next old one.

**Purpose.** It uses the most expensive lesson of a modernization.

**What it includes.** Decisions with reasons in the repository. Tests that describe behaviour. Dependencies that can be exchanged. Small, regular updates by agents, instead of a leap every ten years. Rules in a form that the business can read. At the end of the project, one question to all: what would have helped us most if our predecessors had left it? The list is usually short and inexpensive.

**Why it is needed.** Every old system was once the modern replacement for one. Its builders were neither stupid nor lazy. They only believed that they would still be there.

**Example.** The platform team went through 23 rejected modernizations. At the new estimate, nine were worthwhile. Seven were carried out within half a year, together at 160,000 euros. They reduced the time for security updates from 19 to four days. The largest of the 23, the replacement of the merchandise system, was still not worthwhile. “It would now cost six million instead of nine,” the CTO said. “It is a much better price for something we do not need.”

> [!WARNING]
>
> ### Common Pitfall
>
> The rewrite in a month. A provider or an enthusiastic colleague shows the generated new system. All screens are there. The rules that are not on any screen are missing, and nobody knows which. Ask for the list of differences from the old one, with real data, over a full year.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a modernization should begin now.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Begin with a slice | High brake or risk, experts available | Learn the true price within weeks |
> | Prepare: facade, recording, knowledge | Expert will leave, date still open | Little money; protects the option |
> | Leave it | Stable, supported, seldom changed | Free of charge; review yearly |

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec-migrating-pricing-module"></a>

## 18.6 Worked Example — Migrating the Pricing Module

**Context and constraints.** The pricing module had been created in 2006 and consisted of 84,000 lines and 310 database procedures. It calculated prices for the stores, the shop and the wholesale business. Support for its runtime environment was to end in 14 months. Two engineers knew it, and one of them would retire in the spring. A rewrite had been estimated at 2.4 million euros in 2022 and rejected. The peak season from November to January was not to be touched.

**Alternatives considered.** The team compared three ways.

<a id="tbl-18-1"></a>



Table 18.1: Ways compared to migrate the pricing module

| Option | Estimate | Reason for the decision |
|:---|:---|:---|
| Translate everything automatically, switch at Easter | 500,000 euros, 5 months | Rejected: nobody could say what would be the same |
| Rebuild according to new requirements | 2 million euros, 2 years | Rejected: too late, and too much of the old unknown |
| Facade, recorded behaviour, eight slices | 1.1 million euros, 12 months | Chosen |



**Outcome.** The two experts were released for half of their time. In six weeks, agents drew up a map and extracted 412 rules, of which the department confirmed 298, corrected 61 and deleted 53. Real requests were recorded for ten weeks, from January to March, and 14,000 cases were chosen. The eight slices went live between May and October. <a href="#fig-18-6">Figure 18.6</a> shows 19 branches never reached from January to March being left out as dead, and one of them, the limit per customer, being needed on the last Friday in November.



<a id="fig-18-6"></a>

![Code that was not reached in ten weeks was considered dead](../../assets/diagrams/rendered/ch18-black-friday.png)

*Figure 18.6: Code that was not reached in ten weeks was considered dead*



**Costs and measures.** Total costs were 1.18 million euros, of which 31,000 were for agents. The new module has 22,000 lines. The time for a new kind of price fell from seven weeks to eight days. In the comparison of 14,000 cases, there were 2,900 differences with 23 causes: 14 errors in the new, six intended corrections and three misunderstandings among the experts themselves.

**Failure scenario.** The recording had not reached 436 branches of the old code. Agents examined them. For 417, they found an explanation: old countries, closed stores, former partners. For 19, no use could be found, neither in the recording nor in the logs of the last six months. The report classified them as “very likely dead”. The list was in the appendix of a document of 60 pages. The department had been sent it for approval, in the week before the holidays. Nobody asked about it, and the 19 branches were not taken over.

One of them read: `if (campaign.type == 'K' && qtyPerCust > campaign.lim)`. Type K stood for “Knaller”, a campaign type for the last Friday in November, invented in 2011 by a colleague who had long since left. It limited the quantity per customer. It ran on one day a year. The logs of six months reached from September back to April.

On this Friday, the new module sold 40 espresso machines at less than cost price to a single customer. He was a dealer. Others followed when it got around in a forum. The price was right. Only the limit was missing. At half past ten, a clerk in the warehouse noticed that a pallet was going to a private address. By then, there were 5,300 orders above the limit. The switch led back to the old module within a minute, since it was still able to run. This had been planned for the first year, and it was the decision that saved the day. For the months after the end of support, extended support had been bought, and the old module was closed to the outside. The loss was 173,000 euros. The deliveries were honoured, as the prices had been displayed.

The experienced engineer, already retired, was reached by telephone in the evening. “Type K? Of course,” he said. “Why did nobody ask me?” He had been asked 340 questions. This one had not been among them, because the report had not marked it as a question but as a result. Since then, unreached branches are no longer called “dead”. They are called “not yet seen”, and each one needs an answer to the question of when it lives. For proof of non-use, the period is 13 months. The remaining 18 were checked in the same week. Sixteen were really dead. Two concerned the leap day.

> [!NOTE]
>
> ### Review Checklist — Modernizing Legacy Systems with Agents
>
> - □ The knowledge comes from code, operation and people, and each statement has evidence.
> - □ Business rules were confirmed, corrected or deleted by the department.
> - □ Expected results were recorded from the old system before the change.
> - □ The recording was supplemented with rare and seasonal cases.
> - □ Every branch that was not reached has an answer to “When does it live?”.
> - □ Mass changes were first carried out on ten different cases by hand.
> - □ All access runs through a facade, including exports and spreadsheets.
> - □ At each point in time, one side is the authority for the data.
> - □ The switch back works, and the old system can run for a full business cycle.
> - □ Switching off has an owner, a list and a date.

*Developed as a case:* [Very likely dead](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/old-pricing-module/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Agents make reading and writing cheap, not knowing and proving.
- The behaviour of the old system is its specification, including the errors.
- Code that runs once a year looks dead for 364 days.
- Learn on ten cases before you do it a thousand times.
- Slices deliver something even if the project is cancelled.
- The bottleneck is the time of those who know the business.
- A modernization pays for itself only when the old is switched off.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Which three sources reveal what an old system does (<a href="#sec-understanding-legacy-code">Section 18.1</a>)?
2.  Why must the expected results come from the old system (<a href="#sec-characterization-tests">Section 18.2</a>)?
3.  When is a transformation tool better than an agent (<a href="#sec-batch-migrations">Section 18.3</a>)?
4.  Why is a facade the first step (<a href="#sec-incremental-replacement">Section 18.4</a>)?
5.  What would have revealed campaign type K in time (<a href="#sec-migrating-pricing-module">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- Feathers, M. *Working Effectively with Legacy Code*. Prentice Hall, 2004.
- Fowler, M. *Refactoring*, 2nd ed. Addison-Wesley, 2018.
- Fowler, M. “Strangler Fig Application”. martinfowler.com, 2004, revised 2024.
- Newman, S. *Monolith to Microservices*. O’Reilly Media, 2019.
- Ziftci, C. et al. “Migrating Code At Scale With LLMs At Google”. *Companion Proceedings of FSE*, ACM, 2025.
- Solovyeva, L. et al. “Leveraging LLMs for Automated Translation of Legacy Code: A Case Study on PL/SQL to Java Transformation”. arXiv 2508.19663, 2025.
- Winters, T., Manshreck, T. and Wright, H. *Software Engineering at Google*. O’Reilly Media, 2020.
- Bellotti, M. *Kill It with Fire: Manage Aging Computer Systems*. No Starch Press, 2021.
- Lehman, M. M. “Programs, Life Cycles, and Laws of Software Evolution”. *Proceedings of the IEEE*,
  1980. 

<!-- /library -->

---

← [17. Guarding the Architecture Against Generated Code](ch17-guarding-the-architecture-against-generated-code.md) · [Contents](../../README.md) · [19. The Developer Platform for Agents](ch19-the-developer-platform-for-agents.md) →
