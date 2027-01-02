← [5. Model-Backed Components and Boundaries](ch05-model-backed-components-and-boundaries.md) · [Contents](../../README.md) · [7. Structured Output, Tools and Contracts](ch07-structured-output-tools-and-contracts.md) →

<a id="sec-prompts-context-artifacts"></a>

# 6. Prompts and Context as Software Artifacts

A prompt is a strange thing. It looks like a letter, is written like a note and behaves like a program. It has no compiler, no type checker and no line that fails. If someone changes a word, everything continues to run, only a little differently. Perhaps this is why prompts are treated so carelessly. They stand in strings, tables and dashboards, are changed on a Friday afternoon and are signed by nobody. This chapter treats them as what they are: source code in a language with weak guarantees. It gives them a home in the repository, a structure and an owner. It shows how code assembles the rest of the context and when optimization by a tool is worthwhile. It also shows how a change to a prompt is reviewed. The closing case takes a prompt of 600 lines apart. Reuse, that old virtue, causes the damage there.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Prompts have grown, and nobody dares to delete a sentence.
> - Text is changed in production without a review or a version.
> - Behaviour changes, and nobody can say which change caused it.
> - Context is assembled in several places by joining strings.
> - Several components share pieces of prompts, or would like to.

> [!TIP]
>
> ### Key Takeaway
>
> A prompt is source code. It needs a version, an owner, tests and a review, and its behaviour is known only after it has been measured. Keep it short, assemble the context in typed code, and treat every shared fragment like a library with several callers.

<a id="sec-prompts-version-control"></a>

## 6.1 Prompts Under Version Control

A prompt whose version is unknown cannot be debugged. This section gives prompts a home.

