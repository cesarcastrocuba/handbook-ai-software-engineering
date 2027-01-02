← [20. Multi-Agent Development Workflows](ch20-multi-agent-development-workflows.md) · [Contents](../../README.md) · [22. Teams, Skills and Careers](ch22-teams-skills-and-careers.md) →

<a id="sec-measuring-impact-economics"></a>

# 21. Measuring Impact and Economics

“How much faster have you become?” is a fair question. It comes from people who approve money, and they are entitled to an answer. The honest one is longer than they would like. Writing code is faster. Whether the company is faster depends on what comes before and after. Whether it has become better can only be seen after months. It is tempting to give a number that is available in place of the one that was asked for: lines, pull requests, share of generated code. Such numbers rise reliably. This chapter shows how the impact of AI on development is measured without deceiving oneself. It treats goals, delivery, quality, experience and money. It treats misuse as well, since it is the normal course of things unless somebody prevents it. The closing case builds a dashboard for five teams. It becomes a target, and four weeks later, it shows only the target.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Management asks for the benefit of the AI tools in figures.
> - A provider presents a number for productivity, and nobody can refute it.
> - Licences or budgets for agents are to be extended or cut.
> - Teams feel faster, but nothing arrives sooner at the customer.
> - A metric begins to be discussed in appraisals.

> [!TIP]
>
> ### Key Takeaway
>
> Begin with the question to be decided and not with the data that are available. Measure delivery, quality, experience and cost together, always with a counterpart. Compare with a state before. Never use the figures to rate people, for from that day on, they measure something else.

<a id="sec-what-to-measure"></a>

## 21.1 What to Measure and Why

A measurement serves a decision. This section starts there. <a href="#fig-21-1">Figure 21.1</a> shows the order of measurement, from the decision to the question to a few paired figures, ending in an answer with its uncertainty.



<a id="fig-21-1"></a>

![From the decision to the question to the figure, and not the other way round](../../assets/diagrams/rendered/ch21-gqm.png)

*Figure 21.1: From the decision to the question to the figure, and not the other way round*



<a id="sec_21_1_1"></a>

### 21.1.1 Starting from the Decision

**Definition.** This procedure first determines what is to be decided and who will do so.

**Purpose.** It restricts measurement to what has consequences.

**What it includes.** Examples: do we extend the licences? Where does an additional check pay off? Is the pilot to be expanded to other teams? For each decision: which answer would lead to which action? If every answer leads to the same action, no measurement is needed. Basili’s approach of goal, question and metric dates from the last century and is still the shortest guide.

**Why it is needed.** Data are available in abundance, and so people start with them. In the end, there is a dashboard with 30 graphs and a meeting in which somebody asks what they mean for us.

<a id="sec_21_1_2"></a>

### 21.1.2 Levels of Impact

**Definition.** These are the levels at which AI has an effect: task, engineer, team, product and company.

**Purpose.** Distinguishing them prevents a result at one level from being claimed for another.

**What it includes.** A task is completed faster. An engineer completes more. A team delivers earlier. A product becomes more valuable. A company earns more. At every transition, part of the effect is lost or postponed, because something else becomes the bottleneck. A study about tasks says little about teams. For every figure, state the level.

**Why it is needed.** Fifty-five per cent faster for a task in a laboratory becomes “55% more productive” on a slide. Between the two lie three levels, several queues and a holiday period.

<a id="sec_21_1_3"></a>

### 21.1.3 The State Before

**Definition.** This is a measurement of the same figures before the change or in a comparable group.

**Purpose.** Without it, an effect cannot be distinguished from everything else that has happened.

**What it includes.** Three months before the introduction, as far as possible from existing data. Comparison groups: teams that start later. Randomly selected tasks, as in <a href="ch03-what-the-evidence-says.md#sec-what-the-evidence-says">Chapter 3</a>, for the most reliable result. Note simultaneous changes: new colleagues, new product, reorganization. If nothing was measured before, begin today and make a modest claim.

**Why it is needed.** “Since the introduction, we have delivered 20% more” may be true. Since the introduction, there has also been a new team lead, and the large customer project ended. Ask what the graph would have looked like without the tools.

