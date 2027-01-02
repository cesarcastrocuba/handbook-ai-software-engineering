← [22. Teams, Skills and Careers](ch22-teams-skills-and-careers.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-adopting-evolving"></a>

# 23. Adopting and Evolving the Practice

This book has 23 chapters, and nobody introduces 23 things at the same time. Nor will everything in it be valid for ever. Some tools it silently presupposes will have a different name in two years. Others will do on their own what whole sections are concerned with here. What remains is the task of leading a group of people through change, without exhausting them, and learning on the way. This last chapter describes the introduction in stages, pilots that prove something, and rules that grow with the experience. It treats the exchange of tools and models as a normal event. Finally, it looks ahead, with the necessary caution. The closing case is a plan for twelve months. In the seventh, the ground shifted. Nobody had touched anything, which was exactly the problem.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Individual teams have experience, and the others should follow.
> - A plan for a year is being asked for in a field that changes quarterly.
> - Rules from the first year are now holding things up.
> - A model or a tool is discontinued or changes its behaviour.
> - The enthusiasm is fading, and the everyday work begins.

> [!TIP]
>
> ### Key Takeaway
>
> Introduce in stages, each with proof before the next. Let practices spread through people who use them. Let rules follow the evidence, in both directions. Pin what you depend on, and practise changing it. Expect the tools to change, and build on what does not.

<a id="sec-adoption-stages"></a>

## 23.1 Adoption Stages

An introduction has recognizable stages. This section describes them and the transitions.

At enterprise level, the *Enterprise AI Governance Handbook* covers adoption and change management across the enterprise in [Section 8.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch08-workforce-skills-and-change.md#sec-adoption-change-management). <a href="#fig-23-1">Figure 23.1</a> shows the four stages of adoption, each resting on the foundation the stage before supplies, and that a step back is allowed.



<a id="fig-23-1"></a>

![Each stage needs a foundation that the previous one supplies](../../assets/diagrams/rendered/ch23-stages.png)

*Figure 23.1: Each stage needs a foundation that the previous one supplies*



<a id="sec_23_1_1"></a>

### 23.1.1 Four Stages

**Definition.** The stages describe how a team moves from individual help to delegated and largely automatic work.

**Purpose.** They show what is next and what is still too early.

**What it includes.** First: assistants for individuals, with a stance and an approved tool. Second: delegated tasks, with specifications, tests and an instruction file. Third: the environment is adapted, with checks, a platform, review classes and measurements. Fourth: parallel and scheduled agents, migrations, automatic merging for narrow classes. Different teams, and even areas within one team, are at different stages. The goal is not the fourth for everybody.

**Why it is needed.** Presentations show stage four. Those who begin there have 20 agents and no test. They then experience <a href="ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a> at first hand.

<a id="sec_23_1_2"></a>

### 23.1.2 Conditions for the Next Stage

**Definition.** Conditions are the proofs a team supplies before it extends the use.

**Purpose.** They replace dates with abilities.

**What it includes.** For delegation: tests that can be trusted, and small tasks. For the third stage: a state measured beforehand, and owners for the rules. For the fourth: a change failure rate that is not rising, an effective stop, months of evidence for each class. The conditions are few and published. The team itself declares that they are met and shows how it knows.

**Why it is needed.** In a plan with dates, stage three comes in April. In April, it says “introduced” on the slide. Whether it is true will be seen in June.

<a id="sec_23_1_3"></a>

### 23.1.3 Where to Start

**Definition.** This choice determines the first teams and tasks for the introduction.

**Purpose.** It creates early experience at bearable risk.

**What it includes.** Teams that want to, with a system they know well and with existing tests. Tasks that recur and can be checked. Not the most critical system and not one that is irrelevant either, since nobody would believe its result. Two to three teams with different conditions. One of them should be sceptical, because its approval counts more.

**Why it is needed.** If the showcase team is successful, everybody says that it was the showcase team. If the grumpiest team of all is successful, people ask how it did it.

<a id="sec_23_1_4"></a>

### 23.1.4 Steps Back

**Definition.** A step back returns an area to an earlier stage when experience speaks against the current one.

**Purpose.** It makes it possible to take risks because they can be undone.

**What it includes.** Triggers are defined beforehand: failure rate, understanding, incidents, costs. The step back affects a class or an area and not everything. It is described as a normal procedure, with an example from a respected team. Afterwards: what is missing, what will be examined, when is the next attempt? The checkout went back twice in the first year.

**Why it is needed.** If every step back is a defeat, there will be none. Then there is only the silent continuation of something that everybody considers wrong.

<a id="sec_23_1_5"></a>

### 23.1.5 Pace

**Definition.** The pace determines how much change a team takes on at the same time.

**Purpose.** It protects delivery capability and people.

**What it includes.** One new habit a month is a lot. Time is planned for it, around a tenth, and taken out of other commitments. Phases without anything new, for instance before the peak season. Observe signs of overload, as in <a href="ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">Chapter 21</a>. The market moves faster than any team, and one need not take part in every movement.

**Why it is needed.** “We are falling behind” is said by companies that try out three tools a week. Those who are ahead have been using one properly for a year.

**Example.** The five teams of the checkout were at different stages after a year. Ordering and storefront had reached stage four for tests and dependency updates. Payment consciously remained at stage two for the core and at three for the rest. In a meeting, the area manager asked when payment would “catch up”. The team lead showed the figures: the lowest change failure rate and the highest understanding of the code. “We are not behind,” she said. “We are finished here, until something changes.”

> [!WARNING]
>
> ### Common Pitfall
>
> The roll-out by e-mail. On Monday, 320 engineers receive a licence and a link. After three months, a third use it daily and a third never. Nobody knows what the last third does. The licence is the smallest part of an introduction.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the size of the next step.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One team, one new practice | Conditions partly met | Learning within weeks; little risk |
> | Several teams, proven practice | Evidence from at least two teams | Quicker effect; accompanying is needed |
> | Whole area | Platform, rules and support are available | Economical; errors affect everybody |

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec-pilots-communities"></a>

## 23.2 Pilots and Communities

Pilots show whether something works, and communities spread it. This section connects the two. <a href="#fig-23-2">Figure 23.2</a> shows a practice spreading from a pilot through evidence and people who show others, with each next team adapting it.



<a id="fig-23-2"></a>

![Practices travel through people, and evidence opens the door](../../assets/diagrams/rendered/ch23-pilots.png)

*Figure 23.2: Practices travel through people, and evidence opens the door*



<a id="sec_23_2_1"></a>

### 23.2.1 Pilots That Prove Something

**Definition.** A pilot is a limited trial with a question, a measure and a decision at the end.

**Purpose.** It distinguishes learning from advertising.

**What it includes.** One question: “Does specification-driven work reduce rework for features of medium size?” Six to eight weeks. State before. Threshold for continuing, changing, stopping. Real work and not specially invented tasks. The result, including a negative one, is published on one page. A pilot without the possibility of failure is an introduction with a different name.

**Why it is needed.** Pilots succeed almost always. Volunteers, attention and a good coach carry anything. The question is whether it still works when these three have gone.

<a id="sec_23_2_2"></a>

### 23.2.2 Transfer to Others

**Definition.** Transfer adapts a proven practice to teams with other conditions.

**Purpose.** It takes seriously that not everything works everywhere.

**What it includes.** What was the condition for success? Tests, knowledge of the area, a certain person? The next team first examines these. The practice is described as a core plus variants: the core stays, the rest may be adapted. Somebody from the first team accompanies for two weeks. After a quarter, the core is reviewed.

**Why it is needed.** The instruction file of the best team, copied into ten repositories, achieves nothing. The conversation that led to it would have achieved something.

<a id="sec_23_2_3"></a>

### 23.2.3 Communities

**Definition.** A community is a voluntary group of people who exchange experience across teams.

**Purpose.** It spreads practices faster and more credibly than instructions do.

**What it includes.** Every two weeks, 45 minutes, with two examples, one of which failed. Real screens and no slides. A channel for questions. A collection of tasks with results. Two hosts who rotate. A study of an introduction at Microsoft in 2026 found that first use spread above all through colleagues and managers. The same study found about 24% more merged changes among users, and its authors call this measure imperfect.

**Why it is needed.** Nobody changes their way of working because of a newsletter. They change it because somebody at the next table was finished with something at eleven in the morning.

<a id="sec_23_2_4"></a>

### 23.2.4 Multipliers

**Definition.** Multipliers are people in the teams who help others and carry experience to and fro.

**Purpose.** They provide help at the place where the question arises.

**What it includes.** One per team, with a tenth of their time, officially. Chosen for patience and not for enthusiasm. They know the platform team personally. They report what does not work. After a year at the latest, the role is passed on, so that knowledge spreads. They receive recognition in the appraisal, because otherwise they do it in the evening.

**Why it is needed.** The most enthusiastic person in a team often convinces least. Their colleagues have been hearing about it for two years.

<a id="sec_23_2_5"></a>

### 23.2.5 Dealing with Scepticism

**Definition.** This attitude treats objections as information and not as resistance.

**Purpose.** It improves the introduction and wins over those who think carefully.

**What it includes.** Listen and note: which experience lies behind it? Many objections concern real defects. Invite sceptics to design the check: “What would you have to see?” Accept that some use less. Decide together on what is binding, such as the review, and what is not, such as the tool. No missionary work. Worries about one’s own profession are answered as in <a href="ch22-teams-skills-and-careers.md#sec-hiring-careers">Section 22.5</a>.

**Why it is needed.** Every introduction has people who say that it will go wrong. In the previous chapter, eleven people were on the phone at four in the morning. Some of them had said so.

**Example.** In the community of the checkout, the fulfilment team presented a failure. An agent had worked for three days on a test environment and got nowhere. Seven other teams had the same problem. Two had solved it. “I have been in this company for twelve years,” a colleague wrote in the channel afterwards, “and this was the first presentation about something that did not work.” The next meeting had twice as many participants.

> [!WARNING]
>
> ### Common Pitfall
>
> The centre of excellence. Eight people in a department know everything about AI and write guidelines for the others. They no longer build software themselves. After a year, nobody asks them any more. Leave the knowledge with those who apply it, and support them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what follows from a pilot.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Continue and pass on | Threshold reached, conditions known | Accompany the next team; describe the core |
> | Repeat with changes | Benefit unclear, cause suspected | One more round only; new question |
> | Stop and publish | Threshold not reached | Saves others the attempt; deserves thanks |

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec-evolving-policies"></a>

## 23.3 Policies and Guardrails That Evolve

Rules from the beginning rarely fit the second year. This section lets them grow. <a href="#fig-23-3">Figure 23.3</a> shows that each rule has a reason, an owner and an expiry, and that evidence loosens it, tightens it or replaces it with a technical check.



<a id="fig-23-3"></a>

![Rules are loosened and tightened by evidence and never only by mood](../../assets/diagrams/rendered/ch23-policy.png)

*Figure 23.3: Rules are loosened and tightened by evidence and never only by mood*



<a id="sec_23_3_1"></a>

### 23.3.1 Rules with an Expiry Date

**Definition.** Such rules are valid for a limited period and are examined consciously before an extension.

**Purpose.** They prevent outdated caution and outdated carelessness.

**What it includes.** Each rule: reason, owner, date, and the observation that would change it. Examination each quarter, all together in an hour: keep, change, delete. <a href="ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a> formulated the stance with an expiry of six months. The number of rules is limited. If a new one is added, an old one is looked at.

**Why it is needed.** Rules are created after incidents, in a hurry and with good intentions. They are never deleted, since nobody wants to be to blame. After three years, they form a museum.

<a id="sec_23_3_2"></a>

### 23.3.2 Loosening by Evidence

**Definition.** This procedure extends the independence of agents for a class of tasks when the data justify it.

**Purpose.** It makes trust a result and not a decision by feeling.

**What it includes.** For example, updates of dependencies: 300 changes in a row without a correction or a failure, which supports a failure rate below 1%, and sampling for a further three months. Then automatic merging for this class. The step is documented like an architecture decision, with the condition for reversal. One class after another. Anthropic reported in 2026 on users of its own coding agent. Those with many sessions approved actions automatically about twice as often as new users. They also interrupted more often, in about 9% of turns against 5%. The cause is open, but trust and attention can evidently grow together.

**Why it is needed.** “It has always gone well up to now” is not evidence as long as nobody has counted. With numbers, it is. The sentence even sounds similar.

<a id="sec_23_3_3"></a>

### 23.3.3 Tightening Without Panic

**Definition.** This procedure responds to an incident with the smallest effective change.

**Purpose.** It avoids a general ban destroying the benefit and driving use underground.

**What it includes.** First, a stop for the affected class. Then the cause: task, context, check, right, review? Then a measure at the point where the cause lies, preferably technical. The class returns when the condition has been fulfilled. After a serious incident, somebody will demand that everything be stopped. The answer is prepared: what is stopped, what is not, and why.

**Why it is needed.** After an incident with a person at the wheel, we examine the process. After one with an agent, we examine whether agents should be allowed. Both deserve the first question.

<a id="sec_23_3_4"></a>

### 23.3.4 From Text to Technology

**Definition.** This step replaces a written rule by a limit or check in the platform.

**Purpose.** It relieves people’s memory and makes the rule reliable.

**What it includes.** “No customer data in prompts” becomes a filter. “Only approved packages” becomes a register. “Two people for payment” becomes an owner rule. What remains as text needs judgement. In the first year, the stance of the retailer shrank from eight sentences to five, since three had been taken over by technology. [Section 17.1 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch17-policy-as-code-and-guardrails.md#sec-policy-engines) describes policy as code.

**Why it is needed.** A guideline of 30 pages proves that one has thought about it. A filter proves that it does not happen. Auditors have started to notice the difference.

<a id="sec_23_3_5"></a>

### 23.3.5 Connection with the Company

**Definition.** This connection aligns the rules of development with those for AI, security and data protection in the whole company.

**Purpose.** It avoids contradictions and double work.

**What it includes.** Who is responsible for what? Company: permitted providers, data classes, legal obligations. Development: methods, checks, review. One contact in each direction. New requirements are translated: what does this mean for a pull request? Evidence is created as a by-product of the work. *Enterprise AI Governance* describes the framework, and this book describes life within it.

**Why it is needed.** In many companies, the AI guideline forbids what the development department has been doing for a year. Both know about it and hope that the other does not ask.

**Example.** In the ninth month, the platform team wanted to allow automatic merging for documentation. The evidence: 412 changes, two corrections, both harmless. The security lead asked about the worst case. Somebody remembered that the operating instructions for the warehouse robots were also documentation. The class received a path and an exception. “The question took two minutes,” the architect said, “and the answer would have taken us a night.”

> [!WARNING]
>
> ### Common Pitfall
>
> The rule for all eternity. In the first month, somebody decides that agents may not touch any database scripts. Two years later, 14 people write scripts by hand, and nobody remembers why. The colleague who had the bad experience has long since moved on.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a rule develops.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Loosen for a class | Counted evidence over at least three months | More speed; sampling and reversal are fixed |
> | Keep | Reason still applies, few complaints | Confirm with a new date |
> | Replace by technology | Clear, checkable, frequently violated | Reliable; one-off construction effort |

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec-tool-model-change"></a>

## 23.4 Managing Tool and Model Change

Models and tools change, whether you want them to or not. This section makes the change routine. <a href="#fig-23-4">Figure 23.4</a> shows a new model tested against the pinned one on own tasks and rolled out to a few teams first, with the old one kept reachable.



<a id="fig-23-4"></a>

![A change of model runs like a change of software](../../assets/diagrams/rendered/ch23-model-change.png)

*Figure 23.4: A change of model runs like a change of software*



<a id="sec_23_4_1"></a>

### 23.4.1 Pinning Versions

**Definition.** Pinning fixes the model, tool and settings with which a team works.

**Purpose.** It ensures that a change in behaviour has a time and a cause.

**What it includes.** Model with an exact version, no “latest”. Settings such as effort and context limit. Version of the tool, plug-ins and skills. Recorded for each run, as in <a href="ch19-the-developer-platform-for-agents.md#sec-observing-coding-agents">Section 19.5</a>. Where a provider does not permit pinning, it is noted as a risk, and the behaviour is checked daily with a few tasks. Pinning is not standing still: a date for the next examination belongs to it.

**Why it is needed.** A library that changed itself at night would be thrown out by any team. With models, this is called an improvement and is announced in a blog.

<a id="sec_23_4_2"></a>

### 23.4.2 Your Own Tasks as a Yardstick

**Definition.** This yardstick is a collection of your own tasks against which every new version is measured.

**Purpose.** It answers whether a change is better for you, independently of published comparisons.

**What it includes.** The 60 tasks from <a href="ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">Chapter 2</a>, supplemented by those from incidents. Several runs per task, success, cost, time, rework. Also compared: does the new one follow our instructions, does it adhere to limits? An evening of computing time and an hour for two people. The tasks remain internal and are renewed, about a fifth per half-year.

**Why it is needed.** In the announcement, the new model is better in eleven of twelve comparisons. Our legacy code was not among them.

<a id="sec_23_4_3"></a>

### 23.4.3 Changing Tools

**Definition.** A change of tools replaces the environment in which engineers work with agents.

**Purpose.** Preparing it prevents dependence on one provider.

**What it includes.** Keep the instructions, skills and connections in open formats, such as `AGENTS.md` and MCP. Checks belong in the pipeline and not in the tool. Contracts for a year at most. Two approved tools side by side are healthy, and five are not. A change costs every engineer about two weeks of habit. It must be worth this, and not only be new.

**Why it is needed.** The best tool changes every quarter. The second best, which everyone has mastered, usually wins.

<a id="sec_23_4_4"></a>

### 23.4.4 Adapting the Instructions

**Definition.** This adaptation checks instructions, skills and restrictions when a new model is used.

**Purpose.** It removes crutches that are no longer needed and closes new gaps.

**What it includes.** Test with half of the instructions left out: does it become worse? Newer models often need less guidance and take existing guidance more literally. Remove workarounds for old weaknesses. Look for new habits, such as larger changes or additional files. <a href="ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">Chapter 13</a> describes the measurement with 40 tasks. The rule file that has grown over three models helps none of them.

**Why it is needed.** “Think step by step” once helped and is still in many files. It has the function of the horseshoe above the door.

<a id="sec_23_4_5"></a>

### 23.4.5 Exercises and Emergencies

**Definition.** This provision prepares for a model or tool ceasing to be available at short notice.

**Purpose.** It keeps the teams able to act and gives negotiating power.

**What it includes.** Causes: failure, price increase, discontinuation, legal change, dispute over terms. A second approved model with which the most important workflows are tested twice a year. An exit plan for each tool: what do we take along, how long does it take? For the longest-running workflows, know the discontinuation dates. *AI Systems Architecture* treats the same for products.

**Why it is needed.** Providers announce the end of a version by e-mail, to the address of the colleague who opened the account two years ago. They now work in purchasing.

**Example.** The retailer tested a new model version that was praised everywhere. On its own 60 tasks, it solved 47 instead of 44. However, the changes were on average 40% larger. For three tasks, it had “tidied up” files that nobody had mentioned. Two sentences in the instructions solved this. A third of the old instructions turned out to be superfluous. The whole test took a day and a half. “Without our tasks,” the engineer remarked, “we would have argued about the blog post.”

> [!WARNING]
>
> ### Common Pitfall
>
> The eternal test phase. Each new tool is tried out for two weeks by half of the team. Nobody masters any of them, the instructions exist in four formats, and the measurements cannot be compared. Fix two dates a year for changes, and collect the news until then.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on a new model version.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Switch for everybody | Better on own tasks, limits adhered to | Plan a few days for instructions |
> | Switch for one type of task | Mixed result | Benefit without risk; two versions to maintain |
> | Stay, examine later | No clear benefit, old version supported | Peace; note the date of discontinuation |

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

Predictions in this field age badly. This section names directions and separates them from certainties.

At system level, the *AI Systems Architecture Handbook* covers emerging directions for AI systems in [Section 23.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch23-evolving-ai-systems.md#sec-emerging-directions-systems).

<a href="#fig-23-5">Figure 23.5</a> shows tools changing in months, methods and roles in years, and the three duties that do not change.



<a id="fig-23-5"></a>

![Tools change quickly, principles slowly, and responsibility not at all](../../assets/diagrams/rendered/ch23-emerging.png)

*Figure 23.5: Tools change quickly, principles slowly, and responsibility not at all*



<a id="sec_23_5_1"></a>

### 23.5.1 Longer Independent Work

**Definition.** This direction concerns agents that work on a task for longer without a person intervening.

**Purpose.** It shifts the task of people further towards the beginning and the end.

**What it includes.** METR observed the length of tasks which models complete with 50% success. It doubled about every seven months in the data up to early 2025, and faster since. The publication of November 2026 estimates about 3.6 months and stresses that such long tasks are hard to measure. The authors themselves point out the limits: other tasks, other people, half of the attempts fail. If the trend holds, specifications and checks for days of work become necessary. The preparation is the same as today, only more thorough. Watch the reliability and not the record.

**Why it is needed.** An agent that works for eight hours and is right in half of the cases is a coin with a day’s wage. What is interesting is when it reaches 95%.

<a id="sec_23_5_2"></a>

### 23.5.2 Proof Instead of Reading

**Definition.** This direction replaces a part of the reading of code by automatically produced proof.

**Purpose.** It could relieve the greatest bottleneck.

**What it includes.** Properties, comparisons, formal specifications, generated evidence that a machine checks. Formal methods were too expensive for most systems. Agents can lower the effort for specifications and proofs. The question remains whether the right thing has been proved. Start small: one important rule, formulated precisely, as in <a href="ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a>.

**Why it is needed.** Perhaps one day, nobody will read generated code any more, just as we do not read machine code today. The compiler, however, has a specification that is right. We would first have to write ours.

<a id="sec_23_5_3"></a>

### 23.5.3 Software for One Purpose

**Definition.** This direction describes small programs that are created for one task or one person and thrown away afterwards.

**Purpose.** It opens a field in which other rules apply.

**What it includes.** Evaluations, conversions, small interfaces for a department. Created by people without training as engineers. Rules: no access to sensitive data without approval, no permanent use without an owner. As soon as somebody relies on it regularly, it becomes real software with real obligations. The platform offers a place for it so that it does not arise on private accounts.

**Why it is needed.** Every company knows the spreadsheet from which the business has been run for ten years. In future, it will have an interface and a login page.

<a id="sec_23_5_4"></a>

### 23.5.4 Changing Interfaces Between People and Agents

**Definition.** This direction concerns the way in which commissions, progress and results are presented.

**Purpose.** It decides how well people keep control.

**What it includes.** From the chat to the task board, and from the difference in lines to the description of behaviour. From the individual result to the overview of many. Open questions: how does one show uncertainty? How does somebody understand ten results in an hour? Good interfaces will make it easy to see what was not checked. Try out new ones by whether errors are found and not by whether they please.

**Why it is needed.** At present, we steer agents the way people steered the first cars, with equipment made for horses. It works. It will look strange later.

<a id="sec_23_5_5"></a>

### 23.5.5 What Remains

**Definition.** This is the part of the profession that persists through all previous changes.

**Purpose.** It gives an orientation that does not depend on the next version.

**What it includes.** Finding out what is needed. Saying clearly what is intended. Dividing the large into parts. Proving that it is right. Operating it when it matters. Answering for it. Treating those who come afterwards considerately. The five principles from <a href="ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a> formulate this for AI. They would have been good advice before it, too.

**Why it is needed.** Assembler, compiler, libraries, cloud: each time, it was said that programming was coming to an end. Each time, more people needed more software. Whether this will be so again is not certain. That somebody must know what it is for, however, is.

**Example.** At the end of the year, the head of engineering asked the teams a question. What would they keep if they had to give up all the AI tools tomorrow? The answers were remarkably similar: the specifications with examples, the tests, the rules in the pipeline, the glossary, the exercise on Wednesdays. “So everything that we should have done before,” she summed up. Nobody contradicted. “But we didn’t,” someone at the back said.

> [!WARNING]
>
> ### Common Pitfall
>
> The strategy based on a forecast. “In 18 months, agents will do everything, so we no longer invest in tests.” If the forecast is right, tests are needed for steering. If it is wrong, they are needed as always. Prefer investments that are right in both cases.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to deal with a new direction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Observe | Early, unclear benefit | An hour per quarter; one person reports |
> | Try | Concerns an actual bottleneck | Pilot with a question and an end |
> | Prepare | Likely and with a long lead time | Investments that also help without it |

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec-twelve-month-plan"></a>

## 23.6 Worked Example — A Twelve-Month Adoption Plan

**Context and constraints.** After the experiences in the checkout, the remaining 282 engineers in 34 teams were to follow. The starting points differed greatly: some had good tests, others none. The board had approved 900,000 euros for a year. The peak season from November to January was to remain undisturbed. The head of engineering wanted a plan that could be changed without losing face.

**Alternatives considered.** Three plans were compared.

<a id="tbl-23-1"></a>



Table 23.1: Adoption plans compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Everybody at once, training in the first quarter | Quick, uniform | Rejected: experience with licences by e-mail |
| Every team by itself | Freedom | Rejected: 34 times the same errors |
| Waves with conditions, accompanied by people from the checkout | Learning between the waves | Chosen |



**Outcome.** The plan had a preparation, three waves and an evaluation, with conditions instead of only dates. Six engineers from the checkout accompanied for four weeks at a time.

<a id="tbl-23-2"></a>



Table 23.2: Twelve-month adoption plan with the condition for each step

| Months | Content | Condition for the next step |
|:---|:---|:---|
| 1–2 | Stance, platform and approved tools for all; state before | Everybody knows the rules; data are available |
| 3–5 | Wave 1: eight teams, delegated tasks | Change failure rate not higher than before |
| 6–8 | Wave 2: 14 teams; rules in the pipeline | Platform bears the load, community is active |
| 9–10 | Wave 3: twelve teams, among them the hesitant ones | Each team has a multiplier |
| 11–12 | Peak season: no changes; evaluation | Decision about the second year |



<a href="#fig-23-6">Figure 23.6</a> shows 22 teams on “latest” when the provider changed the default model, rejections rising from 18% to 41%, and the correction to a pinned version tested daily.



<a id="fig-23-6"></a>

![Nothing had been pinned, and so the ground moved in month seven](../../assets/diagrams/rendered/ch23-month-seven.png)

*Figure 23.6: Nothing had been pinned, and so the ground moved in month seven*



**Costs and measures.** The expenditure was 840,000 euros, about half of which was for people’s time. After twelve months, 29 of 34 teams were at stage two or higher. Three had consciously remained at stage one, and two had stepped back. The lead time had fallen by 17% on average, with a range from +4 to −38%. The change failure rate was unchanged. In the survey, 71% said that their work had become better, 11% that it had become worse. All of the latter were called.

**Failure scenario.** In the second week of the seventh month, the pull requests in the second wave became worse. They were larger, contained unrequested alterations and ignored parts of the instructions. The share of rejected changes rose from 18 to 41%. The eight new teams that had begun that week took it for normal. “We thought we were too stupid,” one of them wrote later. The accompanying engineers adapted the instructions, each in a different way. Two teams stepped back to stage one. In the community, there was talk of “AI fatigue”.

After three weeks, a multiplier in the merchandise team compared two runs for the same task from the records. One was from June and one from July. The model had a different name. The provider had set a new version as the default on the ninth of the month. It had announced this properly, by e-mail and in the release notes. The mail had gone to a collective address. The tool was configured with “latest” for 22 teams, as this was the default of the installation script. The script came from the checkout. There, somebody had later changed the setting, but nobody had thought of the script.

The new version was not worse. It was better, as it turned out in the end. However, it followed instructions more literally and interpreted “Leave the code cleaner than you found it” as a commission. The old one had politely ignored this sentence. With four altered lines, the share of rejected changes fell to 14%, lower than ever before. Three weeks, 22 teams and a lot of confidence had been lost. The direct cost was estimated at 95,000 euros.

“We told everyone that they must pin their dependencies,” the platform lead said, “and we forgot the largest one.” Since then, the version has been fixed centrally. A new one runs through the 60 tasks, then two teams, and then everybody, with a message two days in advance. Every morning, ten tasks run with the pinned version, since providers also change things under the same name. The two teams that had stepped back received a visit and an apology. In the final evaluation, the head of engineering put this incident on the second page, before the successes. “The plan was good,” it said there, “and it was wrong in month seven. We noticed it because people had written down what they were doing.” This is perhaps the shortest summary of this book.

> [!NOTE]
>
> ### Review Checklist — Adopting and Evolving the Practice
>
> - □ The introduction takes place in stages with conditions and not only with dates.
> - □ The first teams include one that is sceptical.
> - □ Every pilot has a question, a measure and an end.
> - □ Failures are presented as well, by people who are respected.
> - □ Every rule has a reason, an owner and an expiry date.
> - □ Independence is extended by class and on the basis of counted evidence.
> - □ Steps back are described as normal and have been used.
> - □ Model, tool and settings are pinned and recorded for each run.
> - □ New versions are measured on our own tasks before the change.
> - □ A second model was tested in an exercise within the last six months.

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- A licence is the smallest part of an introduction.
- Conditions prove an ability, while a date only proves that time has passed.
- Practices travel from person to person and not by circular.
- Trust in agents should be the result of counting.
- Pin the model as you pin every other dependency.
- Instructions that helped an old model can mislead a new one.
- What remains is saying what is intended, proving it and answering for it.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Which conditions should be met before a team delegates tasks (<a href="#sec-adoption-stages">Section 23.1</a>)?
2.  What distinguishes a pilot from an introduction with another name (<a href="#sec-pilots-communities">Section 23.2</a>)?
3.  How is independence extended responsibly (<a href="#sec-evolving-policies">Section 23.3</a>)?
4.  Why are your own tasks more important than published comparisons (<a href="#sec-tool-model-change">Section 23.4</a>)?
5.  Which three omissions together led to the lost weeks (<a href="#sec-twelve-month-plan">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025.
- Kwa, T. et al. “Measuring AI Ability to Complete Long Tasks”. METR, 2025. Published as “Measuring AI Ability to Complete Long Software Tasks”, *NeurIPS*, 2025.
- Murphy-Hill, E., Butler, J. and Savelieva, A. “Adoption and Impact of Command-Line AI Coding Agents: A Study of Microsoft’s Early 2026 Rollout of Claude Code and GitHub Copilot CLI”. arXiv 2607.01418, 2026.
- METR. “AI R&D-Relevant; Model Capabilities Are Improving Rapidly and Are Getting Harder to Measure”. 20 November 2026.
- McCain, M. et al. “Measuring AI Agent Autonomy in Practice”. Anthropic, 2026.
- Thoughtworks. *Technology Radar*, Volume 34. April 2026.
- Stack Overflow. *Developer Survey*, 2025 and 2026.
- Agentic AI Foundation. *AGENTS.md*, open format. agents.md.
- Ford, N., Parsons, R., Kua, P. and Sadalage, P. *Building Evolutionary Architectures*. O’Reilly Media, 2nd edition, 2022.
- Rogers, E. M. *Diffusion of Innovations*, 5th ed. Free Press, 2003.
- Wenger, E., McDermott, R. and Snyder, W. M. *Cultivating Communities of Practice*. Harvard Business School Press, 2002.

<!-- /library -->

---

← [22. Teams, Skills and Careers](ch22-teams-skills-and-careers.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
