← [2. How Models and Coding Agents Behave](ch02-how-models-and-coding-agents-behave.md) · [Contents](../../README.md) · [4. Principles and an Engineering AI Stance](ch04-principles-and-an-engineering-ai-stance.md) →

<a id="sec-what-the-evidence-says"></a>

# 3. What the Evidence Says

“Developers are 55% faster with AI.” “Developers are 19% slower with AI.” Both sentences come from careful experiments, and both are quoted in presentations. Both are useless without the rest of the story. An engineering leader who wants to decide on tools, training or staff finds plenty of numbers and little orientation. The studies differ in people, tasks, tools and year. Many measure what is easy to count. This chapter reads the evidence as an engineer reads a measurement: what was measured, under which conditions, and how certain is it? It goes through speed, quality, security, delivery and teams, and it states clearly what is not known. It ends with a team that ran its own experiment. The result was honest. What was made of it was less so.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You must decide on tools or training and are confronted with contradictory numbers.
> - Management expects a productivity gain that somebody read about.
> - Your team feels faster, and the delivery dates do not move.
> - You want to measure the effect of agents in your own organization.
> - A supplier’s study is to serve as the basis for a contract.

> [!TIP]
>
> ### Key Takeaway
>
> The effect of AI on development is real, uneven and smaller for the whole than for the single step. Feeling and measurement differ. Published studies tell you what to look for. Only a small, honest experiment of your own tells you what is true for you, and for how long.

<a id="sec-reading-productivity-studies"></a>

## 3.1 Reading Productivity Studies

Before the numbers come the questions. This section gives a short tool kit for reading a study. <a href="#fig-3-1">Figure 3.1</a> shows the four questions that turn the headline “55% faster” into a statement with conditions.



<a id="fig-3-1"></a>

![Five questions lead from a headline to a usable statement](../../assets/diagrams/rendered/ch03-reading.png)

*Figure 3.1: Five questions lead from a headline to a usable statement*



<a id="sec_3_1_1"></a>

### 3.1.1 Kinds of Studies

**Definition.** Studies of development differ in how they create a comparison between working with and without AI.

**Purpose.** The kind determines what a study can prove.

**What it includes.** Controlled experiments assign people or tasks at random. They can show causes, usually for small tasks and short periods. Field experiments do the same in real companies. Observations compare those who use a tool with those who do not, and the groups often differ in other ways too. Surveys collect opinions. Reports of suppliers can be any of these, with an interest attached. The table arranges them.

<a id="tbl-3-1"></a>



Table 3.1: Kinds of studies on AI in software development

| Kind | Strength | Weakness | Example |
|:---|:---|:---|:---|
| Controlled experiment | Shows causes | Artificial or few tasks | Web server in JavaScript, 2023 |
| Field experiment | Real work | Adoption is uneven | Three companies, published 2025 |
| Repository study | Large numbers | Causes unclear | Agents in open source, 2026 |
| Survey | Breadth, attitudes | Self-assessment | DORA, Stack Overflow |



**Why it is needed.** “A study with 5,000 participants” impresses more than “an experiment with 16”. For the question whether a tool makes people faster, the small one is stronger. The large one tells how fast 5,000 people feel. Both are useful, and they answer different questions.

<a id="sec_3_1_2"></a>

### 3.1.2 What Is Counted

**Definition.** The outcome measure is the quantity in which a study expresses an effect.

**Purpose.** It decides whether the effect matters to the enterprise.

**What it includes.** Time for a given task. Number of completed tasks or pull requests. Lines of code, accepted suggestions, commits. Satisfaction. Errors, rework, incidents. The first ones are easy to collect and far from the benefit. More pull requests can mean more work done or the same work in smaller pieces. No measure is wrong in itself. Each needs the sentence “this would also rise if…”. <a href="ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">Chapter 21</a> develops measures for your own use.

**Why it is needed.** The rate of accepted suggestions was a popular number for years. It rises when suggestions are shorter, when people are tired and when they accept in order to edit. An enterprise that pays for accepted suggestions will receive accepted suggestions.

<a id="sec_3_1_3"></a>

### 3.1.3 Size and Uncertainty

**Definition.** Uncertainty is the range in which the true effect probably lies, given the data of the study.

**Purpose.** It prevents treating a rough estimate as an exact value.

**What it includes.** A confidence interval says more than a single number. A slowdown of 19% with a range from 2% to 39% means that the direction is fairly certain and the size is not. If the range includes zero, the study has not proved an effect. That is not proof that none exists. Few participants, large differences between people and short periods widen the range. Differences between people are usually larger than differences between tools.