<a id="sec_21_1_4"></a>

### 21.1.4 Figures with a Counterpart

**Definition.** This rule supplements each figure with a second one that would become worse if the first were gained dishonestly.

**Purpose.** It makes shifting of problems visible.

**What it includes.** Delivery frequency with change failure rate. Time for the review with errors found later. Costs per run with accepted results. Share of agents with rework. Both appear side by side, on the same page. [Section 24.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-delivery-performance) treats delivery performance and architecture.

**Why it is needed.** Any single figure can be improved by making something else worse. Usually, this happens without malice. One simply looks at where the light is.

<a id="sec_21_1_5"></a>

### 21.1.5 Stating Uncertainty

**Definition.** This practice names the range, the size of the group and the limits of a result.

**Purpose.** It protects against decisions that rely on chance.

**What it includes.** “Between 2% slower and 27% faster” is a good answer and was the result of <a href="ch03-what-the-evidence-says.md#sec-what-the-evidence-says">Chapter 3</a>. Small groups fluctuate strongly. Differences under 10% with five teams are noise. Compare over quarters and not over weeks. What is not known is written beside it. Management accustomed to figures from finance can deal with ranges if they are explained.

**Why it is needed.** A number with a decimal place appears researched. People who say, “We do not know exactly, but probably between these two values” seem insecure. They are, however, the only ones who have looked.

**Example.** The CTO asked for “the productivity gain”. The architect asked in return which decision depended on it. It concerned 90,000 euros for licences in the coming year. “So the question is whether it is worth more than 90,000,” she said. This could be answered with a rough calculation: about 40 minutes per engineer per week were sufficient. The precise number was no longer required by anybody.

> [!WARNING]
>
> ### Common Pitfall
>
> The figure that is there. The tool of the provider supplies “accepted suggestions: 31%” and “hours saved: 4,200”. The second is the first multiplied by an assumption that the provider has made. Use your own question and your own data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the method for a statement about impact.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Randomly assigned tasks | A costly decision, tasks comparable | Most reliable; weeks of effort |
> | Comparison before and after with a control group | Introduction in stages | Usable; other influences remain |
> | Survey and samples | Direction is sufficient | Quick; feelings deceive about speed |

<a id="sec-delivery-quality-metrics"></a>

## 21.2 Delivery and Quality Metrics

Two groups of figures belong together: how fast something arrives, and whether it lasts. This section selects them.

