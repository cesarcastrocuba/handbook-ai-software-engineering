← [3. What the Evidence Says](ch03-what-the-evidence-says.md) · [Contents](../../README.md) · [5. Model-Backed Components and Boundaries](ch05-model-backed-components-and-boundaries.md) →

<a id="sec-engineering-ai-stance"></a>

# 4. Principles and an Engineering AI Stance

May I paste this log into the assistant? Must I say that an agent wrote this? Who signs for the change? Engineers ask such questions every day, usually silently, and each of them finds their own answer. In a team of eight, eight policies are in force at the same time. The enterprise has a policy too. It has eleven pages, speaks of “responsible innovation” and does not mention logs. Between the policy of the enterprise and the daily work, something is missing: a short, clear stance of the engineering organization. This chapter develops it. It begins with a few principles, turns them into sentences that decide cases, and clarifies accountability, data, licences and confidentiality. It then asks what should not be delegated at all. The closing case shows a good stance with one rule that looked particularly strict. It protected a folder.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Engineers ask what they may do with AI tools, or have stopped asking.
> - The enterprise’s policy exists and does not answer questions of daily work.
> - Teams handle generated code, data and tools in contradictory ways.
> - You must explain to customers or auditors how code is created.
> - A decision is needed on which work people keep in their own hands.

> [!TIP]
>
> ### Key Takeaway
>
> A stance is short, decides real cases and names the person who answers. It says what is allowed as clearly as what is forbidden. Rules that matter are built into the environment, and the rest is explained well enough for an engineer to decide the next case alone.

<a id="sec-principles-ai-engineering"></a>

## 4.1 Principles for AI in Engineering

Principles guide when no rule fits. This section proposes five and shows how they are used.

