← [11. From Assistance to Delegation](ch11-from-assistance-to-delegation.md) · [Contents](../../README.md) · [13. Context Engineering for Codebases](ch13-context-engineering-for-codebases.md) →

<a id="sec-specification-driven-development"></a>

# 12. Specification-Driven Development

For forty years, developers have been told to write down what they intend to build before they build it. For forty years, they have had good reasons not to. The document was outdated before the ink had dried, and the code was the only truth anyway. Now there is a reader who actually reads the document, follows it literally and turns it into code within an hour. This changes the calculation. A specification is no longer a promise to the management. It is an input. This chapter shows how it is written so that people and agents can work with it. It follows the way from the specification to plans and tasks, keeps text and code together, and says honestly where the method does harm. The closing case has an excellent specification of four pages. It fails because of a sentence that does not appear in it.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Agents deliver what was said and not what was meant.
> - Several people or agents work on a feature that must fit together.
> - Decisions about behaviour are hidden in conversations with a tool.
> - Specifications exist and nobody knows whether they are still true.
> - A team wants to introduce a tool for specification-driven development.

> [!TIP]
>
> ### Key Takeaway
>
> Write down behaviour, limits and examples before the code, in a length that people really read. Mark what is open instead of leaving it out. Let the tests prove that text and code agree, and use the method where misunderstanding is expensive.

<a id="sec-specification-as-source"></a>

## 12.1 The Specification as Source

What role does the text play once the code exists? This section distinguishes three answers. <a href="#fig-12-1">Figure 12.1</a> shows the three levels of specification by how long the text stays important, from the merge to replacing the code.



<a id="fig-12-1"></a>

![Three levels differ in how long the text remains important](../../assets/diagrams/rendered/ch12-spec-levels.png)

*Figure 12.1: Three levels differ in how long the text remains important*



<a id="sec_12_1_1"></a>

### 12.1.1 What a Specification Is

**Definition.** A specification describes the observable behaviour of a system or a part of it, and the conditions that apply to it.

**Purpose.** It creates agreement about the goal before anybody works on the solution.

**What it includes.** Behaviour from the point of view of users and neighbouring systems. Rules with examples. Limits: what is not included. Qualities with numbers. Open questions. It does not contain which classes there are. This belongs in the design, which has other readers and changes for other reasons. A specification is short enough to be read completely. [Section 16.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-executable-specifications) describes executable specifications.

**Why it is needed.** Without a common text, everybody has the correct picture in their head. The pictures differ, and nobody notices until the first demonstration. An agent has no picture at all. It paints one, from the words it was given and from what is customary elsewhere.

<a id="sec_12_1_2"></a>

### 12.1.2 Written First

**Definition.** At this level, a specification is written before the work on a task and serves only this task.

**Purpose.** It improves the result of a delegation at little cost.

**What it includes.** One to two pages, together with the agent if desired, checked by a person, then implemented. After the merge, the text has done its work. It may be deleted or lie in the history. Piskala, in an overview from 2026, calls this level spec-first, as Böckeler does. It suits most features. The tests preserve the behaviour from then on.

**Why it is needed.** Teams believe that a specification must be maintained forever and therefore write none. A text for a week is worthwhile as well. Nobody refuses a sketch because it will not hang in a museum.

<a id="sec_12_1_3"></a>

### 12.1.3 Kept Alongside

**Definition.** At this level, the specification remains and is changed together with the code. Its usual name is spec-anchored.

**Purpose.** It preserves the intention for parts that live for a long time and are changed by many.

**What it includes.** The text lies in the repository, beside the module it describes. A change in behaviour begins in the text. People may still change the code by hand, and this makes it the middle way. Checks in the pipeline connect sentences and tests. It is worthwhile for rules of the business, for interfaces and for areas with audits. Piskala considers it the best level for most systems in production. This book is more careful: it costs maintenance, and it is chosen for few parts. Section <a href="#sec-spec-code-aligned">12.4</a> shows how the agreement is secured.

**Why it is needed.** For the calculation of refunds, somebody asks each year, “Why is it like this?” The code answers what it does. Only a text can say that it was intended.

<a id="sec_12_1_4"></a>

### 12.1.4 The Text as the Only Source

**Definition.** At this level, people edit only the specification, and the code is generated from it. Its usual name is spec-as-source. It is the strict form of the method: nobody touches the code.

**Purpose.** It promises to move work completely to the level of intention.

**What it includes.** The idea is old: model-driven development attempted it with diagrams. It has lasted in narrow areas where the generator is a program with fixed rules. Piskala names two: server stubs from the description of an interface, and control software for engines from models. A language model is a different generator. It accepts imprecise language and does not produce the same code twice. Böckeler observed this even with detailed specifications. Suitable areas for it today are narrow: conversions, forms, code with complete tests. For everything else, the level is an experiment.