At enterprise level, the *Enterprise AI Governance Handbook* covers value and adoption indicators for the portfolio in [Section 22.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch22-metrics-and-board-reporting.md#sec-value-adoption-indicators). <a href="#fig-21-2">Figure 21.2</a> shows speed, stability and durability read together, per team and over quarters, as the start of a conversation.



<a id="fig-21-2"></a>

![Speed and stability are read as a pair](../../assets/diagrams/rendered/ch21-delivery-quality.png)

*Figure 21.2: Speed and stability are read as a pair*



<a id="sec_21_2_1"></a>

### 21.2.1 Delivery Performance

**Definition.** Delivery performance describes how fast and reliably changes reach production.

**Purpose.** It covers the whole path and not only the writing.

**What it includes.** The well-known figures of DORA: lead time for a change, frequency of deployment, change failure rate, time for recovery, and rework on deployments. Collected automatically from pipelines. In 2025, the DORA report found more throughput with greater use of AI and, at the same time, less stability. This is precisely the combination one overlooks when looking only at the first half.

**Why it is needed.** These figures measure the system and not the people. A team with a slow pipeline does not become faster through agents. It merely has more changes waiting in front of it.

<a id="sec_21_2_2"></a>

### 21.2.2 Lead Time by Stage

**Definition.** This division shows how long work lies in each phase: idea, specification, construction, review, delivery.

**Purpose.** It reveals where a gain disappears.

**What it includes.** For the checkout, before: 11 days from commission to delivery, of which 2.5 were for writing. This must not be compared with DORA’s figure, which covers only the part from commit to production. If writing takes half the time, nearly ten days remain. The greatest part was waiting: for clarification, for review, for a time slot. Measure with timestamps from existing tools. Improve the longest wait first. Often, it has nothing to do with AI.

**Why it is needed.** The one part that everybody talks about is a quarter of the path. If one accelerates it infinitely, one gains a quarter.

<a id="sec_21_2_3"></a>

### 21.2.3 Quality After Delivery

**Definition.** This group of figures shows what goes wrong after delivery and what it costs.

**Purpose.** It is the most important counterpart for all figures about speed.

**What it includes.** Change failure rate by class and by origin. Errors reported by customers. Time until an error is discovered. Incidents according to severity. Causes: missing specification, missing test, wrong review. Look at every serious one individually. Statistics come second, as there are fortunately few. Errors from generated code often appear later, so observe for at least three months.

**Why it is needed.** The first weeks after an introduction always look splendid. The bill for quality is sent with a payment term.

<a id="sec_21_2_4"></a>

### 21.2.4 Durability

**Definition.** Durability describes how long code remains and how costly later changes become.

**Purpose.** It captures effects that no delivery figure shows.

**What it includes.** Share of lines that are changed again within 30 days. Files per feature. Duplicated blocks. Violations of rules. In 2026, GitClear reported a strong increase in repeated blocks and a decrease in moved code across many repositories. Look at the trend in your own code, according to <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a>. Rework has harmless reasons as well: a changed wish is not a defect.

**Why it is needed.** Code that is replaced after two weeks counted as output twice. In the statistics, this team is the most productive one.

<a id="sec_21_2_5"></a>

### 21.2.5 What Not to Count

**Definition.** These are figures that are easy to obtain and mislead when used as a goal or proof.

**Purpose.** Knowing them saves time and wrong conclusions.

**What it includes.** Lines of code. Number of commits or pull requests. Share of generated code. Accepted suggestions. Tokens used. Story points compared between teams. They can be useful for operating the platform or for finding a question. They say nothing about benefit. The Technology Radar of November 2026 advises caution with throughput of code as a measure of productivity.

**Why it is needed.** “46% of our code is written by AI” is quoted in annual reports. Would we be proud if it were 80? Nobody knows whether this number should rise.

**Example.** The five teams compared a quarter before with a quarter after the introduction of delegated work. The lead time fell from 11 to 8.6 days. The change failure rate first rose from 4.0 to 6.1%. After the measures of <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>, it sank to 3.4%. “If we had stopped measuring after the first quarter,” the architect remarked, “we would have either celebrated or abandoned it. Both would have been wrong.”

> [!WARNING]
>
> ### Common Pitfall
>
> The average over everything. The average lead time has improved. Behind it, 60 small generated changes take an hour each, and the important ones take longer than before, since the reviewers are busy. Look at the distribution and at the kinds of work separately.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the small set of figures for a team.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lead time and change failure rate | Beginning | Two figures, automatically available, balanced |
> | Plus stages and rework | Bottleneck unclear | Shows where to start; needs clean timestamps |
> | Plus structure and experience | Agents in use for longer | Complete picture; quarterly is enough |

<a id="sec-developer-experience"></a>

## 21.3 Developer Experience

Those who do the work see things that no system measures. This section asks them. <a href="#fig-21-3">Figure 21.3</a> shows figures from systems and answers from people checking each other, with their contradictions leading to one improvement per quarter.



<a id="fig-21-3"></a>

![Figures from systems and answers from people correct one another](../../assets/diagrams/rendered/ch21-experience.png)

*Figure 21.3: Figures from systems and answers from people correct one another*



<a id="sec_21_3_1"></a>

### 21.3.1 What Experience Includes

**Definition.** Developer experience covers how well people can do their work: feedback, mental load and concentration.

**Purpose.** It explains results and indicates problems before figures do.

**What it includes.** The SPACE framework names five dimensions: satisfaction, performance, activity, communication and efficiency. It warns against using only one of them. Three groups of questions are enough. How quickly do you receive feedback? How well do you understand the code you are responsible for? How often can you work undisturbed? With agents, a fourth is added: do you still feel responsible for the result?

**Why it is needed.** Engineers who no longer understand their system hardly appear in any delivery figure. They appear in the figures for recruitment, a year later.

<a id="sec_21_3_2"></a>

### 21.3.2 Asking Properly

**Definition.** This part designs a survey that provides usable answers and is not a burden.

**Purpose.** It gives a voice to quieter people as well.

**What it includes.** Six to eight questions, quarterly, three minutes. The same ones each time, so that trends are visible. One open question. Anonymous, with results only from five people upwards. Ask about concrete experiences in the last week and not about opinions on AI. The results are shown to everybody, together with what follows from them.

**Why it is needed.** The second survey is only answered honestly if something happened after the first. If nothing happens three times, the answers become polite.

<a id="sec_21_3_3"></a>

### 21.3.3 Felt and Measured Speed

**Definition.** This comparison contrasts how fast people consider themselves with how fast they were.

**Purpose.** It prevents feelings from being sold as measurements, and measurements from being sold as experience.

**What it includes.** In the METR study of 2025, experienced developers were slower with AI and believed they had been faster. The authors reported later that tools and conditions had changed and that a new design was needed. The gap between feeling and measurement is the lasting lesson. Ask both. Feelings still count: whoever finds work more pleasant stays longer.

**Why it is needed.** Waiting for an agent feels shorter than thinking for oneself. The clock does not know this difference.

<a id="sec_21_3_4"></a>

### 21.3.4 Load and Interruptions

**Definition.** This view records how the kind of load changes when agents take over writing.

**Purpose.** It detects exhaustion that is not explained by working hours.

**What it includes.** More switching, more judging, less flow. Reviewing is more strenuous than writing, and it has no natural end. Signs: open results in the evening, work at night “because the agent has just finished”, reviews without comments. Agree on blocks of time without agents and on rules for the evening. Talk about it, since everybody considers it a personal weakness.

**Why it is needed.** An agent does not know closing time. Its results wait with a green dot, and green dots are difficult to ignore.

<a id="sec_21_3_5"></a>

### 21.3.5 Understanding as a Measure

**Definition.** This measure examines whether the team understands and can explain its own system.

**Purpose.** It captures the greatest long-term risk of generated code.

**What it includes.** Once a quarter: select a random module and ask who can explain it and who could correct it at night. The self-assessment in the survey: “I would be confident in changing this area without an agent.” The map from <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>. The trend per area is more important than the value. If it falls, plan time for understanding, just as for a repair.

**Why it is needed.** Nothing in the pipeline turns red when a team loses its understanding. It becomes noticeable in an incident, at the most expensive hour.

**Example.** In the survey of the ordering team, the satisfaction with the tools rose to 4.4 out of five. The answer to “I understand the code I am responsible for” fell from 4.1 to 3.2. Both were in the same quarter. “We are happily getting lost,” an engineer had written in the open field. The team lead put the sentence on the first slide of the next meeting. An afternoon a week was then reserved for reading, without agents. After two quarters, the value was 3.9.

> [!WARNING]
>
> ### Common Pitfall
>
> Satisfaction as proof of benefit. “92% would not like to do without it” is a reason to look closer and not a result. People do not want to do without coffee either. Ask what has become easier and what more difficult.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the way of asking the team.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short survey each quarter | More than about eight people | Trends; anonymous; needs consequences |
> | Conversation in the retrospective | Small team with trust | Reasons at once; quiet people say little |
> | Questions directly after a task | A particular tool is examined | Fresh memory; disturbs if used often |

<a id="sec-cost-per-change"></a>

## 21.4 Cost per Change

At the end of the day, what counts is what a change costs that remains in place. This section calculates it.

At enterprise level, the *Enterprise AI Governance Handbook* covers the total cost of an AI use case in [Section 4.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch04-ai-value-economics-and-funding.md#sec-total-cost-ai-use-case). <a href="#fig-21-4">Figure 21.4</a> shows that people account for four fifths of the cost, so the model is the smallest item in the cost per change that lasts.



<a id="fig-21-4"></a>

![The model is the smallest item on the bill](../../assets/diagrams/rendered/ch21-cost.png)

*Figure 21.4: The model is the smallest item on the bill*



<a id="sec_21_4_1"></a>

### 21.4.1 A Complete Calculation

**Definition.** The complete calculation covers all costs that a change causes, from the clarification to later corrections.

**Purpose.** It makes different ways of working comparable.

**What it includes.** Working time in all phases, tokens and licences, platform and pipeline, share of dropped attempts, rework and incidents. Divided by the changes that are still there after 90 days. Rough values suffice, with hourly rates from finance. For the checkout, the average was 1,610 euros before and 1,270 after a year. A change here is a finished item of work, which usually consists of several pull requests. The range between kinds of work was greater than this difference.

**Why it is needed.** Discussions turn on the price of tokens because it is on an invoice. The time of people is on no invoice, and it accounts for four fifths.

<a id="sec_21_4_2"></a>

### 21.4.2 Marginal and Fixed Costs

**Definition.** This distinction separates what each additional change costs from what is incurred in any case.

**Purpose.** It shows from which quantity an investment pays off.

**What it includes.** Fixed: platform, instructions, tests, training, maintenance of the rules. Marginal: tokens, review, pipeline. For the checkout, the fixed part was about 170,000 euros in the first year. Agents lower the marginal costs for tasks with a good check. Therefore, quantity pays, but only where quantity is needed. A small team with few changes needs the small solution.

**Why it is needed.** In the first year, almost everything is investment. If one looks at the end of the first quarter, it was a bad idea. If one never looks, one does not notice when it really is one.

<a id="sec_21_4_3"></a>

### 21.4.3 Where the Saved Time Goes

**Definition.** This question pursues what happens with the time that is gained.

**Purpose.** It decides whether a gain in efficiency becomes a benefit for the company.

**What it includes.** Possibilities: more features, better quality, repaying debt, learning, fewer overtime hours, fewer people. Each is a decision, and without one, the time trickles away. It rarely comes in blocks: 20 minutes here, 40 there. State beforehand what it is intended for. If nobody can say, the calculation is not worth making.

**Why it is needed.** “We save five hours a week per person” is a claim that finance adds up to 40 positions. Ask on which day of the week the five hours are.

<a id="sec_21_4_4"></a>

### 21.4.4 Value Instead of Output

**Definition.** This view asks what use the delivered changes have, not how many there are.

**Purpose.** It protects against producing the wrong things efficiently.

**What it includes.** For larger features, an expectation is recorded in advance and checked after three months: used by whom, with what effect? Many features have none, as was already the case before AI. If building becomes cheap, choosing becomes more important. The money saved is best invested in finding out what is worth building.

**Why it is needed.** Producing twice as many features of which two thirds are not used means maintaining twice as many unused ones. Efficiency then accelerates the growth of the burden.

<a id="sec_21_4_5"></a>

### 21.4.5 Budgets and Forecasts

**Definition.** A budget plans expenditure on models and platform and adapts it to actual use.

**Purpose.** It avoids both surprises and needless restrictions.

**What it includes.** Forecast by kinds of work and quantity, not by head. Prices per token fall, and consumption per task rises, usually faster. Warnings at 70 and 90%. No hard stop in the middle of the month for people who are working. Expensive kinds of work are examined and not expensive people. Contracts with a short term, since the market changes quickly.

**Why it is needed.** The price per token has been falling for years. The bill has been rising for years. Both are true because we have found something to do with it.

**Example.** The storefront team calculated two similar features. The first was largely built by agents: 38 euros for tokens, two days of review and rework, a total of 1,900 euros. The second was developed in conversation: 11 euros for tokens, two and a half days of work, a total of 2,300. After 90 days, there had been a correction to the first for 400 euros. “So they cost the same,” somebody said. “No,” the team lead replied. “For the second, we know how it works.” They did not find a price for this, but they wrote it down.

> [!WARNING]
>
> ### Common Pitfall
>
> Return on investment by multiplication. Hours saved according to a survey, times the hourly rate, times all engineers, times 220 days. The result is 4.1 million euros, and nobody finds them in the accounts. Calculate per change, with real data, and compare.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what a budget increase must be justified with.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rough threshold calculation | Small amount, reversible | An hour; sufficient for licences |
> | Cost per change over two quarters | Platform, several teams | Reliable direction; needs data from before |
> | Trial with a control group | Large, lasting commitment | Best basis; takes a quarter |

<a id="sec-misuse-metrics"></a>

## 21.5 Misuse of Metrics

Every figure can do harm when it is used wrongly. This section describes the most common ways. <a href="#fig-21-5">Figure 21.5</a> shows the loop in which a figure that becomes a target changes behaviour until the figure improves and the work does not, and the rule that prevents it.



<a id="fig-21-5"></a>

![When a figure becomes a target, behaviour follows the figure](../../assets/diagrams/rendered/ch21-misuse.png)

*Figure 21.5: When a figure becomes a target, behaviour follows the figure*



<a id="sec_21_5_1"></a>

### 21.5.1 Goodhart’s Law

**Definition.** This law says that a measure ceases to be a good measure once it becomes a target.

**Purpose.** It explains why good figures become useless after being linked to rewards.

**What it includes.** If the number of pull requests counts, they become smaller and more numerous. If coverage counts, there are tests without assertions. If the use of agents counts, agents are started. Agents intensify the effect, because they can optimize any figure within minutes. This applies to their own targets, too: <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a> showed a test that was satisfied through a special case.

**Why it is needed.** People used to have to exert themselves to improve a figure without improving anything. Now one can delegate it.

<a id="sec_21_5_2"></a>

### 21.5.2 Rating Individuals

**Definition.** This misuse uses figures about work to assess or compare individual people.

**Purpose.** Excluding it is the condition for honest data.

**What it includes.** Whoever helps others, clarifies requirements and prevents nonsense has poor figures. Whoever creates much has good ones. In several countries, the works council has a say, and the law sets limits for monitoring. Therefore: written down, technically supported by evaluation only from the team upwards, and confirmed by management in front of everybody. Performance is discussed between people who know the work.

**Why it is needed.** The most valuable engineer in the ordering team had the fewest commits. She spent the year preventing three projects. This cannot be read in any dashboard, unless one had entered there what did not happen.

<a id="sec_21_5_3"></a>

### 21.5.3 Comparing Teams

**Definition.** This misuse ranks teams by figures whose meaning depends on their circumstances.

**Purpose.** Avoiding it keeps teams willing to show problems.

**What it includes.** Different products, ages, risks and dependencies. The payment team delivers less often, for good reasons. Compare each team with itself over time. Presentations to several teams show ranges without names, or what a team itself chooses to tell. Learning from another team needs a conversation and not a table.

**Why it is needed.** In a ranking, somebody is last. This team spends the next quarter on its figures. The others learn from it as well.

<a id="sec_21_5_4"></a>

### 21.5.4 Using Quotas

**Definition.** This misuse prescribes how much AI is to be used.

**Purpose.** Recognizing it avoids expensive activity without benefit.

**What it includes.** “At least 50% of the code with AI”, “every engineer uses an agent daily”, lists of the greatest consumers of tokens. Such rules are created out of concern about being left behind. They produce use. For learning, time, examples and permission to try things out are more suitable. If a tool is good, a quota is unnecessary. If it is not, a quota is harmful.

**Why it is needed.** Nobody has ever prescribed a quota for the use of a good editor.

<a id="sec_21_5_5"></a>

### 21.5.5 Agreeing on the Rules

**Definition.** This agreement states what is measured, for what purpose, who sees it and what will not be done with it.

**Purpose.** It creates the trust without which figures become worthless.

**What it includes.** One page, together with the teams: purpose, figures, level of evaluation, access, storage, exclusions. Teams see their data first and may comment on them. Changes are announced. The agreement expires after a year and is renewed. The first breach by a superior is discussed openly, because afterwards everybody knows whether the page is valid.

**Why it is needed.** Trust in figures is lost through a single sentence in a single appraisal. “I have seen that you only …” gets around within a day.

**Example.** In a neighbouring company, a table with token consumption per engineer was displayed in the kitchen as a motivation. The top position alternated between two people. One of them later told the platform team of the retailer how he had done it. An agent had summarized the entire code base each night and deleted the summary in the morning. “I never read it,” he said. “But I was first eleven times.”

> [!WARNING]
>
> ### Common Pitfall
>
> Introducing a dashboard only to look. The dashboard is introduced for learning. Half a year later, it is attached to a bonus agreement, because it is there and looks objective. Determine at the beginning who may use it for what, and delete what no longer has a purpose.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when somebody wants to use a figure as a target.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Refuse and offer the question behind it | It concerns people or a single figure | Unpleasant once; protects the data |
> | Goal for a team with a counterpart | Team chooses it itself, limited in time | Can help; look for side effects monthly |
> | Threshold as an alarm | Stability, cost | Triggers a conversation, not a reward |

<a id="sec-dashboard-five-teams"></a>

## 21.6 Worked Example — A Dashboard for Five Teams

**Context and constraints.** After a year with agents, the CTO had two questions. Was the investment of 170,000 euros worthwhile, and should other areas follow? The five checkout teams had different ways of working. There were data from the source control, the pipeline and the platform. The works council demanded a written agreement. The board wanted an answer in ten weeks.

**Alternatives considered.** The architect, together with one person from each team, examined three proposals.

<a id="tbl-21-1"></a>



Table 21.1: Dashboard proposals compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Dashboard of the tool provider | Available immediately | Rejected: activity only, evaluation by person possible |
| Large study with a control group | Best evidence | Rejected: ten weeks are too short, nobody without agents left |
| Eight figures in four pairs, with a survey, per team | Balanced, from existing data | Chosen |



**Outcome.** One page per team and quarter came into being. Every figure had its counterpart, a comparison with the previous year and one sentence by the team.

<a id="tbl-21-2"></a>



Table 21.2: Dashboard for five teams: question, figure, counterpart and change in a year

| Question | Figure | Counterpart | Before → after one year |
|:---|:---|:---|:---|
| Do we deliver faster? | Lead time | Change failure rate | 11 → 8.6 days; 4.0 → 3.4% |
| Is the work lasting? | Rework within 30 days | Files per feature | 9 → 12%; 6 → 8 |
| How is it for us? | Satisfaction with tools | Understanding of own code | 3.4 → 4.3; 4.1 → 3.8 |
| What does it cost? | Cost per lasting change | Share of dropped runs | 1,610 → 1,270 euros; – → 22% |



<a href="#fig-21-6">Figure 21.6</a> shows a ranking that raised runs by 210% while merged work rose by 3%, and the agreement that deleted it.



<a id="fig-21-6"></a>

![A figure for learning became a target, and in four weeks it was worthless](../../assets/diagrams/rendered/ch21-target.png)

*Figure 21.6: A figure for learning became a target, and in four weeks it was worthless*



**Costs and measures.** The construction took seven weeks, with an average of one person. The answer to the board was one page: worthwhile, with a saving of about 21% per lasting change and a warning about the structure and the understanding of the code. With about 2,400 lasting changes a year, this was some 800,000 euros. “Probably between 400,000 and one million,” it said beneath. The board approved the continuation and asked about the lower limit. It was the best question of the meeting.

**Failure scenario.** The agreement was still a draft when the dashboard went live. An area manager liked it. She was responsible for two of the five teams, and she missed a figure on whether the engineers were making use of the opportunity. From the data of the platform, she had a table created, “Agent runs per person and week”, with the names in descending order. It was meant as an incentive. In the quarterly goals, she added one line: “Increase in the use of agents by 50%.”

After four weeks, the number of runs had risen by 210%. The number of merged changes had risen by 3%. The costs for models exceeded the plan by 19,000 euros. The survey did not take place until later. On the platform, it was noticeable that many runs finished without a result, most of them on Thursday afternoon. The table was sent on Friday.

In the runs, one found what one always finds in such a case. Agents explained files that nobody wanted explained. They formulated commit messages for changes that had already been committed. One engineer had written a small script that started a run every hour with the task of looking for spelling mistakes. The script was well tested. Two of the best people were at the bottom of the list. One of them had spent the month clarifying with the tax department how refunds abroad work. She had started two runs, both of them useful. She asked in the retrospective whether she should be looking for another job.

At that point, three engineers went to the architect, and she went to the area manager. The conversation was short. The area manager had believed that she was creating transparency. She deleted the table the same day and told both teams why. “I was measuring how well you follow my wish,” she said. “You follow it excellently.” The line disappeared from the goals. The agreement was signed the week after, with an additional sentence: evaluations by person are technically disabled, for everybody, including the CTO. Three months passed before the figures from the platform could be used again. The understanding of the code was the last to recover: in this quarter, many had answered the survey with a five for everything. One had written in the open field, “Please do not count this.”

> [!NOTE]
>
> ### Review Checklist — Measuring Impact and Economics
>
> - □ The decision that depends on the measurement is named.
> - □ Every figure states the level to which it applies.
> - □ There is a state before or a comparison group.
> - □ Every figure has a counterpart on the same page.
> - □ Ranges and unknowns are written beside the result.
> - □ Lead time is divided into stages, including waiting.
> - □ The team’s understanding of its own code is asked about regularly.
> - □ The costs include review, rework and dropped runs.
> - □ It has been written down what the figures will not be used for.
> - □ Evaluations by person are technically excluded.

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Begin with the decision and not with the available data.
- Between a faster task and a faster company lie four transitions.
- Every figure needs one that would betray cheating.
- Feelings about speed are unreliable but not unimportant.
- People’s time is four fifths of the bill, and tokens are the smallest item.
- If building becomes cheap, choosing becomes valuable.
- A figure that becomes a target soon measures only obedience.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Why is the level of a statement about impact important (<a href="#sec-what-to-measure">Section 21.1</a>)?
2.  Which figures belong together as a pair, and why (<a href="#sec-delivery-quality-metrics">Section 21.2</a>)?
3.  What does the comparison of felt and measured speed teach (<a href="#sec-developer-experience">Section 21.3</a>)?
4.  Which costs are usually missing in a calculation (<a href="#sec-cost-per-change">Section 21.4</a>)?
5.  At which point would the agreement have prevented the damage (<a href="#sec-dashboard-five-teams">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- Forsgren, N., Storey, M.-A., Maddila, C., Zimmermann, T., Houck, B. and Butler, J. “The SPACE of Developer Productivity”. *ACM Queue*, 19(1), 2021.
- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025.
- Becker, J. et al. “Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity”. METR, 2025.
- Murphy-Hill, E., Butler, J. and Savelieva, A. “Adoption and Impact of Command-Line AI Coding Agents: A Study of Microsoft’s Early 2026 Rollout of Claude Code and GitHub Copilot CLI”. arXiv 2607.01418, 2026.
- GitClear. *The Maintainability Gap: AI Code Quality in 2026*. 2026.
- Basili, V. R., Caldiera, G. and Rombach, H. D. “The Goal Question Metric Approach”. *Encyclopedia of Software Engineering*. Wiley, 1994.
- Peng, S. et al. “The Impact of AI on Developer Productivity: Evidence from GitHub Copilot”. arXiv 2302.06590, 2023.
- Noda, A. et al. “DevEx: What Actually Drives Productivity”. *ACM Queue*, 2023.
- Strathern, M. “‘Improving Ratings’: Audit in the British University System”. *European Review*, 5(3), 1997.
- Sadowski, C. and Zimmermann, T. (eds.) *Rethinking Productivity in Software Engineering*. Apress,
  2019. 
- Austin, R. D. *Measuring and Managing Performance in Organizations*. Dorset House, 1996.

<!-- /library -->

---

← [20. Multi-Agent Development Workflows](ch20-multi-agent-development-workflows.md) · [Contents](../../README.md) · [22. Teams, Skills and Careers](ch22-teams-skills-and-careers.md) →