**Why it is needed.** A result of 4% with a range from minus 9% to plus 15% became “4% faster” on a slide, and “AI saves two hours a week” in a budget. Each step lost a piece of the truth. The study had said that it did not know.

<a id="sec_3_1_4"></a>

### 3.1.4 Who Took Part

**Definition.** The population of a study comprises the people, repositories and tasks from which the result was obtained.

**Purpose.** It shows whether the result can be transferred to one’s own situation.

**What it includes.** Students or experienced engineers. New code or a repository of a million lines that people have known for years. Paid participants. Those who declined. The last point has become important: many developers no longer want to work without AI, not even for an experiment. A study then loses exactly those who benefit most. This kind of selection cannot be corrected afterwards by calculation.

**Why it is needed.** A result with freelancers on a small new program says little about experts in a large, familiar code base. The two sentences at the beginning of this chapter come from exactly these two situations. They do not contradict each other at all.

<a id="sec_3_1_5"></a>

### 3.1.5 The Age of a Result

**Definition.** The age of a result is the distance between the tools at the time of the measurement and those in use today.

**Purpose.** It prevents decisions on the basis of tools that no longer exist.

**What it includes.** From experiment to publication takes one to two years. In this time, several generations of tools appear. What ages quickly: absolute effects. What ages slowly: mechanisms, for example that people overestimate their own speed, that reviews become the bottleneck, or that beginners gain more. A good reader collects mechanisms and dates the numbers. This chapter was completed in December 2026, and its numbers will be old when you read them.

**Why it is needed.** Sceptics quote the study from early 2025 and enthusiasts the announcement of yesterday. Both choose the date that suits them. A simple rule helps: no number without its year in the same sentence.

**Example.** The head of engineering received three slides from three suppliers: 55%, 30% and “up to ten times”. The architect wrote the answers to five questions beneath each of them. The first came from 95 freelancers who built the same small web server in 2022. The second was a survey of the supplier’s own customers. For the third, no source could be found. The slides were not used. The page with the five questions was, and it has since hung beside the coffee machine.

> [!WARNING]
>
> ### Common Pitfall
>
> Averages of studies. Somebody takes six results and calculates the mean: 21%. The studies measured different things, with different people, in different years. The mean belongs to no situation on earth. Look for the study that resembles your situation most, or measure.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much weight a study receives in a decision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Basis of the decision | Similar people, tasks and tools; independent; recent | Well founded; rare |
> | Hypothesis for your own experiment | Mechanism is plausible, conditions differ | Normal case; takes some weeks |
> | Background only | Supplier’s study, survey, old tools | Shows topics; carries no numbers |

<a id="sec-effects-on-speed"></a>

## 3.2 Effects on Speed

The most studied question has the least simple answer. This section goes through the most important results and their conditions. <a href="#fig-3-2">Figure 3.2</a> shows that the same tool gives a large gain on new, small tasks and a loss or an uncertain gain for experts in a known repository.



<a id="fig-3-2"></a>

![The effect depends on the task, the person and the year](../../assets/diagrams/rendered/ch03-speed.png)

*Figure 3.2: The effect depends on the task, the person and the year*



<a id="sec_3_2_1"></a>

### 3.2.1 Small Tasks Under Laboratory Conditions

**Definition.** Laboratory studies measure the time for a given, limited task with and without assistance.

**Purpose.** They show what is possible under favourable conditions.

**What it includes.** In the experiment published in 2023, 95 freelancers built a web server in JavaScript. The group with an assistant was about 56% faster. The task was new, common, small and complete in itself. There was no existing code, no review and no operation. Later laboratory studies found smaller gains, or gains only for some of the tasks. For work that resembles this situation, such as prototypes and scripts, the size of the effect is credible.

**Why it is needed.** The number became famous because it was the first. It describes the best case. An enterprise that plans with it assumes that all its work consists of new small web servers. In the retailer’s checkout, such tasks made up about 6% of the working time.

<a id="sec_3_2_2"></a>

### 3.2.2 Field Experiments in Companies

**Definition.** Field experiments give access to a tool to randomly selected developers in real companies and compare their work.

**Purpose.** They show the average effect in daily work.

**What it includes.** An evaluation of three experiments at Microsoft, Accenture and another large company with 4,867 developers found 26% more completed tasks per week. The standard error was about 10 points, so the true effect may lie between roughly 6% and 46%. Less experienced and newer employees used the tool more and gained more. The tools were assistants for completing code, before the age of agents. Pull requests were counted, not customer benefit. This remains the broadest randomized evidence.

