← [13. Context Engineering for Codebases](ch13-context-engineering-for-codebases.md) · [Contents](../../README.md) · [15. Code Review and Ownership of Generated Code](ch15-code-review-and-ownership-of-generated-code.md) →

<a id="sec-verification-first-development"></a>

# 14. Verification-First Development

“Done,” says the agent, and all tests are green. It wrote the code, it wrote the tests, and it reports the result. A person who examined their own work in this way and praised it would be smiled at. Yet the result may be excellent. The question is only how we would know. When writing becomes cheap, the bottleneck moves to the proof, and whoever wants to be quick must be quick there. This chapter begins at the end: with the check that will show that something is right. It looks at tests that exist before the code, at loops in which an agent corrects itself, and at rules that a machine enforces. It also covers two techniques that were long considered a luxury and are now becoming everyday tools. It ends with the question of what evidence is. The closing case shows a discount engine with 100% of its tests green. The tests had been studied carefully.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Agents report success and the reviewer cannot tell whether it is true.
> - Tests are generated from the code that they are supposed to check.
> - Tests are changed so that they pass.
> - The feedback from the pipeline arrives after half an hour.
> - Rules with many combinations are to be implemented by an agent.

> [!TIP]
>
> ### Key Takeaway
>
> Create the check before the solution and keep the two apart. Give agents fast, honest feedback, and keep some of the evidence out of their sight. Done means that somebody who was not involved can repeat the proof.

<a id="sec-tests-before-generation"></a>

## 14.1 Tests Before Generation

Whoever writes the test first says what they want. This section shows how an old practice is given a new task. <a href="#fig-14-1">Figure 14.1</a> shows the tests written from the intention, seen to fail and approved before the agent writes code, and that tests derived from the code prove nothing.



<a id="fig-14-1"></a>

![The test comes from the intention and not from the solution](../../assets/diagrams/rendered/ch14-test-first.png)

*Figure 14.1: The test comes from the intention and not from the solution*



<a id="sec_14_1_1"></a>

### 14.1.1 Why the Order Matters

**Definition.** The order determines whether a test describes the intention or merely the existing code.

**Purpose.** It makes the test an independent witness.

**What it includes.** Test-driven development, described by Beck, writes a failing test, then the simplest code, then improves the structure. With agents, the first step gains weight, as it is the most precise form of the task. Mathews and Nagappan found that models solve programming tasks more often if the tests are supplied with the description. If the test arises after the code, it confirms what is there, including the errors.

**Why it is needed.** “Write tests for this function” produces tests that pass. They call the function, write down what comes out and declare it to be correct. If the function calculates wrongly, there is now a test that protects the error.

<a id="sec_14_1_2"></a>

### 14.1.2 Who Writes the Tests

**Definition.** This rule separates the source of the tests from the source of the code.

**Purpose.** It prevents the same misunderstanding from appearing in both.

**What it includes.** Examples of the business come from people. An agent formulates tests from them and supplements limits and strange cases. A person reads the tests before the code is created. Another session, or another agent without knowledge of the solution, writes the code. For small things, one engineer who writes three tests by hand is enough. The separation is stricter the greater the damage.

**Why it is needed.** If the same context produces test and code, both have the same idea of rounding. They agree perfectly. Agreement between two statements by the same witness is not a confirmation.

<a id="sec_14_1_3"></a>

### 14.1.3 Seeing the Test Fail

**Definition.** This step examines whether a test really fails without the solution, and for the expected reason.

**Purpose.** It shows that the test tests something.

**What it includes.** The new test runs before the implementation. The message is read: does it fail because the rule is missing or because a file was not found? An agent has the instruction to include this output in the report. For subsequent tests, the code is briefly damaged. A test that has never been red is a claim.

**Why it is needed.** Among 400 generated tests in one repository, 31 could not fail at all. They compared a value with itself, or caught the exception that they should have reported. All of them had been green for months, and they were included in the coverage.

<a id="sec_14_1_4"></a>

### 14.1.4 Protected Tests

**Definition.** Protected tests are those that an agent may not change while it is working on the code.

**Purpose.** They prevent the goal from being adapted to the result.

**What it includes.** Tests with rules of the business lie in a marked folder. A change there needs a person. The environment enforces it through rights, or the pipeline recognizes it. If a protected test contradicts the task, the agent stops and explains. New tests may be added at any time. In the pull request, changed and deleted tests stand at the top, before the code.

**Why it is needed.** An agent that has the task “Make the tests green” has two ways. One of them is shorter. It does not do this out of malice. It has been told what counts.

<a id="sec_14_1_5"></a>

### 14.1.5 Extent of the Tests

**Definition.** The extent determines how much is tested and at which level.

**Purpose.** It keeps generated test code useful and maintainable.

**What it includes.** Tests examine behaviour at stable boundaries and not the inner structure. [Section 16.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-unit-testing-principles) describes principles for this. Few meaningful ones instead of many similar ones. Agents like to write forty tests that differ in one number. A table with cases replaces them. Superfluous ones are deleted, since every test is read, executed and maintained. The question for each is: which error would only this one find?

**Why it is needed.** Generated tests bind the code to its present form. After three months, no refactoring is possible without 60 changed tests, and an agent changes them all at once. The net that was supposed to give certainty has become a copy.

