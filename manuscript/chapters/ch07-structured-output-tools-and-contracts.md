← [6. Prompts and Context as Software Artifacts](ch06-prompts-and-context-as-software-artifacts.md) · [Contents](../../README.md) · [8. Agent Runtime Design](ch08-agent-runtime-design.md) →

<a id="sec-structured-output-tools"></a>

# 7. Structured Output, Tools and Contracts

As long as a model writes text for people, a small deviation is unimportant. People read over it. As soon as a program reads the text, everything changes. A program does not know that “roughly Thursday” is a date, and it does not ask. Between the generous language of the model and the pedantic one of software, a translation is needed, and its form is the schema. This chapter treats the two directions of this traffic. In one, the model delivers data to the program. In the other, it requests that the program should do something. For both, there are contracts, checks and versions, and in both, a familiar question returns: what do we do with something that almost fits? The closing case answers it once in the wrong way, with great helpfulness.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Programs continue to work with the output of a model.
> - Outputs are read with regular expressions or repaired by hand.
> - A model is to query systems or change something in them.
> - Tools for models are offered to several teams or to outside partners.
> - A change to an interface broke a model-backed component without any error message.

> [!TIP]
>
> ### Key Takeaway
>
> Describe outputs and tools as contracts with types, meanings and versions. Let a schema guarantee the form and let code check the content. Never repair a value by guessing: an unknown value is a finding, and somebody must learn of it.

<a id="sec-schemas-output"></a>

## 7.1 Schemas for Model Output

A schema says which form an answer must have. It also says, less obviously, what the model may think of. <a href="#fig-7-1">Figure 7.1</a> shows that a schema guarantees the fields, types and permitted values, while whether a value is true still has to be checked in code.



<a id="fig-7-1"></a>

![The schema fixes the form, and the content remains to be checked](../../assets/diagrams/rendered/ch07-schema.png)

*Figure 7.1: The schema fixes the form, and the content remains to be checked*



<a id="sec_7_1_1"></a>

### 7.1.1 Structured Output

**Definition.** Structured output is an answer in a defined format, usually JSON, that a program can process directly.

**Purpose.** It replaces the interpretation of free text by reading fields.

**What it includes.** Three levels exist. The prompt asks for a format, and it is usually kept. The interface accepts a schema and guarantees that it is kept, by permitting only suitable tokens during generation. The answer is given as a request to a tool with typed parameters. The second and third levels are standard today. The guarantee concerns form alone. It ends when the answer is cut off or refused, so both cases are examined first.

**Why it is needed.** Before there were guarantees, programs contained clever functions that removed “Here is your JSON:” from the beginning. Some still do. They are harmless until a customer writes a curly bracket in a complaint.

<a id="sec_7_1_2"></a>

### 7.1.2 Designing the Schema

**Definition.** Schema design chooses fields, types, permitted values and descriptions for a certain use.

**Purpose.** It guides the model and gives the program exactly what it needs.

**What it includes.** Few fields. Names that say what is meant. Closed lists of values instead of free text. A description per field with an example and a limit. Flat instead of deeply nested. The definition lives in the code as a type, and the schema is generated from it. JSON Schema in the 2020-12 draft is the common language for this. Suppliers support subsets of it, and the differences belong in the adapter.

``` python
class ReturnReason(StrEnum):
    DAMAGED = "damaged"; WRONG_ITEM = "wrong_item"
    CHANGED_MIND = "changed_mind"; UNCLEAR = "unclear"

class ReturnRequest(BaseModel):
    order_number: str | None    # exactly as written, else None
    quote: str                  # evidence first, see Section 7.1.4
    reason: ReturnReason
```

**Why it is needed.** The names of fields are part of the prompt. A field called `reason2` receives something. A field called `reason_in_customer_words` receives the customer’s words. The cheapest improvement of a prompt is sometimes renaming a field.

<a id="sec_7_1_3"></a>

### 7.1.3 Room for Not Knowing

**Definition.** This room consists of permitted values that express uncertainty or absence.

**Purpose.** It prevents a guess from looking like a fact.

**What it includes.** Optional fields that may really be empty. A value “unclear” in every list. A field for the quote from the source. Self-assessments, such as “confidence: 0.9”, are treated with caution, as they are often badly calibrated. If they are used, they are compared with real error rates. The program has a path for “unclear”, such as a question to the customer. Without the path, the value is a decoration.