**Why it is needed.** A quarter more pull requests is a lot. Whether a quarter more was achieved is a second question, which the authors themselves raise. The result supports the introduction of assistants. It does not support a reduction of staff by a quarter.

<a id="sec_3_2_3"></a>

### 3.2.3 Experienced People in Their Own Code

**Definition.** This research examines experts who work on repositories they have known for years.

**Purpose.** It shows the limits of assistance where knowledge is already in people’s heads.

**What it includes.** In early 2025, METR had 16 experienced open-source developers work on 246 real tasks. With AI allowed, they took 19% longer. Beforehand they had expected to be 24% faster, and afterwards they still believed they had been 20% faster. Reasons included time for waiting, checking and cleaning up, high standards of the projects and much unwritten knowledge. The researchers warned against transferring the result to other situations.

**Why it is needed.** The slowdown is the famous half of the result. The other half is more durable: people who were slower felt faster by a wide margin. A survey can therefore not answer the question of speed, no matter how many people take part.

<a id="sec_3_2_4"></a>

### 3.2.4 The Follow-up and Its Lesson

**Definition.** The follow-up study tried to repeat the measurement with newer tools and more people.

**Purpose.** It shows how difficult the measurement itself has become.

**What it includes.** In February 2026, METR published data from 57 developers and more than 800 tasks. Those who had taken part before were estimated to be 18% faster with AI, with a range from 38% faster to 9% slower. The new ones were 4% faster, with a range from 15% faster to 9% slower. The researchers called this weak evidence and probably too low. Between 30% and 50% of the participants had held back tasks that they did not want to do without AI. The design is being changed.

**Why it is needed.** This honesty is worth more than a clean number. It says: the tools have improved, the effect is probably positive, and its size is unknown. Whoever claims to know it exactly has not read the study.

<a id="sec_3_2_5"></a>

### 3.2.5 From the Task to the Whole

**Definition.** The effect on the whole is what remains of a gain in one step when waiting times, review and rework are included.

**Purpose.** It explains why individual speed does not appear in delivery dates.

**What it includes.** If writing takes a quarter of the total time and becomes twice as fast, the total shrinks by an eighth. If the review becomes longer, less remains. If the queue in front of the review grows, the total time can even rise. This is an old law of throughput and has nothing to do with AI. The gain appears when the bottleneck is relieved: smaller changes, automatic checks, fewer hand-overs.

**Why it is needed.** The developer says: “I finished in an hour.” The product owner says: “It took two weeks.” Both are right, and they are arguing about different clocks. A shared look at the whole path ends the argument.

**Example.** The cart team kept a simple record for four weeks. Before each task, people estimated how much an agent would save. Afterwards they noted the actual time and what they would probably have needed alone. The average estimate was 35%. The average after the fact was 28%. The comparison with similar tasks from the previous quarter showed 11%. Nobody had cheated. Waiting for the agent had not been felt as work.

> [!WARNING]
>
> ### Common Pitfall
>
> The gain is spent before it exists. A budget assumes 30% more output from January, so two positions are not filled. In March, the team is slower than before, with more code and fewer people. Plan with a gain only when it has appeared in delivery and has stayed for two quarters.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which effect on speed to assume in planning.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None, benefit goes into quality and learning | Start, no data of your own | Safe; no pressure on reviews |
> | A cautious value from your own measurement | Measured over at least one quarter | Credible; must be repeated |
> | Value from studies or suppliers | Never as the only basis | Quick; disappointment is probable |

<a id="sec-effects-on-quality-and-security"></a>

## 3.3 Effects on Quality and Security

Faster is of little use if errors grow along with it. This section reviews what is known about the quality of generated code. <a href="#fig-3-3">Figure 3.3</a> shows the same increase in code per week leading to rework with weak tests and large changes, and to stable operation with strong tests and small changes.



<a id="fig-3-3"></a>

![Quality follows from the surrounding practice more than from the tool](../../assets/diagrams/rendered/ch03-quality.png)

*Figure 3.3: Quality follows from the surrounding practice more than from the tool*



<a id="sec_3_3_1"></a>

### 3.3.1 Correctness

**Definition.** Correctness describes whether generated code does what was asked.

**Purpose.** It is the first condition, and the easiest one to measure with tests.

**What it includes.** Benchmarks show rapid progress in tasks with tests. In daily work, the most frequent complaint is different: in the Stack Overflow survey of 2025, 66% of respondents named solutions that are “almost right”. They cost time, because the error must first be found. In the same survey, 46% distrusted the accuracy of the tools and 33% trusted it. In the previous year, trust had been higher. In the survey of October 2026, 93% wanted to see the source of an answer before trusting it. More use and less trust are not a contradiction. They may be signs of experience.

