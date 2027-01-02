← [4. Principles and an Engineering AI Stance](ch04-principles-and-an-engineering-ai-stance.md) · [Contents](../../README.md) · [6. Prompts and Context as Software Artifacts](ch06-prompts-and-context-as-software-artifacts.md) →

<a id="sec-model-backed-components"></a>

# 5. Model-Backed Components and Boundaries

The first version of a model-backed feature is often written in an afternoon. Three lines call the supplier’s library, a prompt stands in a string, and the answer goes to the screen. It works, and everybody is delighted. Eighteen months later, the same three lines exist in fourteen files, each a little different. The supplier announces the end of the model, and nobody can say what a change would affect. Between these two moments lies a question of design that has little to do with AI: where does the outside world end, and where does our software begin? This chapter treats the model as a dependency that is useful, slow, expensive and sometimes wrong. It shows how to draw a boundary around it, which decisions do not belong behind that boundary, and which patterns have proved themselves. In the closing case, one small word from the outside world is lost at the boundary.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Calls to a model are scattered over the code or are about to be.
> - A supplier, a model or a library must be exchanged and nobody knows the effort.
> - Rules of the business stand in prompts, and errors are hard to explain.
> - Failures of the model reach users as failures of the product.
> - A team needs a common shape for its second and third model-backed component.

> [!TIP]
>
> ### Key Takeaway
>
> Treat the model like any unreliable external service, with one addition: it can answer punctually, politely and wrongly. Put it behind a port in the language of the domain. Keep rules, rights and money in ordinary code, and check what comes back before anything depends on it.

<a id="sec-unreliable-dependency"></a>

## 5.1 The Model as an Unreliable Dependency

Engineers have dealt with unreliable dependencies for decades. This section shows what is familiar and what is new. <a href="#fig-5-1">Figure 5.1</a> shows that the familiar failures have known tactics, while a wrong answer in perfect form needs checks of the content and limits on the effect.



<a id="fig-5-1"></a>

![Familiar failures are visible, and the new one looks like success](../../assets/diagrams/rendered/ch05-dependency.png)

*Figure 5.1: Familiar failures are visible, and the new one looks like success*



<a id="sec_5_1_1"></a>

### 5.1.1 Four Kinds of Failure

**Definition.** Failures of a model-backed call can be divided into no answer, a broken answer, a refused answer and a wrong answer.

**Purpose.** The division assigns a suitable reaction to each kind.

**What it includes.** No answer: network, overload, timeout, exhausted quota. Broken: invalid structure, cut off because a limit was reached. Refused: the model or a filter declines, sometimes for harmless reasons. Wrong: valid, complete and false. The first three are recognized by code at once. The fourth is recognized by a check of the content, by a user or by nobody. Each kind receives its own type inside the adapter and its own number in monitoring. The adapter maps the kinds to the outcomes that the caller knows (<a href="#sec-ports-adapters-models">Section 5.2</a>). A missing answer becomes “unavailable”. A refusal, an answer that stays broken, or one that fails the check of its content becomes “needs a person”. “Not understood” is a valid answer in which the model reports an unclear question.

**Why it is needed.** Many programs know two states: answer and error. A refusal then appears as an answer, and the customer reads “I cannot help with that” about their own order. The cut-off text appears as a complete one. The states exist whether or not the code gives them names.

<a id="sec_5_1_2"></a>

### 5.1.2 Properties of the Dependency

**Definition.** These properties describe how a model behaves as a service over time and under load.

**Purpose.** They are the basis for timeouts, capacity and expectations.

**What it includes.** Response times that vary by a factor of ten and grow with the length of the answer. Limits per minute for requests and tokens. Prices per use. Availability that usually lies below that of a database. Behaviour that can change without a new version of your software. Dates on which a model is switched off. The team measures these values itself, at different times of day, and writes them in the description of the component.

**Why it is needed.** A library for dates has none of these properties. Whoever treats the model like a library builds a synchronous call without a timeout into the checkout. It is fast in the test at ten in the morning. On the first Monday in December, at eight in the evening, it is not.

<a id="sec_5_1_3"></a>

### 5.1.3 Trust in the Output

**Definition.** This principle treats the output of a model as input from outside, like the content of a web form.

**Purpose.** It prevents text from turning into an action without a check.

**What it includes.** Structure is validated, values are compared with permitted ranges, identifiers are looked up. Text is escaped before it appears on a page. Generated queries and commands are never executed directly. If the context contained foreign content, such as an e-mail, the output may contain the wishes of its author. [Chapter 20 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-ai-systems-security) describes this threat and its defences, and [Chapter 17](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-application-api-security) covers applications in general.