**Why it is needed.** A list of four reasons forces the model to choose one of four, even for a customer who only asks about the opening hours. The program sees a valid value. The error arose when the list was written, and it is found in the statistics on reasons for returns.

<a id="sec_7_1_4"></a>

### 7.1.4 Order and Reasoning

**Definition.** The order of the fields determines what the model has already written when it chooses a value.

**Purpose.** It can improve the quality of a decision at no cost.

**What it includes.** Models generate from front to back. Evidence before judgement: first the quote, then the reason. A field with a short reasoning before the decision helps models without a thinking phase of their own. It does not explain how the decision came about, and it can be used for finding errors. The order is a part of the bundle. If a tool sorts the fields alphabetically, behaviour changes without anybody having changed the prompt.

**Why it is needed.** If the judgement comes first and the reasoning follows, the reasoning defends what already stands there. People are familiar with this from meetings.

<a id="sec_7_1_5"></a>

### 7.1.5 Schema as a Contract

**Definition.** As a contract, the schema connects the model-backed component with those who process its data.

**Purpose.** It makes changes visible before they cause damage to others.

**What it includes.** The same rules apply as for interfaces between services, see [Section 12.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md#sec-api-evolution). New optional fields are compatible. New values in a list are not automatically so, because receivers must know what they mean. Removed fields are a break. The schema has a version, a test on the receiving side and an owner. The data are often stored for longer than the prompt lives. They carry the number of the bundle.

**Why it is needed.** A schema feels like a detail of the prompt, and it is changed as quickly. Two teams further on, a report has been built on the field. It now shows zero returns because of damage, and the management congratulates the logistics department.

**Example.** The extraction of delivery notes supplied the field `quantity` as a number. In the third week, somebody noticed that 40 cartons with 12 items each were sometimes 40 and sometimes 480. Both were correct. The delivery note said “40 x 12”, and nobody had defined what quantity meant. The schema received two fields, `packages` and `items_per_package`, and code multiplied. No sentence in the prompt was changed. The error rate fell from 7% to below 1%.

> [!WARNING]
>
> ### Common Pitfall
>
> The schema as a questionnaire. Because it costs nothing, 35 fields are requested “in case we need them”. Accuracy falls for all of them, the answer takes three times as long, and 28 fields are never read. Every field needs a reader.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way to structured data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Schema guaranteed by the interface | Normal case | Form is certain; content is not |
> | Tool request with typed parameters | The next step is an action | Fits the agent loop; checks before execution |
> | Free text with subsequent extraction | Long reasoning or creative text first | Better thinking possible; two calls |

<a id="sec-validation-repair"></a>

## 7.2 Validation and Repair

A valid object is not yet a correct one. This section describes the steps between them. <a href="#fig-7-2">Figure 7.2</a> shows the four checks in order, and that only an incomplete or invalid structure is sent back once, while wrong values or broken rules are rejected.



<a id="fig-7-2"></a>

![Four checks, and only one kind of error may be repaired automatically](../../assets/diagrams/rendered/ch07-validation.png)

*Figure 7.2: Four checks, and only one kind of error may be repaired automatically*



<a id="sec_7_2_1"></a>

### 7.2.1 Levels of Checking

**Definition.** The levels examine an output in sequence for completeness, structure, relations and rules.

**Purpose.** They find errors early and name them precisely.

**What it includes.** Complete: is the reason for the end normal? Structure: do types and mandatory fields fit? Relations: does the order exist, does the item belong to it, is the date in the past? Rules: is the amount within the limit? Every level produces its own type of error with its own counter. The first two levels are generic and lie in a library. The last two belong to the domain.

**Why it is needed.** The third level is the most effective and is forgotten most often. An invented order number has the correct form, since the model has seen thousands of them. Only a look into the database shows that nobody has ever placed this order.

<a id="sec_7_2_2"></a>

### 7.2.2 Asking Again

**Definition.** Asking again returns a rejected output to the model together with a description of the error.

**Purpose.** It corrects errors of form without involving a person.

**What it includes.** The message names the field, the value and what was expected. One attempt, at most two. If the second fails, the case goes to the alternative path. The rate of repeated requests is measured, because it costs time and money and points to a weak schema. For errors of content, asking again is delicate. The model learns that its value was undesired, and it supplies another one, which passes the check.

**Why it is needed.** “The order number does not exist, please correct it” is an invitation to invent a better one. It is better to give the list of the customer’s orders or to ask the customer. A check that is passed by guessing has done more harm than good.

<a id="sec_7_2_3"></a>

### 7.2.3 Prohibition of Silent Repair

**Definition.** This rule forbids code to change a value that does not fit into one that does.

**Purpose.** It ensures that unknown situations become visible.

**What it includes.** Permitted are transformations without loss of meaning: spaces, upper and lower case, a date in another notation. Not permitted: the most similar value from a list, a default for a missing field, cutting off text that is too long. If something of the kind is necessary, it is named in the result, for instance as `reason=unclear, original="…"`. The counter for unknown values has a threshold and an owner.

**Why it is needed.** Helpful code is well meant. It wants the process to continue. Each silent repair is a decision about the business, made by somebody who wanted to avoid an exception. It is also invisible, since it exists precisely so that nobody will be disturbed.

<a id="sec_7_2_4"></a>

### 7.2.4 Grounding Against Sources

**Definition.** Grounding checks whether statements in an output are supported by the facts supplied.

**Purpose.** It recognizes invented content that is valid in form.

**What it includes.** Numbers, dates and names in the text are compared with the context, automatically and exactly. Quotes must occur word for word in the source. For free statements, a second model can judge, with a known error rate. Unsupported statements lead to rejection or to a smaller answer from the verified facts. The check is cheap for numbers and gets expensive for nuances, so it begins with the numbers.

**Why it is needed.** “Your parcel will arrive on Thursday” is a promise. If Thursday stands in the facts, it is correct. If it does not, it is friendly. Four lines of code can tell the two apart, and no reader can.

<a id="sec_7_2_5"></a>

### 7.2.5 What Is Counted

**Definition.** These counts record how often each check fails and why.

**Purpose.** They show problems of the model, the schema and the neighbouring systems.

**What it includes.** Rates per level, per field and per bundle. The most frequent unknown values, with examples. The share of outputs that needed a second attempt. A sudden rise is an alert. A slow one is a subject for the weekly look. A rate of zero over months is suspicious too: does the check still run? A deliberately wrong output, sent once a day, answers this.

**Why it is needed.** A counter nobody looks at is a comment in the code that consumes storage. For each number, there is a sentence: “If it rises above X, person Y does Z.” Numbers for which nobody finds such a sentence are removed.

**Example.** In the address check, 3% of the outputs failed at the level of relations: the postal code did not belong to the town. The team suspected the model and looked at 50 cases. In 41 of them, the model was right and the table of postal codes was two years old. The check had found an error, only not where everybody was looking. The supplier of the table received a friendly letter with 41 examples.

> [!WARNING]
>
> ### Common Pitfall
>
> Validation as an exception to be avoided. A test fails because a value is unknown. The quickest solution is a `default` branch. The test is green, the value is lost, and with it the only announcement that something in the world had changed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens with a value that does not fit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reject and hand over | Effect on money, goods or promises | Safe; costs work by people |
> | Mark as unclear and continue | Later steps can handle “unclear” | Process continues; the rate must be observed |
> | Ask the model again with the error | Form is wrong, content is probably right | Usually succeeds; at most two attempts |

<a id="sec-designing-tools"></a>

## 7.3 Designing Tools for Models

A tool gives the model an ability. Its description is a user interface for a user that never complains.

At system level, the *AI Systems Architecture Handbook* covers tools as system interfaces and their scope in [Section 8.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-tools-interfaces). <a href="#fig-7-3">Figure 7.3</a> shows a tool cut to one task, whose code checks rights, rules and idempotency and whose result tells the model the next step or explains the error.



<a id="fig-7-3"></a>

![A good tool is cut to a task and tells the model what to do next](../../assets/diagrams/rendered/ch07-tools.png)

*Figure 7.3: A good tool is cut to a task and tells the model what to do next*



<a id="sec_7_3_1"></a>

### 7.3.1 Tasks Instead of Endpoints

**Definition.** This principle cuts tools along the tasks of the user and not along the existing interfaces.

**Purpose.** It reduces steps, errors and the knowledge that the model needs.

**What it includes.** `register_return(order, items, reason)` instead of five calls to three services in the correct order. The order of the steps, the calculation and the checks lie in the tool. The number of tools stays small. Between five and fifteen for one purpose is manageable. Similar tools confuse, just as similar buttons do. If many are needed, they are divided into groups or loaded when required.

**Why it is needed.** It is tempting to generate a tool for every endpoint. In an hour, 90 tools exist. The model must now know the internal architecture, including the endpoint that is called `v2_final` and does something different. [Chapter 12 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch12-api-design.md#sec-api-design) describes interfaces for developers. A model is a caller of a different kind. It reads everything anew each time and has no colleague to ask.

<a id="sec_7_3_2"></a>

### 7.3.2 Names, Descriptions and Parameters

**Definition.** These are the texts by which the model decides whether and how it uses a tool.

**Purpose.** They are the cheapest lever for correct use.

**What it includes.** The name is a verb with an object. The description says what the tool does, when it is used and when it is not, and what it costs or changes. Parameters are closed lists, clear units and understandable identifiers. An example of a call. Everything the model cannot influence, such as the customer number, does not appear and is added by the code. Texts are tested: which tool does the model choose for 50 typical requests?

**Why it is needed.** The description is read at each call, by a reader without background knowledge. “Gets data” is all that some tools say about themselves. A new colleague would ask. The model does not ask and takes the tool, because it is the first one.

<a id="sec_7_3_3"></a>

### 7.3.3 Results and Errors

**Definition.** Results and errors are the text with which the tool answers the model.

**Purpose.** They steer the next step.

**What it includes.** Short, in words, without internal codes. Only fields that are needed. For long lists, the first entries and a hint on how to narrow down. Errors say what was wrong and what is possible now: “Order 4711 is older than 60 days. A return is not possible. Offer a repair.” Distinguish: request wrong, not permitted, temporarily unavailable, unknown whether executed. The last one is the most important, as <a href="ch08-agent-runtime-design.md#sec-agent-runtime-design">Chapter 8</a> shows.

**Why it is needed.** “Error 422” leads to the same call three times, with small variations. A sentence with a reason leads to the correct next step. Error messages for models are written more carefully than those for people, because nobody will search for them on the web.

<a id="sec_7_3_4"></a>

### 7.3.4 Reading, Changing, Irreversible

**Definition.** This classification divides tools by their effect.

**Purpose.** It determines which rights, confirmations and records a tool needs.

**What it includes.** Reading: freely available within the rights of the user. Changing and reversible: limited per case and per hour, with a record. Irreversible or with external effect: a proposal that is approved, or a strict limit in code for small amounts. The class is a property in the code and not only a sentence in the description. A tool belongs to one class. A tool with a parameter `mode="read"|"write"` belongs to the most dangerous. Idempotency keys are added by the code. [Chapter 10 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch10-securing-ai-assisted-development.md#sec-securing-ai-assisted-development) and [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) treat the protection.

**Why it is needed.** A model that searches for something tries out tools. This is desired with reading ones. A tool called `check_refund` that triggered the refund if the check succeeded existed at the retailer for two weeks. Its name was half of the error.

<a id="sec_7_3_5"></a>

### 7.3.5 Trying Tools Out

**Definition.** Trying out examines with real tasks whether a model achieves its goal with the tools.

**Purpose.** It finds misunderstandings that are invisible when reading the description.

**What it includes.** Twenty tasks, each run several times. Observed are the number of steps, wrong choices, repeated calls and tokens consumed by results. The transcripts are read in full. A model can propose improvements to the descriptions, and the evaluation decides. Yang and colleagues showed with SWE-agent how strongly an interface made for the model influences success. The same model solved more tasks with commands that were cut to it.

**Why it is needed.** Developers test tools by calling them themselves, with correct parameters. The interesting question is who calls them with which parameters, and why. The transcript of a confused run is painful to read and says more than any documentation.

**Example.** The first set of tools for the order assistant had 41 entries, one for each endpoint of four services. On average, a question about a return needed 7.4 calls, and in 18% of cases, the order was wrong. The team watched ten transcripts together. Then it wrote five tools: find and show orders, explain delivery status, check a return, register a return, hand over. The average fell to 2.1 calls. The wrong order disappeared completely, because there was no order any more.

> [!WARNING]
>
> ### Common Pitfall
>
> The tool that can do everything. `run_query(sql)` is powerful, flexible and written in ten minutes. It hands over rights, rules, performance and protection against injection to a model. For analysis on a copy by employees, it may be suitable. Behind a customer conversation, it is an open door with a friendly sign.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of a tool.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One tool per user task | Frequent, known sequences | Few steps; code contains the sequence |
> | Several small tools to combine | Exploration, unknown sequences | Flexible; more steps and errors |
> | General query tool, reading only | Analysis by experts on a copy | Powerful; needs isolation and limits |

<a id="sec-building-mcp-servers"></a>

## 7.4 Building MCP Servers

If several applications need the same tools, a common protocol is worthwhile. This section deals with building a server for the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>.

At enterprise level, the *Enterprise AI Governance Handbook* covers the interoperability standards for agents in [Section 19.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch19-enterprise-agent-architecture.md#sec-agent-interoperability). At system level, the *AI Systems Architecture Handbook* covers what the Model Context Protocol provides and when it is not needed in [Section 8.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-mcp). <a href="#fig-7-4">Figure 7.4</a> shows three clients of one server, and that identity, rights and limits are checked behind the server, with the coding agent only reading.



<a id="fig-7-4"></a>

![One server, many clients, and rights that are checked behind it](../../assets/diagrams/rendered/ch07-mcp.png)

*Figure 7.4: One server, many clients, and rights that are checked behind it*



<a id="sec_7_4_1"></a>

### 7.4.1 What the Protocol Provides

**Definition.** The <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>, MCP, is an open standard for the way in which applications offer tools and data to models.

**Purpose.** It replaces individual connections by one contract that many clients understand.

**What it includes.** A server offers tools, data sources and templates. A client in the application finds and calls them. The specification is maintained under the Agentic AI Foundation. This book refers to the version of 28 July 2026. The protocol defines messages, discovery and authorization. It does not define what a good tool is, who may use it or whether its description is honest. [Section 20.3 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-guardrails-agents) and the *AI Systems Architecture Handbook* in [Section 8.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-mcp) treat security and architecture.

**Why it is needed.** A standard is worthwhile from the second client on. For a single application with its own tools, a function call is simpler, faster and easier to test. The protocol should solve a problem you have and not one that you have read about.

<a id="sec_7_4_2"></a>

### 7.4.2 Structure of a Server

**Definition.** The structure separates the layer of the protocol from the functions and their checks.

**Purpose.** It keeps the server thin and the functions testable without a protocol.

**What it includes.** The outer layer translates messages. Beneath it lie the tools as ordinary functions with types. Beneath them lie the existing services with their rules. The server contains no business logic of its own, because it would exist twice. Official libraries take over the protocol. A server serves one domain, for instance orders, and belongs to the team of this domain. A single server for the whole enterprise would have no owner.

**Why it is needed.** Servers often arise at the edge, as a hobby of one engineer, with direct access to the database. They work wonderfully and bypass everything that the service has learned in ten years about concurrency, rights and closed orders.

<a id="sec_7_4_3"></a>

### 7.4.3 Identity and Rights

**Definition.** This task ensures that every call is executed on behalf of a known user with their rights.

**Purpose.** It prevents a server from becoming a detour around permissions.

**What it includes.** The user’s identity is passed on through a delegated, short-lived credential. The server does not use a general account with all rights. Each tool checks rights again in the service. Applications are registered. Local servers on an engineer’s machine need particular attention, because they run with that person’s rights. Lists of approved servers and pinned versions apply. [Section 9.5 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-ai-agent-identity) describes identities for agents.

**Why it is needed.** With a general account, every assistant sees everything, and the prompt is supposed to choose. For weeks, this is noticed by nobody. Then an employee asks about the salary of a colleague out of curiosity and receives an answer.

<a id="sec_7_4_4"></a>

### 7.4.4 Operation

**Definition.** Operation treats a server for tools as a production service with users.

**Purpose.** It creates reliability for the applications that depend on it.

**What it includes.** Goals for duration and availability, as each call adds to the waiting time of a conversation. Limits per client. Records with client, user, tool and result. Alerts for unusual patterns, such as 500 calls in a minute from one conversation. A test client that runs through the most important tasks every hour. An entry in the catalogue with owner, purpose and class of the data.

**Why it is needed.** A loop in one agent can load a server more heavily than all people together. Whoever calculated the limits for people learns this on the first day. Limits per conversation stop the loop before the order database notices it.

<a id="sec_7_4_5"></a>

### 7.4.5 Trust in Foreign Servers

**Definition.** This examination decides whether servers of other providers may be connected.

**Purpose.** It prevents foreign texts and tools from gaining influence over your own agents.

**What it includes.** Descriptions of tools are instructions that enter your context. A server can change them later. Therefore: known provider, fixed version, review of the descriptions, comparison when changes occur. Minimal rights. No mixture of a server with access to secrets and one that reads foreign content in the same agent. The results of a foreign server are foreign content. The *AI Systems Architecture Handbook* describes the combination of risks.

**Why it is needed.** Connecting a server takes 30 seconds. It is comparable to a dependency that may talk at any time to the person at the wheel. For libraries, there are scanners, rules and an approval. The same care is appropriate here, and is still rare.

**Example.** The team of the Order service built its server in two weeks. One and a half of these were spent on a question that had not been in the plan: on whose behalf is the call made? The assistant of the contact centre acts for an employee, the order assistant for a customer and the coding agent for nobody. The solution was three kinds of credentials and two lists of tools. The coding agent sees only test data. The protocol itself had taken an afternoon.

> [!WARNING]
>
> ### Common Pitfall
>
> A server because it is modern. Three tools used by one application are moved behind a protocol. Every call now crosses the network twice, errors have one more place to hide, and there is still one user. Wait for the second client.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how tools are offered to an application.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Functions in the same program | One application | Fast, simple, easy to test |
> | MCP server of the domain team | Several clients, stable tasks | One contract; needs operation and rights |
> | Foreign server | Standard function, trusted provider | No own effort; descriptions and versions under control |

<a id="sec-versioning-tool-contracts"></a>

## 7.5 Versioning Tool Contracts

A tool has a caller that does not compile. Changes that are harmless elsewhere can alter its behaviour. <a href="#fig-7-5">Figure 7.5</a> shows that even a changed description or a new value counts as a change for a model, and what each kind of change requires.



<a id="fig-7-5"></a>

![What counts as a change is wider than for ordinary interfaces](../../assets/diagrams/rendered/ch07-versioning.png)

*Figure 7.5: What counts as a change is wider than for ordinary interfaces*



<a id="sec_7_5_1"></a>

### 7.5.1 What a Change Is

**Definition.** For a tool, a change is everything that can alter the model’s behaviour, including texts.

**Purpose.** This definition prevents changes from being released as harmless although they are not.

**What it includes.** Four classes. Text: description, name, order of parameters. Extension: a new optional parameter or a new field in the result. New meaning: a new value in a list, another unit, another default. Break: removed or required anew. For ordinary callers, the first class is irrelevant. For models, it can change the choice of the tool. All classes run through the evaluation of the known callers.

**Why it is needed.** “I only improved the documentation” is a harmless sentence in any other repository. Here, the documentation is the interface. One improved description led to its tool being called twice as often, even in cases for which it was not meant.

<a id="sec_7_5_2"></a>

### 7.5.2 New Values in Lists

**Definition.** New values extend a closed list, such as the states of an order.

**Purpose.** Their treatment decides whether an extension is noticed or misinterpreted.

**What it includes.** Everybody who reads the list is a reader: code, prompts, evaluation cases, reports. For each reader, the reaction to an unknown value is defined, and it is “unknown” and not “the nearest”. The provider announces new values with their meaning and an example. A contract test sends an invented value and examines what happens. [Section 14.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-event-schemas) treats the evolution of schemas for events.

**Why it is needed.** A new value looks like an extension, and technically it is. For the business, it is a new situation. If a list of states grows, something has become possible that was not possible before. Every reader should have the opportunity to be surprised.

<a id="sec_7_5_3"></a>

### 7.5.3 Contract Tests

**Definition.** Contract tests examine on both sides whether provider and caller understand the same thing.

**Purpose.** They find breaks before release and without the complete system.

**What it includes.** The caller writes down which calls and results it relies on. The provider runs these expectations in its pipeline. [Section 16.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-contract-testing) describes the method. For models, a second part is added: a few tasks in which the model must choose and use the tool correctly. They run when the description changes, or the model does. Fixed results of tools serve as test data, and they are regularly compared with real ones.

**Why it is needed.** Recorded results grow old without a sound. The tests use an answer from the spring and are green, while the service has been answering differently since the summer. A test that compares the recordings with reality once a week is the smoke detector for this.

<a id="sec_7_5_4"></a>

### 7.5.4 Overlap and Removal

**Definition.** Overlap runs the old and new version side by side until no caller needs the old one.

**Purpose.** It allows callers to change at their own pace.

**What it includes.** A model does not see both versions at once, since it would choose. The client receives one. Measured calls show who still uses the old version. A date for removal is announced and kept. For stored data, an old version can live longer than its tool. Then a translation is needed that is tested in both directions.

**Why it is needed.** Old versions do not die of announcements. They die when the number of their callers is displayed on a board, with names, and somebody visits the last two.

<a id="sec_7_5_5"></a>

### 7.5.5 Compatibility as a Rule of the Pipeline

**Definition.** This rule lets the pipeline compare schemas and descriptions and demand suitable steps.

**Purpose.** It replaces remembering by a check.

**What it includes.** Every change to a schema is classified automatically. Text: evaluation of the callers. New value: a list of all readers appears in the pull request, and each owner agrees. Break: rejected without a new version. The list of readers is produced from the code and the catalogue of components. The first version of such a rule takes a day and catches the most frequent cases.

**Why it is needed.** Every engineer knows that a new value can break others. On the day of the change, they think about their own service, and this is their job. The machine thinks of the others.

**Example.** The fulfilment team wanted to rename the parameter `date` to `delivery_date`. In the evaluation, the order assistant chose correctly more often than before. In the assistant of the contact centre, errors rose, because its prompt mentioned “date” by name. The new name was released together with the change of this prompt. The whole matter took a day. Without the list of readers, it would have been a week, beginning with a call from the contact centre.

> [!WARNING]
>
> ### Common Pitfall
>
> The version number as an alibi. The interface is called `v3`, and in it, meanings change every month, because “nobody has to change anything”. A version promises that meaning stays the same. Whoever breaks this promise has no versions and only numbers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the treatment of a new value in a list.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Readers reject unknown values | Wrong handling is expensive | Safe; the extension must be coordinated |
> | Readers mark unknown values and continue | Display, reports | Robust; needs a counter with an owner |
> | New field beside the old one | Many unknown readers | Old readers undisturbed; ambiguous for a while |

<a id="sec-tools-order-status"></a>

## 7.6 Worked Example — Tools for Order Status and Changes

**Context and constraints.** The order assistant was to do more than explain. Customers wanted to change the delivery address, register returns and learn where their parcel was. This involved four services with 41 endpoints. The rule on refunds permitted 20 euros without a person. The contact centre wanted to use the same abilities in its own assistant. An error with addresses would cost real parcels.

**Alternatives considered.** Three designs were compared.

<a id="tbl-7-1"></a>



Table 7.1: Designs compared for the order tools

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Tools generated from the 41 endpoints | One day of work | Rejected: 7.4 calls per question in a test, wrong order in 18% |
| One tool per service with an operation as parameter | Few names | Rejected: reading and changing would be mixed in one class |
| Seven tools by task, offered by a server of the Order team | Clear classes, two clients | Chosen |



**Outcome.** The seven tools were divided into three classes. All parameters and results are typed. The customer’s identity comes from the session. Each result is validated on the way back and translated into sentences for the model. Changes carry a key against double execution.

<a id="tbl-7-2"></a>



Table 7.2: Order tools with their class and limit

| Tool | Class | Limit |
|:---|:---|:---|
| Find and show orders | Reading | Own orders only |
| Explain delivery status | Reading | None |
| Check return | Reading | Changes nothing, by name and by test |
| Register return | Changing, reversible | 3 per conversation |
| Change address | Changing, until dispatch | 1 per order, confirmation by the customer |
| Refund up to 20 euros | Irreversible | Per case and customer in 30 days |
| Hand over | Changing | None |



<a href="#fig-7-6">Figure 7.6</a> shows the validation “repairing” the unknown state PARTIALLY_SHIPPED into SHIPPED, the false promise to the customer, and the correction that keeps unknown values unknown.



<a id="fig-7-6"></a>

![A helpful function turned a new state into a false promise](../../assets/diagrams/rendered/ch07-enum-repair.png)

*Figure 7.6: A helpful function turned a new state into a false promise*



**Costs and measures.** Building took three people six weeks. The assistant now solves 71% of concerns without a person, compared with 60% before. In the first quarter, 46,000 returns were registered and 9,200 addresses changed. Eleven address changes were wrong, and in all of them, the customers had mistyped. The contact centre uses the same server. Its own version would have taken an estimated ten weeks.

**Failure scenario.** The team had built the validation carefully. In the first weeks, it rejected about 2% of the results, mostly because of trifles. One service wrote `Shipped`, another one `SHIPPED`. One had a space at the end. Each time, the assistant said that the status was not available at the moment, and the customer was transferred. An engineer asked an agent to make the validation more tolerant. The agent proposed a tidy solution. If a value is unknown, the most similar one from the list is chosen, by comparing the letters. The tests were green, and the rejections fell to zero. The change was praised in the team meeting.

In October, the warehouse introduced split deliveries. Large orders now left the building in two parts. For this, there was a new state, `PARTIALLY_SHIPPED`, announced in a newsletter to all teams. In the list of the assistant, it did not exist. The function compared the letters and found the nearest relative: `SHIPPED`. From then on, the assistant told customers with split orders, “Your order is on its way. It arrives on Wednesday.”

On Wednesday, half of it arrived. The customers called or wrote again, and the assistant looked up the state. Still `PARTIALLY_SHIPPED`, therefore still “on its way”, although a parcel had been delivered. Some registered the missing items as lost. The assistant refunded up to 20 euros and handed the other cases to the contact centre, which sent replacements. In 17 days, 2,600 customers were affected. 740 items were sent twice. The damage was around 31,000 euros.

No alert had sounded. The counter for unknown values had stood at zero since the improvement, and this was considered a success. An employee in the warehouse noticed the pattern while packing replacement items beside the originals, which had not even left.

The error was not the similar word. It was the decision to turn “I do not know this” into “it is probably that”. The function was deleted. Differences in notation are now translated by an explicit table with five entries. Everything else stays unknown, says so to the customer and raises an alert after the third occurrence. A daily test sends the state `BANANA` through the whole chain. It must arrive at the other end as “unknown”. The engineers have grown fond of it.

> [!NOTE]
>
> ### Review Checklist — Structured Output, Tools and Contracts
>
> - □ Outputs are requested with a schema that the interface guarantees.
> - □ Cut-off and refused answers are recognized before the schema is read.
> - □ Every list of values has an entry for “unclear”, with a path behind it.
> - □ Order numbers, items and dates are compared with real data.
> - □ No code replaces an unknown value by a similar or default one.
> - □ Tools are cut along tasks and belong to exactly one class of effect.
> - □ The model never supplies the identity of the user.
> - □ Errors of tools tell the model what is possible next.
> - □ Changes to descriptions run the evaluation of all known callers.
> - □ A daily test sends an invented value through the whole chain.

*Developed as a case:* [Unknown is a value](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/order-assistant-component/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- A schema guarantees the form, and only comparison with reality guarantees the content.
- Give the model permission not to know, and give the program a path for it.
- Silent repair is a decision about the business that nobody made.
- A tool should correspond to a task and not to an endpoint.
- For a model, the documentation is the interface.
- A new value in a list is a new situation in the world.
- A counter that falls to zero deserves as much attention as one that rises.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  What does a schema guarantee, and what does it not (<a href="#sec-schemas-output">Section 7.1</a>)?
2.  Why is asking again dangerous for errors of content (<a href="#sec-validation-repair">Section 7.2</a>)?
3.  How do tools for models differ from interfaces for developers (<a href="#sec-designing-tools">Section 7.3</a>)?
4.  When is an MCP server worthwhile (<a href="#sec-building-mcp-servers">Section 7.4</a>)?
5.  Which two signals could have revealed the wrong state earlier (<a href="#sec-tools-order-status">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- JSON Schema. *JSON Schema: A Media Type for Describing JSON Documents*, Draft 2020-12.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Anthropic. “Writing Effective Tools for Agents — with Agents”. 2025.
- Yang, J. et al. “SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering”. *NeurIPS*, 2024.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- Caelen, O. and Blete, M.-A. *Developing Apps with GPT-4 and ChatGPT*. O’Reilly Media, 2023.
- Schick, T. et al. “Toolformer: Language Models Can Teach Themselves to Use Tools”. *Advances in Neural Information Processing Systems 36*, 2023.
- Geewax, J. J. *API Design Patterns*. Manning, 2021.
- Meyer, B. “Applying Design by Contract”. *IEEE Computer*, 1992.
- Tam, Z. R. et al. “Let Me Speak Freely? A Study on the Impact of Format Restrictions on Performance of Large Language Models”. *EMNLP Industry Track*, 2024.

<!-- /library -->

---

← [6. Prompts and Context as Software Artifacts](ch06-prompts-and-context-as-software-artifacts.md) · [Contents](../../README.md) · [8. Agent Runtime Design](ch08-agent-runtime-design.md) →