**Why it is needed.** “Almost right” is more expensive than “wrong”. A wrong answer is discarded in ten seconds. An almost right one is read, adapted, debugged and defended, because half an hour has already been invested in it.

<a id="sec_3_3_2"></a>

### 3.3.2 Maintainability

**Definition.** Maintainability describes how easily code can be understood and changed later.

**Purpose.** It shows costs that do not appear until months afterwards.

**What it includes.** A study from 2026 compared 401 open-source repositories that had introduced agents with 606 similar ones. Commits rose by 36% and added lines by 77%. In this group, warnings from static analysis rose by about 18%. In a second one with assistants in the editor, the rise was similar but not statistically certain. The complexity of the code rose by about 39%. The gain in speed appeared mainly where agents were the first AI tool. Another study observed about 112,000 pull requests over three months. Changes by agents survived slightly less long than those by people.

**Why it is needed.** Complexity is a loan. It is not repaid by the person who took it out, and it does not appear in any sprint report. When the next change takes longer, everybody blames the age of the system. It is eight months old.

<a id="sec_3_3_3"></a>

### 3.3.3 Security

**Definition.** Security effects are weaknesses that enter the software through generated code or through the way it is used.

**Purpose.** Knowing them allows targeted checks instead of general distrust.

**What it includes.** The study from 2022 found weaknesses in about 40% of the programs generated for security-relevant tasks. In an experiment with 47 people, those with an assistant wrote less secure code and rated it as more secure. A study from 2025 found that 21.7% of the packages recommended by open models did not exist, and 5.2% for commercial ones. The tools have improved since then, and the mechanisms remain. Attacks on the agents themselves have been added; [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) covers them.

**Why it is needed.** The numbers from 2022 are quoted as if they were laws of nature. They describe a tool that no longer exists. The confidence of people is more constant. It is the reason why a check must not depend on how somebody feels about their code.

<a id="sec_3_3_4"></a>

### 3.3.4 Tests and Documentation

**Definition.** This effect concerns the amount and value of tests and documentation created with assistance.

**Purpose.** It shows an area in which the benefit can be large and also deceptive.

**What it includes.** Tests and documentation were always wanted and seldom written. Now they arise as a by-product. Coverage rises. DORA’s research of 2024 associated more use of AI with better documentation and better code quality in the view of the respondents. The value depends on independence: tests from the code confirm the code. Documentation from the code repeats the code in more words. What is missing is the reason, and a model does not know it unless somebody says it.

**Why it is needed.** A repository with 3,000 generated tests feels safe. If a rule changes, 400 of them become red, and nobody knows which are right. The agent adapts all of them. After that, the tests protect whatever happens to be there.

<a id="sec_3_3_5"></a>

### 3.3.5 What Protects Quality

**Definition.** Protective practices are those with which teams keep quality stable despite more code.

**Purpose.** They turn findings from studies into decisions.

**What it includes.** The common pattern of the studies: AI amplifies what is there. Good tests, small changes, fast feedback, clear structure and a review with substance hold the line. Where they are missing, more arises faster of what was already bad. For a team, this means that the first investment is rarely the tool. The table links findings with practices of this book.

<a id="tbl-3-2"></a>



Table 3.2: Findings that protect quality and the practices of this book

| Finding | Practice | Chapter |
|:---|:---|:---|
| “Almost right” costs time | Specification and tests before code | <a href="ch12-specification-driven-development.md#sec-specification-driven-development">12</a>, <a href="ch14-verification-first-development.md#sec-verification-first-development">14</a> |
| Complexity and duplicates grow | Rules in the pipeline, clean-up | <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> |
| People are too confident | Checks independent of the author | <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> |
| Invented packages | Approved sources | <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> |
| Reviews become the bottleneck | Small changes, review by risk | <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> |



**Why it is needed.** It is tempting to consider quality a matter of the next model. Perhaps it is. The practices help with every model, including the present one, and they help on the day when the model is not available.

**Example.** The pricing team compared 90 changes made with agents and 90 made without, from the same half-year and of similar size. Defects found after the release were almost equal: 7 and 6. The changes with agents were on average 38% longer. The team looked at the ten longest ones. In eight, there was code for cases that did not exist. A rule of one sentence was added to the instructions, and a limit of 400 lines to the pipeline. In the next quarter, the difference in length fell to 9%.