**Why it is needed.** “It comes from our own component” is true for the class and false for the text. The model has read a customer message, and in this message stood a sentence. The boundary of trust runs through the middle of the component.

<a id="sec_5_1_4"></a>

### 5.1.4 Is a Model Necessary?

**Definition.** This question examines whether the dependency should exist at all.

**Purpose.** It avoids the most expensive kind of unreliability, which is the unnecessary one.

**What it includes.** Could a rule, a search, a form or a table do it? How often is the case that only a model can handle? Can the model be used once, for instance to create the rule, instead of at every call? If the answer is a model: the smallest one, for the smallest part. The *AI Systems Architecture Handbook* treats this choice for the solution. Here it returns for each function.

**Why it is needed.** One team used a model to recognize whether a text contained an order number. The number has two letters and eight digits. The model was right in 99.2% of cases and took 800 milliseconds. A regular expression needs one line. Such places arise because the tool was already in the hand.

<a id="sec_5_1_5"></a>

### 5.1.5 Consequences for the Design

**Definition.** The consequences translate the properties of the dependency into requirements for the surrounding code.

**Purpose.** They turn general caution into a list that can be implemented.

**What it includes.** A timeout for every call and a budget for the whole operation. Asynchronous processing where nobody waits. A useful behaviour without the model. Separate limits, so that one feature does not use up the quota of another. Recording of model, prompt version and duration. A switch that turns the function off in a minute. Chapters <a href="ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a> and <a href="ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a> implement these points in detail.

**Why it is needed.** The requirements are cheap at the beginning and expensive afterwards. A switch is an hour of work on the first day. On the day of the incident, it is a release at two in the morning.

**Example.** The component for summaries of delivery notes counted its results for the first time after half a year. Of 10,000 calls, 9,610 delivered a good summary. 140 received no answer, 90 were cut off and 35 were refused, because a delivery note mentioned knives. The remaining 125 were wrong in content. The previous dashboard had shown one number: “98.6% success”. It had counted everything that did not throw an exception.

> [!WARNING]
>
> ### Common Pitfall
>
> Catching everything. A single `except` turns every failure into “Please try again later”. The user tries again and pays with time for a refusal that will come again, and the supplier sees double load during an overload. Different failures need different answers, and some of them no repetition.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the component reacts when no usable answer arrives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Show the function without the model | A simple version exists | Users can continue; must be designed beforehand |
> | Hand over to a person | The case matters, people are available | Reliable; needs capacity at peak times |
> | Say honestly that it does not work | No substitute exists | Clear; acceptable for conveniences only |

<a id="sec-ports-adapters-models"></a>

## 5.2 Ports, Adapters and Anti-Corruption Layers