Whoever tries it out needs four rules. Generated files are marked and lie in their own folder. Only the generation job may write to this folder, and the pipeline compares the files with the checksums that the job recorded. The model, the instructions and the text are recorded with each version. And the checks cover what the text leaves open, because they take the place of the reader. Section 14.5.6 names them.

**Why it is needed.** If the code is not read, everything that the text leaves out is decided by the generator, anew each time. A compiler does this too, but its decisions are specified, tested and the same tomorrow.

<a id="sec_12_1_5"></a>

### 12.1.5 Which Level When

**Definition.** This choice assigns each part of a system the level that corresponds to its life span and risk.

**Purpose.** It avoids both paperwork for trifles and guesswork for important rules.

**What it includes.** No specification: small corrections, internal conversions. First: features of several days. Alongside: rules about money, contracts with others, regulated processes. As a source: generated clients and the like. The choice stands in the instructions of the repository, so that it need not be discussed for every ticket. It can change when a part becomes important.

**Why it is needed.** Teams introduce the method “for everything”, and after six weeks for nothing. A bug fix of three lines with a specification of two pages convinces everybody that specifications are nonsense.

The level is not the same as the mode of work in <a href="ch11-from-assistance-to-delegation.md#sec-three-modes">Section 11.1</a>. The mode says who holds the thread, and the level says what the text is worth afterwards. An assistant that only completes lines needs no specification at all. Delegation needs at least a good ticket. The two choices together decide which checks are necessary, as <a href="ch14-verification-first-development.md#sec_14_5_6">Section 14.5.6</a> shows.

**Example.** The checkout teams went through 30 tasks of the last quarter and asked which would have benefited from a specification. The answer was seven. Four of these had been delivered late, and three had been built twice. For the other 23, it would have been additional work. “Seven out of thirty,” said the architect. “This is not a religion. It is a tool for Tuesdays and Thursdays.”

> [!WARNING]
>
> ### Common Pitfall
>
> The specification as an afterthought. The code exists, and an agent writes a specification from it, because the process demands one. It describes precisely what the code does, including the errors, and calls them requirements. Mark such texts as “derived”, and have a person confirm each rule.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level for a part of the system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None, only a good ticket | Small, clear, reversible | No overhead; relies on tests |
> | Specification for the task | Several days of work, several participants | Better first attempt; text may expire |
> | Specification kept with the code | Money, contracts, audits | Intention is preserved; needs maintenance and checks |
> | Specification as the only source | Narrow area, fixed form, complete checks | Nobody edits the code; the checks must replace the reader |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-spec-to-plan"></a>

## 12.2 From Specification to Plan and Tasks

Between the desired behaviour and the first line of code, there are decisions. This section makes them visible. <a href="#fig-12-2">Figure 12.2</a> shows the three steps of specification, plan and tasks, each with its own question and a gate where a person approves.



<a id="fig-12-2"></a>

![Each step has its own question, and a person answers at every gate](../../assets/diagrams/rendered/ch12-spec-plan.png)

*Figure 12.2: Each step has its own question, and a person answers at every gate*



<a id="sec_12_2_1"></a>

### 12.2.1 Separate Questions

**Definition.** Specification, plan and tasks separate the questions of what, how and in which order.

**Purpose.** Each can be checked by the people who understand it.

**What it includes.** The specification is examined by the business. The plan is examined by engineers and architects. The tasks are examined by the team. Tools such as GitHub’s Spec Kit or Kiro, as labelled examples, follow this sequence and create a file for each stage. The sequence is more important than the tool. For small features, plan and tasks fit on half a page in the same file.

**Why it is needed.** If the three are mixed, the business approves the use of a queue. The engineers then discover during implementation that gift cards were forgotten. Everybody has read the text, and everybody has read the wrong part.

<a id="sec_12_2_2"></a>

### 12.2.2 The Plan Within the Architecture

**Definition.** The plan describes how the behaviour is realized with the existing structure and which decisions are necessary for it.

**Purpose.** It prevents every feature from inventing its own architecture.