> [!WARNING]
>
> ### Common Pitfall
>
> Quality measured by feeling. In a survey, 59% of respondents say that AI improves their code. This is a statement on satisfaction. Defects, rework and time for the next change tell a different part of the story, and often a different story. Collect both, and do not merge them into one value.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which signals of quality to observe while introducing agents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Defects after release and changes undone | From the first day | Meaningful; appear late |
> | Size, complexity, duplicates | From the first day | Early; indirect |
> | Opinion of reviewers and on-call staff | Monthly, three questions | Shows causes; subjective |

<a id="sec-effects-on-delivery-and-teams"></a>

## 3.4 Effects on Delivery and Teams

What happens to the whole organization? This section turns to research on delivery, people and learning. <a href="#fig-3-4">Figure 3.4</a> shows AI amplifying what is already there: more throughput on good foundations, more failures on weak ones.



<a id="fig-3-4"></a>

![AI as an amplifier of what is already there](../../assets/diagrams/rendered/ch03-delivery.png)

*Figure 3.4: AI as an amplifier of what is already there*



<a id="sec_3_4_1"></a>

### 3.4.1 Throughput and Stability

**Definition.** Throughput describes how quickly changes reach production, and stability how often they cause problems there.

**Purpose.** Together they show whether speed reaches the customer without damage.

**What it includes.** In 2024, DORA’s research found a surprising relation. For 25% more adoption of AI, throughput was estimated to fall by 1.5% and stability by 7.2%. The report of 2025, with nearly 5,000 respondents, found a positive relation with throughput. The relation with instability remained unfavourable. The authors suppose that teams have learned to use the tools, while their control systems have not kept pace. Both reports rest on surveys and show relations, not causes.

**Why it is needed.** More changes per week with the same rate of failures means more failures per week. If every failure occupies three people for a day, the gain is gone. Stability is therefore not the opposite of speed. It is its precondition, now as before.

<a id="sec_3_4_2"></a>

### 3.4.2 AI as an Amplifier

**Definition.** The amplifier effect states that AI strengthens existing strengths and weaknesses of an organization.

**Purpose.** It directs attention from the tool to the conditions.

**What it includes.** DORA describes seven capabilities that go together with greater benefit. Among them are a clear policy on AI, healthy internal data that AI can reach and strong version control. Small batches, a focus on users and a good internal platform complete the list. None of them is new. About 90% of the respondents used AI at work, so having the tool no longer distinguishes anybody. The difference lies in what surrounds it.

**Why it is needed.** Two competitors buy the same licence on the same day. One year later, one delivers better, and the other has the same problems at higher speed. The licence was never the advantage. This is unpleasant for budgets, because foundations cannot be ordered.

<a id="sec_3_4_3"></a>

### 3.4.3 Learning and Skill

**Definition.** Skill effects concern what people learn or forget when they work with assistance.

**Purpose.** They show long-term consequences that no quarterly number contains.

**What it includes.** In an experiment published in January 2026, 52 mostly junior engineers learned a new library. Those with AI scored 50% in a subsequent test, those without 67%. They had been two minutes faster on average, a difference that was not statistically significant. The manner of use was decisive. Those who asked for explanations learned well. Those who let the tool do everything learned little. The study was small, short and conducted by a supplier of such tools, against its own commercial interest. <a href="ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a> returns to it.

**Why it is needed.** A beginner delivers from the first week, and everybody is pleased. In the ninth month, something fails that no agent can explain. The enterprise then notices that it has trained somebody to operate a tool and not to understand a system.

<a id="sec_3_4_4"></a>

### 3.4.4 Satisfaction and Strain

**Definition.** This effect concerns how work with agents feels and how much it exhausts people.

**Purpose.** It shows whether a way of working can be maintained for years.

**What it includes.** Many developers report more enjoyment, since tedious work is reduced. According to DORA’s report of 2025, more than 80% feel more productive, while exhaustion and friction remained unchanged. New burdens are reported as well: continuous checking of other people’s code, several agents at the same time, constant interruption. Reviewing is less satisfying for many than writing. The distribution matters: if some write with agents and others only review, the second group leaves.

**Why it is needed.** Work has an economy of energy. Four hours of intensive checking exhaust more than six hours of writing. A plan that fills the saved time with more checking does not save time. It uses up people.

<a id="sec_3_4_5"></a>

### 3.4.5 What Is Not Known

**Definition.** Open questions are those for which no reliable evidence exists yet.

**Purpose.** Naming them protects against false certainty in both directions.