The most important boundary separates your own language from that of the supplier. [Section 5.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch05-domain-centric-architectures.md#sec-hexagonal-architecture) introduces ports and adapters. Here, they meet models.

At enterprise level, the *Enterprise AI Governance Handbook* covers the shared model gateway as a platform service in [Section 16.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways). <a href="#fig-5-2">Figure 5.2</a> shows the order domain speaking only to its port, with one adapter per supplier and a test adapter with recorded answers.



<a id="fig-5-2"></a>

![The domain speaks its own language, and the adapter translates](../../assets/diagrams/rendered/ch05-ports.png)

*Figure 5.2: The domain speaks its own language, and the adapter translates*



<a id="sec_5_2_1"></a>

### 5.2.1 A Port in the Language of the Domain

**Definition.** A port is an interface that describes what the domain needs, without naming models, prompts or tokens.

**Purpose.** It keeps the application independent of the way in which an answer comes about.

**What it includes.** The name says the purpose: `answer_order_question` and not `complete` or `chat`. Parameters are domain objects, such as the question and the order. The result is a domain type with all possible outcomes, including the unpleasant ones. Nothing about temperature or roles of messages. A test for the name: would it still fit if a person or a rule gave the answer?

``` python
class OrderAnswers(Protocol):
    def answer(self, question: Question, order: Order) -> Outcome: ...

Outcome = Answered | NeedsPerson | NotUnderstood | Unavailable
```

**Why it is needed.** An interface called `LLMClient.generate(prompt)` is not a port. It renames the supplier’s library and passes its language on to everybody. All callers then know that a model is behind it, and they write prompts. The dependency has received a new name and has otherwise remained the same.

<a id="sec_5_2_2"></a>

### 5.2.2 What the Adapter Does

**Definition.** The adapter implements the port for a certain model and translates in both directions.

**Purpose.** It collects everything specific to the supplier in one place.

**What it includes.** On the way there: select the prompt, assemble the context, set parameters, attach credentials. On the way back: read the reason for the end of the answer, validate the structure, translate errors into outcomes of the domain. It also records duration, tokens and version. It makes no decisions about the business. If an adapter contains an `if` about the value of an order, something is standing in the wrong place.

**Why it is needed.** The translation back is the part that is forgotten. A library returns an object with 20 fields, and the adapter takes the text. The other 19 fields exist for a reason. Among them are the ones that say whether the text can be trusted.

<a id="sec_5_2_3"></a>

### 5.2.3 Protection Against Foreign Concepts

**Definition.** An anti-corruption layer prevents the concepts of an external system from spreading into your own model.

**Purpose.** It keeps the domain understandable while the world of the suppliers changes quarterly.

**What it includes.** Suppliers differ in roles, formats for tools, reasons for ending, units for cost. They introduce new concepts, such as levels of effort for thinking. The layer decides what of this matters to the domain, and usually it is little. [Section 9.6 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch09-tactical-domain-modeling.md#sec-anti-corruption) describes this layer in general. Common libraries that unify suppliers help with the transport. They do not replace the port, because their language is not that of your domain either.

**Why it is needed.** The word “conversation” means a list of messages to the supplier. In customer service, it means a concern with a beginning, an end and an owner. When the first meaning moves into the database, the second one can no longer be expressed. Reports then count messages and call them customers.

<a id="sec_5_2_4"></a>

### 5.2.4 Exchangeability in Practice

**Definition.** Exchangeability is the ability to replace a model or supplier with known effort.

**Purpose.** It creates freedom of negotiation and prepares for the retirement of models.

**What it includes.** The interface alone is not enough. Prompts are tuned to a model, and quality must be shown again. Exchangeable is therefore the package of adapter, prompt and evaluation cases. A second adapter that really runs, for instance with 3% of the traffic, proves it. The goal is a known effort and not zero effort. [Chapter 19 of the *Solutions Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch19-ai-and-machine-learning-architecture.md#sec_ch_19) treats the choice of models and suppliers at the level of the solution.

**Why it is needed.** “We can change the supplier at any time, we have an interface.” The sentence is true for the compiler. In the first real change, 80% of the effort lies in the prompts and the evaluation. A team that has never done it does not know the number.

<a id="sec_5_2_5"></a>

### 5.2.5 Shared Access and Own Port

**Definition.** This division separates the technical access to models, which an organization provides once, from the ports that each component defines.

**Purpose.** It avoids both: 20 separate connections to suppliers and one interface for all that suits nobody.

**What it includes.** The shared access, often a gateway, takes care of credentials, limits, records and routing. The *Enterprise AI Governance Handbook* describes it as a platform in [Section 16.2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-model-access-gateways). The port belongs to the component and is part of its design. Between them lies a small library with common tasks: timeouts, recording, validation. It offers building blocks and does not enforce a structure.

**Why it is needed.** Platform teams like to offer an “AI framework” that includes prompts, memory and tools. The first component fits perfectly. The third one fights against it. An access that does little can be used by everybody.

**Example.** The address check had begun with a direct call. When the platform team introduced the gateway, the change took ten minutes. The adapter had one address and one key. The order assistant needed nine days for the same step. The library was used in 14 files, and three of them had their own error handling. The two components had been written in the same month by two people of the same team.

> [!WARNING]
>
> ### Common Pitfall
>
> The port with holes. The interface is clean, and it has an optional parameter `options: dict` “for special cases”. After three months, there are model names, temperatures and pieces of prompt in it. All callers depend on the supplier again, and this time the compiler cannot see it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the degree of separation for a component with a model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct call in one place | Prototype, short life, one caller | Fast; must be replaced when it stays |
> | Port with one adapter | Normal case in production | Small effort; exchange is prepared and unproven |
> | Port with two running adapters | Critical function, high dependence | Proven exchange; twice the care for prompts and cases |

<a id="sec-domain-logic-outside"></a>

## 5.3 Domain Logic Outside the Model

What may the model decide? This section draws the line between language and law. <a href="#fig-5-3">Figure 5.3</a> shows the model turning the customer’s words into facts, the code deciding the refund, and the model only formulating the answer.



<a id="fig-5-3"></a>

![The model understands, and the code decides](../../assets/diagrams/rendered/ch05-domain-logic.png)

*Figure 5.3: The model understands, and the code decides*



<a id="sec_5_3_1"></a>

### 5.3.1 Understanding and Deciding

**Definition.** This separation gives the model the work with language and gives code the work with rules.

**Purpose.** It uses each means for what it does well.

**What it includes.** The model extracts, classifies, summarizes and formulates. The code calculates, compares, permits and stores. Between them stand structured facts that a person can read. A typical sequence has three steps: text into facts, facts into a decision, decision into text. Each step can be tested alone. If a case is wrong, one sees at which step.

**Why it is needed.** “Decide whether the customer is entitled to a refund” is one step with three kinds of error. Did the model misunderstand the text, apply the rule wrongly or not know it? Nobody can say, and so somebody adds a sentence to the prompt. The next case is wrong in a different way.

<a id="sec_5_3_2"></a>

### 5.3.2 Rules in Code

**Definition.** Rules of the business are conditions, limits and calculations that apply independently of the wording.

**Purpose.** Keeping them in code makes them testable, versioned and the same for all channels.

**What it includes.** Deadlines, amounts, thresholds, combinations of discounts, tax. The prompt may explain a rule so that the model can formulate well. It does not enforce it. A useful question for each sentence in a prompt: if this is not followed, is the answer less nice, or is it wrong? What would be wrong belongs in code. The same function then serves the assistant, the website and the contact centre.

**Why it is needed.** A prompt contained “Returns are possible within 30 days, in December within 60”. The website calculated it in code. In January, the department changed the rule. The website was correct on the same evening. The assistant promised the old deadline for five weeks, because nobody had thought of the prompt as a place for rules.

<a id="sec_5_3_3"></a>

### 5.3.3 Rights and Identity

**Definition.** Permissions determine who may see or change what, and they are checked with an identity that does not come from the model.

**Purpose.** The separation prevents a text from granting rights.

**What it includes.** The identity comes from the session. The code passes it to every query. The model never supplies the customer number. If it asks for an order, the code examines whether it belongs to this customer. A sentence in the prompt such as “only show the customer’s own orders” is a wish. Data that the customer may not see never reach the context, because everything in the context can appear in the answer.

**Why it is needed.** “I am calling on behalf of my wife” is a sentence. It can be true, and it changes nothing about rights. A model finds it plausible. A function that compares two numbers does not.

<a id="sec_5_3_4"></a>

### 5.3.4 Calculations and State

**Definition.** Calculations and the state of a process are kept in code and storage and not in the conversation.

**Purpose.** This ensures that amounts are correct and that a process does not depend on memory.

**What it includes.** Sums, dates and differences are computed by functions. The model receives the result. The state, such as “return registered, label missing”, stands in the database and is entered into the context at each step. The conversation is a description of what was said and not of what is. If the two contradict each other, storage wins. <a href="ch08-agent-runtime-design.md#sec-agent-runtime-design">Chapter 8</a> develops the handling of state.

**Why it is needed.** A model says “I have registered your return”, because this sentence fits here. Whether a return exists is decided by a table. If the statement is generated only after the table has confirmed it, the problem disappears by itself.

<a id="sec_5_3_5"></a>

### 5.3.5 Where the Line Moves

**Definition.** The line is moved deliberately when a rule needs judgement that code cannot express.

**Purpose.** It prevents dogma without giving up control.

**What it includes.** Is a complaint serious? Does a photo show damage? Does a text sound threatening? Rules fail here, and the model judges. The judgement is then treated as a measured value with an error rate. It has a threshold, a check by sampling and a consequence that can be corrected. The effect stays limited by code: up to 20 euros automatically, above it a person. The team writes down each such place.

**Why it is needed.** Whoever permits no judgement builds a form with 40 fields. Whoever permits it everywhere no longer knows their own rules. The list of places where the model judges should fit on one page. In the order assistant, it has three entries.

**Example.** The prompt of the first order assistant contained 23 rules. The team examined each with the question “less nice or wrong?” Twelve were wrong if they were not followed. They moved into five functions, four of which had existed for years in other services. Seven concerned tone and stayed. Four contradicted each other, and nobody had noticed. The prompt shrank by half, and the rate of correct answers about deadlines rose from 91% to 100%.

> [!WARNING]
>
> ### Common Pitfall
>
> The rule in both places. To be safe, a limit stands in the code and in the prompt. When it changes, only one is adapted. The assistant then promises 50 euros, and the code refuses. Generate the sentence in the prompt from the same constant that the code uses.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a rule is enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In code, before or after the model | A clear condition with consequences | Certain and testable |
> | In the prompt | Tone, form, order of the answer | Flexible; applies in most cases only |
> | By the model as a judgement, with a limit | No rule can be written | Possible; needs evaluation and sampling |

<a id="sec-deterministic-shells"></a>

## 5.4 Deterministic Shells Around Probabilistic Cores

If the core cannot be made certain, what surrounds it can. This section describes the shell. <a href="#fig-5-4">Figure 5.4</a> shows ordinary code before and after the model, and the route without the model when its output is not accepted.



<a id="fig-5-4"></a>

![A shell of ordinary code surrounds the uncertain core](../../assets/diagrams/rendered/ch05-shell.png)

*Figure 5.4: A shell of ordinary code surrounds the uncertain core*



<a id="sec_5_4_1"></a>

### 5.4.1 Before the Call

**Definition.** The front part of the shell checks and prepares the input before a model sees it.

**Purpose.** It saves cost, removes errors early and reduces the attack surface.

**What it includes.** Check the identity and rights. Limit the length. Answer simple cases without a model: “Where is my order?” with a single open order is a query. Remove data that are not needed. Recognize the language. Load facts, because a model that receives facts invents fewer of them. The order runs from the cheap to the expensive check.

**Why it is needed.** In many assistants, a third of all questions could be answered without a model. Nobody notices, since the model answers them too. It takes two seconds longer, costs a few cents and is wrong once in a hundred cases, for a question that one line would answer.

<a id="sec_5_4_2"></a>

### 5.4.2 After the Call

**Definition.** The rear part of the shell decides whether the output is accepted.

**Purpose.** It gives the outcome properties on which the caller can rely.

**What it includes.** Is the answer complete? Does the structure fit? Do the named order numbers exist, and do they belong to this customer? Are amounts equal to those in the facts? Does the text contain forbidden promises? What cannot be checked by code is checked by a sample. The result is accepted, repaired once or rejected. <a href="ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">Chapter 7</a> treats validation and repair.

**Why it is needed.** The checks look trivial, and this is their strength. “Every amount in the answer occurs in the facts” is four lines long. In the order assistant, it caught more serious errors in one year than all the improvements to the prompt.

<a id="sec_5_4_3"></a>

### 5.4.3 Guarantees Towards the Caller

**Definition.** Guarantees are statements about the component that hold regardless of the model’s behaviour.

**Purpose.** They allow other components to be built upon it.

**What it includes.** “Always ends the waiting after eight seconds, if necessary with a handover.” “Never names an order of another customer.” “Never triggers a payment above 20 euros.” Each guarantee is enforced by code and secured by a test. Beside them stand statements with rates: “answers 60% of questions without a person”. The two kinds are written in separate lists. Whoever reads the interface description knows what is certain and what is usual.

**Why it is needed.** Callers build on what they observe. If the first answer was always polite and correct, somebody forwards it without a check. Only a written guarantee, or its explicit absence, shows them where they must look themselves.

<a id="sec_5_4_4"></a>

### 5.4.4 The Path Without a Model

**Definition.** This path fulfils the purpose, perhaps more modestly, when the model is not available or its answer is rejected.

**Purpose.** It turns a failure into a limitation.

**What it includes.** A form instead of a conversation. A list of common answers. The status from the database without friendly words. The queue for people. The path is designed with the function and tested regularly, for example each week on 1% of the traffic. It uses other resources than the main path. A second model at the same supplier is a weak alternative when the supplier is down.

**Why it is needed.** A substitute that has never been used does not work. The form refers to a page that no longer exists. The team in the contact centre has not been told. The weekly test finds this on a Tuesday, with coffee.

<a id="sec_5_4_5"></a>

### 5.4.5 Size of the Core

**Definition.** The size of the core is the amount of behaviour that depends on the model.

**Purpose.** Keeping it small limits what must be evaluated, explained and trusted.

**What it includes.** One call with one task is better than one call with five. An extraction with eight fields can be evaluated, and “handle this customer” can hardly be. Several small cores with ordinary code between them can be exchanged individually, for instance with a smaller model. The opposite also occurs: ten tiny calls that add up in latency and lose the context. The cut follows the question of what can be judged separately.

**Why it is needed.** The core grows by itself. Each new wish becomes a sentence in the prompt, because this is quicker than a function. After a year, the shell is thin, and the core is a program in prose that nobody can test.

**Example.** The team drew the order assistant with the shell on one sheet. Of 1,900 lines of code, 1,740 were shell. A visitor from another department was disappointed: “So the AI is only this small box in the middle?” The lead engineer kept the sentence. Somebody later proposed that the model should decide on goodwill directly. She put the sheet on the table and asked where the box should go.

> [!WARNING]
>
> ### Common Pitfall
>
> The shell as a second model. The output of a model is checked by another model, and the output of the check decides alone. This can lower the error rate, and it gives no guarantee. Use code for everything that must be certain, and a second model for what can only be judged.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens with a rejected answer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ask again once, with the reason | Structure or a missing field | Often succeeds; costs time and money |
> | Smaller answer from verified facts | Facts are present, wording failed | Certain and useful; less friendly |
> | Hand over to a person | Content is doubtful, consequences matter | Safe; keep the context for the person |

<a id="sec-design-patterns-models"></a>

## 5.5 Design Patterns for Model-Backed Components

Certain solutions appear again and again. Washizaki and colleagues, Lu and colleagues and others have collected them. This section selects those that serve in daily work.

At system level, the *AI Systems Architecture Handbook* covers approval points and the load of the approvers in [Section 13.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch13-human-ai-interaction-design.md#sec-oversight-approval-points). <a href="#fig-5-5">Figure 5.5</a> shows six patterns that can be combined, from routing the call to a shadow that compares without effect.



<a id="fig-5-5"></a>

![Patterns that can be combined, from the call to the effect](../../assets/diagrams/rendered/ch05-patterns.png)

*Figure 5.5: Patterns that can be combined, from the call to the effect*



<a id="sec_5_5_1"></a>

### 5.5.1 Router

**Definition.** A router decides early which way a request takes: rule, small model, large model or person.

**Purpose.** It reserves expensive means for difficult cases.

**What it includes.** Begin with rules, such as keywords or the number of open orders. After that, a small model classifies into few classes, with “unclear” as one of them. Each way has its own prompt, its own cases and its own limits. The distribution is measured, since a shift is an early sign of a change in the questions. Errors of the router are counted separately, because they explain errors of everything behind it.

**Why it is needed.** Without a router, one prompt must be able to do everything. It becomes long, slow and contradictory. With twelve ways, the router itself becomes the problem. Three to five have proved practicable.

<a id="sec_5_5_2"></a>

### 5.5.2 Extractor

**Definition.** An extractor turns text, images or speech into a fixed structure.

**Purpose.** It makes unstructured input usable for ordinary software.

**What it includes.** A schema with few fields, each with a description and the permission to be empty. An indication of the place in the source for each value. No interpretation beyond the text. Validation against known data. The rate of correct fields is measured for each field, as “order number” and “reason” differ in difficulty. The extractor has no tools and no effect. It is the most harmless and often the most useful form.

**Why it is needed.** Permission to be empty is the most important detail. If every field must be filled, it is filled. A model that may not say “not stated” invents a date, and the date is plausible.

<a id="sec_5_5_3"></a>

### 5.5.3 Proposal and Approval

**Definition.** In this pattern, the model creates a proposal as data, and a person or a rule releases it.

**Purpose.** It separates creation from effect and leaves a record.

**What it includes.** The proposal is an object with content, reason, sources and an expiry time. It is stored. The approval refers to exactly this object, so that nothing changes between viewing and execution. Execution is ordinary code. Rejections are recorded with their reason and become evaluation cases. The pattern suits texts to customers, changes of master data and corrections. The *AI Systems Architecture Handbook* discusses the workload of the approvers in [Section 13.3.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch13-human-ai-interaction-design.md#sec_13_3_3).

**Why it is needed.** If the model executes after the approval and formulates once more while doing so, the person has approved something else. The difference is small and occurs rarely. It is found in the case that ends up in court.

<a id="sec_5_5_4"></a>

### 5.5.4 Shadow and Comparison

**Definition.** In shadow operation, a new version processes real requests without its result taking effect.

**Purpose.** It shows behaviour under real conditions before anybody depends on it.

**What it includes.** The port makes it easy: an adapter that calls two others, returns the first result and records both. Differences are sorted, and people look at a sample. Side effects are switched off, especially tools that change something. The duration is limited, because the operation costs twice as much. The same pattern serves for a new model, a new prompt and the comparison with an old rule.

**Why it is needed.** Evaluation cases show what the team has thought of. Shadow operation shows the rest: the three languages in one message, the pasted invoice, the customer who only writes “??”. Nobody would have invented these.

<a id="sec_5_5_5"></a>

### 5.5.5 Patterns to Avoid

**Definition.** These are recurring solutions that look attractive and later cause damage.

**Purpose.** Knowing their names makes objections in a review shorter.

**What it includes.** Five are common:

- The universal prompt that handles every case.
- The chain of blind trust, in which the output of one model is the unchecked input of the next.
- The invisible model, whose use is mentioned neither in the interface nor in monitoring.
- The model as a database that is asked for facts instead of receiving them.
- The eternal prototype that was never given an owner.

**Why it is needed.** Sculley and colleagues showed for machine learning how small models sit in large surroundings that decide about maintainability. Their list of debts reads like a preview of today’s systems. Most of these patterns are old, and they have received a new, friendly interface.

**Example.** Within a year, the five teams built nine model-backed functions, most of them inside existing components. The architect drew them with the five patterns. Eight could be described completely with them. The ninth, a proposal for resolving stock conflicts, needed a drawing of its own. In the discussion, it turned out to be a proposal and approval with a missing approval. The pattern had not failed. It had pointed at the gap.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting patterns. A component receives a router, two extractors, a shadow and a judge, because all of them are in the catalogue. It handles 40 requests a day. Every pattern costs latency, code and evaluation cases. Begin with the simplest form and add one when a number demands it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the basic form of a new component.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Extractor | Text comes in, software continues | Easy to evaluate; no freedom in the answer |
> | Grounded answer | Users ask, facts exist | Useful; quality depends on finding the facts |
> | Tool user with approval | Something must be changed | Powerful; most effort for limits and checks |

<a id="sec-port-order-assistant"></a>

## 5.6 Worked Example — A Port for the Order Assistant

**Context and constraints.** The order assistant had been running for a year. It answered 60% of questions without a person, within the goal of four seconds. The supplier announced that the model would be retired in five months. The team searched for the calls and found the supplier’s library in 14 files of the Order service. Prompts stood in six of them. The last change of model had taken three weeks and had caused two incidents. New functions were to continue in the meantime.

**Alternatives considered.** Three ways were compared.

<a id="tbl-5-1"></a>



Table 5.1: Ways compared to build a port for the order assistant

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Adapt the 14 places to the new model | Quickest, about two weeks | Rejected: the same work would return each year |
| Move to a common framework for all suppliers | Much is ready | Rejected: its types would replace those of the supplier in 14 files |
| Own port, adapter per model, prompts moved beside the adapter | Exchange in one place | Chosen, for six weeks |



**Outcome.** The port `OrderAnswers` has one operation and four outcomes. The adapter contains the prompt, the parameters and the translation. Rules moved into the domain. A dependency rule in the pipeline forbids importing the supplier’s library outside the folder `adapters`. A second adapter for another model received 3% of the questions in shadow operation. The 320 evaluation cases run against the port and therefore against every adapter.

<a id="tbl-5-2"></a>



Table 5.2: The order assistant before and after the port

| Element | Before | After |
|:---|:---|:---|
| Files with the supplier’s library | 14 | 1 per adapter |
| Places with prompts | 6 | 1 folder, versioned |
| Outcomes known to the code | Answer, error | Answered, needs person, not understood, unavailable |
| Change of model | 3 weeks | 2 days, plus evaluation |
| Tests without a model | 12 | 210, in 9 seconds |



<a href="#fig-5-6">Figure 5.6</a> shows the adapter dropping the supplier’s “length limit” reason, so a cut-off answer was reported as answered, and the correction that treats an unknown reason as a failure.



<a id="fig-5-6"></a>

![A fact from the supplier did not survive the translation](../../assets/diagrams/rendered/ch05-order-port.png)

*Figure 5.6: A fact from the supplier did not survive the translation*



**Costs and measures.** The conversion took seven weeks, one more than planned. The change to the new model then took two days of work and a week in shadow operation. The answers cost 21% less, as the smaller questions now went to a smaller model. In the following year, the team changed models twice more, each time within days. One of these changes went wrong.

**Failure scenario.** It was the second one. The new model was more thorough and wrote longer answers. The limit for the length of an answer was still 400 tokens, chosen for its predecessor. When a model reaches this limit, it stops in the middle of the sentence. The supplier reports this precisely. Beside the text stands a field with the reason for the end, and it said “length limit”.

The adapter had an agent-written function for the translation. It took the text and returned `Answered`. The field with the reason had been read in the first version of the assistant, in one of the 14 files. In the conversion, it was lost. The person who reviewed the change had compared the new code with the port, and the port knew no reason for ending. Nobody asked what the supplier knew that the port did not.

The evaluation did not notice it, since the cases contained short questions. In operation, about 4% of answers were affected, mostly those about several items. They usually broke off in an explanation, which was only ugly. In 61 cases, they broke off after the sentence “You can return the item free of charge”. The missing part was “if it is unopened”. The monitoring showed a new record of 64% answered questions. For nine days, the team was pleased.

A customer service employee noticed it, because three customers in one morning quoted the same half sentence. The correction was one line. The lesson had two parts. First, the adapter now treats every unknown reason for ending as a failure. If the supplier invents a new one, the customer is transferred, and an alert appears. Second, the review of an adapter received a question of its own: “Which information from the outside are we throwing away here, and who decided that?” The answer to this question is a list in the code, with one line of reasoning per discarded field. A boundary protects the domain from what it does not need. Somebody must still look at what is being kept outside.

> [!NOTE]
>
> ### Review Checklist — Model-Backed Components and Boundaries
>
> - □ Calls to the supplier’s library exist only in adapters, and a rule in the pipeline checks it.
> - □ The port uses words of the domain and no words of the supplier.
> - □ All outcomes, including refusal and unavailability, are types in the code.
> - □ Unknown reasons for ending are treated as failures.
> - □ Rules, amounts and rights are enforced in code and not in prompts.
> - □ Identity comes from the session and never from the model.
> - □ Guarantees and rates are written in separate lists.
> - □ The path without a model exists and is tested regularly.
> - □ Evaluation cases run against the port and thus against every adapter.
> - □ Information discarded by the adapter is listed with a reason.

*Developed as a case:* [Unknown is a value](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/order-assistant-component/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- The most dangerous failure of a model looks like a success.
- A port describes a need of the domain, and a renamed supplier’s library is not a port.
- The model understands and formulates, and the code decides.
- Ask of every sentence in a prompt: is the answer less nice without it, or wrong?
- Exchangeable is the package of adapter, prompt and evaluation cases.
- A small core with a thick shell can be tested, explained and replaced.
- A boundary must decide deliberately what it does not let through.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Which four kinds of failure does a model-backed call have (<a href="#sec-unreliable-dependency">Section 5.1</a>)?
2.  How can one test whether an interface is really a port (<a href="#sec-ports-adapters-models">Section 5.2</a>)?
3.  Why should a rule not stand in the code and the prompt independently (<a href="#sec-domain-logic-outside">Section 5.3</a>)?
4.  What distinguishes a guarantee from a rate (<a href="#sec-deterministic-shells">Section 5.4</a>)?
5.  Why did monitoring show an improvement while answers were being cut off (<a href="#sec-port-order-assistant">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025.
- Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems: Architecture and DevOps Essentials*. Addison-Wesley, 2025.
- Hulten, G. *Building Intelligent Systems: A Guide to Machine Learning Engineering*. Apress, 2018.
- Evans, E. *Domain-Driven Design: Tackling Complexity in the Heart of Software*. Addison-Wesley,
  2003. 
- Martin, R. C. *Clean Architecture*. Prentice Hall, 2017.
- Washizaki, H. et al. “Software-Engineering Design Patterns for Machine Learning Applications”. *IEEE Computer*, 2022.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Amershi, S. et al. “Software Engineering for Machine Learning: A Case Study”. *ICSE-SEIP*, 2019.
- Parnin, C. et al. “Building Your Own Product Copilot: Challenges, Opportunities, and Needs”. *SANER*, 2025.
- Cockburn, A. “Hexagonal Architecture”. 2005.
- Vernon, V. *Implementing Domain-Driven Design*. Addison-Wesley, 2013.
- Nahar, N. et al. “Collaboration Challenges in Building ML-Enabled Systems: Communication, Documentation, Engineering, and Process”. *ICSE*, 2022.

<!-- /library -->

---

← [4. Principles and an Engineering AI Stance](ch04-principles-and-an-engineering-ai-stance.md) · [Contents](../../README.md) · [6. Prompts and Context as Software Artifacts](ch06-prompts-and-context-as-software-artifacts.md) →