**What it includes.** Affected modules and contracts. Data that are added or changed. The existing solutions that are reused, by name. Decisions with alternatives, as a decision record if they are important. Migration and release. Risks. An agent is good at drafting it, if it can read the architecture. The architect reads the plan and not the 2,000 lines afterwards. [Section 22.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch22-architecture-as-code.md#sec-decision-records) describes decision records.

**Why it is needed.** An agent without a plan solves the task where it is standing. It writes a new service for opening hours, although there is one, three folders further on. In the plan, this is one sentence. In the code, it is a pull request of two days.

<a id="sec_12_2_3"></a>

### 12.2.3 Tasks That Can Be Checked

**Definition.** Tasks divide the plan into steps, each with a result that can be checked independently.

**Purpose.** They limit the size of changes and the extent of errors.

**What it includes.** Every task names the sentences of the specification that it fulfils and the tests that prove it. The order: contracts and tests first, risky things early, conversions separately. Dependencies are marked, and what can take place in parallel is recognizable. The list is kept in the repository, so that every session knows the status. A task is finished when its check is green, and not when the agent says so.

**Why it is needed.** A list of 40 tasks looks like control. If the check is missing in each of them, it is a list of 40 claims. Seven tasks with a check are better.

<a id="sec_12_2_4"></a>

### 12.2.4 Gates with People

**Definition.** Gates are the points at which a person approves before the next stage begins.

**Purpose.** They catch errors where correcting them is cheapest.

**What it includes.** After the specification: is this the desired behaviour? After the plan: does this fit our system? After each task: is it right? The approval means that somebody has read it, therefore the texts are short. For low risk, gates are combined. A gate that has never sent anything back is examined.

**Why it is needed.** In front of a gate, text piles up faster than ever, since it is generated. People approve what they have not read, because it looks good. A text that nobody reads is more dangerous than none, since everybody believes that somebody has read it.

<a id="sec_12_2_5"></a>

### 12.2.5 Learning Backwards

**Definition.** This feedback corrects the specification when implementation shows that it was wrong or incomplete.

**Purpose.** It keeps the sequence from turning into a one-way street.

**What it includes.** Implementation always reveals something. The agent has the instruction to stop at contradictions and to name them. The change is made in the text first, then in the tests, then in the code. Small discoveries are collected and added in one go. Big ones lead back to the business. A specification that did not change at all during implementation has probably not been read.

**Why it is needed.** Critics call the method a return to the waterfall. They are right wherever nothing flows back. The difference lies not in the documents but in the time until the first correction: then months, now hours.

**Example.** For the display of delivery dates, an agent drafted a plan with eleven steps. The architect needed four minutes to read it and wrote two remarks. “The calendar service already exists” removed three steps. “Who decides on the text for delays?” led to a question to the business that had been overlooked by everybody. In the previous month, a similar feature without a plan had taken five days, two of them for removing a second calendar.

<a id="sec_12_2_6"></a>

### 12.2.6 Tools That Carry the Sequence

**Definition.** Specification tools are toolkits and development environments that guide an agent through specification, plan and tasks, and store each stage as a file.

**Purpose.** They make the sequence of this section the default path rather than a matter of discipline.

**What it includes.** Where each stage is stored and for how long; which agents and editors the tool works with; whether it suits existing code or only new projects; how much text it produces for a small change; and which level of <a href="#sec_12_1_5">Section 12.1.5</a> it supports.

<a id="tbl-12-1"></a>



Table 12.1: Market examples of tools that carry the specification sequence (December 2026)

| Tool | Kind | How the stages are kept |
|:---|:---|:---|
| <span data-product="bmad-method">BMad Method</span> | Open-source method with agent roles, installed as skills in coding tools | Briefs, specifications, architecture and tickets; a fast lane for small changes |
| <span data-product="kiro">Kiro</span> (AWS) | Agent editor and command-line agent | Requirements in a structured “shall” form, design and tasks per feature; tests derived from the requirements |
| <span data-product="openspec">OpenSpec</span> | Open-source toolkit for many coding agents | One folder per change with proposal, specifications, design and tasks; archived changes update the specifications |
| <span data-product="spec-kit">Spec Kit</span> (GitHub) | Open-source toolkit with a command-line installer | A constitution of principles, then specify, plan, tasks and implement; a branch per specification in its default flow |
| <span data-product="tessl">Tessl</span> | Framework and registry of specifications for libraries | Specifications kept as the main artifact; generated code marked as derived from them |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

The tools differ in how long the text lives. Spec Kit and Kiro mostly produce a specification for a change: it guides the work and loses value afterwards, the first level of <a href="#sec_12_1_5">Section 12.1.5</a>. OpenSpec keeps the specifications of the system and merges each finished change into them, which is closer to a specification kept alongside the code. Tessl aims furthest: it keeps specifications as the main artifact and is exploring spec-as-source, with generated code marked as derived. BMad Method sits above them and assigns the stages to agent roles such as analyst, architect and developer. Böckeler, who compared three of these tools, found that the term covers quite different practices. The choice follows the level the team has chosen, the agents it already uses and how much text it is willing to read at each gate (Section 12.2.4). A tool that produces more text than the team reads moves the problem rather than solving it.

**Why it is needed.** Teams often pick the tool first and inherit its level by accident. A team that wanted specifications kept with the code ends up with one folder per change and no current description of the system.

**Example.** The checkout teams tried two tools on the same feature, the display of pickup windows. The first produced 23 pages of specification, plan and tasks; the second produced a proposal of one page, three specification changes and nine tasks, and after the merge it updated the specification of the pickup service. The teams kept the second for rules about money and pickup, and wrote plain tickets for everything else.

> [!WARNING]
>
> ### Common Pitfall
>
> Paper as progress. A tool creates a specification, a plan, a data model, research notes and a task list, together 60 pages for a filter in a list. Böckeler reports a small bug fix that a tool turned into four user stories with 16 acceptance criteria. The amount of text must fit the task.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the number of stages for a feature.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Everything in one page | Up to two days, one engineer | Quick; mixes the questions, which is acceptable here |
> | Specification and plan separately | Several days, architecture affected | Two readings by the right people |
> | All stages with gates | Several teams, high risk | Safe but slow; justified for few projects |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-writing-specifications"></a>

## 12.3 Writing Specifications Agents Can Use

A good specification for agents is a good specification. The errors of a bad one merely appear faster. This section describes the craft.

At system level, the *AI Systems Architecture Handbook* covers requirements for behaviour, quality scenarios and limits that must hold in [Section 2.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch02-framing-the-problem-and-requirements.md#sec-functional-quality-requirements). <a href="#fig-12-3">Figure 12.3</a> shows that each rule comes with examples and values, that what is not included is named, and that open questions have an owner.



<a id="fig-12-3"></a>

![Rules need examples, and gaps need a name](../../assets/diagrams/rendered/ch12-writing-spec.png)

*Figure 12.3: Rules need examples, and gaps need a name*



<a id="sec_12_3_1"></a>

### 12.3.1 Rules in a Clear Form

**Definition.** Rules in a clear form state condition and behaviour in one sentence each.

**Purpose.** They leave little room for interpretation and can be numbered, tested and discussed.

**What it includes.** “When the order contains only items that are available in the store, the customer can choose collection on the same day.” One rule per sentence, with a number. The same words for the same things as in the domain model, see [Section 8.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch08-strategic-ddd.md#sec-ubiquitous-language). Verbs with clear meaning: must, may, must not. No “quickly”, “usually” or “if appropriate” without a number. Forms such as EARS or Given-When-Then help. They are aids and not the goal.

**Why it is needed.** “The customer is informed in good time” is agreed on by everybody. The agent chooses 24 hours. The business had thought of two, and the store of “as soon as it is on the shelf”. All three have read the same sentence.

<a id="sec_12_3_2"></a>

### 12.3.2 Examples

**Definition.** Examples show a rule with concrete values, including the limit and the exception.

**Purpose.** They are the most precise part of a specification and become tests directly.

**What it includes.** For each important rule, a small table: input, situation, result. The normal case, the value on the limit, the value beside it, the strange case. People from the business supply examples more easily than rules. The discussion about an example finds the rule nobody had mentioned. Agents follow examples more strictly than text, therefore they must be right.

<a id="tbl-12-2"></a>



Table 12.2: Examples that specify readiness for collection

| Time of order | Store closes | Available | Ready for collection |
|:---|:---|:---|:---|
| 14:00 | 20:00 | Yes | Today from 16:00 |
| 18:30 | 20:00 | Yes | Tomorrow from 10:00 |
| 18:00 | 20:00 | Yes | Today from 20:00: not possible, so tomorrow from 10:00 |



**Why it is needed.** The third line cost the retailer’s team a quarter of an hour. The rule said “two hours”. The store said, “Nobody will open the door at eight.” A rule without an example would have been approved and implemented. It would have produced customers in front of a locked door.

<a id="sec_12_3_3"></a>

### 12.3.3 Limits and What Is Not Included

**Definition.** This part names what the feature deliberately does not do and what must not change.

**Purpose.** It prevents helpful extensions and answers questions in advance.

**What it includes.** “No collection for furniture in this version.” “The existing delivery options remain unchanged.” “No new notifications.” A list of three to eight points. For agents, it also contains technical limits: no new dependency, the public interface stays the same. What is excluded for ever and what comes later are distinguished.

**Why it is needed.** Agents complete things. If a list is missing in the display of stores, they add a search and a map. A person would have thought of it as well, and would have gone home.

<a id="sec_12_3_4"></a>

### 12.3.4 Qualities and Failures

**Definition.** This part states how good the behaviour must be and what happens when something fails.

**Purpose.** It brings to light the requirements that nobody mentions, because everybody considers them self-evident.

**What it includes.** Response time, load, accessibility, languages, security, traceability, each with a number or a reference to a standard. Behaviour if the stock service does not answer, if the item is not found, if the customer does not come. At least as many sentences about the exception as about the normal case. A checklist per repository helps, since the qualities are repeated.

**Why it is needed.** The agent builds the successful path beautifully. For errors, it chooses a general message, because nothing else was said. In operation, the exceptions are the part that costs work, and they are cheap to discuss beforehand.

<a id="sec_12_3_5"></a>

### 12.3.5 Naming Gaps

**Definition.** Naming gaps means explicitly recording what is not known, not decided or assumed.

**Purpose.** It keeps silence from being filled by somebody who does not know that there is a question.

**What it includes.** A section “Open and assumed”. Every entry has an owner and a date, or an assumption with the note that it is one. The agent has the task of looking for gaps before it begins: “List ten situations that the text does not answer.” The result is often excellent. In the implementation, every assumption of its own is listed, and not hidden in a comment.

**Why it is needed.** A text cannot say what it has forgotten. A reader who asks can. People with experience in the area ask by themselves. Agents do it only when they are told, and otherwise they decide with great confidence.

**Example.** Before the implementation of vouchers, an agent was given the text and only one task: find what is missing. It supplied 24 questions. Nine were trivial and eight had already been answered elsewhere. Seven made the product owner go pale, among them “What happens if a voucher is redeemed and the order is then cancelled in part?” The seven questions took an afternoon. In the opinion of the product owner, they were the most useful thing that the tool had ever produced, and it was not code.

> [!WARNING]
>
> ### Common Pitfall
>
> The specification that describes the solution. “A table `pickup_slots` with a foreign key is created.” The business cannot check it, and the agent cannot find anything better. Write down the behaviour, and leave the table to the plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of the rules.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short sentences with numbers | Most features | Readable for all; examples must be added |
> | Tables with examples | Calculations, limits, combinations | Very precise; the reason must stand beside it |
> | Executable scenarios | Long life, many participants, audits | Text is a test; more care and tools |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-spec-code-aligned"></a>

## 12.4 Keeping Specification and Code Aligned

As soon as text and code exist side by side, they begin to drift apart. This section slows this down. <a href="#fig-12-4">Figure 12.4</a> shows the check that every rule has a test and every test a rule, which keeps text and code together.



<a id="fig-12-4"></a>

![Tests hold text and code together](../../assets/diagrams/rendered/ch12-aligned.png)

*Figure 12.4: Tests hold text and code together*



<a id="sec_12_4_1"></a>

### 12.4.1 Connecting Rules and Tests

**Definition.** This connection gives each rule a number that occurs in at least one test.

**Purpose.** It shows which statements are proved and which are only claimed.

**What it includes.** The test bears the number in its name or as a mark. A small script compares: rules without a test, tests without a rule, deleted rules. The result appears in the pull request. Not every rule can be tested automatically. For these, it is recorded how they are checked. The examples of the specification are read from the text and executed, wherever this is feasible with little effort.

**Why it is needed.** “This is in the specification” is an argument in a discussion. “This is in the specification and is checked at every build” ends it.

<a id="sec_12_4_2"></a>

### 12.4.2 Changes Begin in the Text

**Definition.** This rule demands that a change in behaviour starts with a change of the specification.

**Purpose.** It keeps the text a source and not a report.

**What it includes.** For the parts that are kept: first the sentence, then the test, then the code, in the same pull request. The reviewer reads in the same order. If only the code changes, the pipeline asks whether behaviour has changed. A label “no change in behaviour” is an answer for which somebody is responsible. For urgent corrections, the text is supplied within two days.

**Why it is needed.** Under pressure, the code is changed. The text can wait, and it waits. After three such cases, everybody knows that the text is not right, and nobody looks at it any more. A document dies from the first exception that was not made up for.

<a id="sec_12_4_3"></a>

### 12.4.3 Finding Drift

**Definition.** Drift is a difference between the text and the actual behaviour that nobody decided on.

**Purpose.** Finding it early keeps the correction small.

**What it includes.** A regular job compares text and code with the help of a model and reports suspicions, with the place in both. It is right in some cases and wrong in others, therefore a person decides. Each quarter, an owner reads through the texts of their area. Questions from support are a good sign: if the text would have answered them wrongly, it has drifted.

**Why it is needed.** Drift has no date. Nobody makes a mistake, and still text and code are different after a year. The question of which of the two is right can then only be answered by the business, and there, people have changed.

<a id="sec_12_4_4"></a>

### 12.4.4 One Place per Statement

**Definition.** This rule keeps every statement in exactly one document, and others refer to it.

**Purpose.** It prevents contradictions between texts.

**What it includes.** Rules of the business stand in the specification, and architectural decisions in their records. Ways of working stand in the instructions of the repository, and contracts in their schema. Overlaps are replaced by references. Agents receive the relevant excerpt. Old specifications of tasks that were not kept are removed from the folder that agents read, because they do not know which text is valid.

**Why it is needed.** In the folder `specs` there are 60 files from two years. Each describes a state that was once planned. An agent finds the best match for “collection” and follows it. It is from the first attempt, which was abandoned.

<a id="sec_12_4_5"></a>

### 12.4.5 Reading and Reviewing

**Definition.** The review of a specification checks whether it is right, complete and understandable.

**Purpose.** It is the cheapest point in the whole process at which errors can be found.

**What it includes.** Readers from the business, from engineering, and one who does not know the subject. Reading aloud finds ambiguities. The third example is calculated by hand. Questions: what would a very literal person build? What would an ill-meaning one do with it? The review has a time limit, and the text a limit of pages. An agent checks beforehand for contradictions and undefined terms.

**Why it is needed.** Reviewing text is unpractised. Engineers correct commas and say “looks good”. With code, everybody knows what to look for. With a specification, a list of five questions makes the difference.

**Example.** The script of the ordering team that compared rules and tests found 14 rules without a test in the first run. Eleven were quickly supplied. For three, nobody could write a test, and this was the interesting result. One of them read: “The system behaves sensibly in the event of a partial delivery.” It had been in the document for a year and had been approved by four people. The conversation about what “sensibly” meant took an hour and produced five rules.

> [!WARNING]
>
> ### Common Pitfall
>
> Synchronizing by machine in both directions. A tool changes the text when the code changes, so that both always agree. They now agree on every error as well. The value of a specification lies in the fact that it can contradict the code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how drift is found.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules linked with tests | Parts that are kept | Reliable for what is testable; effort at the start |
> | Regular comparison by a model | Many texts, little time | Finds suspicions; needs people for the decision |
> | Reading by the owner each quarter | Few important texts | Thorough; depends on discipline |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-limits-of-method"></a>

## 12.5 Limits of the Method

Every method has areas in which it does harm. This section names them, so that it survives where it helps. <a href="#fig-12-5">Figure 12.5</a> shows the two questions that decide between a specification, a prototype first, or a ticket with tests.



<a id="fig-12-5"></a>

![The method pays where misunderstanding is expensive](../../assets/diagrams/rendered/ch12-limits.png)

*Figure 12.5: The method pays where misunderstanding is expensive*



<a id="sec_12_5_1"></a>

### 12.5.1 Unknown Goals

**Definition.** This limit concerns projects whose desired behaviour can only be found by trying it out.

**Purpose.** Recognizing it prevents precise descriptions of the wrong thing.

**What it includes.** New ways of operating something, products without a model, questions of taste. Here, seeing comes before writing. A prototype supplies the answer, and the specification describes what was learned. It would be wrong to write 20 pages about a display nobody has seen. Even with known goals, a part usually remains unknown, and it is built first.

**Why it is needed.** A specification gives confidence, also to a wrong idea. The more complete it is, the harder it is to say, “I think that nobody needs this.”

<a id="sec_12_5_2"></a>

### 12.5.2 Effort and Benefit

**Definition.** This consideration compares the time for writing and maintaining with the avoided errors.

**Purpose.** It keeps the method in an appropriate place.

**What it includes.** Writing costs an engineer and a specialist some hours. The benefit arises from fewer repetitions, quicker reviews and preserved intention. It is large with several participants and small with one who knows everything. Teams measure it with a simple comparison: how often did features come back for the same reason, with and without? If there is no difference, the text was superfluous or bad.

**Why it is needed.** The effort is visible and the benefit is not, because nobody sees the misunderstanding that did not occur. This leads to abandoning it too early. The opposite leads to keeping it because it is a method. Counting for one quarter helps against both.

<a id="sec_12_5_3"></a>

### 12.5.3 Precision and Language

**Definition.** This limit arises because natural language remains ambiguous, however carefully it is written.

**Purpose.** It explains why a specification does not replace tests and code.

**What it includes.** Each addition brings new words with new ambiguities. At some point, a text that is precise enough is as long as the program and harder to check. Before this, one changes to the more precise form: examples, tables, schemas, tests. Brooks wrote in 1986 about the hard part of building software. It is the specification, design and testing of the conceptual construct and not the labour of representing it. Agents take over the labour. The hard part has remained where it was.

**Why it is needed.** “If only the specification were complete enough, the rest would happen by itself.” The complete specification exists. It is called source code.

<a id="sec_12_5_4"></a>

### 12.5.4 False Certainty

**Definition.** False certainty arises when the existence of a text is taken for its fulfilment.

**Purpose.** Naming it keeps attention on the result.

**What it includes.** An agent that has a specification follows it mostly and not always. It leaves out a rule, interprets one, or builds something again that already exists. Böckeler observed exactly this and spoke of a false sense of control. The remedies are the same as without a specification: tests, small steps, review. The text makes checking easier, because it says what one should look for.

**Why it is needed.** The more thorough the preparation, the smaller the inclination to check afterwards. “It was all in there.” This is what the report on the closing case of this chapter begins with.

<a id="sec_12_5_5"></a>

### 12.5.5 Introduction in a Team

**Definition.** This is the gradual adoption of the method with observation of its effect.

**Purpose.** It lets a team find the extent that fits it.

**What it includes.** Begin with one feature that suits it and with volunteers. A template of one page, no tool. After three features, look back: what helped, what was not read? Then decide on a tool, if at all. Two or three written examples in the repository teach more than a training course. The product owner is part of it from the first day, since half of the work lies there.

**Why it is needed.** A tool brings its own process, with folders, stages and terms. Whoever begins with it learns the tool and believes that it is the method. When it is replaced after a year, nothing remains.

**Example.** A team working on delivery had used a tool for all tasks since the summer. The architect asked them to show the last ten folders. The team had read four of them completely. For three, there were contradictions with the code. For the remaining three, nobody could remember having opened them. The team kept the method for features with other teams and wrote ordinary tickets for the rest. The number of texts fell to a fifth, and all of them were read.

> [!WARNING]
>
> ### Common Pitfall
>
> The method as a measure against distrust. After a failed project, everything must be specified and approved. The texts grow, because everybody protects themselves in them. The next project fails with better documentation. Write for the person who has to build it and not for the one who might ask later.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a feature is specified.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yes, before the work | Several participants, clear goal, expensive errors | Agreement before building |
> | Prototype first, then specify | Goal is unclear | Learning before writing; two steps |
> | No, ticket and tests are enough | Small, familiar, reversible | Quick; intention lives in tests |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-specifying-click-collect"></a>

## 12.6 Worked Example — Specifying Click and Collect Changes

**Context and constraints.** Customers can order online and collect in one of 220 stores. This was to become possible on the same day, within two hours. The ordering, fulfilment and storefront teams were involved, together with the store organization. A first attempt a year earlier had failed: three teams had built three interpretations of “available”. The feature was to be ready in eight weeks. Agents were to do most of the implementation.

**Alternatives considered.** Three approaches were compared.

<a id="tbl-12-3"></a>



Table 12.3: Approaches compared to specify the click and collect changes

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Tickets per team, coordination in meetings | Familiar | Rejected: this was the way that had failed |
| Complete specification with all technical details | Everything decided | Rejected: 40 pages in the draft, read by nobody |
| Four pages on behaviour, plan per team, 17 tasks | Readable, common basis | Chosen |



**Outcome.** The specification contained 22 rules, three tables with examples, a list of what was not included and nine open questions. Seven of these were answered within a week. It was written by the product owner and two engineers, and a store manager read it aloud. The plans of the three teams were half a page each. The 17 tasks were connected with rules and tests.

<a id="tbl-12-4"></a>



Table 12.4: Parts of the click and collect specification

| Part | Example |
|:---|:---|
| Rule 4 | When the order is placed more than two hours before closing time, collection is possible today |
| Example | Ordered 18:00, closing 20:00: tomorrow from 10:00 |
| Not included | Furniture, chilled food, payment in the store |
| Quality | Availability shown in under 300 ms for 95% of requests |
| Open | Who pays if the item is missing on the shelf? Owner: store organization |



<a href="#fig-12-6">Figure 12.6</a> shows that the unmentioned regional holidays were filled by the assumption “no entry means regular hours”, which led to 190 orders for 23 closed stores.



<a id="fig-12-6"></a>

![The gap in the text was filled with a sensible-looking assumption](../../assets/diagrams/rendered/ch12-silence.png)

*Figure 12.6: The gap in the text was filled with a sensible-looking assumption*



**Costs and measures.** The feature was ready after seven and a half weeks. Of the 17 tasks, 13 were accepted at the first attempt. No team had to rebuild its part because of another one, unlike the year before. In the first three months, 118,000 orders were collected on the same day, 97% of them within the promised time. The specification had cost about nine days of work.

**Failure scenario.** In the seventh week of operation, a customer in the north-east was standing in front of a closed store. On her phone was a message: “Your order is ready for collection today from 14:00.” It was a local holiday, which applied in one region and not in the others. She was not alone. In 23 stores, 190 orders had been accepted for this day.

Rule 9 in the specification read: “The opening hours are taken from the store service.” This was correct. The store service knew regular hours and national holidays. For regional ones, it supplied nothing, neither closed nor open. For this case, the agent had to do something. It had written: `# no special entry: assume regular hours`. The code was clean and tested. The comment was honest. It stood in line 88 of a file that nobody had read closely, because the task was “all in the specification”.

The store manager who had read the text aloud was asked afterwards why he had not noticed. “I did not hear anything wrong,” he said. “One does not hear what is missing.” Everybody had checked the 22 rules. Nobody had asked for the 23rd.

The team did not make the specification longer. It could not have contained every gap, and a text with 80 rules would have been read by nobody. It changed the treatment of silence. Agents now keep a list of their assumptions, in the pull request and not in the code. “The text does not say what applies when there is no entry. I have assumed regular hours.” A person approves each one or passes the question on. In the next feature, the list had eleven entries. Eight were harmless, and three went to the business. In addition, the draft of each specification is given to an agent with the question of what is missing, before anybody approves it. When the team did this with the old text as a test, “regional holidays” was in fourth place.

The missing entry in the store service was supplied within a day. The stores had always known when they were closed. Somebody would only have had to ask.

> [!NOTE]
>
> ### Review Checklist — Specification-Driven Development
>
> - □ The level of the specification is chosen per part and written down.
> - □ The text can be read in 15 minutes and was read by the business.
> - □ Rules are numbered and state condition and behaviour.
> - □ Important rules have examples with values, including limits.
> - □ A list says what is not included.
> - □ Failures and qualities are described, not only the normal case.
> - □ Open questions and assumptions have an owner.
> - □ An agent was asked what is missing before the approval.
> - □ Assumptions made during the implementation are listed and approved.
> - □ Rules and tests refer to each other, and the pipeline checks it.

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- A specification is now an input that a tireless reader follows literally.
- It may be thrown away after the task, and it is still worthwhile.
- Where nobody touches the code, the checks must do the work of the reader.
- Examples are the most precise and the most readable part.
- What the text does not say is decided by whoever builds it.
- The value of a specification lies in its ability to contradict the code.
- Use the method where misunderstanding is expensive and the goal is known.
- Nobody hears what is missing, so ask for it explicitly.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  What distinguishes the three levels of specification (<a href="#sec-specification-as-source">Section 12.1</a>)?
2.  Which question belongs to which stage (<a href="#sec-spec-to-plan">Section 12.2</a>)?
3.  Why does a list of what is not included matter for agents (<a href="#sec-writing-specifications">Section 12.3</a>)?
4.  Why must text and code not be synchronized automatically in both directions (<a href="#sec-spec-code-aligned">Section 12.4</a>)?
5.  How could the gap on regional holidays have been found (<a href="#sec-specifying-click-collect">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Piskala, D. B. “Spec-Driven Development: From Code to Contract in the Age of AI Coding Assistants”. arXiv 2602.00180, 2026.
- Böckeler, B. “Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl”. martinfowler.com,
  2025. 
- GitHub. “Spec-driven development with AI: Get started with a new open source toolkit”. 2025.
- Thoughtworks. *Technology Radar*, Volume 34. April 2026.
- Adzic, G. *Specification by Example*. Manning, 2011.
- Brooks, F. P. “No Silver Bullet: Essence and Accidents of Software Engineering”. 1986. Reprinted in *The Mythical Man-Month*, anniversary ed. Addison-Wesley, 1995.
- Mavin, A. et al. “Easy Approach to Requirements Syntax (EARS)”. *IEEE International Requirements Engineering Conference*, 2009.
- Wiegers, K. and Beatty, J. *Software Requirements*, 3rd ed. Microsoft Press, 2013.
- Parnas, D. L. and Clements, P. C. “A Rational Design Process: How and Why to Fake It”. *IEEE Transactions on Software Engineering*, 1986.

<!-- /library -->

---

← [11. From Assistance to Delegation](ch11-from-assistance-to-delegation.md) · [Contents](../../README.md) · [13. Context Engineering for Codebases](ch13-context-engineering-for-codebases.md) →