**What it includes.** The effect of agents over several years. The maintainability of large systems that were mostly generated. The development of a generation of engineers who began with agents. The effect on whole enterprises, measured in results. The value of many methods in this book, which rest on experience and not on experiments. The research is a few years old and its subject changes every quarter. “We do not know” is a complete sentence in a board meeting.

**Why it is needed.** A gap in knowledge is quickly filled by those who speak loudest. A list of open questions, with the date on which they will be examined again, is a calm answer to both enthusiasm and fear.

**Example.** The architect prepared a page for the management meeting with three columns: “well supported”, “disputed” and “unknown”. Under the first stood that new employees benefit more and that people overestimate their speed. Under the second stood the size of the effect for experienced teams. Under the third stood maintainability after three years. A member of management said it was the first presentation on AI that had not tried to sell something. The team received a budget for its own measurement.

> [!WARNING]
>
> ### Common Pitfall
>
> The league table of teams. Someone compares the teams by use of AI and by pull requests. The team at the bottom has the most difficult system and the fewest incidents. In the next quarter, it splits its changes into three and climbs to second place. Compare teams only with their own past.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what the organization improves first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform, tests and small batches | Stability is already weak | Benefits all; less visible than a tool |
> | Policy and access to tools | People use private tools | Quick; creates a common basis |
> | Training and exchange | Tools exist, results differ widely | Uses existing knowledge; needs time in the calendar |

<a id="sec-building-local-evidence"></a>

## 3.5 Building Local Evidence

Your own organization is the only one whose results you can transfer to it. This section shows how to measure with modest means. <a href="#fig-3-5">Figure 3.5</a> shows an experiment that starts from a decision, assigns tasks by chance and is evaluated exactly as agreed beforehand.



<a id="fig-3-5"></a>

![A small experiment with a question, a comparison and an end](../../assets/diagrams/rendered/ch03-local.png)

*Figure 3.5: A small experiment with a question, a comparison and an end*



<a id="sec_3_5_1"></a>

### 3.5.1 The Question

**Definition.** The question of an experiment states which decision depends on its result.

**Purpose.** It prevents collecting data that nobody will use.

**What it includes.** Not “Does AI help?” but “Should we delegate changes of kind X to agents?” One main measure and two counterparts, for example total time, defects and opinion of reviewers. The result that would lead to a “no”, written down before the start. The period and the budget. If no result would change the decision, the experiment is a decoration. The honest course is then to decide and save the work.

**Why it is needed.** After the measurement, there is always a reading that confirms what one wanted. If it has been written down beforehand what counts as success, this path is closed. This single page is the most effective part of the whole method.

<a id="sec_3_5_2"></a>

### 3.5.2 Designing the Comparison

**Definition.** The design determines how work with and without the examined means is compared.

**Purpose.** It makes sure that differences come from the means and not from people or tasks.

**What it includes.** The strongest simple form: a coin decides for each task whether an agent may be used. Each person then works in both ways. Tasks are described and estimated before the coin is tossed. Alternatives are a gradual introduction by team, or a comparison before and after. The latter is weak, since everything else changes too. Tasks that people refuse to do without AI are counted, because they carry information.

<a id="tbl-3-3"></a>



Table 3.3: Designs for an internal comparison

| Design | Reliability | Effort | Suitable for |
|:---|:---|:---|:---|
| Chance per task | High | Medium | Teams with many similar tasks |
| Gradual by team | Medium | Low | Introduction in many teams |
| Before and after | Low | Very low | First impression |
| Same tasks twice, two people | High for few tasks | High | Special questions |



**Why it is needed.** Volunteers are enthusiastic and capable. If they receive the tool first and are compared with the rest, the tool appears wonderful. The measurement has shown that capable enthusiasts are capable and enthusiastic.

<a id="sec_3_5_3"></a>

### 3.5.3 Measuring

**Definition.** Measurement collects a few values that describe the whole path of a change and its consequences.

**Purpose.** It avoids proving success in one place and paying for it in another.

**What it includes.** Total time from the start to production. Working time, noted roughly by the people. Time for review. Size. Changes undone and defects within 30 days. Two questions after each task: how sure are you, how laborious was it? Values come from existing systems where possible. No comparison between people and no names in the evaluation. The works council is involved in the design and not informed of the result.

**Why it is needed.** If people fear that a number will be used against them, the number becomes better and the truth worse. A clear promise at the beginning, kept once, is the basis of every later measurement. A broken one ends measuring for years.

<a id="sec_3_5_4"></a>

### 3.5.4 Evaluating

**Definition.** Evaluation turns the values into a statement with uncertainty.