At enterprise level, the *Enterprise AI Governance Handbook* covers principles and strategic guardrails for AI in the enterprise in [Section 2.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch02-ai-strategy-and-ambition.md#sec-ai-principles-guardrails). <a href="#fig-4-1">Figure 4.1</a> shows that five principles decide new cases, that a repeated case becomes a rule, and that a rule that matters is built into the environment.



<a id="fig-4-1"></a>

![Few principles decide the cases that no rule foresaw](../../assets/diagrams/rendered/ch04-principles.png)

*Figure 4.1: Few principles decide the cases that no rule foresaw*



<a id="sec_4_1_1"></a>

### 4.1.1 People Answer

**Definition.** This principle states that every result with an effect has a person who answers for it.

**Purpose.** It keeps responsibility with somebody who can bear it.

**What it includes.** The person who submits a change can explain it. The person who starts an agent answers for its actions, including those at night. The owner of a component answers for the behaviour of the model in it. Naming a tool is information and never an excuse. The principle also protects: whoever answers may say no, even if the agent has already finished the work.

**Why it is needed.** If responsibility is not assigned, it is found after an incident. It then usually falls on the person who touched the change last, or on the one who is absent. Both are unfair, and both teach people to touch as little as possible.

<a id="sec_4_1_2"></a>

### 4.1.2 Evidence Before Confidence

**Definition.** This principle demands that trust in a result rests on a check and not on the impression it makes.

**Purpose.** It compensates for the persuasive form of generated work.

**What it includes.** Tests from the specification, measured rates, sources that were opened. The effort of checking follows the possible damage. “It looks good” is the beginning of a review. Statements by a model about its own work, such as “all tests pass”, are claims. They are checked by looking at the test run. The principle applies to people as well, and few enjoy that.

**Why it is needed.** Generated texts and programs are well written. In the past, good form was a sign of care, because careful people produced it. This sign has lost its meaning. A team must consciously replace it by another one.

<a id="sec_4_1_3"></a>

### 4.1.3 Smallest Sufficient Means

**Definition.** This principle prefers the simplest solution that fulfils the purpose, with or without AI.

**Purpose.** It avoids models where a rule is enough, and agents where a script is enough.

**What it includes.** The order: ordinary code, a model with fixed steps, an agent. In development: a search and replace, a tool for refactoring, an agent. Fewer rights, less data, less context. A smaller model if it fulfils the threshold. The more powerful means must justify itself and not the simpler one. Simple means are cheaper, more predictable and still understood in five years.

**Why it is needed.** An agent converts date formats in 200 files. It costs 14 euros, takes 40 minutes and overlooks three. A regular expression costs nothing, takes a second and overlooks the same three. With the expression, one knows why.

<a id="sec_4_1_4"></a>

### 4.1.4 Reversible Steps

**Definition.** This principle demands that steps with assistance of AI can be undone, or are checked by a person beforehand.

**Purpose.** It allows speed where errors are cheap and demands care where they are not.

**What it includes.** Work in branches and protected environments. Small changes. Flags instead of big releases. Migration of data with a way back. Commands that delete, send or pay need a confirmation by a person or a limit outside the agent. The question before each task: if this goes wrong, how do we get back, and how long does that take?

**Why it is needed.** The best protection against errors is not to prevent them all. It is to make them harmless. A team with a way back within five minutes can grant freedoms that would be reckless elsewhere. Its courage comes from its infrastructure.

<a id="sec_4_1_5"></a>

### 4.1.5 Openness About Use

**Definition.** This principle demands that the use of AI is visible where it matters to others.

**Purpose.** It enables reviews, learning and trust.

**What it includes.** A note in the pull request if an agent wrote a substantial part, with the task and the checks. Marking of automatic contributors. Honest answers to customers and auditors. No obligation to report every completed line, since this would only produce noise. Openness also applies to failures: a shared list of what did not work is more useful than ten success stories. [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) describes traces in the delivery chain.

**Why it is needed.** If use must be hidden, people learn it alone, make the same errors and warn nobody. Where a colleague may say “the agent wrote this and I do not fully understand line 40”, the error is found in the review and not at night.

**Example.** An engineer in the fulfilment team wanted an agent to clean up old labels in the storage. No rule existed. They went through the principles. Who answers? They do. Evidence? A list of files before deletion. Smallest means? A script would be enough, written by the agent. Way back? The storage keeps versions for 30 days. Openness? A ticket. The work was done in an hour, without asking anybody. This was exactly what the principles were for.

> [!WARNING]
>
> ### Common Pitfall
>
> Principles that nobody could reject. “We use AI responsibly, transparently and for the benefit of people.” No engineer has ever decided a case with it. A principle is useful if a reasonable team could have chosen the opposite, and if it costs something now and then.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how new questions about the use of AI are answered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By the engineer, on the basis of principles | Experienced people, reversible consequences | Fast; differences are accepted |
> | By a small group within two days | Data, rights or external effects involved | Consistent; must really answer in time |
> | By a central office | Legal questions, contracts | Safe; slow, should remain rare |

<a id="sec-clear-ai-stance"></a>

## 4.2 A Clear AI Stance

DORA’s research names a clear and communicated stance on AI as one of the capabilities that go with greater benefit. This section shows what makes a stance clear.

At enterprise level, the *Enterprise AI Governance Handbook* covers acceptable use, data classes and the fast path against shadow AI in [Section 14.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-acceptable-use-shadow-ai). <a href="#fig-4-2">Figure 4.2</a> shows the path from the enterprise policy to daily work through one page of stance, the environment and the repository’s own instructions.



<a id="fig-4-2"></a>

![From the policy of the enterprise to the next keystroke](../../assets/diagrams/rendered/ch04-stance.png)

*Figure 4.2: From the policy of the enterprise to the next keystroke*



<a id="sec_4_2_1"></a>

### 4.2.1 What a Stance Contains

**Definition.** An engineering stance is a short text that states how an organization works with AI in development and why.

**Purpose.** It replaces silence and guessing by shared expectations.

**What it includes.** Purpose: what do we hope for, and what do we not want? Approved tools and how to get them. Data that may and may not be entered. Expectations of generated work. Parts that people write themselves. What must be disclosed. Whom to ask, with a promise about the time for an answer. A date and an owner. One page is enough. Details stand where they are needed: in templates, in the repository and in the environment.

**Why it is needed.** Silence is a stance too. Careful people read it as a prohibition and do without the benefit. Bold ones read it as permission and do without the protection. The enterprise receives the worst from both groups, and learns about neither.

<a id="sec_4_2_2"></a>

### 4.2.2 Allowed as Clearly as Forbidden

**Definition.** Clarity in both directions means that a stance names permitted uses as precisely as prohibited ones.

**Purpose.** It gives people the safety to use the tools.

**What it includes.** Concrete sentences with examples. “You may paste public and internal source code into the approved tool.” “You may let agents open pull requests, and you may not let them merge.” “You may use the time you save for refactoring without asking.” A list with three columns is easier to read than paragraphs. Where the answer depends on circumstances, the circumstance is named.

<a id="tbl-4-1"></a>



Table 4.1: What the stance allows, allows with a condition and forbids

| Yes | Only with a condition | No |
|:---|:---|:---|
| Source code in the approved tool | Production logs: after cleaning | Customer data in any prompt |
| Agents in the prepared environment | Agents on own machine: without credentials | Agents with access to production |
| Generated tests | For business rules: cases by people | Merging without a responsible person |
| Drafts of documents and decisions | Statements with numbers: with source | Unapproved tools with internal code |



**Why it is needed.** Policies consist mostly of prohibitions, because these are easy to write. An engineer who finds nothing about their case assumes the worst. The uncertainty costs more than some of the errors that were to be prevented.

<a id="sec_4_2_3"></a>

### 4.2.3 Reasons

**Definition.** Reasons explain which danger or benefit stands behind a rule.

**Purpose.** They make it possible to apply the rule to new cases and to change it when its reason disappears.

**What it includes.** One sentence per rule. “No production credentials, because an agent executes commands that it finds in files.” “Business rules from people, because a model implements what is customary.” With the reason, an engineer recognizes that the same applies to a configuration file. If a reason no longer holds, for instance because the environment now prevents the danger, the rule is removed. Rules without a reason are never removed.

**Why it is needed.** A rule without a reason is followed as long as somebody is watching. With a reason, it is followed by people who agree and challenged by people who know better. Both are what one wants from engineers.

<a id="sec_4_2_4"></a>

### 4.2.4 From Text to Environment

**Definition.** This step builds the important rules into tools, rights and pipelines.

**Purpose.** It makes the correct behaviour the simplest one and relieves memory.

**What it includes.** Approved tools are installed, and others are blocked. The environment of the agent contains no credentials for production. A filter recognizes customer data before it is sent. The pull request template asks for the responsible person. The pipeline rejects changes above a certain size. For each rule in the text, there is the question: can the environment do this? What remains in the text is judgement.

**Why it is needed.** A stance with 20 rules demands that people think of 20 things while they are thinking about something else. Under time pressure, three remain. If the environment takes over fifteen, attention is sufficient for the remaining five.

<a id="sec_4_2_5"></a>

### 4.2.5 Keeping It Alive

**Definition.** Maintenance adapts the stance to new cases, tools and experience.

**Purpose.** It keeps the text true and therefore respected.

**What it includes.** An owner, usually the architect or head of engineering. Changes by pull request, open to all engineers. A review each quarter, and one hour with new cases from daily life. A history of changes with reasons. Numbers: how often was a question asked, how long did the answer take, how often was an exception needed? After an incident, the first question is what the stance had said about it.

**Why it is needed.** A text from last spring forbids agents that can execute commands. By now, everybody uses them. The rule is broken daily, and with it the others lose their force. One sentence that is out of date costs the whole page its authority.

**Example.** The first draft of the retailer’s stance had four pages and 31 rules. The architect tested it with 20 real questions from the chat of the past month. It answered six. The second draft was written backwards, from the questions to the rules. It had one page and answered 17. The remaining three went to the legal department and came back with one sentence each. Nobody missed the other three pages.

> [!WARNING]
>
> ### Common Pitfall
>
> A stance as protection for its authors. The text says that “employees are responsible for compliance with all applicable regulations”. It decides nothing, and after an incident it proves that somebody else was to blame. Engineers recognize this in the first paragraph and stop reading.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strict the stance is at the beginning.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open, with few clear limits | Good environment, experienced teams | Fast learning; some errors are accepted |
> | Limited to certain tasks and repositories | Checks are still missing | Controlled; must be extended on fixed dates |
> | Prohibited for certain areas | Law, contract or safety demands it | Clear; pushes use into the dark if unexplained |

<a id="sec-accountability-generated-work"></a>

## 4.3 Accountability for Generated Work

“Who is responsible?” seems to be a simple question. This section shows where it becomes complicated.

At enterprise level, the *Enterprise AI Governance Handbook* covers mandate and accountability for AI at the governing body in [Section 9.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch09-ai-governance-operating-model.md#sec-mandate-accountability). <a href="#fig-4-3">Figure 4.3</a> shows the three questions a person must answer before merging, and that a change without answers goes back smaller or explained.



<a id="fig-4-3"></a>

![Three questions a person answers before a change is merged](../../assets/diagrams/rendered/ch04-accountability.png)

*Figure 4.3: Three questions a person answers before a change is merged*



<a id="sec_4_3_1"></a>

### 4.3.1 Author, Reviewer and Owner

**Definition.** The three roles separate who submits a change, who checks it and who lives with the component afterwards.

**Purpose.** The separation ensures that each task is performed by somebody who is aware of it.

**What it includes.** The author defined the task and accepted the result, also when an agent wrote the code. The reviewer has not been involved and examines whether the change is right. The owner is the team that operates the component and decides on its direction. An agent can support each role and hold none. If a person lets an agent write and another agent review, one person has done everything. They need a second person.

**Why it is needed.** With agents, the author often knows as little of the code as the reviewer. Each relies on the other. The classic four eyes have looked at the change, and none of them has read it. The roles must therefore be stated anew, although they are old.

<a id="sec_4_3_2"></a>

### 4.3.2 Understanding as a Condition

**Definition.** The condition of understanding demands that the author can explain a change without the help of the tool.

**Purpose.** It prevents code from entering the system that nobody understands.

**What it includes.** Explaining means: purpose, way of working, alternatives, behaviour in the event of an error. Not every line, and certainly the surprising ones. The depth follows the risk. A script for one evening needs less than a payment. A reviewer may ask at any time, “explain this to me”. If the answer is “I would have to ask the agent”, the change is not ready. [Section 17.3 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch17-code-quality.md#sec-code-review) describes code review as a practice.

**Why it is needed.** Code that nobody understood on the day it was created will not be better understood later. The first person who really has to understand it is the one on call. They have an incident, no context and a clock that is running.

<a id="sec_4_3_3"></a>

### 4.3.3 Actions of Agents

**Definition.** This accountability concerns what agents do beyond code: commands, tickets, messages, changes in systems.

**Purpose.** It prevents gaps for actions that nobody ordered explicitly.

**What it includes.** The person who starts an agent answers for what it does within its rights. The person who grants rights answers for their extent. Recurring agents have an owner, a purpose and an end date. Their actions run under their own identity and are recorded. For actions towards the outside, such as comments in other projects, the same courtesy applies as for people. <a href="ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">Chapter 19</a> describes identities and rights.

**Why it is needed.** An agent opened 40 tickets in an open-source project, politely worded and mostly wrong. The volunteers there needed a weekend. The enterprise first heard of it through an angry post with its name in the title. Nobody had wanted this, and somebody had started it.

<a id="sec_4_3_4"></a>

### 4.3.4 Errors and Consequences

**Definition.** This rule describes how the organization reacts when generated work causes damage.

**Purpose.** It keeps people willing to report errors early.

**What it includes.** A review without blame, which asks about conditions: size of the change, time pressure, missing test, unclear rule. The person who answers explains and is not punished for an honest mistake. Concealment and deliberate circumvention are treated differently. The result is a change in the environment and rarely an appeal. “Pay more attention” is not a measure.

**Why it is needed.** If the first incident ends with a reprimand, the second one will not be reported. Teams then learn of errors from customers. The rule that people answer needs the promise that answering is not dangerous.

<a id="sec_4_3_5"></a>

### 4.3.5 Law and Contracts

**Definition.** Legal accountability concerns duties towards customers, authorities and partners that do not disappear when tools are used.

**Purpose.** It shows engineers where they must involve others.

**What it includes.** The producer is liable for software, whatever wrote it. The EU’s new product liability directive explicitly covers software and applies to products placed on the market after 9 December 2026. For products with digital elements, the Cyber Resilience Act demands care for security over the period of support. Its main duties apply from 11 December 2027, and duties to report since 11 September 2026. Contracts with customers may prohibit or limit AI tools. The use of a coding assistant is usually not high-risk under the <span data-source="eu-regulation-2024-1689">AI Act</span>, and evaluating developers with AI can be. The *Enterprise AI Governance Handbook* treats these rules in [Section 11.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector) and [Section 14.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch14-responsible-ai-policies-and-controls.md#sec-acceptable-use-shadow-ai).

**Why it is needed.** “The model did it” is not a defence in any of these texts. For engineers, one consequence matters most: records. Who decided on what basis, and what was checked? Whoever can show this has fulfilled the largest part.

**Example.** A pull request in the payment team contained 220 lines and a perfect description. The reviewer asked why the function made exactly three attempts. The author did not know. The agent had chosen the number. They looked at it together. The payment provider blocks a card after four failed attempts within a minute, and the calling service already tried twice. Six attempts would have been made. The question had taken ten seconds.

> [!WARNING]
>
> ### Common Pitfall
>
> Signing without reading. A field “I have understood this change” is introduced, and everybody ticks it. After two weeks, it means nothing. Ask one concrete question instead that has a different answer for each change, such as “What breaks if this is wrong?”

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what is demanded of the author of a generated change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Explanation on request | Low risk, small changes | Little effort; depends on questions |
> | Short written answer to one question | Normal case | Shows understanding; one minute per change |
> | Presentation to a second engineer | Payment, security, data migration | Deep; reserved for important changes |

<a id="sec-data-licences-confidentiality"></a>

## 4.4 Data, Licences and Confidentiality

Whoever works with a model sends something away and takes something in. This section covers both directions.

At enterprise level, the *Enterprise AI Governance Handbook* covers liability, consumer, employment and sector rules in [Section 11.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-liability-consumer-sector). <a href="#fig-4-4">Figure 4.4</a> shows that classes and a filter decide what leaves for an approved tool, and that what comes back is checked for licences, packages and origin.



<a id="fig-4-4"></a>

![What leaves the building and what comes in](../../assets/diagrams/rendered/ch04-data-flow.png)

*Figure 4.4: What leaves the building and what comes in*



<a id="sec_4_4_1"></a>

### 4.4.1 Classes of Input

**Definition.** Classes of input determine which information may be entered into which tools.

**Purpose.** They answer the most frequent question of daily work without an inquiry.

**What it includes.** Few classes with examples from engineering. Public: documentation, open source. Internal: most source code. Sensitive: algorithms for fraud detection, unpatched weaknesses, prices before publication. Prohibited: credentials, customer data, data of colleagues. Each class has a list of permitted tools. The class of a repository is visible in its description. Logs, database extracts and screenshots deserve special attention, because they carry personal data without looking like it.

**Why it is needed.** Nobody pastes a customer table into an assistant. They paste an error message of 200 lines. In line 143 stands an e-mail address, and in line 144 the order. The person was thinking of the error and not of the data.

<a id="sec_4_4_2"></a>

### 4.4.2 Contract and Settings

**Definition.** Contract and settings regulate what the supplier may do with the input.

**Purpose.** They are the difference between an approved tool and the same tool on a private account.

**What it includes.** No use for training. Period of storage and place of processing. Subcontractors. Access by employees of the supplier. Rights to the output. Protection against claims concerning copyright. Settings that must be made, such as switching off the sharing of conversations. The same product exists with different conditions for private people and enterprises. Engineers do not read contracts, so the approved tool must be easy to reach.

**Why it is needed.** “But it is the same model.” It is, and the contract is a different one. On the private account, the source code may be used for improvement. The person saved three minutes for the request of a licence, and nobody can take the text back.

<a id="sec_4_4_3"></a>

### 4.4.3 Licences of the Output

**Definition.** This risk consists of generated code resembling protected code whose licence creates obligations.

**Purpose.** Knowing it allows sensible precautions without paralysis.

**What it includes.** Short, common patterns are rarely a problem. Longer passages that match public code verbatim can be. Several tools offer a filter or an indication of the source. Scanners for licences examine new files. Requests such as “write it as in project X” are avoided. The legal position is developing, with proceedings in several countries. The view of the enterprise’s legal department applies, and engineers need its short form: what do we check, and from what length?

**Why it is needed.** The question usually comes at the worst moment: during the sale of a company or in a tender. “Can you confirm that your product contains no code under licence Y?” A scanner that has been running for two years answers this in an hour.

<a id="sec_4_4_4"></a>

### 4.4.4 Protection of Own Knowledge

**Definition.** This protection concerns knowledge that distinguishes the enterprise and should not reach others.

**Purpose.** It directs caution to the few things that are really worth protecting.

**What it includes.** Most source code of a retailer is not a secret. It connects systems and would be of little use to others. Worth protecting are rules against fraud, conditions of suppliers, weaknesses that are not yet repaired, plans. These are few places, and they can be named. There, stricter rules apply: other tools, self-hosted models or none. Everything else is treated as normal, so that attention is available for what matters.

**Why it is needed.** If everything is strictly confidential, nothing is. Engineers then paste the harmless and the dangerous with the same uneasy feeling. A list of five repositories that are really sensitive has more effect than a stamp on 150.

<a id="sec_4_4_5"></a>

### 4.4.5 Copyright and Marking

**Definition.** This subject concerns whether generated code is protected and how its origin is recorded.

**Purpose.** It clarifies what can be claimed and what must be proved.

**What it includes.** In many countries, copyright requires a human creation. Purely generated parts may not be protected. For most enterprise software, this has little practical weight, as it is not sold as a work. For products and libraries, it does. A record helps: which parts arose with substantial assistance, and what did people contribute? A line in the commit is enough. Contributions to open-source projects follow their rules, and these range from welcome to forbidden.

**Why it is needed.** An engineer contributed a repair to a library that the retailer uses daily. The project rejected it, because it does not accept generated contributions. The engineer had not known this and had not mentioned it. One look at the rules of the project would have saved both sides an unpleasant exchange.

**Example.** The platform team placed a filter between the assistants and the network. It recognizes credentials, e-mail addresses, telephone and card numbers and replaces them before sending. In the first month, it replaced 2,140 items. The team published the number, without names. Most came from three sources: logs of one service, test data with real addresses and a configuration file. All three were cleaned at the source. In the sixth month, there were 90. The filter had shown where the real problem was.

> [!WARNING]
>
> ### Common Pitfall
>
> Trust in the word “enterprise”. A tool has an enterprise plan, therefore everything may be entered. The plan regulates what the supplier does. It does not regulate whether customers have agreed, whether the region fits, or who in your own organization can read the shared conversations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the protection for highly sensitive repositories.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Same tools with additional filter | Sensitive parts can be recognized | Simple; depends on the filter |
> | Self-hosted model | Strict requirements, enough volume | Full control; weaker models, more effort |
> | No AI tools in this place | Few, stable, critical components | Safe; people there need an explanation and time |

<a id="sec-what-not-to-delegate"></a>

## 4.5 What Not to Delegate

The most interesting part of a stance is the list of things that people keep. This section offers criteria for it. <a href="#fig-4-5">Figure 4.5</a> shows the three reasons to keep work with people, judgement, learning and irreversible effect, and that agents may still prepare that work.



<a id="fig-4-5"></a>

![Three reasons to keep work in human hands](../../assets/diagrams/rendered/ch04-not-delegate.png)

*Figure 4.5: Three reasons to keep work in human hands*



<a id="sec_4_5_1"></a>

### 4.5.1 Decisions About Values

**Definition.** These are decisions in which interests, risks and goals are weighed against each other.

**Purpose.** Keeping them with people preserves legitimacy and responsibility.

**What it includes.** What does the product promise? Which error is worse, a refused customer or a fraud that slips through? Whom does a change disadvantage? Which debt do we accept? A model can list arguments, find contradictions and play the opponent. It has nothing to lose, and this is why it cannot decide. Thresholds for models belong here too: 94% is good enough for what, and for whom?

**Why it is needed.** Delegation happens quietly. Somebody asks for “a sensible threshold”, receives 0.8 and enters it. A decision about several thousand customers has been made. If one asks later who made it, one finds a line in a file with no author but a tool.

<a id="sec_4_5_2"></a>

### 4.5.2 Work Through Which People Learn

**Definition.** This is work whose value lies partly in the understanding that arises from doing it.

**Purpose.** Protecting it preserves the ability to judge and to intervene.

**What it includes.** The first version of a difficult core. The search for the cause of an unusual error. The first weeks in a new system. Parts of the training of young engineers. Such work is chosen deliberately, with a reason that everybody knows. It does not mean writing everything by hand. It may mean solving it by hand once and delegating the next twenty similar cases.

**Why it is needed.** Understanding is not handed over with the result. A team that has delegated the core of its pricing owns a price engine and no longer has a pricing team. This is noticed when the rules change, in about a year.

<a id="sec_4_5_3"></a>

### 4.5.3 Actions That Cannot Be Undone

**Definition.** These are actions whose consequences remain even if the error is recognized at once.

**Purpose.** A person before the step prevents damage that no way back can heal.

**What it includes.** Deleting data without a copy. Messages to customers. Payments. Publication of packages or weaknesses. Changes to rights. Agents may prepare them, with a preview, and a person triggers them. If the number is too high for people, the action is made reversible: a waiting period, a storage bin for deleted items, a limit per hour. The question is directed at the design of the system and not only at the agent.

**Why it is needed.** Attention at the decisive moment is a scarce resource. If a person confirms 200 steps a day, the one that matters is among them. Keep the list of irreversible actions short enough for each one to be noticed.

<a id="sec_4_5_4"></a>

### 4.5.4 Work Without a Check

**Definition.** This is work whose result nobody could judge.

**Purpose.** The criterion prevents a dependence on trust that nothing supports.

**What it includes.** An optimization in a field in which nobody in the team is competent. A legal text. A cryptographic procedure. A translation into a language that nobody speaks. The solution may be excellent. The team cannot know. The options: bring in competence, use a proven library, choose a simpler solution. “The agent has checked it twice” adds nothing.

**Why it is needed.** The limit of what may be delegated is the ability to judge and not the ability of the tool. As the tool becomes better, this limit does not move by itself. It moves when people learn.

<a id="sec_4_5_5"></a>

### 4.5.5 Conversations Between People

**Definition.** These are exchanges whose purpose is the relationship and the shared understanding, and not the text.

**Purpose.** Keeping them prevents teams from communicating only through documents that nobody wrote.

**What it includes.** Feedback to a colleague. Conversations with users. The discussion of a design in which people discover that they mean different things. The apology after an error. Agents may help with preparation or notes. If a generated review comment answers a generated pull request description, two people have avoided a conversation, and both think that it took place.

**Why it is needed.** Teams consist of trust, and trust arises from attention. A polite, generated praise costs nothing, and everybody notices that. It is worth less than two crooked words from a person who has really looked.

**Example.** The five teams were asked to name one piece of work each that they wanted to keep. Payment named the reconciliation with the bank. Pricing named the decision on how discounts combine, though not the code for it. Ordering named the first conversation with the contact centre before each new feature. Fulfilment named the design of labels, “because we once stood in the warehouse for it”. Cart named nothing and asked to be allowed to decide in half a year. The list was put into the stance as it was.

> [!WARNING]
>
> ### Common Pitfall
>
> The list of pride. Teams keep what they enjoy or what they are known for, and call it critical. Meanwhile, the threshold for fraud is chosen by an agent. Examine each item against the three reasons: judgement, learning, effect.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the list of non-delegated work is set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By each team, with reasons | Teams know their domain | Accepted; differs between teams |
> | Common minimum for all | Payment, security, personal data | Clear for auditors; may be too coarse |
> | Checked by the environment | Boundaries can be expressed technically | Reliable; protects only what was described exactly |

<a id="sec-retailer-engineering-ai-stance"></a>

## 4.6 Worked Example — The Retailer’s Engineering AI Stance

**Context and constraints.** After the survey of the five checkout teams, the retailer had one approved tool and eleven different instruction files. The enterprise policy left engineering to define its own rules. The head of engineering wanted one page for all 320 engineers. The legal department, the works council and data protection had to agree. The text was to be in force before the freeze of the peak season, in nine weeks.

**Alternatives considered.** Three ways of writing it were discussed.

<a id="tbl-4-2"></a>



Table 4.2: Ways of writing the engineering AI stance compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Adopt the text of a well-known company | Ready in a week | Rejected: other tools, other risks, nobody would own it |
| Central working group writes, teams comment | Coherent | Rejected: the first four-page draft had shown the result |
| Start from real questions, eight engineers write, all may change | Answers daily cases | Chosen |



**Outcome.** The stance has eight sentences, each with a reason and an example. A table with three columns shows what is allowed. An address for questions promises an answer within two working days.

<a id="tbl-4-3"></a>



Table 4.3: Sentences of the retailer’s stance and how each is supported

| Sentence | How it is supported |
|:---|:---|
| A person answers for every change | Template asks what breaks |
| Approved tools only, access within one day | Others are blocked |
| No customer data and no credentials in prompts | Filter before sending |
| Agents work in the prepared environment | No production access there |
| Agents propose and people merge | Protected branches |
| Rules of the business get tests from people | Marked test folders |
| Say so if an agent wrote a substantial part | Line in the commit |
| Payment code is written by people | Check on the folder `payment/` |



<a href="#fig-4-6">Figure 4.6</a> shows how a check on the payment folder missed the refund calculation once it moved to a shared folder, and that the new check looks at the effect.



<a id="fig-4-6"></a>

![A rule about knowledge became a rule about a folder](../../assets/diagrams/rendered/ch04-retailer-stance.png)

*Figure 4.6: A rule about knowledge became a rule about a folder*



**Costs and measures.** The work took eight weeks and about 45 days. In a survey after three months, 88% of engineers said that they knew what they were allowed to do, compared with 34% before. The address received 61 questions in the first month and 14 in the sixth. The median answer took five hours. Use of the approved tool rose from 52% to 81%, and use of others fell below a level that could be measured.

**Failure scenario.** The last sentence had been the most disputed one. The payment team had demanded it: “Payment code is written by people.” It sounded strict and was easy to check. The pipeline rejected every commit by an agent in the folder `payment/`. The auditors praised the rule.

In the spring, the ordering team tidied up. The calculation of partial refunds existed in two places, in payment and in ordering. An engineer moved it to a shared library, `shared/money`, as good design suggests. The move was made by a person and approved by the payment team. Two months later, the storefront team wanted to support a second currency. An agent extended the library. It changed 60 lines, all tests passed, and two people reviewed it. Neither of them was from the payment team. Why should they have been? The folder was called `shared`.

The agent had introduced a parameter for the number of decimal places and set a default. For partial refunds with three or more items, the remainder was now distributed differently. For eleven days, one in 40 partial refunds was wrong by up to four cents. The daily reconciliation with the bank failed. It was the payment team that noticed it. They found nothing in their own folder, and for two days they searched there.

“Our rule worked perfectly,” said the payment lead in the review. “It protected a folder.” The intention had been different. Money should be calculated by people who understand money. The check had translated this into a path, because paths are easy to check. When the code moved, the meaning stayed behind.

The sentence was rewritten: “Code that calculates or moves money is changed only with a person from the payment team.” The check now asks about effect. Whoever uses the type `Money` in a calculation needs an approval from this team, in any folder. The same review found that two other sentences had also been tied to places. The regular examination of the stance received a new question for each rule: “What would have to be renamed for this check to become blind?”

> [!NOTE]
>
> ### Review Checklist — Principles and an Engineering AI Stance
>
> - □ The stance fits on one page and has an owner and a date.
> - □ It was tested with real questions from daily work.
> - □ Permitted uses are named as clearly as prohibited ones.
> - □ Each rule has a reason in one sentence.
> - □ Important rules are supported by the environment.
> - □ Every change has an author who can explain it.
> - □ Classes of input name logs and test data explicitly.
> - □ Licences and origin of new code are checked automatically.
> - □ The list of non-delegated work rests on judgement, learning or effect.
> - □ Checks follow the intention of a rule and not a folder or name.

*Developed as a case:* [Correct and incomplete](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/stance-and-evidence/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- Silence is a stance too, and it has the worst effects of all.
- A principle is useful when a reasonable team could have chosen the opposite.
- Good form is no longer a sign of care, so evidence must replace it.
- Whoever starts an agent answers for what it does.
- Personal data reaches tools through logs, not through tables.
- The limit of delegation is the ability to judge the result.
- A check that is tied to a place becomes blind when the code moves.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  How can one test whether a principle is useful (<a href="#sec-principles-ai-engineering">Section 4.1</a>)?
2.  Why should a stance name what is allowed (<a href="#sec-clear-ai-stance">Section 4.2</a>)?
3.  What distinguishes author, reviewer and owner when an agent has written the code (<a href="#sec-accountability-generated-work">Section 4.3</a>)?
4.  Which class of input most often contains hidden personal data (<a href="#sec-data-licences-confidentiality">Section 4.4</a>)?
5.  Why did a correct check fail to protect the calculation of refunds (<a href="#sec-retailer-engineering-ai-stance">Section 4.6</a>)?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- DORA. *DORA AI Capabilities Model*. Google Cloud, 2025.
- National Institute of Standards and Technology. *Secure Software Development Practices for Generative AI and Dual-Use Foundation Models: An SSDF Community Profile*, SP 800-218A. 2024.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- Farley, D. *Modern Software Engineering*. Addison-Wesley, 2022.
- Directive (EU) 2024/2853 on liability for defective products. 2024.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI: Best Practices for Creating Trustworthy AI Systems*. Addison-Wesley, 2023.
- OpenSSF. *Security-Focused Guide for AI Code Assistant Instructions*. 2025.
- ACM and IEEE Computer Society. *Software Engineering Code of Ethics and Professional Practice*.
  1999. 
- National Institute of Standards and Technology. *Secure Software Development Framework (SSDF) Version 1.1*, SP 800-218. 2022.

<!-- /library -->

- Section 4.4 in the data trilogy: *Data Governance Handbook*, [Section 19.1, Rights to Use Data for Training and Grounding](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-rights-to-use-data) and [Section 6.4, Handling Rules per Class](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch06-classification-and-sensitivity.md#sec-handling-rules).

---

← [3. What the Evidence Says](ch03-what-the-evidence-says.md) · [Contents](../../README.md) · [5. Model-Backed Components and Boundaries](ch05-model-backed-components-and-boundaries.md) →