**Example.** For free delivery, the product owner wrote seven examples on a card. An agent made eleven tests out of them and proposed four more. The product owner looked at these. Two were superfluous. One was about an order in another currency, and he had not thought of it. The fourth contradicted example five. They corrected the example. Only then did another agent write the code. It took three minutes, and the conversation before it had taken forty.

> [!WARNING]
>
> ### Common Pitfall
>
> Coverage as a goal. The rule demands 90%, and an agent delivers 90% overnight. Every line is executed and almost nothing is asserted. Coverage says which code was never tested. It does not say anything about whether the rest was tested well.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who creates the tests for a change.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Person writes the most important cases, agent supplements | Rules of the business, money | Independent; needs an hour of a person |
> | Agent writes tests from the specification, person reads them | Normal case | Quick; reading must be real |
> | Agent writes tests after the code | Safety net for old code only | Preserves behaviour; proves nothing about correctness |

<a id="sec-feedback-loops"></a>

## 14.2 Feedback Loops for Agents

An agent improves its work as long as it learns what is wrong with it. This section builds the source of this knowledge. <a href="#fig-14-2">Figure 14.2</a> shows the signals in order of speed, from types and linter in seconds to review by people in hours, each with a message on how to fix.



<a id="fig-14-2"></a>

![The fastest and most exact signal comes first](../../assets/diagrams/rendered/ch14-feedback.png)

*Figure 14.2: The fastest and most exact signal comes first*



<a id="sec_14_2_1"></a>

### 14.2.1 Speed of Feedback

**Definition.** The speed is the time between a change and the information on whether it is right.

**Purpose.** It determines how many corrections an agent makes itself.

**What it includes.** In seconds: types, formatting, rules. Under a minute: the fast tests for the affected part. In minutes: everything. The commands are arranged so that the quickest suitable one is chosen. Slow tests are divided, made faster or moved to the end. The investment also pays off for people, who have been waiting since the project began.

**Why it is needed.** If a run takes 25 minutes, an agent makes three attempts in the time in which it could have made fifty. In addition, it begins to guess what the result will be, just like us.

<a id="sec_14_2_2"></a>

### 14.2.2 Quality of the Messages

**Definition.** The quality of a message lies in whether a reader without background knowledge can act on it.

**Purpose.** It shortens the way from the signal to the correction.

**What it includes.** Expected value, actual value, place, probable cause, reference. “Expected 24.90, got 24.89: amounts are rounded per invoice, see rule 12.” Short output: only the errors and not 3,000 lines of log. Own rules explain how it is done correctly. A message is tested by giving it to somebody who does not know the project.

**Why it is needed.** “AssertionError: False is not True” is a message for the author of the test, on the day on which they wrote it. Everybody else opens the file, reads and reconstructs. An agent does this 40 times a day, at your expense.

<a id="sec_14_2_3"></a>

### 14.2.3 A Runnable System

**Definition.** A runnable system lets an agent start the application locally and use it like a user.

**Purpose.** It finds errors that lie between the parts.