**Purpose.** It shows what may be concluded and what may not.

**What it includes.** Difference and range, not only the mean. A few long tasks can dominate a mean, so the median and the individual points are shown too. A look at groups: kinds of task, experience, repositories, with caution in small groups. What does not fit is mentioned. A second person who was not involved checks the calculation. With 200 tasks, only effects from about 15% become visible. This is acceptable, because smaller effects do not justify a change of the way of working.

**Why it is needed.** “No clear difference” is a frequent and valuable result. It means that the team may choose what it prefers. Nobody writes an article about this sentence. It saves more money than most articles.

<a id="sec_3_5_5"></a>

### 3.5.5 Deciding and Repeating

**Definition.** The conclusion translates the result into a decision with a date for the next examination.

**Purpose.** It ensures that the evidence is used and ages in an orderly way.

**What it includes.** A page with question, design, result, decision, limits. Publication within the organization, including failures. An expiry date: after six months or a major change of tools, the result is considered old. A smaller repetition with the most important kind of task. The experience of planning remains, and the second experiment takes half the time.

**Why it is needed.** Without an expiry date, a result becomes a belief. “We tested that, it does not work” was true in March of the previous year. The person who tested it has left, and the sentence has stayed.

**Example.** The fulfilment team wanted to know whether plans written before the code were worthwhile. For six weeks, a coin decided. With a plan, tasks took three minutes longer to start and 21% less time in total. For tasks under one hour, there was no difference. The team decided to require plans for larger tasks only, and wrote “valid until June” beneath the rule. In June, it tested again. The result had become weaker, and the limit was raised to half a day.

> [!WARNING]
>
> ### Common Pitfall
>
> The pilot that cannot fail. Selected people, selected tasks, support by the supplier, and the date of the general introduction is already fixed. Such a pilot is training and not an experiment. Call it training, and save the money for the evaluation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the effort for evidence before a decision.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short record over four weeks | Decision is reversible and cheap | Orientation; prone to wishful thinking |
> | Experiment with chance | Decision affects many teams or money | Reliable; six to ten weeks |
> | External study with experts | Contract in millions, dispute | Independent; expensive and slow |

<a id="sec-internal-experiment-pull-requests"></a>

## 3.6 Worked Example — An Internal Experiment on Pull Requests

**Context and constraints.** After the introduction of a common agent, management asked for “the number”. A supplier had promised 40%. The five checkout teams felt faster, and the delivery dates had hardly moved. The head of engineering approved eight weeks for a measurement. It was not to delay any date, and the works council demanded that no person be identifiable.

**Alternatives considered.** The architect proposed three designs.

<a id="tbl-3-4"></a>



Table 3.4: Designs compared for the experiment on pull requests

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Compare before and after | No effort | Rejected: new product release in between |
| Two teams with, two without | Easy to explain | Rejected: teams and systems differ too much |
| Chance per task, 24 volunteers | Each person compared with themselves | Chosen: 212 tasks in eight weeks |



**Outcome.** The question, the main measure and the threshold were written down before the start. A coin in the ticket system decided. The main measure was total time from start to production. A gain of 10% or more was to lead to the use of agents for all suitable tasks.

<a id="tbl-3-5"></a>



Table 3.5: Results of the experiment on pull requests

| Measure | With agent, compared with without | Range |
|:---|:---|:---|
| Total time from start to production | −14% | −27% to +2% |
| Time for writing | −46% | −55% to −35% |
| Time for review | +31% | +12% to +53% |
| Defects within 30 days | 11 and 9 | No clear difference |
| Own estimate of the gain | −30% | — |



<a href="#fig-3-6">Figure 3.6</a> shows the honest result, 14% less total time with a wide range and 31% more review, and the side result of 40% more pull requests that ended on a slide.



<a id="fig-3-6"></a>

![One experiment and the two numbers that left the building](../../assets/diagrams/rendered/ch03-retailer-experiment.png)

*Figure 3.6: One experiment and the two numbers that left the building*



The report had one page. It said that a gain was probable but not proved, since the range just included zero. Its size was uncertain, and much of it was lost in reviews. The recommendation: agents for tasks with clear goals, and investment in smaller changes and automatic checks.

**Costs and measures.** The experiment cost 31 working days, most of them for the ticket system and the evaluation. In 19 cases, people asked to be allowed to use the agent although the coin said no. These cases were reported. The teams then reduced the size of changes. A smaller repetition five months later showed a gain of 22%, with a range from 11% to 32%.

