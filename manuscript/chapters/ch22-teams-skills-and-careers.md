← [21. Measuring Impact and Economics](ch21-measuring-impact-and-economics.md) · [Contents](../../README.md) · [23. Adopting and Evolving the Practice](ch23-adopting-and-evolving-the-practice.md) →

<a id="sec-teams-skills-careers"></a>

# 22. Teams, Skills and Careers

Every profession has a point at which it becomes visible who has mastered it. For pilots, it is the failure of the autopilot. For software engineers, it is a night on call. The assistant is silent, or it is saying the same thing for the fifth time, and somebody has to understand what the system is doing. On all other days, the difference is hard to see, and with agents it becomes even harder. Beginners deliver results like professionals. Professionals forget what they no longer practise. Teams wonder whether they still need as many people, or different ones. This chapter treats the human side of the change. It covers how teams are sized, which skills count, how the young ones learn and how the experienced ones do not forget. The closing case takes place at a quarter past two in the morning. The module worked perfectly for eight months. During this time, nobody had read it.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams are to become smaller, larger or differently composed because of AI.
> - Junior engineers deliver quickly and cannot explain what they deliver.
> - Experienced people notice that they can no longer do something they once could.
> - Job descriptions and interviews date from the time before the agents.
> - Somebody asks whether we still need beginners at all.

> [!TIP]
>
> ### Key Takeaway
>
> Size teams according to what they can understand, not what they can generate. Practise the skills that are needed when the agent fails, deliberately and regularly. Invest in beginners, because nobody becomes experienced without having been one.

<a id="sec-team-structures"></a>

## 22.1 Team Structures and Cognitive Load

If building becomes cheaper, the reasons for the size of teams change. This section examines which remain.