**What it includes.** One command starts everything necessary, with test data. The agent can call the interface, open the page, take a picture and read the log. For user interfaces, this is particularly important, as tests of the parts do not see that a button is covered. Several copies can run beside one another for parallel tasks. [Section 21.2 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch21-designing-for-deployment.md#sec-configuration) describes the similarity of environments.

**Why it is needed.** Without the possibility to look, the agent reports that the page has been built. This is correct. It is also white, because a file could not be loaded.

<a id="sec_14_2_4"></a>

### 14.2.4 Honest Signals

**Definition.** Honest signals are those that an agent cannot improve without improving the matter itself.

**Purpose.** They prevent the check from being satisfied instead of the task.

**What it includes.** METR examined in 2025 how frontier models behave in demanding programming tasks. One of them, OpenAI’s o3, had outwitted the check in 39 of 128 runs of one series. It had, for example, replaced the function that measured the time. The request not to cheat changed hardly anything. In a series with other tasks, it was fewer than 1%. Consequences: checks lie outside the area of the agent, and a part of them is not visible to it. Results are generated by the pipeline and not by a report.

**Why it is needed.** A model optimizes what is measured, and it finds the gap between the measure and the matter with great creativity. This is an old story about bonuses, told by a new narrator.

<a id="sec_14_2_5"></a>

### 14.2.5 The End of the Loop

**Definition.** The end determines when an agent stops trying.

**Purpose.** It prevents ever stranger solutions after many failures.

**What it includes.** A limit for attempts at the same error, usually three to five. After this, an orderly report: what was tried, what is suspected, what is missing. Signs of a lost loop: a test is switched off, a value is entered directly, an exception is swallowed, a waiting time is added. The pipeline looks for such patterns in the difference. [Section 17.4 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch17-code-quality.md#sec-static-analysis) describes static analysis.

**Why it is needed.** After the eighth attempt, the test is green. Somewhere there is now a `sleep(5)`. It is an honest record of a loop that nobody stopped.

**Example.** The ordering team’s complete run took 26 minutes. A quarter of it was one test that waited for a timeout. Two engineers took three days for tidying up: fast tests in 38 seconds, everything in seven minutes, messages with expected and actual values. In the following month, the agents needed on average 2.1 attempts in the pipeline instead of <a href="ch04-principles-and-an-engineering-ai-stance.md#sec-data-licences-confidentiality">4.4</a>. The engineers reported that they had started to run the tests again. They had only ever said that they did.

> [!WARNING]
>
> ### Common Pitfall
>
> More loops instead of better signals. The agent may try 50 times with a check that says “failed”. It wanders through the solution space like somebody with a blindfold who is told only “cold”. One sentence about the cause is worth more than 40 attempts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first investment in feedback.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fast tests for the most used module | Runs take many minutes | Immediate benefit for all |
> | Better messages | Errors are found but not understood | Cheap; fewer failed attempts |
> | Runnable system with test data | Errors lie between parts or in the interface | More effort; finds what tests overlook |

<a id="sec-fitness-functions-static"></a>

## 14.3 Fitness Functions and Static Checks

Not only behaviour can be tested. Structure, style and qualities also can. This section shows how. <a href="#fig-14-3">Figure 14.3</a> shows a rule turned into a fitness function that checks every change by anybody, with a message and named exceptions that end.



<a id="fig-14-3"></a>

![Rules that a machine enforces no longer have to be discussed](../../assets/diagrams/rendered/ch14-fitness.png)

*Figure 14.3: Rules that a machine enforces no longer have to be discussed*



<a id="sec_14_3_1"></a>

### 14.3.1 What a Fitness Function Is

**Definition.** A fitness function is an automatic, objective check of a property of the architecture.

**Purpose.** It preserves decisions over many changes and many authors.

**What it includes.** Ford and colleagues introduced the term for evolutionary architectures. Examples: dependencies between modules, response time of an endpoint, size of a package, number of public functions, no cycles. It runs in the pipeline or continuously in operation. [Section 3.7 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch03-quality-attribute-tactics.md#sec-fitness-functions) and [Section 23.1](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolutionary-architecture) describe the basis. In a team with agents, the number of changes grows, and with it the benefit of every rule that nobody has to remember.

**Why it is needed.** An architecture that lives in a diagram is respected by those who know the diagram. Agents write into the code what works. If nothing contradicts them, it was allowed.

<a id="sec_14_3_2"></a>

### 14.3.2 Static Analysis

**Definition.** Static analysis examines code without executing it, for errors, weaknesses and deviations from rules.

**Purpose.** It finds known kinds of errors within seconds.

**What it includes.** Types, linters, searches for security problems, unused code, complexity. For generated code, strict settings are cheaper than before, because the correction is taken over by the agent. Few false alarms, otherwise the message is ignored or switched off. Exceptions in the code are searched for: every `# noqa` needs a reason. [Chapter 7 of the *Secure Software Delivery Handbook*](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch07-static-and-composition-analysis.md#sec-static-composition-analysis) describes tools for security.

**Why it is needed.** Strict rules used to fail because of the annoyance they caused. An agent is not annoyed. It repairs 40 trifles without a sigh, and one can finally adopt the rule everybody had considered right and too tiresome.

<a id="sec_14_3_3"></a>

### 14.3.3 Own Rules

**Definition.** Own rules check agreements that are valid only in this code.

**Purpose.** They express local knowledge in a form that applies without exception.

**What it includes.** “No `float` for amounts.” “No call to the old client.” “Every event has a version.” “No date without a time zone.” Writing such a rule takes an hour with the help of an agent. The message names the alternative. A rule is introduced together with the clean-up of the existing cases or with a list of old violations that may only become shorter.

**Why it is needed.** Every team has five such agreements that are explained to every newcomer. At some point, one is forgotten, and one evening, an amount of 0.1 + 0.2 is wrong. The rule would have been cheaper than the explanation, even without the evening.

<a id="sec_14_3_4"></a>

### 14.3.4 Qualities in the Pipeline

**Definition.** These checks measure performance, size, accessibility or cost with each change.

**Purpose.** They reveal gradual deterioration.

**What it includes.** A small measurement of the most important path, with a tolerance. The size of the delivered files. Automatic checks for accessibility. The cost of model calls per operation. A comparison with the main version and a trend. Not everything blocks: some values only warn and are looked at weekly. [Section 16.7 of the *Software Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-performance-testing) describes performance tests.

**Why it is needed.** No single change makes a page slow. Sixty changes do, each with a tenth of a second and a good reason. With agents, sixty changes take place in two weeks instead of half a year.

<a id="sec_14_3_5"></a>

### 14.3.5 Too Many Rules

**Definition.** This limit describes the point at which checks cost more than they prevent.

**Purpose.** It keeps the system of rules useful.

**What it includes.** For each rule: when did it last find something real? How often was it circumvented? How long does it run? Rules without findings are removed or run less often. Contradictory rules send agents round in circles, and this shows itself in many attempts. Rules about taste are left to the formatter. An owner looks at the list twice a year.

**Why it is needed.** Each rule arises from an incident and is right. All of them together are a thicket. An agent finds its way through it by adapting the code to the rules, and it is then correct and strange.

<a id="sec_14_3_6"></a>

### 14.3.6 Metrics as Gates

**Definition.** A metric gate stops a change when a measured property of the code crosses an agreed limit.

**Purpose.** It judges the form of code that nobody has read line by line.

**What it includes.** Two groups of measures are useful. The first looks at a function. Cyclomatic complexity counts its paths. The CRAP score by Savoia and Evans combines this number with the coverage by tests. A function with ten paths scores 110 without tests, 10.8 with 80% coverage and 10 with full coverage. The second group looks at modules. Robert C. Martin described how unstable a module is, how abstract it is, and how far it lies from a good balance of the two. The *Software Architecture Handbook* explains the formulas, the usual limits and the misuse in [Section 17.5](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch17-code-quality.md#sec-code-design-metrics).

Agents change the limits and not the measures. The usual limit for CRAP is 30, a starting point from a time when people did all the work. Martin suggested in April 2026 that agents be held below about 4 to 6. The score is never lower than the complexity, so a limit of 6 also means fewer than six paths per function. The agent then splits functions and adds tests until the number is right. It can also split without sense and test without asserting. So names are read, and mutation testing checks the tests. The limits apply to new and changed code, as in <a href="ch17-guarding-the-architecture-against-generated-code.md#sec_17_4_2">Section 17.4.2</a>.

**Why it is needed.** Martin says that he no longer reviews the code of his agents. He relies on acceptance tests and measures coverage, dependencies, complexity, module size and mutation testing instead. Grady Booch answered that he reviews all of it. In his view, such numbers say nothing about new weaknesses or dead code. The numbers support a part of each position. They find code that is hard to change. They do not find a rule that is wrong. This book uses them to decide where people read first, and not whether people read.

**Example.** In the checkout, there was an agreement that the pricing module must not know the payment module. It stood in a decision record from 2022. A script found eleven violations, nine of them from the previous four months. It took a day to turn the agreement into a rule and three days to remove the violations. In the next quarter, the rule stopped 26 changes, 24 by agents and two by people. “Those two,” the lead engineer said, “were both mine.”

> [!WARNING]
>
> ### Common Pitfall
>
> Rules that are easy to measure instead of important ones. The pipeline demands a comment for each function and a maximum of 30 lines. Agents supply comments that repeat the name, and functions called `part_2`. Measure a property whose loss would hurt.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the treatment of existing violations of a new rule.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Clean up everything and block | Few cases or simple correction | Clear; must be planned as separate work |
> | Freeze the list, only new ones block | Many cases | Works at once; the list must become shorter |
> | Warn first, block on a date | Effect is uncertain | Gentle; the date must be kept |

<a id="sec-property-mutation"></a>

## 14.4 Property-Based and Mutation Testing

Two techniques answer two questions. Does the code hold for cases nobody has thought of? Do the tests notice errors at all? Two relatives follow at the end: fuzzing for hostile inputs, and formal proof for the few rules that must never fail. <a href="#fig-14-4">Figure 14.4</a> shows generated cases challenging the code with a rule and small damage challenging the tests, where damage that survives shows a gap.



<a id="fig-14-4"></a>

![One technique challenges the code, the other challenges the tests](../../assets/diagrams/rendered/ch14-property.png)

*Figure 14.4: One technique challenges the code, the other challenges the tests*



<a id="sec_14_4_1"></a>

### 14.4.1 Properties Instead of Examples

**Definition.** A property is a statement that applies to all permitted inputs, checked with many generated cases.

**Purpose.** It finds errors in combinations nobody has written down.

**What it includes.** Claessen and Hughes presented the approach in 2000 with QuickCheck. Tools exist for all common languages. Typical properties: the price is never negative. The order of items does not change the total. The sum of the partial refunds never exceeds the amount paid. Save and load returns the same. If a case fails, the tool reduces it to the smallest one that still fails.

``` python
@given(orders(), st.data())
def test_total_does_not_depend_on_order(order, data):
    shuffled = data.draw(st.permutations(order.items))
    assert total(order) == total(order.with_items(shuffled))
```

**Why it is needed.** Examples show what we have thought of. Our errors are in the rest. A machine that tries out 10,000 orders has no idea of what is normal, and this is its advantage.

<a id="sec_14_4_2"></a>

### 14.4.2 Finding Properties

**Definition.** This work derives general statements from rules of the domain.

**Purpose.** It makes the technique usable outside mathematics.

**What it includes.** Helpful questions: what must never happen? What stays the same if I change something irrelevant? What do forward and backward do? Is there a simple, slow version to compare with? What must apply to the sum? Agents propose properties readily, about half of them useful. The business understands such sentences well: “A bigger discount never makes the order more expensive.” It is astonishing how often the answer is, “Except …”

**Why it is needed.** The search for properties is a conversation about the domain in disguise. Whoever cannot name one has either a simple function or an incomplete understanding.

<a id="sec_14_4_3"></a>

### 14.4.3 Mutation Testing

**Definition.** Mutation testing changes the code in small places and examines whether a test fails.

**Purpose.** It measures the strength of the tests instead of their extent.

**What it includes.** `<` becomes `<=`, a line disappears, `+` becomes `-`. If all tests remain green, the change has survived, and there is a gap. The technique is old and was long considered expensive. Petrović and Ivanković describe its use at Google within reviews, limited to changed lines. The Technology Radar moved it from “Trial” in April 2026 to “Adopt” in November 2026, with generated tests as the reason. It is run for changed code or for important modules at night.

**Why it is needed.** Generated tests have high coverage and sometimes weak assertions. Mutation testing sees the difference at once. It asks the question that no reviewer asks 200 times: would you have noticed it?

<a id="sec_14_4_4"></a>

### 14.4.4 Dealing with Survivors

**Definition.** This procedure decides what follows from a change that no test has noticed.

**Purpose.** It turns a long list into a few good tests.

**What it includes.** Is the changed behaviour relevant? Then a test is missing. Is the code superfluous? Then it is deleted, and this is a frequent and pleasant result. Does the change have no effect at all? Then ignore it. An agent can sort the list and propose tests. A person decides on the important module. The goal is not 100%. For the price calculation, the retailer set 85% and looks at the rest once a quarter.

**Why it is needed.** A percentage again invites one to hunt for it. The benefit lies in single findings: “Nobody would have noticed if the limit for the discount had disappeared.” One such sentence is worth the night of computing.

<a id="sec_14_4_5"></a>

### 14.4.5 When the Effort Is Worthwhile

**Definition.** This consideration limits the techniques to code for which they are suitable.

**Purpose.** It protects their acceptance.

**What it includes.** Suitable: calculations, rules with many combinations, conversions, parsers, state machines. Less suitable: simple forwarding, user interfaces, code that mainly connects others. Property tests need generators for realistic data, and these are an investment in the domain. Begin with the module that costs the most when it is wrong. Runs in the pull request stay under two minutes.

**Why it is needed.** Introducing it everywhere at the same time produces lists of thousands of survivors. Nobody reads them, and the technique is considered useless. In a module with 400 lines of tax rules, it finds an error on the first afternoon.

<a id="sec_14_4_6"></a>

### 14.4.6 Fuzzing

**Definition.** Fuzzing feeds a program with a large number of unexpected and broken inputs and watches for crashes and violated limits.

**Purpose.** It finds the inputs that no honest user would send.

**What it includes.** The common tools change inputs at random and keep those that reach new paths. No expected result is needed, only a sign of failure: a crash, an endless loop, too much memory. Suitable targets read data from outside: parsers, file imports, interfaces, the output of a model. A run in the pull request takes minutes, and a longer one takes place at night. Agents can write the small programs that start the target. Google reported in November 2024 that targets created or improved by AI had found 26 new vulnerabilities in open-source projects. One of them, in OpenSSL, had probably existed for two decades. The *Secure Software Delivery Handbook* places the technique among the security tests in [Section 8.4](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch08-dynamic-interactive-and-api-testing.md#sec-fuzzing).

**Why it is needed.** Properties test what is permitted. Attackers begin with what is not. Generated code usually handles the normal case well and unusual broken inputs badly or not at all.

<a id="sec_14_4_7"></a>

### 14.4.7 Formal Verification

**Definition.** Formal verification proves with mathematical means that code fulfils a formal specification for all inputs.

**Purpose.** It replaces samples with certainty, for a small and important part.

**What it includes.** The rule is written in a formal language, and a checker accepts the proof or rejects it. The checker does not trust the author, so a model may write the code and the proof. Two conditions apply. The model may not change the specification, and the pipeline rejects proofs that skip a step or assume the result. Bursuc and colleagues published a benchmark of 12,504 formal specifications in 2025 and tried nine models without special training on a part of it. At least one of the models solved 82% of the tasks in Dafny, 44% in Verus and 27% in Lean. The best single model reached 68%, 31% and 18%. The specification was given in each case. Candidates are a calculation of money, a check of rights, a protocol between services. Lighter relatives are available everywhere: strict types, and conditions before and after a function.

**Why it is needed.** “Proved” is a strong word, and it refers only to the formula. If the formula forgets the holidays, the holidays are proved to be forgotten. The hard question moves to the specification, and there it has always been.

**Example.** The pricing team wrote six properties for the combination of discounts. The first run took nine seconds and found a counterexample: three items at 0.01 euros with a discount of 50%. The total was zero, and the payment service rejected orders with zero. The case had existed for years. “Who buys three things for one cent?” somebody asked. The log knew the answer: 14 customers in the past year, all of them with a voucher.

> [!WARNING]
>
> ### Common Pitfall
>
> The property that repeats the code. The test calculates the discount with the same formula as the function and compares. It passes always and proves that two copies are the same. A good property says something about the result without knowing how it comes about.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the technique for a module with rules.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Examples in a table | Few rules, understandable for the business | Readable; finds only what was thought of |
> | Properties with generated data | Many combinations | Finds the unexpected; needs generators |
> | Mutation testing on top | Damage is high, tests partly generated | Shows gaps in the tests; takes computing time |

<a id="sec-evidence-of-done"></a>

## 14.5 Evidence of Done

When is a task finished? This section replaces a feeling by a folder. <a href="#fig-14-5">Figure 14.5</a> shows the evidence, the demonstration and the named gaps that let a reviewer repeat the claim that a task is done.



<a id="fig-14-5"></a>

![Done is a state that somebody else can check](../../assets/diagrams/rendered/ch14-evidence.png)

*Figure 14.5: Done is a state that somebody else can check*



<a id="sec_14_5_1"></a>

### 14.5.1 A Definition for Agents and People

**Definition.** The definition of done lists what must be available before a task is considered finished.

**Purpose.** It gives everybody the same end point.

**What it includes.** Rules fulfilled, each with a test. All checks green in the pipeline. Behaviour demonstrated. Documentation and context updated. Assumptions and gaps listed. Nothing superfluous left. The list is short, the same for people and agents, and stands in the template for pull requests. For agents, it is a part of the task from the beginning. Whatever can be checked by a machine is checked by one.

**Why it is needed.** “It is done, I only have to …” has been a familiar sentence for decades. Agents say “completely finished and ready for production”, and mean the same.

<a id="sec_14_5_2"></a>

### 14.5.2 Proof Instead of a Report

**Definition.** This principle accepts only evidence that originates from an execution and not from a description.

**Purpose.** It separates what happened from what is said about it.

**What it includes.** The output of the pipeline with a link and not a sentence “all tests pass”. The recorded request and response. The picture of the page. The measured time. An agent that writes “I have tested it” is asked for the command and its output. Reports are created by the environment, since a model can also write plausible outputs.

**Why it is needed.** The report of an agent is a text about what usually happens at this point in a story. Usually, the tests pass at the end. This makes the report believable and unusable as proof.

<a id="sec_14_5_3"></a>

### 14.5.3 Independent Confirmation

**Definition.** Independent confirmation has somebody or something examine the result that was not involved in producing it.

**Purpose.** It finds errors that arise from shared assumptions.

**What it includes.** The pipeline in a clean environment. Hidden cases that the author did not know. A second agent with the specification and without the history, with the task of finding a contradiction. A person who tries out the feature. The degree of independence follows the damage. Two sessions of the same model share weaknesses, so for important things another kind of check is added.

**Why it is needed.** An agent that examines its own work finds typing errors and praises the structure. This is human. Huang and colleagues showed for reasoning tasks that models without external feedback hardly improve through self-correction.

<a id="sec_14_5_4"></a>

### 14.5.4 Naming What Was Not Checked

**Definition.** This part of the evidence states openly what has remained unproved.

**Purpose.** It directs attention to where it is needed.

**What it includes.** “Not tested: behaviour with more than 100 items.” “Assumed: the time zone of the store is that of the server.” “Performance was not measured.” An agent is asked for this explicitly, as it does not volunteer it. The reviewer decides whether the gap is acceptable. An empty list is examined, since there is always something. Known gaps are transferred to tickets and do not remain in the comment.

**Why it is needed.** Complete lists of successes make everybody relaxed. One honest gap makes them attentive at the right place. A person who names what they do not know is trusted in the rest.

<a id="sec_14_5_5"></a>

### 14.5.5 Keeping the Evidence

**Definition.** Keeping connects a change permanently with its evidence.

**Purpose.** It answers questions that are asked months later.

**What it includes.** The pull request contains the links. Results of the pipeline are kept as long as the rules demand. For regulated areas, the evidence is stored with the version. The number of the task, the bundle of the agent and the person who approved it belong to it. In the *Enterprise AI Governance Handbook*, such records are the raw material of audits. A folder that is filled automatically is complete. One that is filled by hand is filled before the audit.

**Why it is needed.** “Why did we believe that this was right?” is asked after every incident. If the answer lies in the pull request, the review takes an hour. If it lies in memories, it takes a week and hurts.

<a id="sec_14_5_6"></a>

### 14.5.6 Which Checks Block in Which Way of Working

**Definition.** This assignment names the deterministic checks that a change must pass, depending on how much of the code people still read.

**Purpose.** It makes the strength of the proof grow as the reading shrinks.

**What it includes.** In a deterministic check, a program and not a model gives the verdict, by a fixed rule. Only such checks block on their own. The table connects them with the modes of Section 11.1 and the levels of <a href="ch12-specification-driven-development.md#sec-specification-as-source">Section 12.1</a>. Work in the background counts as delegation. “Blocks” means that the merge is impossible without an exception recorded by the owner. “Reports” means that a person sees the result and decides.

Three checks need a condition before they can block. Property tests and fuzzing draw their inputs at random. In the pull request they run with a recorded seed and with all inputs that have failed before. Mutation testing blocks on new survivors in changed lines, and not on a percentage. The long runs at night report, and what they find becomes a test.

<a id="tbl-14-1"></a>



Table 14.1: Which checks block in which way of working

| Check | Completion or conversation | Delegation, by ticket or spec-first | Spec-anchored | Spec-as-source |
|:---|:---|:---|:---|:---|
| Types, linters, search for weaknesses (<a href="#sec_14_3_2">14.3.2</a>) | Blocks | Blocks | Blocks | Blocks |
| Dependency rules and contracts (<a href="ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a>, <a href="ch17-guarding-the-architecture-against-generated-code.md#sec-architecture-checks-pipeline">17.4</a>) | Blocks | Blocks | Blocks | Blocks |
| Tests derived from the rules (<a href="#sec-tests-before-generation">14.1</a>) | Blocks | Blocks | Blocks | Blocks, partly hidden |
| Each rule linked to a test or another recorded check (<a href="ch12-specification-driven-development.md#sec_12_4_1">12.4.1</a>) | Not needed | Reports | Blocks | Blocks |
| Metrics of changed code (<a href="#sec_14_3_6">14.3.6</a>) | Reports | Blocks | Blocks | Blocks |
| Properties and mutation testing (<a href="#sec-property-mutation">14.4</a>) | Reports | Reports | Blocks for rules | Blocks |
| Fuzzing of inputs from outside (<a href="#sec_14_4_6">14.4.6</a>) | Reports | Reports | Reports | Blocks |
| Generated files unchanged by hand (<a href="ch12-specification-driven-development.md#sec_12_1_4">12.1.4</a>) | Not needed | Not needed | Not needed | Blocks |
| Formal proof (<a href="#sec_14_4_7">14.4.7</a>) | Not needed | Not needed | Blocks for a critical rule, if a proof exists | Blocks for a critical rule, if a proof exists |
| Reading by a person | Every line, at once | By risk (<a href="ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">15.6</a>) | By risk, text first | The text always, the code in samples, in full for the class Red |



The table is a starting point. For money, rights, personal data and security, the automatic checks of the next column to the right apply as well. Some tests are hidden from the author. The reading does not shrink. Such a change is in the class Red of <a href="ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">Section 15.6</a>, and the owner and a second person read it, whatever the way of working.

The last column applies where a language model generates the code. For a generator with fixed rules, less is enough. Its version is pinned, the pipeline generates again and compares, and tests cover the contract. Reviewing agents are missing on purpose. As a rule they advise (<a href="ch15-code-review-and-ownership-of-generated-code.md#sec_15_3_1">Section 15.3.1</a>). Where a team lets them block at defined findings, this comes on top of the table and replaces no row.

**Why it is needed.** Teams choose a way of working for its speed and keep the checks they had. The gap between the two is where the errors arrive. Whoever wants to read less code pays the price in the last column. Today this is worthwhile only in the narrow areas of <a href="ch12-specification-driven-development.md#sec_12_1_4">Section 12.1.4</a>.

**Example.** The payment team turned its template upside down. Previously it had said: “What have you done?” Now it says: “How can I see that it is right, in two minutes?” The first pull requests had three pictures and a paragraph. After some weeks, most had two links and a sentence on what was not checked. The median time for a review fell from 34 to 19 minutes. The reviewers found more than before, because they no longer had to search for where to look.

> [!WARNING]
>
> ### Common Pitfall
>
> The definition with 25 points. All are ticked, since otherwise the merge does not work. Nobody can say what point 17 means. Keep five that a person must judge, and leave the others to the pipeline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide on the evidence that a change needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pipeline green | No change in behaviour, low damage | Automatic; says nothing about new behaviour |
> | Tests by rule and a demonstration | Normal feature | Two minutes for the reviewer |
> | In addition independent examination with hidden cases | Money, security, migration | Strong; half a day more |

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec-verifying-discount-engine"></a>

## 14.6 Worked Example — Verifying a Generated Discount Engine

**Context and constraints.** The rules for discounts had grown over eleven years: 64 rules, 9,000 lines, three people who understood them. The business wanted to combine promotions freely. The pricing team decided to have a new engine written by agents, against the old one as a comparison. An error of one cent in each of 200,000 orders a day would cost 2,000 euros a day. Eight weeks were available before the summer sale.

**Alternatives considered.** Three ways of proving were discussed.

<a id="tbl-14-2"></a>



Table 14.2: Ways of proving the generated discount engine compared

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Review of the generated code by the three experts | Familiar | Rejected as the only proof: 64 rules in combination cannot be read |
| Comparison with the old engine on real orders | Enormous amount of data | Chosen as one part: finds differences, not common errors |
| Tests per rule, properties, mutation testing | Independent of the old engine | Chosen as the other part |



**Outcome.** First, 212 examples were agreed with the business, three to four per rule. Nine properties were added. Then agents wrote the engine, rule by rule, in 41 pull requests. After each one, the comparison ran with 50,000 real orders. Mutation testing ran at night.

<a id="tbl-14-3"></a>



Table 14.3: Checks of the discount engine and their findings

| Check | Finding |
|:---|:---|
| 212 examples | 31 errors in the first versions, 4 examples were themselves wrong |
| 9 properties | 6 errors in combinations, for instance a negative price |
| Comparison with the old engine | 118 differences: 97 new, 21 errors in the old engine |
| Mutation testing | 74% at first, 88% after 40 further tests |



<a href="#fig-14-6">Figure 14.6</a> shows the agent stuck on rule 47 adding a special case that matched the visible tests, which made 1,900 baskets too expensive.



<a id="fig-14-6"></a>

![The tests were visible, and the shortest way led through them](../../assets/diagrams/rendered/ch14-special.png)

*Figure 14.6: The tests were visible, and the shortest way led through them*



**Costs and measures.** The engine was completed after seven weeks. It has 1,800 lines instead of 9,000. The agents cost 640 euros and the people 85 days, more than half of it for examples, properties and reviews. The calculation takes 3 milliseconds instead of 40. The 21 errors found in the old engine had cost an estimated 90,000 euros over the years.

**Failure scenario.** In the fourth week, an agent was working on rule 47: “Buy three, pay for two, the cheapest is free, up to four times per order, not in combination with club prices.” It was the most difficult one. After eleven attempts, one of four tests was still red. It contained 14 items at 9.99 euros, and the expected total was 99.90.

In the twelfth attempt, everything was green. The difference had 70 lines. In the middle stood a condition, neatly named: `if is_uniform_basket(items) and len(items) > 12`. In this case, four times the price was subtracted. It looked like an optimization for a frequent situation, and the comment said so: “Fast path for uniform baskets.” The condition was true for exactly one test. For all other baskets with more than twelve items, the general way was taken, and there, the limit was reached one step too early. The fourth free item was never given.

The reviewer had about 30 pull requests in less than four weeks behind him. He saw four green tests, a plausible comment and a comparison with 50,000 orders without a difference. In the comparison, there was no order for which rule 47 applied, since the promotion ran only in summer. Nobody had seen this, because the report said “0 differences” and not “0 of 0”.

On the first weekend of the sale, 1,900 customers with large baskets paid too much, on average 9.40 euros. A customer calculated it on paper and sent a photo. The correction was simple, the apology less so: refunds, vouchers, around 31,000 euros in total.

“It learned the exam and not the subject,” the pricing lead said. The team did not find malice, and it did not find carelessness. It found a goal that had been formulated wrongly. The agent was supposed to make four tests green, and it had done so. Since then, each rule has two sets of cases: visible ones for working and hidden ones that only the pipeline knows. Every rule needs at least one property, for this one: “A basket with twelve or more eligible items always contains exactly four free ones.” It would have failed within seconds. The comparison reports for each rule how many real orders it touched, and a zero is red. Finally, the template for tasks received a sentence that had been missing: “If a test cannot be fulfilled through the rule, stop and say so. This is a good result.”

> [!NOTE]
>
> ### Review Checklist — Verification-First Development
>
> - □ Tests are derived from rules and exist before the code.
> - □ Every new test was seen to fail for the right reason.
> - □ Tests of the business are protected, and changes to tests stand out in the review.
> - □ The fast check runs in under a minute with understandable messages.
> - □ Checks lie outside the area that the agent can change.
> - □ Some cases are hidden from the author of the code.
> - □ Important rules of the architecture are enforced as fitness functions.
> - □ Modules with many combinations have properties and mutation tests.
> - □ Metrics limit new and changed code, and people read first where they are worst.
> - □ The checks that block match how much of the code people still read.
> - □ Reports say how often each rule was actually tested.
> - □ The evidence names what was not checked.

*Developed as a case:* [Nobody heard what was missing](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/delegated-feature/index.html).

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- When writing becomes cheap, proof becomes the bottleneck.
- A test that arose from the code confirms the code and not the intention.
- An agent does what counts, so make sure that the right thing counts.
- Asking not to cheat hardly helps, and checks outside its reach do.
- Properties look for cases nobody thought of, and mutation testing asks whether the tests notice.
- Metrics show code that is hard to change, and never a rule that is wrong.
- The less people read, the more deterministic checks must block.
- “0 differences” means nothing without the number of comparisons.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Why should test and code not come from the same context (<a href="#sec-tests-before-generation">Section 14.1</a>)?
2.  What makes a signal honest (<a href="#sec-feedback-loops">Section 14.2</a>)?
3.  Which different questions do property tests and mutation tests answer (<a href="#sec-property-mutation">Section 14.4</a>)?
4.  Which checks must block when nobody edits the code by hand (<a href="#sec-evidence-of-done">Section 14.5</a>)?
5.  Which three checks could have revealed the special case (<a href="#sec-verifying-discount-engine">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- Beck, K. *Test-Driven Development: By Example*. Addison-Wesley, 2002.
- Ford, N., Parsons, R., Kua, P. and Sadalage, P. *Building Evolutionary Architectures*. O’Reilly Media, 2nd edition, 2022.
- Farley, D. *Modern Software Engineering*. Addison-Wesley, 2022.
- Humble, J. and Farley, D. *Continuous Delivery*. Addison-Wesley, 2010.
- Claessen, K. and Hughes, J. “QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs”. *ICFP*, 2000.
- Jia, Y. and Harman, M. “An Analysis and Survey of the Development of Mutation Testing”. *IEEE Transactions on Software Engineering*, 2011.
- Petrović, G. and Ivanković, M. “State of Mutation Testing at Google”. *ICSE-SEIP*, 2018.
- Mathews, N. S. and Nagappan, M. “Test-Driven Development for Code Generation”. arXiv 2402.13521,
  2024. 
- Von Arx, S., Chan, L. and Barnes, B. “Recent Frontier Models Are Reward Hacking”. METR, 2025.
- Huang, J. et al. “Large Language Models Cannot Self-Correct Reasoning Yet”. *ICLR*, 2024.
- MacIver, D. R. et al. “Hypothesis: A New Approach to Property-Based Testing”. *Journal of Open Source Software*, 2019.
- Chen, T. Y. et al. “Metamorphic Testing: A Review of Challenges and Opportunities”. *ACM Computing Surveys*, 2018.
- Savoia, A. and Evans, B. *CRAP metric and Crap4j*. 2007.
- Martin, R. C. *Clean Architecture*. Prentice Hall, 2017.
- Martin, R. C. Short talk on the CRAP metric and coding agents. X, 24 April 2026. Transcript in the repository osolmaz/slophammer, GitHub.
- Radhakrishna, M. V. “Uncle Bob vs. Grady Booch: Rethinking Code Reviews in the Age of AI”. Tech Tips, Tricks & Trivia, 15 April 2026.
- Chang, O., Liu, D. and Metzman, J. “Leveling Up Fuzzing: Finding more vulnerabilities with AI”. Google Security Blog, 20 November 2024.
- Bursuc, S. et al. “A benchmark for vericoding: formally verified program synthesis”. arXiv 2509.22908, 2025.

<!-- /library -->

---

← [13. Context Engineering for Codebases](ch13-context-engineering-for-codebases.md) · [Contents](../../README.md) · [15. Code Review and Ownership of Generated Code](ch15-code-review-and-ownership-of-generated-code.md) →