At system level, the *AI Systems Architecture Handbook* covers everything that changes the answer and the release bundle in [Section 20.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch20-deployment-and-release-architecture.md#sec-versioning). <a href="#fig-6-1">Figure 6.1</a> shows that an edit reaches production only as part of a bundle of prompt, model, parameters and schema, and that every answer records that bundle’s version.



<a id="fig-6-1"></a>

![From an edit to a version that every answer can name](../../assets/diagrams/rendered/ch06-prompt-version.png)

*Figure 6.1: From an edit to a version that every answer can name*



<a id="sec_6_1_1"></a>

### 6.1.1 A Place in the Repository

**Definition.** Prompts are stored as files in the repository of the component that uses them.

**Purpose.** This makes changes visible, reversible and connected with the code that depends on them.

**What it includes.** One file per prompt, in a readable text format, with a short head: purpose, owner, model, expected variables. The file lies beside the adapter and not in a central folder for all prompts of the enterprise. Code and prompt change in the same pull request, since they often need each other. The history answers the question of why a sentence is there. A comment in the file is removed before sending and costs no tokens.

**Why it is needed.** In a string between two functions, a prompt is invisible to everybody who could improve it, such as the specialists of the contact centre. In a file with plain text, they read it, find the outdated opening hours and propose a correction. They have never opened the code beside it. Tafreshipour and colleagues examined 1,262 changes to prompts in 243 public repositories. Only 21.9% of them were documented in the commit message.

<a id="sec_6_1_2"></a>

### 6.1.2 The Bundle as a Unit

**Definition.** A bundle combines everything that determines the behaviour of a call: prompt, model with exact version, parameters, schema, tool descriptions.

**Purpose.** It makes behaviour reproducible, as far as it can be reproduced.

**What it includes.** The parts are released together under one number. A change to any of them creates a new bundle. The evaluation refers to the bundle and not to the prompt alone. Model names with “latest” are not permitted, because the bundle would change without a new version. If the context depends on an index or a glossary, their versions are recorded too.

**Why it is needed.** “The prompt is unchanged, and yet the answers are worse.” In most such cases, something else in the bundle has changed: the model behind an alias, the description of a tool, the order of the fields. Whoever versions only the prompt looks in the wrong place for a long time.

<a id="sec_6_1_3"></a>

### 6.1.3 Separate Release of Prompts

**Definition.** Separate release means that a bundle can be put into operation without a new release of the whole application.

**Purpose.** It shortens the reaction time for corrections and allows gradual introduction.

**What it includes.** The bundle is loaded as configuration, with a signature or at least an exact version. The same steps apply as for code: review, evaluation, gradual release, switching back. [Section 21.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-feature-flags) describes flags and gradual delivery. A convenient editor in a web interface is allowed as long as it creates a pull request. An editor that writes directly into production is not.

**Why it is needed.** Specialists want to correct texts without waiting for a release. This is reasonable. If the path through the repository takes a day, a second path arises. It is a text field in an administration page with a button called “Save”.

<a id="sec_6_1_4"></a>

### 6.1.4 Traceability of Every Answer

**Definition.** Traceability connects each answer in operation with the version of the bundle that produced it.

**Purpose.** It allows errors to be explained and effects of a change to be measured.

**What it includes.** Each call records the number of the bundle, a reference to the context used and the reason for the end. Recording follows the rules for personal data. From an answer, one can find the bundle. From a bundle, one can find all answers. This enables the question after a release: what do the 200 differences look like? <a href="ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">Chapter 9</a> describes the telemetry.

**Why it is needed.** A customer complains about an answer from Tuesday. Without a version, the investigation consists of trying it out with today’s prompt. Today it answers correctly. The case is closed, and nobody has learned anything.

<a id="sec_6_1_5"></a>

### 6.1.5 Ownership of Prompts

**Definition.** Ownership determines who may change a prompt, who must agree and who answers for its effect.

**Purpose.** It brings together knowledge of the subject and responsibility for operation.

**What it includes.** The team that operates the component owns the prompt. Specialists contribute content and see the results. Certain parts have special owners, such as the text about allergens or legal notices. This is expressed with the means of the repository, for instance a file with code owners. A prompt without an owner is treated like code without one: it is adopted or deleted.

**Why it is needed.** Prompts attract helpers. Marketing wants a warmer tone, the legal department wants a notice, support wants an exception. Each request is sensible. Without an owner who can say no, the prompt becomes the minutes of all meetings.

**Example.** The search synonyms at the retailer came from a model that ran weekly. In March, a search for “torch” suddenly found only barbecue lighters. It took four days to find the cause. A colleague had tidied up the prompt in the supplier’s console and removed the sentence about British and American usage. There was no version and no announcement, just a very helpful colleague. Since then, the console has been a place for experiments, and its key opens nothing in production.

> [!WARNING]
>
> ### Common Pitfall
>
> The folder of versions by name. `prompt-v2-final-new.txt` lies beside `prompt-v2-final.txt`, and the code reads a third one. The repository already keeps the history. One file per purpose is enough, and the number belongs to the bundle.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the prompts of a component live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the component’s repository, released with it | Normal case, few prompts | Simple; correction needs a release |
> | In the repository, released separately as a bundle | Frequent changes, specialists involved | Fast and traceable; needs loading and checks |
> | In a separate management tool | Many teams, central requirements | Comfortable; versions must be connected with the code |

<a id="sec-prompt-structure"></a>

## 6.2 Structure and Modularity

Long prompts have the same diseases as long functions. This section describes the means against them.

At system level, the *AI Systems Architecture Handbook* covers good instructions, examples and templates in [Section 7.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch07-context-architecture.md#sec-instructions-examples). <a href="#fig-6-2">Figure 6.2</a> shows the order of the prompt, from the stable role and rules to the facts of the case and the question, which is marked as data.



<a id="fig-6-2"></a>

![Stable parts first, variable parts last, each with one task](../../assets/diagrams/rendered/ch06-prompt-structure.png)

*Figure 6.2: Stable parts first, variable parts last, each with one task*



<a id="sec_6_2_1"></a>

### 6.2.1 Parts and Order

**Definition.** The structure divides a prompt into sections with one task each and arranges them from the stable to the variable.

**Purpose.** It makes the text easier to understand for people and models and enables caching of the beginning.

**What it includes.** Role and goal in few sentences. Rules with a reason. Description of the output. Examples. Then the facts of the case and finally the question. Sections have headings or tags. Foreign content is marked as such, so that it is not confused with instructions. This marking helps, and it is no protection against attacks. The stable part stays the same down to the character, since suppliers reuse only an identical beginning.

**Why it is needed.** A date at the very top of the prompt, perhaps as “Today is Tuesday”, makes the beginning different every day. If the time is included, it is different every second. The reuse then never applies, and the bill is several times higher because of one friendly line.

<a id="sec_6_2_2"></a>

### 6.2.2 Few and Clear Rules

**Definition.** This principle limits a prompt to the instructions that demonstrably have an effect.

**Purpose.** It keeps the text understandable and prevents rules from weakening each other.

**What it includes.** Every sentence has a reason and at least one evaluation case that fails without it. Describe the goal instead of every step, because current models infer a great deal. Say what is to be done and not only what is forbidden. Avoid capital letters and threats. They were helpful for earlier models and today tend to lead to exaggeration. Test deletions: remove a section, run the evaluation, and if nothing changes, leave it out.

**Why it is needed.** Prompts grow because additions are safe and deletions feel dangerous. After an incident, one sentence is added. After 40 incidents, there are 40 sentences, half of which concern a model that no longer exists.

<a id="sec_6_2_3"></a>

### 6.2.3 Fragments and Reuse

**Definition.** Fragments are pieces of prompt that are used in several places, such as the tone of the brand or a safety notice.

**Purpose.** They ensure uniformity where uniformity is really required.

**What it includes.** A fragment has a name, an owner and a version. The using prompt names the version, like a dependency. A list shows who uses it. Changes are evaluated with the cases of all users. Reuse is worthwhile for rules that must be the same everywhere. For wording that merely happens to be similar, two copies are better. [Section 2.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch02-design-principles.md#sec-cohesion-coupling) describes the coupling that arises otherwise.

**Why it is needed.** Between two functions, a shared part has an interface that hides the inside. Between two prompts, there is no interface. Every word of the fragment touches every other word in the text. Reuse of prompts is therefore coupling in its strongest form.

<a id="sec_6_2_4"></a>

### 6.2.4 Examples in the Prompt

**Definition.** Examples show the model input and desired output instead of describing them.

**Purpose.** They clarify format, tone and borderline cases, often better than rules.

**What it includes.** Few, varied and correct. They include a difficult case and one in which the correct answer is “I do not know”. They do not come from the evaluation cases, because the measurement would then be worthless. Check whether peculiarities of the examples are copied: if all of them are about kettles, answers become shorter for other things. Examples need care like code. A changed rule makes the old example a wrong instruction.

**Why it is needed.** If a rule and an example contradict each other, the example usually wins. After a change to the rule, somebody searches for the reason for the old behaviour in the rules. It stands 80 lines further down, in quotation marks.

<a id="sec_6_2_5"></a>

### 6.2.5 Templates and Variables

**Definition.** Templates connect the fixed text of a prompt with values that code inserts.

**Purpose.** They separate language and logic and make insertions checkable.

**What it includes.** A simple template language without calculations. Named variables with types. A missing value is an error and not an empty string. A test renders the prompt with typical and extreme values and compares it with a stored version, so that a review shows the complete text. Conditions in the template are used sparingly. More than two of them mean that these are several prompts.

**Why it is needed.** “Dear None, your order None” is funny in a presentation. In a prompt, one does not see it, because the model answers politely anyway. It assumes that there is no order and says so to a customer who has just paid for it.

**Example.** The team tested the 14 capitalized words in the prompt of the order assistant. “NEVER mention competitors” had an effect that nobody wanted. If customers asked about the compatibility of a kettle filter from another brand, the assistant refused to speak about it. With the sentence “Compare our prices with nobody else’s, and answer technical questions about any brand”, it behaved correctly. The reason had done more than the capital letters.

> [!WARNING]
>
> ### Common Pitfall
>
> The prompt as an apology. “Please try to be as accurate as possible, and do not make mistakes.” Such sentences comfort the author. A model that could avoid errors on request would have done so already. Provide facts and check the result instead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how two prompts with similar content are handled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared fragment with a version | Content must be identical, for instance a legal text | Uniform; every change concerns all users |
> | Two independent texts | Similar by chance, different tasks | Independent; double care |
> | Generate the passage from common data | Prices, deadlines, names | Always correct; needs a source in code |

<a id="sec-assembling-context"></a>

## 6.3 Assembling Context in Code

The prompt is the smaller part of what a model receives. The larger part is assembled by code for each call.

At system level, the *AI Systems Architecture Handbook* covers selecting and ordering context for a step in [Section 7.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch07-context-architecture.md#sec-selecting-ordering). <a href="#fig-6-3">Figure 6.3</a> shows the context built by a program that selects by rights within a budget, and that records what it left out as well as what it included.



<a id="fig-6-3"></a>

![The context is the result of a program with a budget](../../assets/diagrams/rendered/ch06-assemble.png)

*Figure 6.3: The context is the result of a program with a budget*



<a id="sec_6_3_1"></a>

### 6.3.1 A Builder with Types

**Definition.** A builder is an ordinary component that creates the context from typed parts.

**Purpose.** It replaces the joining of strings in many places by one testable program.

**What it includes.** Each part has a type, a source, a priority and an estimated size. The builder arranges, shortens and renders. It has no access to the network. The data are loaded beforehand and passed in, so that it can be tested without anything else. [Section 5.5 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch05-domain-centric-architectures.md#sec-functional-core-imperative-shell) describes this separation of a functional core from its surroundings.

``` python
context = (ContextBuilder(budget=6000)
    .fixed(rules)
    .required(order_facts)
    .optional(history, priority=2)
    .optional(passages, priority=1)
    .build())
context.left_out   # -> [Part('history', tokens=1850)]
```

**Why it is needed.** When context is joined in five places, each has its own idea of what comes first and what is cut off. An error then occurs only with long histories, on certain days, in one of the five places.

<a id="sec_6_3_2"></a>

### 6.3.2 Budget and Priorities

**Definition.** The budget limits the size of the context, and the priorities determine what is dropped first.

**Purpose.** It keeps cost and duration predictable and quality stable.

**What it includes.** The budget lies far below the technical limit, because more context does not mean better answers. What is indispensable, such as the facts of the order, is fixed. History is summarized or limited to the last exchanges. Passages are limited in number. If the indispensable part does not fit, the call is rejected and not silently shortened. The *AI Systems Architecture Handbook* describes the budget of the solution, and here it becomes a parameter with a test.

**Why it is needed.** Silent shortening is the most unpleasant form of a loss of data. The system works in the test and with 95% of customers. The remaining 5% have many orders, are therefore the best customers and receive answers based on half of the facts.

<a id="sec_6_3_3"></a>

### 6.3.3 Facts in a Good Form

**Definition.** This task transforms data into a form that a model understands reliably.

**Purpose.** It avoids errors that arise from abbreviations, codes and unnecessary fields.

**What it includes.** Words instead of codes: “delivered on Tuesday, 3 March” instead of `ST=40`. Units and currencies stand beside each number. Only fields that are relevant. Relations are stated: “Item 2 of order 4711”. Dates are calculated by code, such as “17 days since delivery”. Missing values are named: “Delivery date: not known”. The names are the same as in the rules of the prompt.

**Why it is needed.** A complete data record with 140 fields is quickly inserted and works in most cases. Among the fields are `del_dt_1` and `del_dt_2`. One is the planned day and the other one the actual day. The model chooses. In case of doubt, people would have asked.

<a id="sec_6_3_4"></a>

### 6.3.4 Rights and Origin

**Definition.** This rule ensures that the context contains only what the recipient may see, with a note of where it came from.

**Purpose.** It prevents leaks and allows statements to be checked.

**What it includes.** Rights are examined when loading and not left to the prompt. Each part carries its origin and its degree of trust. Text from customers, suppliers and the web counts as foreign. If foreign parts are present, tools with an effect can be switched off for this call. The record names the parts used without copying their content. [Section 20.2 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch20-security-architecture-for-ai-systems.md#sec-securing-models-retrieval) covers the security of data and retrieval.

**Why it is needed.** “Do not mention the internal note” is an invitation. Everything in the context can appear in the output, by accident or on skilful request. The only internal note that is certain to remain internal is the one that was not included.

<a id="sec_6_3_5"></a>

### 6.3.5 Tests of the Context

**Definition.** These tests check the assembled context without calling a model.

**Purpose.** They find most errors of a model-backed function in milliseconds and free of charge.

**What it includes.** Rendered examples in a file, compared at each change. Extreme cases: no order, 60 orders, a name with quotation marks, an empty history. Properties: the facts of the order are always included, the budget is never exceeded, no other customer appears. When an answer is wrong, the first look goes to the rendered context. Could a well-informed person have answered correctly with this text?

**Why it is needed.** Teams test the model and forget what they put into it. In many wrong answers, the model has done its best with a wrong or incomplete context. This is good news, since this part is ordinary software.

**Example.** For the last question, the team held a small competition. Twenty wrong answers were printed out with their context, and two employees of the contact centre had to answer with exactly these facts. In 13 cases, they could not. The delivery date was missing, the status was a code, the returned item was not marked. “We would have asked you what 40 means,” one of them wrote on the sheet. All 13 were repaired in the builder, and the prompt remained untouched.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything into the context. The window is large, therefore the whole customer history goes in. The answers become slower, more expensive and often worse, because the important line lies between 300 unimportant ones. Include what is needed for the question, and let the model request more through a tool.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the model receives additional facts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Loaded beforehand by code | Need is predictable | Fast, testable; sometimes superfluous |
> | Requested by the model through tools | Need depends on the question | Precise; more steps and time |
> | Both: basics beforehand, details on request | Normal case in assistants | Balanced; two paths to test |

<a id="sec-prompt-optimization"></a>

## 6.4 Prompt Optimization and Programming

Can a machine write better prompts? Partly. This section describes when tools help.

At system level, the *AI Systems Architecture Handbook* covers the choice between better instructions, retrieval, tuning and agents in [Section 3.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-prompting-retrieval-tuning-agents). <a href="#fig-6-4">Figure 6.4</a> shows that the optimizer runs hundreds of times against a measure, and that held-back cases and a person’s reading decide whether the result is kept.



<a id="fig-6-4"></a>

![Optimization needs a measure first, and an untouched set at the end](../../assets/diagrams/rendered/ch06-optimization.png)

*Figure 6.4: Optimization needs a measure first, and an untouched set at the end*



<a id="sec_6_4_1"></a>

### 6.4.1 Working by Hand First

**Definition.** Manual improvement means changing a prompt on the basis of analysed errors, one change at a time.

**Purpose.** It creates the understanding without which no tool can be used sensibly.

**What it includes.** Collect 30 errors and sort them by cause. The most frequent cause first. One change, then the evaluation. Notes on what had no effect. Often the solution lies outside the prompt: a missing fact, an unclear category, a rule that belongs in code. Zamfirescu-Pereira and colleagues observed that people without experience try single examples and generalize from them. Engineers do this too, with better tools.

**Why it is needed.** Trying things out with one example is satisfying. The sentence is changed, the example works, the matter is closed. Whether three others stopped working at the same moment remains unknown, because nobody asked them.

<a id="sec_6_4_2"></a>

### 6.4.2 Programs Instead of Texts

**Definition.** In this approach, the task is described as a typed function with input, output and measure, and a tool creates the prompt.

**Purpose.** It separates what is to be achieved from the wording for a certain model.

**What it includes.** DSPy by Khattab and colleagues is a labelled example. The developer writes signatures and modules, and an optimizer selects instructions and examples according to a measure. If the model changes, optimization is run again. The benefit is greatest with several connected steps and clear measures, such as extraction and classification. The generated prompts are results like compiled code. They are stored, versioned and not edited by hand.

**Why it is needed.** Whoever tunes prompts by hand does this work again for every model. The program describes the task, and it survives. This is the old argument for higher programming languages, and it had its opponents then too.

<a id="sec_6_4_3"></a>

### 6.4.3 Measure Before Optimizing

**Definition.** This condition requires a reliable measure before optimization begins.

**Purpose.** It prevents the optimizer from improving the wrong thing with great energy.

**What it includes.** Enough cases, divided into three groups: for developing, for selecting, and untouched for the end. A measure that includes the costs of an error, for instance wrong promises counted five times. Limits for length and price. A judge based on a model is checked against people beforehand. An optimizer finds every weakness of a measure within an hour.

**Why it is needed.** If length is accidentally rewarded, the texts become long. If the judge likes friendly words, they become friendly. The number rises, and customers notice nothing good. Optimization is a machine that takes the measure at its word.

<a id="sec_6_4_4"></a>

### 6.4.4 Prompts Written by Models

**Definition.** Models can write, shorten and criticize prompts for other models or for themselves.

**Purpose.** They save time for drafts and find contradictions that people overlook.

**What it includes.** Useful tasks: find contradictory rules, propose test cases, shorten by half with the same meaning, explain why an answer came about. The explanation is a guess, since a model has no insight into its own workings. The result is a proposal and passes through the same evaluation. People read the final text completely, because they must answer for it. Generated prompts tend to be long and full of emphasis.

**Why it is needed.** A model improves a prompt by adding. After five rounds, it is five times as long and sounds very thorough. The evaluation shows the same value at the first and at the fifth round. Only the price has risen reliably.

<a id="sec_6_4_5"></a>

### 6.4.5 The End of Optimization

**Definition.** This is the point at which further improvement of the wording is no longer worthwhile.

**Purpose.** It directs effort to other levers when this one is exhausted.

**What it includes.** Signs: changes move the value within its normal fluctuation. Errors come from missing facts or from ambiguity in the task. Different experts disagree about the right answer. Then other means help: better context, a different division of the task, a larger model, a clearer rule from the business. Fine-tuning a model is a further possibility with its own costs, and it needs the same cases. The *AI Systems Architecture Handbook* compares these ways in [Section 3.3](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch03-solution-patterns-and-selection.md#sec-prompting-retrieval-tuning-agents) and [Section 4.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-fine-tuning-distillation).

**Why it is needed.** The last three percentage points are the most expensive, and they often do not lie in the text. In one component, a week of work on the wording brought one point. One conversation with the warehouse about the meaning of “partly delivered” brought four.

**Example.** The classification of delivery notes ran through an optimizer for one night. Accuracy on the development cases rose from 87% to 95%, for 31 euros. On the untouched cases, it rose from 88% to 91%. The team was disappointed for a moment and then satisfied: three honest points for one night. The new prompt contained one curious example about frozen peas, chosen by the machine. Nobody could explain it. Without it, the value on the development cases fell by one point, so it stayed, with a comment.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing on the evaluation set. The same 100 cases are used for improving and for proving. The value reaches 98% and does not mean anything any more. Keep a set that is touched only before a release, and refill it from operation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the way to a better prompt.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By hand, based on analysed errors | Beginning, few cases, unclear task | Understanding grows; slow with many variants |
> | With an optimizer and a measure | Clear measure, 100 cases or more | Systematic, repeatable for new models; can overfit |
> | Not the prompt, but facts or task | Errors arise before the model | Often the greatest gain; needs others in the enterprise |

<a id="sec-reviewing-prompts"></a>

## 6.5 Reviewing Prompt Changes

How does one review a sentence? The difference shows one changed word, and the effect is spread over thousands of answers. <a href="#fig-6-5">Figure 6.5</a> shows that a one-sentence pull request is reviewed with the rendered text and the changed answers side by side.



<a id="fig-6-5"></a>

![The reviewer reads the text and the differences in behaviour](../../assets/diagrams/rendered/ch06-prompt-review.png)

*Figure 6.5: The reviewer reads the text and the differences in behaviour*



<a id="sec_6_5_1"></a>

### 6.5.1 What Belongs in the Request

**Definition.** A request to change a prompt contains the reason, the change, the results and the changed behaviour.

**Purpose.** It gives reviewers something they can judge.

**What it includes.** The reason: which observed error is to disappear, with an example? One change per request. The result of the evaluation, before and after, with the range of fluctuation. Ten changed answers side by side, including the worst. The new case that covers the error. Costs and length, if they change. The pipeline creates most of this automatically and writes it as a comment.

**Why it is needed.** “Improved the prompt” with a difference of 40 lines cannot be reviewed. The reviewer reads the text, finds it well written and agrees. Good English is not a property that this review was supposed to check.

<a id="sec_6_5_2"></a>

### 6.5.2 Reading for Behaviour

**Definition.** This way of reading examines what a sentence may cause in unexpected situations.

**Purpose.** It finds side effects that evaluation cases do not cover.

**What it includes.** Questions for each new sentence. To whom does it also apply? What would a very literal person do with it? Does it contradict another one? Does it presuppose a fact that is not always present? Can it be tested? Does it belong in code? An example is “Always offer an alternative”. It is also applied to the customer who writes that their father has died and that they want to return his present.

**Why it is needed.** Authors have one situation before their eyes, and the sentence applies in all of them. The reviewer’s task is to think of the others. This cannot be replaced by a tool, and people from customer service are astonishingly good at it.

<a id="sec_6_5_3"></a>

### 6.5.3 Two Perspectives

**Definition.** Two perspectives combine the knowledge of the subject with the knowledge of the system.

**Purpose.** They ensure that a change is right in content and safe in technology.

**What it includes.** A specialist judges the answers: is this correct, would we say it like that? An engineer judges the change: length, contradictions, cost, effect on other prompts, sense of the evaluation. For small changes, one of them is enough, depending on the kind. Specialists see a simple view with question, old and new answer. They do not have to understand a pipeline.

**Why it is needed.** Without specialists, a prompt becomes technically neat and wrong in content. Without engineers, it becomes right in content and 4,000 words long. Both have been seen, sometimes in the same prompt, one half each.

<a id="sec_6_5_4"></a>

### 6.5.4 Size of Changes and Release

**Definition.** This practice keeps changes to prompts small and introduces them gradually.

**Purpose.** It makes effects attributable and limits the damage of an error.

**What it includes.** One sentence, one request. Model and prompt are not changed at the same time, unless the new model demands it. Release to 5% of the traffic, comparison of the most important rates, then all. Switching back takes a minute and is tried out. After the release, somebody reads 30 real answers. The date is entered in the dashboard, so that later curves can be explained.

**Why it is needed.** Three improvements in one release have one common result. If the value falls, one of them is bad, or two are bad and one good. The team discusses this for a day. Three separate releases would have taken an hour each.

<a id="sec_6_5_5"></a>

### 6.5.5 Emergency Changes

**Definition.** An emergency change corrects harmful behaviour in a shortened process.

**Purpose.** It allows fast action without the loss of all control.

**What it includes.** The first means is a switch: turn off the function or the affected way. The second is going back to the previous bundle. A new sentence is the third, because it has unknown side effects. If it is necessary: two people, a short evaluation with the critical cases, a time limit. On the next working day, it is properly reviewed or removed. The case enters the evaluation.

**Why it is needed.** Under pressure, a sentence is added in capital letters, and it helps. It remains for years, since nobody remembers which emergency it belonged to. A date and a number behind it would have been enough to delete it one day.

**Example.** A pull request added one sentence: “If the customer is annoyed, apologize.” The evaluation remained the same. In the ten changed answers, a specialist saw something else. The assistant now apologized for things that were not the retailer’s fault, such as the weather. In two answers, the apology sounded like an admission of a defect. The sentence became “If we made an error, apologize once and say what happens next”. The review had taken eleven minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Approval because of the total number. “The value is unchanged, therefore harmless.” The average hides that 20 cases improved and 20 others became worse. Always look at the cases that changed, in both directions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the depth of review for a prompt change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One reviewer and automatic evaluation | Typing errors, tone in one place | Fast; limited to a defined list |
> | Specialist and engineer, differences read | Rules, new abilities | Normal case; about 15 minutes |
> | In addition gradual release with observation | Effects on money, safety or many users | Safe; takes one to two days |

<a id="sec-refactoring-prompt"></a>

## 6.6 Worked Example — Refactoring a Six-Hundred-Line Prompt

**Context and constraints.** In two years, the prompt of the order assistant had grown to 600 lines. It had first been cut down and then extended by three teams. It covered orders, returns, deliveries, complaints and gift cards. Five people had left traces in it. It contained 31 rules about returns, some of them twice. Each call cost 9,000 tokens before the customer had said anything. A change in one place regularly altered another one. The assistant could not be switched off, as it handled 11,000 conversations a week.

**Alternatives considered.** Three ways were discussed.

<a id="tbl-6-1"></a>



Table 6.1: Ways compared to refactor the long prompt

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Write a new prompt from scratch | Clean and short | Rejected: hidden knowledge in the old one, no comparison during the work |
| Let a model shorten it | Done in an hour | Rejected as the whole answer: rules disappeared without notice; used for drafts |
| Refactor step by step with evaluation cases | Always working, each step reversible | Chosen |



**Outcome.** The team proceeded as with old code. First came a safety net: 380 real questions with approved answers, plus the 320 existing cases. Then every line was given a mark for its purpose. Lines without an identifiable purpose were removed one by one, and the evaluation decided. Rules moved into code. The rest was cut into modules by topic. A router chooses the topic, so that a call receives only what it needs.

<a id="tbl-6-2"></a>



Table 6.2: The prompt before and after the refactoring

| Measure | Before | After |
|:---|:---|:---|
| Length | 600 lines in one file | 210 lines in 11 modules |
| Tokens per call before the question | 9,000 | 1,900 |
| Correct answers in 700 cases | 90% | 94% |
| Time to first word | 1.9 s | 1.1 s |
| Lines nobody could explain | 140 | 0 |



<a href="#fig-6-6">Figure 6.6</a> shows how one unversioned sentence about tone reached the address check and put text into the second address line of labels.



<a id="fig-6-6"></a>

![One friendly sentence travelled into a component that needed none](../../assets/diagrams/rendered/ch06-shared-tone.png)

*Figure 6.6: One friendly sentence travelled into a component that needed none*



**Costs and measures.** The refactoring took two people five weeks beside their other work. 390 lines disappeared. In 230 of them, the evaluation showed no difference at all. Cost per conversation fell by 58%. The most valuable result was unplanned. New employees read the eleven modules in half an hour and understood what the assistant was supposed to do.

**Failure scenario.** Encouraged by the success, the team looked for more. The section about tone existed in similar form in the order assistant, in the summary of delivery notes and in the address check. It was turned into a shared fragment, `tone`, with eight lines. Everybody was satisfied. Three copies had become one, as one had learned.

Four months later, marketing asked for a warmer voice. Somebody changed the fragment: “Address the customer in a friendly way, and thank them for their information.” The evaluation of the order assistant ran and improved slightly. It was the only evaluation that ran, because the change was made in its repository. Two people reviewed it and liked it. The fragment was loaded by reference, without a version. An hour later, it was active in all three components.

The address check does not talk to anybody. It receives an address, corrects its spelling and returns fields. It had received the section on tone because its prompt had once been copied from the assistant. Now it thanked people for their information. In most cases, the schema prevented this. In the field for the second line of the address, free text was permitted. From that evening on, some parcels carried labels with the line “Thank you for providing your address!” Below it stood the street.

The sorting machine in the distribution centre could not read 1,300 of these labels. The parcels were sorted by hand, on a Friday. The recipients received them one or two days later. Some posted pictures of the friendliest label in the country. The damage was 6,000 euros and a nickname for the team.

The review found no careless person. It found a dependency that nobody had seen. In code, the address check would have imported a library, and the pipeline would have known all three users. The fragment was text, and text does not look like a dependency. The three rules that followed fit on a card. A fragment has a version, and every user names it. A change runs the cases of all users. Before sharing, the question is asked whether the texts *must* be the same or only *are* the same. For the address check, the answer was simple. Its prompt has no tone at all today.

> [!NOTE]
>
> ### Review Checklist — Prompts and Context as Software Artifacts
>
> - □ Prompts live in the repository of the component and have an owner.
> - □ Prompt, model version, parameters and schema form a numbered bundle.
> - □ Every answer records the bundle that produced it.
> - □ Each rule in the prompt has a reason and a case that fails without it.
> - □ Context is assembled by a typed builder with a budget and reports omissions.
> - □ Facts reach the model in words, with units, and only if the recipient may see them.
> - □ Rendered prompts are compared in tests without calling a model.
> - □ Optimization uses separate, untouched cases for the final judgement.
> - □ Reviewers see changed answers side by side and not only a total.
> - □ Shared fragments have versions, and a change runs the cases of all users.

*Developed as a case:* [Unknown is a value](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/order-assistant-component/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- A prompt is source code in a language with weak guarantees.
- Only the bundle of prompt, model, parameters and schema has a behaviour.
- Additions feel safe and deletions feel dangerous, so prompts grow unless somebody tests deletions.
- Many wrong answers are caused by a wrong context, and this is ordinary software.
- An optimizer takes the measure at its word.
- Reviewing a prompt means reading changed behaviour.
- Shared text is a dependency, even if no tool shows it.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  What belongs to a bundle, and why is the prompt alone not enough (<a href="#sec-prompts-version-control">Section 6.1</a>)?
2.  When are two copies of a text better than a shared fragment (<a href="#sec-prompt-structure">Section 6.2</a>)?
3.  How can the assembly of context be tested without a model (<a href="#sec-assembling-context">Section 6.3</a>)?
4.  What must exist before an optimizer is used (<a href="#sec-prompt-optimization">Section 6.4</a>)?
5.  Which information would have revealed the three users of the fragment (<a href="#sec-refactoring-prompt">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- Berryman, J. and Ziegler, A. *Prompt Engineering for LLMs*. O’Reilly Media, 2025.
- Huyen, C. *AI Engineering: Building Applications with Foundation Models*. O’Reilly Media, 2025.
- Anthropic. “Effective Context Engineering for AI Agents”. 2025.
- Khattab, O. et al. “DSPy: Compiling Declarative Language Model Calls into State-of-the-Art Pipelines”. *ICLR*, 2024.
- Zamfirescu-Pereira, J. D., Wong, R. Y., Hartmann, B. and Yang, Q. “Why Johnny Can’t Prompt: How Non-AI Experts Try (and Fail) to Design LLM Prompts”. *CHI*, 2023.
- Tafreshipour, M. et al. “Prompting in the Wild: An Empirical Study of Prompt Evolution in Software Repositories”. *MSR*, 2025.
- Sahoo, P. et al. “A Systematic Survey of Prompt Engineering in Large Language Models: Techniques and Applications”. arXiv 2402.07927, 2024.
- Liu, N. F. et al. “Lost in the Middle: How Language Models Use Long Contexts”. *Transactions of the Association for Computational Linguistics*, 12, 2024.
- Brown, T. B. et al. “Language Models Are Few-Shot Learners”. *NeurIPS*, 2020.
- White, J. et al. “A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT”. arXiv 2302.11382, 2023.

<!-- /library -->

---

← [5. Model-Backed Components and Boundaries](ch05-model-backed-components-and-boundaries.md) · [Contents](../../README.md) · [7. Structured Output, Tools and Contracts](ch07-structured-output-tools-and-contracts.md) →