At enterprise level, the *Enterprise AI Governance Handbook* covers the home of each AI capability and its skills in [Section 3.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch03-ai-capability-model-and-maturity.md#sec-organizing-ai-capabilities). <a href="#fig-22-1">Figure 22.1</a> shows building becoming much faster while understanding and operating hardly do, which limits the size of the area one team can carry.



<a id="fig-22-1"></a>

![Agents raise what a team can build, not what it can carry](../../assets/diagrams/rendered/ch22-teams.png)

*Figure 22.1: Agents raise what a team can build, not what it can carry*



<a id="sec_22_1_1"></a>

### 22.1.1 Cognitive Load as the Limit

**Definition.** Cognitive load is the amount a team must know and keep in mind in order to be responsible for its area.

**Purpose.** It remains the measure for team boundaries, including with agents.

**What it includes.** Skelton and Pais made it the basis of their team design. Agents lower the part of the load that comes from syntax, tools and searching. They raise another part: more code, more changes, more decisions. The question for each team is, “Could you repair every part of your area at night?” If the answer is no in two places, the area is too large, regardless of how quickly it was built. [Section 24.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch24-socio-technical-architecture.md#sec-team-topologies) describes the approach.

**Why it is needed.** A team of three can now generate a system that used to need twelve. It can then not look after it. The nine missing people did not only type.

<a id="sec_22_1_2"></a>

### 22.1.2 Smaller Teams, Larger Areas

**Definition.** This tendency assigns a wider responsibility to fewer people with many agents.

**Purpose.** Examining it separates real gains from borrowed ones.

**What it includes.** It works for new products without a history, with good checks and people who master the entire breadth. It becomes risky with old systems, high damage and rotating on-call service. A minimum remains: at least two people for every area, enough for holidays, illness and nights. In the checkout, seven of 38 positions were cut after a misread study (<a href="ch03-what-the-evidence-says.md#sec-internal-experiment-pull-requests">Section 3.6</a>). All seven were restored later, but two people had already left. In the end no team was smaller, and the teams took over work that had been lying around for years.

**Why it is needed.** The famous team of one person with 50 agents exists. It has no holidays, no contradiction and no successor.

<a id="sec_22_1_3"></a>

### 22.1.3 Roles in the Team

**Definition.** Roles describe who takes responsibility for what when agents carry out a large part of the construction.

**Purpose.** They fill gaps that arise when activities shift.

**What it includes.** More weight for: clarifying requirements, architecture, verification, operation. New tasks, not necessarily new positions: care of the instructions, the evaluations, the connections. Specialists for interface and backend come closer to each other, as each can build in the other’s field with help. Depth is still needed for the assessment. Product managers build prototypes themselves, which improves discussions and does not replace the construction.

**Why it is needed.** Everybody can do a little of everything now. If something is really difficult, one needs someone who can do one thing properly. This person is more important than before and less visible.

<a id="sec_22_1_4"></a>

### 22.1.4 Platform and Enabling

**Definition.** These teams relieve the others by operating common foundations and passing on knowledge.

**Purpose.** They keep the load for product teams bearable.

**What it includes.** The platform from <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> with a few people. In addition, two or three experienced colleagues who work with one team for four weeks at a time. They bring examples along, build with them and leave again. They are not a centre to which work is handed over. Success is when the team no longer needs them.

**Why it is needed.** Good ways of working do not spread through documents. They spread when somebody looks over a shoulder and asks, “How did you do that?”

<a id="sec_22_1_5"></a>

### 22.1.5 Collaboration Between People

**Definition.** Collaboration consists of conversations, joint work and help among the members of a team.

**Purpose.** Protecting it preserves trust and shared knowledge.

**What it includes.** Whoever asks an agent does not ask a colleague. This is quicker and costs contacts through which knowledge used to travel. Countermeasures: pair work with an agent as the third, a weekly round about surprising results, common reviews of large changes. The team lead looks at who has not spoken to anybody for a week. Office days are used for conversation and not for headphones.

**Why it is needed.** “Do you have a minute?” was the most important learning channel in many teams. It has become noticeably quieter, and at first, everybody finds that pleasant.

**Example.** The payment team counted the questions that were asked in its channel. Before the introduction, there were 60 a week and a year later 14. “We were proud,” the team lead said, “of being so independent.” Then somebody left. It turned out that three people had solved the same problem with three different agents, in three ways. Since then, there has been a quarter of an hour on Wednesdays: “What did you ask your agent this week that you would once have asked us?”

> [!WARNING]
>
> ### Common Pitfall
>
> Reduce first, then learn. In expectation of the productivity, a third of the positions is cut. The gain comes later and smaller, and the knowledge has gone at once. Let the capacity arise first, and decide then what it is used for.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the area of a team whose output has increased.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Same area, more depth | Debt, missing tests, long wish list | Low risk; benefit is less conspicuous |
> | Larger area | Related subject, load is bearable, on-call covered | More responsibility; understanding must grow too |
> | Fewer people | Area is permanently smaller | Only when proved; keep at least the minimum |

<a id="sec-skills-needed"></a>

## 22.2 Skills Engineers Need

If writing loses importance, something else gains it. This section names what counts.

At enterprise level, the *Enterprise AI Governance Handbook* covers roles and competencies for AI across the enterprise in [Section 8.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch08-workforce-skills-and-change.md#sec-roles-competencies-ai). <a href="#fig-22-2">Figure 22.2</a> shows the foundation of programming, data and systems staying in place while the five skills around the code gain weight.



<a id="fig-22-2"></a>

![The skills around the code gain weight, and the foundation remains](../../assets/diagrams/rendered/ch22-skills.png)

*Figure 22.2: The skills around the code gain weight, and the foundation remains*



<a id="sec_22_2_1"></a>

### 22.2.1 Judging

**Definition.** Judging is the ability to recognize whether a result is right, suitable and sufficient.

**Purpose.** It is the skill that limits the use of all others.

**What it includes.** Read code quickly and with suspicion. Recognize missing cases. Notice when an explanation is too smooth. Estimate orders of magnitude. Know where errors of this kind usually hide. It is trained by reviewing with an experienced person, by looking for planted errors, and by examining incidents. It requires that one has built something oneself.

**Why it is needed.** Generating used to be difficult and judging a by-product. Now generating is a by-product. Nobody has learned judging as a subject, and so everybody believes they can do it.

<a id="sec_22_2_2"></a>

### 22.2.2 Specifying

**Definition.** Specifying is the ability to say what is intended so that somebody else can build it correctly.

**Purpose.** It determines the quality of delegated work.

**What it includes.** Goals, rules, examples, limits, criteria. Conversations with the business, in its language. Recognizing contradictions. Naming what is not required. <a href="ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a> describes the craft. It is trained by having others build from your own text, whether they are people or agents, and by looking at the result without excuses.

**Why it is needed.** Many good engineers discovered while writing the code what was wanted. Whoever delegates must know it beforehand. This is a different kind of thinking, and it is harder for some.

<a id="sec_22_2_3"></a>

### 22.2.3 Designing

**Definition.** Designing is the ability to divide a system into parts and to weigh qualities against each other.

**Purpose.** It preserves the structure that agents do not see on their own.

**What it includes.** Boundaries, contracts, data flows, failure cases, trade-offs, as in Chapter 16. It becomes important earlier in a career, because even beginners now commission larger parts. It is trained by proposals of one’s own before asking, by records and by looking back at decisions. Books help, and consequences help more.

**Why it is needed.** Whoever wrote ten classes a week used to feel bad design in their own fingers. Whoever has a hundred classes generated feels nothing. The feedback must now be sought.

<a id="sec_22_2_4"></a>

### 22.2.4 Operating and Finding Causes

**Definition.** This skill covers understanding running systems and tracking down an unexpected behaviour.

**Purpose.** It is needed when nothing else helps any more.

**What it includes.** Reading logs, traces and metrics. Forming and testing hypotheses instead of guessing. Knowledge of networks, databases, concurrency and operating systems. Staying calm. Agents help with collecting and comparing, and they are weak with what is new. It is trained in exercises with artificial failures and in incidents with somebody who explains aloud.

**Why it is needed.** The easy errors are found by an agent. What remains are the difficult ones, and they arrive undiluted. Bainbridge described this for factories in 1983, as an irony of automation.

<a id="sec_22_2_5"></a>

### 22.2.5 Working with Agents

**Definition.** This is the skill of cutting tasks, supplying context, steering progress and assessing results.

**Purpose.** It decides how much benefit somebody gains from the same tools.

**What it includes.** The practices of Parts III and IV. Knowing which task is suitable. Recognizing early when a run goes astray. Trying things out and noting what works. It can be learned within weeks, considerably faster than the other four. Details become outdated within months, and the principles do not. Therefore, less training on tools and more exchange about examples.

**Why it is needed.** Courses on formulating prompts are booked up. The best results come from people who know exactly what they want and recognize whether they have received it. This is in the other four sections.

**Example.** The checkout examined who had the most success with delegated tasks. It was neither the youngest nor those with the most runs. At the top were an engineer with 20 years of experience in databases and a former tester. “I write down what could go wrong,” the tester said. “Then I send it off.” Their tasks were accepted at the first attempt in 81% of cases, against an average of 58%.

> [!WARNING]
>
> ### Common Pitfall
>
> The expert for prompts as a profession. A position is created for somebody who formulates requests for everybody. After half a year, the models understand simpler requests, and nobody else has learned it. Distribute the skill, and create positions for lasting tasks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what is trained first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Judging and reviewing | Agents are already in use | Greatest effect on errors; needs practice with others |
> | Specifying | Many results are off target | Better commissions; involve the business |
> | Finding causes | On-call service relies on few people | Protection in emergencies; exercises are needed |

<a id="sec-junior-engineers"></a>

## 22.3 Junior Engineers and Learning

Beginners were taught through simple tasks. Agents now do these. This section finds a new way.

At enterprise level, the *Enterprise AI Governance Handbook* covers AI literacy programmes by role in [Section 8.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch08-workforce-skills-and-change.md#sec-ai-literacy-programmes). <a href="#fig-22-3">Figure 22.3</a> shows the order of learning: an own attempt first, then the agent as tutor, then explaining to a person, then a little more responsibility.



<a id="fig-22-3"></a>

![Learning needs effort first, then help, then an explanation](../../assets/diagrams/rendered/ch22-juniors.png)

*Figure 22.3: Learning needs effort first, then help, then an explanation*



<a id="sec_22_3_1"></a>

### 22.3.1 Why Beginners Are Needed

**Definition.** This consideration gives reasons for hiring and training people without experience.

**Purpose.** It counters the short-term calculation that agents replace them.

**What it includes.** Experienced engineers are created only from beginners, over five to ten years. Whoever stops will notice it when nobody is left. In addition, beginners ask questions that nobody asks any more. A study by Brynjolfsson, Chandar and Chen on payroll data in the USA, revised in August 2026, found a clear pattern. In the occupations most exposed to AI, employment of people aged 22 to 25 had not kept pace with that of less exposed peers. It was 19% lower than it would otherwise have been. For experienced people, there was no such gap. The authors show a connection and not a law of nature.

**Why it is needed.** The calculation of each individual company is right: a beginner costs more than an agent. If all of them calculate in this way, there will be no experienced people in ten years, and each will be surprised.

<a id="sec_22_3_2"></a>

### 22.3.2 Learning Needs Effort

**Definition.** This principle says that lasting knowledge arises from one’s own attempt and not from reading a solution.

**Purpose.** It explains why quick results and learning can contradict each other.

**What it includes.** Shen and Tamkin let 52 mostly junior engineers learn a new library, in an experiment published in 2026. With AI help, they scored 50% on average in the subsequent test and 67% without. Those who used the help for questions and explanations did well. Those who had the solution written did not. Prather and colleagues observed in 2024 that struggling students using such tools considered themselves better than they were. The opposite side is measured as well. In three field experiments, Cui and colleagues found the largest output gains among junior and recently hired developers. High output and low understanding can therefore arrive together in the same person. The conclusion is not a ban but an order: first yourself, then the help.

**Why it is needed.** One does not become strong by watching a machine lift weights. The weight still ends up on top, so the result looks the same.

<a id="sec_22_3_3"></a>

### 22.3.3 Suitable Tasks

**Definition.** These are tasks at which beginners learn something and whose result is still needed.

**Purpose.** They replace the simple tasks that agents have taken over.

**What it includes.** An error with an unknown cause, with an experienced person nearby. Writing characterization tests for a module and explaining it afterwards. Reviewing a generated change and presenting the findings. A small feature from the conversation with the business to operation, slowly and completely. A week in which nothing is generated. On-call service as a second person. The purpose of learning is stated so that nobody measures the speed.

**Why it is needed.** The simple tasks were never there for the simple results. They were the training ground. If the ground is built over, somebody must plan a new one.

<a id="sec_22_3_4"></a>

### 22.3.4 Accompanying

**Definition.** Accompanying is regular work of an experienced person with a less experienced one.

**Purpose.** It passes on what is contained in no text and no model.

**What it includes.** Fixed hours, twice a week, on real work. Thinking aloud: “Why am I becoming suspicious here?” Questions instead of answers. Common review of the work with agents: what did you ask, why did you believe it? The time is counted as work and recognized in appraisals. One person accompanies at most two.

**Why it is needed.** An agent answers every question patiently, including the wrong ones. An experienced person says, “Why do you want to know that?” This is often where the learning begins.

<a id="sec_22_3_5"></a>

### 22.3.5 Checking Progress

**Definition.** This check determines whether understanding grows and not only output.

**Purpose.** It notices early when somebody is building without comprehending.

**What it includes.** No tests as at school but conversations: “Explain this part to me. What happens if the message arrives twice?” Small exercises without help, announced. Growing responsibility: from the function to the module to the on-call service. Beginners keep a journal of what surprised them. If the output is high and the explanations are thin, the tasks are changed and not the person criticized.

**Why it is needed.** Formerly, one recognized beginners by their code. Now the code looks good. One recognizes them by silence when asked, “Why?”

**Example.** Two beginners started in the ordering team in the same month. One of them delivered twice as much in the first quarter. In the first exercise, a service was to be brought back to life after an artificial failure, without an agent. The faster one looked at the logs for 40 minutes without forming an idea. The slower one needed twelve. “I have read a lot of answers,” the faster one said afterwards. “I haven’t had many questions.” They themselves asked for three months in which they would write first and only then ask.

> [!WARNING]
>
> ### Common Pitfall
>
> The beginner as an operator. Junior people receive the agents, and experienced ones receive the reviews. The first group learns nothing, and the second drowns. After a year, both have resigned. Mix the tasks, in both directions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the use of agents while learning.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Without, for selected exercises | Foundations are being laid | Slow; lasting understanding |
> | As a tutor: questions and hints | Normal case in the first year | Good balance; needs self-control |
> | As a builder, with an explanation afterwards | Known area, result is urgent | Useful output; learning is small |

<a id="sec-skill-loss"></a>

## 22.4 Skill Loss and Overreliance

Those who can do something can also forget it. This section keeps skills alive.

At enterprise level, the *Enterprise AI Governance Handbook* covers task and job redesign and the protection of skills in [Section 8.3](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch08-workforce-skills-and-change.md#sec-task-job-redesign). <a href="#fig-22-4">Figure 22.4</a> shows the loop in which a reliable agent lets a rare skill fade unnoticed, and the scheduled exercise that keeps it alive.



<a id="fig-22-4"></a>

![What is only needed rarely must be practised on purpose](../../assets/diagrams/rendered/ch22-skill-loss.png)

*Figure 22.4: What is only needed rarely must be practised on purpose*



<a id="sec_22_4_1"></a>

### 22.4.1 Overreliance

**Definition.** Overreliance is accepting results without a check, because they were right so often.

**Purpose.** Recognizing it helps to keep the check where it is needed.

**What it includes.** Signs: short reviews, “The agent said so”, no more surprises. It grows with reliability: the better the tool, the rarer the check. Appeals do not help, because attention cannot be ordered. What helps is arranging the check so that it requires an active contribution: a prediction beforehand, an explanation in one’s own words, planted errors. Dell’Acqua and colleagues showed that people using AI for a task outside its abilities were less often correct than those without.

**Why it is needed.** Nobody examines a calculator. For a calculator, this is right. An agent feels like one and is not.

<a id="sec_22_4_2"></a>

### 22.4.2 Which Skills Must Remain

**Definition.** This selection determines which abilities the team must retain even though agents take over the activity.

**Purpose.** It avoids preserving everything out of nostalgia.

**What it includes.** Question: what do we need when the agent fails or errs? Usually: finding causes in your own system, reading unknown code, understanding data, taking back a change, basic design. Not needed: remembering syntax, writing configuration by heart. Write a list per team, at most seven points. Each point carries the names of two people who can do it.

**Why it is needed.** We no longer do long division, and civilization has survived. We should still notice when a result is wrong by a factor of ten.

<a id="sec_22_4_3"></a>

### 22.4.3 Practising Deliberately

**Definition.** Deliberate practice exercises important skills on a schedule, without pressure and with feedback.

**Purpose.** It replaces the practice that everyday life no longer offers.

**What it includes.** Once a month, two hours: an artificial failure, a puzzle from an old incident, a small conversion by hand. Once a quarter, an on-call exercise without AI. Rotating leadership. Pilots fly by hand regularly for this reason. [Chapter 20 of the *Detection and Incident Response Handbook*](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch20-exercises-adversary-emulation.md#sec-exercises-emulation) describes exercises for incidents. The results reveal gaps in the system as well as in the people.

**Why it is needed.** “We have no time for exercises” is what everybody says who has never had an incident at night in an unknown module. After this, the time is there.

<a id="sec_22_4_4"></a>

### 22.4.4 Healthy Habits

**Definition.** These are small, everyday practices that keep one’s own thinking active.

**Purpose.** They work without a programme and without supervision.

**What it includes.** First your own hypothesis, then the question to the agent. Read before asking. Once a day, do something small yourself. In case of an unexpected result, understand why before continuing. Close the agent when you are thinking about a design. Write important texts yourself, at least the first version. Every engineer chooses two of these and tells the others.

**Why it is needed.** The habit of asking first arises within a fortnight. It is comfortable, and that is why one does not notice that one’s own idea no longer comes at all.

<a id="sec_22_4_5"></a>

### 22.4.5 If the Tools Fail

**Definition.** This provision determines how the team works when the model or the platform is unavailable.

**Purpose.** It ensures the ability to act in the worst moment.

**What it includes.** What is impossible without agents? What becomes slower? Emergency instructions that a person can follow, on paper or at least in the repository. Tools that work without a model. One day per half-year on which everybody works without it. The findings are regularly surprising: a deployment that only the agent knows, or a query that nobody can write any more.

**Why it is needed.** Failures come together. The incident that takes the shop down can also take down the access to the model. Then the 38 checkout engineers sit in front of code that they own.

**Example.** The platform team held its first day without agents on a Wednesday in March. By ten o’clock, there was a list of nine things that nobody knew by heart. By noon, somebody had discovered that the instructions for restoring a database began with “Ask the agent to”. In the afternoon, it was unusually loud in the room, and there was laughter. “We talked to each other,” wrote one of them in the feedback. “I recommend it.”

> [!WARNING]
>
> ### Common Pitfall
>
> The hero without a net. One person in the team “still understands how it works”. Everybody else relies on it. They go on holiday, and the module fails. Skills that lie with one person are not skills of the team.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a skill is preserved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Everyday use, reserved for people | Needed frequently and critical | Most certain; costs output |
> | Regular exercise | Needed rarely, high damage | A few hours a month; must be on a schedule |
> | Give up on purpose | Replaceable, low damage | Frees the head; write down the decision |

<a id="sec-hiring-careers"></a>

## 22.5 Hiring and Career Paths

Job descriptions, interviews and career levels come from a different time. This section renews them. <a href="#fig-22-5">Figure 22.5</a> shows interviews with and without an agent, and levels set by responsibility and judgement, both derived from the work of the next two years.



<a id="fig-22-5"></a>

![What is tested should be what will be needed](../../assets/diagrams/rendered/ch22-careers.png)

*Figure 22.5: What is tested should be what will be needed*



<a id="sec_22_5_1"></a>

### 22.5.1 Requirements

**Definition.** Requirements describe which abilities and experiences are needed for a position.

**Purpose.** They attract suitable people and keep away wrong expectations.

**What it includes.** Foundations, judgement, communication, learning ability, experience in the subject area. Not: “five years of experience with tool X”, which has existed for two. State how the team works with agents, honestly. For experienced positions: examples of decisions and their consequences. For beginners: curiosity and persistence. Drop what an agent does tomorrow.

**Why it is needed.** Many advertisements ask for more tools than before and for less experience. In this way, one finds people who know many tools.

<a id="sec_22_5_2"></a>

### 22.5.2 Interviews

**Definition.** Interviews are the procedure for observing abilities and not only for hearing about them.

**Purpose.** They must adapt when every written task can be generated.

**What it includes.** Work on a real, slightly modified repository. One part with an agent: how is the task cut, what is checked, what is believed? One part without: explaining code, looking for an error, sketching a design on the board. Announced beforehand and the same for everybody. Homework says little now, unless it is discussed. Questions about an error of one’s own remain the best.

**Why it is needed.** The puzzle on the whiteboard was already a poor test. Now it tests something that neither the person nor the agent will do. At least it is equally unfair to both.

<a id="sec_22_5_3"></a>

### 22.5.3 Career Levels

**Definition.** Levels describe what is expected from one stage to the next.

**Purpose.** They steer what people devote themselves to.

**What it includes.** By responsibility, reach and judgement, not by output. Entry: completes and explains tasks. Middle: is responsible for an area, delegates reliably. Senior: shapes decisions and develops others. Beyond: forms the way several teams work. For each level, a sentence on the use of agents. The development of others counts from the middle level onwards, visibly, since otherwise nobody does it.

**Why it is needed.** Whoever rewards output gets it, now in any quantity. Whoever wants experienced people in five years rewards those who create them.

<a id="sec_22_5_4"></a>

### 22.5.4 Paths for Experienced People

**Definition.** These are possibilities for experienced engineers whose everyday work is changing strongly.

**Purpose.** They retain knowledge and take worries seriously.

**What it includes.** Some blossom, because they can finally build what they have long had in mind. Others lose what they loved about the job: writing itself. Both are normal, and both are talked about. Possible emphases: architecture, quality, operation, accompanying, demanding parts of the code. Time for learning in working hours. Nobody is called old-fashioned for being sceptical. The sceptics find the errors.

**Why it is needed.** “I became a programmer because I like programming” is a sentence that deserves an answer. “You will get used to it” is not one.

<a id="sec_22_5_5"></a>

### 22.5.5 Honest Communication

**Definition.** This communication states openly what will change in jobs and what is not known.

**Purpose.** It preserves trust in a phase with many rumours.

**What it includes.** What is planned, what is not, when will it be decided? What becomes of the time that is gained? Who is supported with learning? Statements about positions only by those who can decide them. The works council is involved early. Questions are answered in the round, including the unpleasant ones. “We do not know” is permitted. The stance from <a href="ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a> receives a section on people.

**Why it is needed.** If nobody speaks about jobs, everybody does. The version in the kitchen is always worse than the plan, and sometimes it is the plan.

**Example.** In an interview at the storefront team, a candidate used the agent brilliantly. In 20 minutes, the feature was finished. Then the interviewer asked for a change that contradicted the design. The candidate had the agent adapt it, and the tests were green. “What would you object to about my wish?” the interviewer asked. A long pause followed. Another candidate had only managed half in the same time. She had asked right at the beginning: “Do you really want that? This would allow two prices for one item.” She has now been working there for a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Only seniors now. “We hire only experienced people, and they work with agents.” The market for them is empty, because everybody has had the same idea. In addition, those who are there have nobody to whom they can pass anything on. Keep a fixed share for beginners, including in bad years.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the next open position.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Beginner | Somebody can accompany, area is stable | Investment over two years; keeps the team learning |
> | Experienced in the subject | Area without depth, high damage | Effective at once; expensive, rare |
> | Nobody, use the gained time | Load has really decreased | Check after half a year; protect the minimum |

<a id="sec-growing-engineers"></a>

## 22.6 Worked Example — Growing Engineers in the Checkout Teams

**Context and constraints.** After 18 months with agents, the 38 engineers of the checkout delivered more than ever. The survey showed a decline in understanding. Of the five beginners who had been hired in the past two years, two were considering leaving. The on-call service was borne by nine people, although 38 were on the list. The head of engineering gave the five team leads two quarters and 5% of the working time.

**Alternatives considered.** Three directions lay on the table.

<a id="tbl-22-1"></a>



Table 22.1: Directions compared for growing engineers in the checkout teams

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Restrict agents for beginners | Forces own work | Rejected: they felt punished, and the experienced forget as well |
| Training catalogue with certificates | Easy to organize | Rejected: knowledge about tools, not about our system |
| Practice in everyday work: learning order, exercises, map, accompanying | Concerns everybody | Chosen |



**Outcome.** Four habits were agreed. Everybody has two hours of practice a month. Each module has two names of people who can explain it. Beginners write a first version themselves in their own learning area. Accompanying counts in the appraisal.

<a id="tbl-22-2"></a>



Table 22.2: Measures of growth before and after two quarters

| Measure | Before | After two quarters |
|:---|:---|:---|
| “I understand the code I am responsible for” (1 to 5) | 3.2 | 3.9 |
| Modules with at least two people who can explain them | 23 of 41 | 38 of 41 |
| People able to take an on-call shift on their own | 9 | 21 |
| Time to the cause in exercises, median | 47 minutes | 19 minutes |
| Beginners who want to stay | 3 of 5 | 5 of 5 |



<a href="#fig-22-6">Figure 22.6</a> shows a module that nobody had read, an agent that named three wrong causes at night, and the correction of two names and an exercise per module.



<a id="fig-22-6"></a>

![The module had an owner in the list and nobody who had read it](../../assets/diagrams/rendered/ch22-night-call.png)

*Figure 22.6: The module had an owner in the list and nobody who had read it*



**Costs and measures.** 5% of the working time was about 1,600 hours in the half-year, corresponding to some 130,000 euros. The output of the teams did not fall measurably. The head of engineering justified the expenditure with one night, which had been the occasion for the entire programme.

**Failure scenario.** On this night, a Sunday in February, no orders reached the stores from 2:15 am. The engineer on call was good and had five years of experience. The affected module distributed orders to the stores. An agent had written it eight months earlier, 2,600 lines, well tested, with a clear description. The colleague who had commissioned it was on parental leave. She had approved it after a careful look at the tests. Nobody else had ever opened it. In the map, it stood in yellow with one name.

He asked the agent. It read the code and named a probable cause within two minutes: the connection to the database. He restarted it. Nothing. The second proposal was a lock, and the third a faulty message. Each was well reasoned and cost 25 minutes. With the fourth, the agent suggested clearing the queue. His finger was already on the key. This would have deleted 10,000 orders. He did not do it, because he did not know what the queue was for. “It was the only smart thing I did that night,” he said later. “I noticed that I had no idea.”

He called colleagues. At four in the morning, eleven people were on the line. One of them, who had only been there for three months, asked what the number 10,000 meant that stood in the configuration. It was the upper limit of the queue. The agent that had built the module had introduced it as a precaution and named it in the documentation in the seventh paragraph. When the limit was reached, the module no longer accepted anything and reported nothing. Because of a sales campaign, 10,000 had been reached for the first time. One line was changed. At a quarter past five, the orders were flowing again. 6,100 deliveries were late, at a cost of 38,000 euros.

There was no error in the module in the narrower sense. It did what was written in it. In the review, the team did not ask why the agent had made four wrong proposals. They asked why nobody had been able to see that they were wrong. Since then, a module goes into operation only when two people can explain it, and one of them must not have commissioned it. Within a month, there is an exercise with an artificial failure. The new colleague with the question about the number led the first one. By the way, she was a beginner, and she had asked because she was reading the configuration line by line. Everybody else had the agent summarize it.

> [!NOTE]
>
> ### Review Checklist — Teams, Skills and Careers
>
> - □ The size of the area fits what the team can understand and operate.
> - □ Every module has two people who can explain it without help.
> - □ Beginners have a learning area in which they try it themselves first.
> - □ Accompanying is planned as working time and recognized.
> - □ The team has a list of skills that must be preserved.
> - □ There is an exercise without AI on a schedule.
> - □ The emergency instructions can be followed by a person.
> - □ Interviews observe work with an agent and without one.
> - □ Career levels reward judgement and the development of others.
> - □ It has been stated openly what the gained time will be used for.

*Developed as a case:* [A day would be more convenient](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/agent-platform-and-adoption/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Agents raise what a team can build and not what it can carry.
- Judging is the skill that limits the benefit of all others.
- Beginners learn through their own attempts and not through finished answers.
- Good code no longer proves that its author understands it.
- The easy errors are solved by agents, so people get the difficult ones undiluted.
- What is needed rarely must be practised on purpose.
- Those who want experienced people in ten years must hire beginners today.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Why does cognitive load remain the measure for the size of an area (<a href="#sec-team-structures">Section 22.1</a>)?
2.  Which skills gain weight, and which can be given up (Sections <a href="#sec-skills-needed">22.2</a> and <a href="#sec-skill-loss">22.4</a>)?
3.  In what order should effort and help follow one another when learning (<a href="#sec-junior-engineers">Section 22.3</a>)?
4.  What can an interview still show (<a href="#sec-hiring-careers">Section 22.5</a>)?
5.  What saved the 10,000 orders, and what would have shortened the night (<a href="#sec-growing-engineers">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Bainbridge, L. “Ironies of Automation”. *Automatica*, 19(6), 1983.
- Shen, J. H. and Tamkin, A. “How AI Impacts Skill Formation”. arXiv 2601.20245, 2026.
- Prather, J. et al. “The Widening Gap: The Benefits and Harms of Generative AI for Novice Programmers”. *ICER*, ACM, 2024.
- Brynjolfsson, E., Chandar, B. and Chen, R. “Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence”. Stanford Digital Economy Lab, revised 2026.
- Dell’Acqua, F. et al. “Navigating the Jagged Technological Frontier”. Harvard Business School working paper 24-013, 2023; published in *Organization Science*, 37(2), 2026.
- Osmani, A. *Beyond Vibe Coding*. O’Reilly Media, 2025.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- Ericsson, K. A., Krampe, R. T. and Tesch-Römer, C. “The Role of Deliberate Practice in the Acquisition of Expert Performance”. *Psychological Review*, 1993.
- Parasuraman, R. and Manzey, D. H. “Complacency and Bias in Human Use of Automation: An Attentional Integration”. *Human Factors*, 2010.
- Reilly, T. *The Staff Engineer’s Path*. O’Reilly Media, 2022.

<!-- /library -->

---

← [21. Measuring Impact and Economics](ch21-measuring-impact-and-economics.md) · [Contents](../../README.md) · [23. Adopting and Evolving the Practice](ch23-adopting-and-evolving-the-practice.md) →