**Failure scenario.** The appendix of the report contained all collected values. On line 14 stood: “Merged pull requests per person and week: +40%.” The explanation stood on the following page. Participants with an agent had divided their work into smaller pull requests, because the instructions for the experiment had recommended it. The amount of work per week had hardly changed.

A manager who was preparing a presentation for the supervisory board looked for a number and found this one. It matched the supplier’s promise exactly. The slide read: “Internal study confirms 40% more output.” Finance was in the room. In the budget for the following year, seven of 38 positions in the checkout teams were removed.

It was discovered by accident, when the works council asked for the source. The architect had to explain in a meeting that their own report said something else. The correction took five weeks and a great deal of trust. Four of the seven positions returned at once, and the other three a year later. Two people had already accepted offers elsewhere. One of them had been the only one who knew the interface to the tax office.

The report itself had been correct in every line. The review found the error in its form. A number that can be misunderstood will be misunderstood, if it is welcome. Since then, reports on experiments have no appendix with uninterpreted values. The first page contains the sentence that must not be concluded from the data. In this case, it would have been: “This does not mean that fewer people can do the same work.” Whoever quotes a number must ask its author first. The author has 24 hours to answer, and so far the answer has always come within the hour.

> [!NOTE]
>
> ### Review Checklist — What the Evidence Says
>
> - □ Every quoted number has a source, a year, a population and a range.
> - □ Self-assessment and measurement are never mixed.
> - □ The effect on the whole path is measured, not only on writing.
> - □ Each main measure has a counterpart for quality.
> - □ The question and the threshold were fixed before the data was collected.
> - □ Chance decides about the comparison, where possible.
> - □ No evaluation allows conclusions on single people.
> - □ Results have an expiry date.
> - □ Reports state what must not be concluded.
> - □ Open questions are named as open.

*Developed as a case:* [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Contradictory studies usually describe different people, tasks and years.
- People feel faster than they are, so surveys cannot measure speed.
- A gain in writing disappears in queues unless reviews are relieved.
- More code brings more complexity where protective practices are missing.
- AI amplifies what an organization already does well or badly.
- Mechanisms age slowly and numbers quickly.
- A small experiment with a coin is stronger than a large survey.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Which five questions turn a headline into a usable statement (<a href="#sec-reading-productivity-studies">Section 3.1</a>)?
2.  Which half of the METR result from 2025 is more durable, and why (<a href="#sec-effects-on-speed">Section 3.2</a>)?
3.  Why is “almost right” more expensive than “wrong” (<a href="#sec-effects-on-quality-and-security">Section 3.3</a>)?
4.  What does the amplifier effect imply for the first investment (<a href="#sec-effects-on-delivery-and-teams">Section 3.4</a>)?
5.  How could a correct report lead to a wrong decision (<a href="#sec-internal-experiment-pull-requests">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Becker, J. et al. “Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity”. METR, 2025.
- METR. “We Are Changing Our Developer Productivity Experiment Design”. February 2026.
- Cui, Z. K. et al. “The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers”. *Management Science*, 2025.
- Peng, S. et al. “The Impact of AI on Developer Productivity: Evidence from GitHub Copilot”. arXiv 2302.06590, 2023.
- DORA. *State of AI-assisted Software Development*. Google Cloud, 2025.
- DORA. *Accelerate State of DevOps Report*. Google Cloud, 2024.
- Agarwal, S., He, H. and Vasilescu, B. “AI IDEs or Autonomous Agents? Measuring the Impact of Coding Agents on Software Development”. *MSR*, 2026.
- Popescu, R. M. et al. “Investigating Autonomous Agent Contributions in the Wild: Activity Patterns and Code Change over Time”. *MSR*, 2026. arXiv 2604.00917.
- Pearce, H. et al. “Asleep at the Keyboard? Assessing the Security of GitHub Copilot’s Code Contributions”. *IEEE Symposium on Security and Privacy*, 2022.
- Perry, N. et al. “Do Users Write More Insecure Code with AI Assistants?”. *ACM CCS*, 2023.
- Shen, J. H. and Tamkin, A. “How AI Impacts Skill Formation”. arXiv 2601.20245, 2026.
- Stack Overflow. *Developer Survey*, 2025 and 2026.
- Kohavi, R., Tang, D. and Xu, Y. *Trustworthy Online Controlled Experiments*. Cambridge University Press, 2020.

<!-- /library -->

---

← [2. How Models and Coding Agents Behave](ch02-how-models-and-coding-agents-behave.md) · [Contents](../../README.md) · [4. Principles and an Engineering AI Stance](ch04-principles-and-an-engineering-ai-stance.md) →
