← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-engineering-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Engineering Artifact Templates

The templates in this appendix describe what each artifact should contain and how to recognize a good one. They are lists of sections and not a mandate to fill them all. A small correction needs a task of ten lines. A component that moves money with a model inside needs most of what is listed.

**Using a template.** Keep the artifacts in the repository, beside the code. Keep them short: whatever an agent can find out by itself does not belong in them. Store each statement once. If a statement can be checked, prefer the check.

**Who writes what.** The table shows the artifacts in the order in which they usually arise.

<a id="tbl-b-1"></a>



Table B.1: Artifacts of AI software engineering

| Artifact | Written by | Needed for | Template |
|:---|:---|:---|:---|
| Engineering stance | Engineers of several teams | The whole organization | B.1 |
| Component sheet | Engineer with the architect | Every component with a model | B.2 |
| Prompt bundle | Engineer | Every component with a model | B.3 |
| Tool contract | Owner of the service | Every tool for a model | B.4 |
| Evaluation case | Engineer and business | Every component with a model | B.5 |
| Task for an agent | Commissioning person | Every delegation | B.6 |
| Specification | Product owner and engineer | Features of medium size or more | B.7 |
| Repository instructions | Team | Every repository with agents | B.8 |
| Pull request with evidence | Author, person or agent | Every change | B.9 |
| Decision record | Architect or engineer | Decisions with lasting effect | B.10 |
| Dependency rule | Architect | The few important boundaries | B.11 |
| Migration plan | Team with the business | Replacement and mass changes | B.12 |
| Pilot sheet | Whoever proposes the pilot | Every pilot | B.13 |



<a id="sec_b_1"></a>

## B.1 Engineering Stance

One page that answers what is allowed (<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">Section 4.2</a>).

<a id="tbl-b-2"></a>



Table B.2: Template for an engineering stance

| Section | What to write | Quality check |
|:---|:---|:---|
| Answerability | Who answers for a change | Contains the word “person” |
| Permitted uses | Tasks and tools that are allowed | As concrete as the prohibitions |
| Inputs | Classes of data and where they may go | Logs and test data are named |
| Prepared environment | Where agents work, and with which rights | Supported by technology |
| Merging | Who may approve what | A new colleague understands it |
| Exceptions | Who decides, and how fast | An answer within two working days |
| Reasons | One sentence for each rule | A sceptic can follow it |
| Validity | Owner, date, next examination | Not more than six months away |



<a id="sec_b_2"></a>

## B.2 Component Sheet

The sheet describes a component with a model inside for those who use or maintain it (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a> and 9).

<a id="tbl-b-3"></a>



Table B.3: Template for a component sheet

| Section | What to write | Quality check |
|:---|:---|:---|
| Purpose | What the component does for its callers | Does not mention the model |
| Why a model | The simpler solution that was tried | With a result |
| Port | Operations and all outcomes | “Unknown” and “unavailable” are included |
| Guarantees | What always holds, enforced in code | Each has a test with its wording |
| Rates | What holds most of the time, with a range | With number of cases and date |
| Limits | Time, cost, length, steps | One deadline for the whole operation |
| Without a model | What happens if it is missing | Tried in the last month |
| Data | What is sent, stored and for how long | Agreed with data protection |
| Discarded information | What the adapter does not pass on | A reason for each field |
| Owner | Team and address | They know about it |



<a id="sec_b_3"></a>

## B.3 Prompt Bundle

A bundle contains everything that determines the behaviour together (<a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">Section 6.1</a>).

<a id="tbl-b-4"></a>



Table B.4: Template for a prompt bundle

| Section | What to write | Quality check |
|:---|:---|:---|
| Number | One identifier for all parts | Appears in every recorded answer |
| Model | Exact version and parameters | No “latest” |
| Modules | Texts by topic, with version | Each rule has a reason and a case |
| Schema | Form of the output | Has a way to say “unclear” |
| Context | Builder, budget and order | Omissions are recorded |
| Fragments | Shared texts with their versions | All users are known |
| Results | Rates per group, changed answers | Compared with the previous bundle |
| Release | Date, approval, way back | Can be reversed without a new build |



<a id="sec_b_4"></a>

## B.4 Tool Contract

A tool has two readers: the model and the owner of the service (Sections <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-designing-tools">7.3</a> and <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-versioning-tool-contracts">7.5</a>).

<a id="tbl-b-5"></a>



Table B.5: Template for a tool contract

| Section | What to write | Quality check |
|:---|:---|:---|
| Name and task | A verb and an object | Can be distinguished from its neighbours |
| Description | When to use it, when not | Tried with ten questions |
| Parameters | Types, lists, limits | The identity of the user is missing on purpose |
| Class | Reading, changing or irreversible | Exactly one |
| Results | Outcomes, including refusal and unknown | Each says what is possible next |
| Repetition | Key against double execution | A second call was tested |
| Versions | Compatible changes and end of old ones | All callers are known |
| Limits | Per call, case, customer and time | Enforced in the service |



<a id="sec_b_5"></a>

## B.5 Evaluation Case

A case is data and can be read by a specialist (<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluations-as-tests">Section 10.3</a>).

<a id="tbl-b-6"></a>



Table B.6: Template for an evaluation case

| Field | What to write | Quality check |
|:---|:---|:---|
| Identifier and group | Stable name, topic, language | The group has enough cases |
| Origin | Incident, conversation, rule | Without personal data |
| Input and state | Question and facts at that time | Complete enough to be repeated |
| Expected properties | Facts that must or must not appear | Checked by code where possible |
| Critical | Whether one failure blocks | Few, and justified |
| Confirmed by | Person and date | Knows the subject |
| Expiry | When the case is examined again | Tied to the rule it tests |



<a id="sec_b_6"></a>

## B.6 Task for an Agent

Ten to twenty lines are usually sufficient (<a href="../chapters/ch11-from-assistance-to-delegation.md#sec-sizing-framing">Section 11.3</a>).

<a id="tbl-b-7"></a>



Table B.7: Template for a task

| Section | What to write | Quality check |
|:---|:---|:---|
| Goal | What will be different afterwards, and for whom | One result |
| Context | Where to look, which decision applies | Pointers and no copies |
| Limits | What must not be touched | Contracts and stored data are considered |
| Check | How success will be recognized | Exists before the work |
| Who else reads this | Result of the search for users | Supplied by a tool |
| Stop and ask | Conditions for returning | “This is a good result” is stated |
| Size | What is too large for one change | Review in about 20 minutes |



A short example:

``` markdown
Goal: The export of invoices also contains the cost centre.
Look at: src/export/, decision 0021. The field exists in `Invoice`.
Do not change: contracts/, the order of existing columns.
Check: make test-fast; new example in tests/export/cost_centre.csv.
Read by: finance import (checked, ignores unknown columns).
Stop if: invoices without a cost centre exist. Report how many.
```

<a id="sec_b_7"></a>

## B.7 Specification

A specification describes behaviour in language that the business can check (<a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a>).

<a id="tbl-b-8"></a>



Table B.8: Template for a specification

| Section | What to write | Quality check |
|:---|:---|:---|
| Purpose | Who needs it, and why | Three sentences |
| Rules | Numbered, with condition and behaviour | Each can be violated |
| Examples | Tables with values and limits | Every important rule has one |
| Not included | What is deliberately missing | Somebody had expected it |
| Failures | What happens if a part is missing | Not only the normal case |
| Qualities | Time, quantity, access, privacy | With numbers |
| Open questions | With an owner and a date | None is hidden in a rule |
| Assumptions | Added during the implementation | Approved one by one |



<a id="sec_b_8"></a>

## B.8 Repository Instructions

Fewer than 100 lines that say what is not obvious (<a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">Chapter 13</a>).

<a id="tbl-b-9"></a>



Table B.9: Template for repository instructions

| Section | What to write | Quality check |
|:---|:---|:---|
| Commands | Quick check, full check, start, with duration | Work in a fresh environment |
| Different from custom | What would surprise an experienced newcomer | Each line has prevented a mistake |
| Stop and ask | Situations for a person | Few and recognizable |
| Read when needed | Pointers to guides and decisions | Targets exist, checked by the pipeline |
| Temporary | With a date and a condition for removal | None is older than its date |



<a id="sec_b_9"></a>

## B.9 Pull Request with Evidence

The text helps somebody who was not there to judge the change (Sections <a href="../chapters/ch14-verification-first-development.md#sec-evidence-of-done">14.5</a> and <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-what-reviewers-check">15.2</a>).

<a id="tbl-b-10"></a>



Table B.10: Template for a pull request

| Section | What to write | Quality check |
|:---|:---|:---|
| Intention | What changes for whom | Can be understood without the code |
| Look here first | The risky places | At most three |
| Evidence | Checks with result and number | “0 of 0” would be noticed |
| Not checked | What remains open | Is never empty |
| Assumptions | Where the task was silent | Each is approved or asked |
| Tests | Added, changed, deleted | Changed and deleted come first |
| New dependencies | Name, age, users, reason | Or “none” |
| Way back | How the change is reversed | Includes data |
| Origin | Substantial share by an agent, and which | One line |



<a id="sec_b_10"></a>

## B.10 Decision Record

One page that explains to a future colleague why (<a href="../chapters/ch16-architecture-work-with-agents.md#sec-decision-records-agents">Section 16.2</a>). The form follows MADR 4.0.0.

<a id="tbl-b-11"></a>



Table B.11: Template for a decision record

| Section | What to write | Quality check |
|:---|:---|:---|
| Problem | Situation, qualities, limits, with numbers | Does not contain the solution |
| Options | Two to four, including doing nothing | All were really considered |
| Facts | Each marked as measured, source or assumed | A script finds numbers without a mark |
| Decision | What, by whom, advised by whom | A name |
| Real reason | What tipped the scales | Would also be said aloud |
| Consequences | What becomes harder | At least one |
| Rejected | Why, and when it would be interesting again | Readable for an agent |
| Check | The rule or measure that watches over it | Or the reason why there is none |



<a id="sec_b_11"></a>

## B.11 Dependency Rule

A rule consists of an intention, a check, a message and exceptions (<a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">Section 17.2</a>).

<a id="tbl-b-12"></a>



Table B.12: Template for a dependency rule

| Section | What to write | Quality check |
|:---|:---|:---|
| Intention | What is to be protected, with the decision | Understood without the rule |
| Check | What the program examines | Runs in seconds |
| Message | What, why and how instead | Names an alternative that exists |
| Way around | The most convenient evasion, and the second check | An agent was asked for it |
| Exceptions | Place, reason, owner, date | Agents cannot add any |
| Trend | Violations and requests for exceptions | Many requests lead to an examination |



<a id="sec_b_12"></a>

## B.12 Migration Plan

The plan is suitable for old systems and for mass changes (<a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">Chapter 18</a> and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-branches-merges-integration">Section 20.3</a>).

<a id="tbl-b-13"></a>



Table B.13: Template for a migration plan

| Section | What to write | Quality check |
|:---|:---|:---|
| Reason | Cost and risk of today, end of support | Includes doing nothing |
| Knowledge | Map, rules confirmed by the business | Each with evidence |
| Expected behaviour | Recordings, period, rare cases | Comes from the old system |
| Not yet seen | Branches that were never reached | An answer to “When does it live?” |
| Slices or batches | Order, first by hand, dependencies | Each has a benefit of its own |
| Data | Which side is the authority, and when | One at a time |
| Comparison | Differences and their three drawers | “Unknown” is empty before the switch |
| Way back | How, how fast, how long available | One full cycle of the business |
| Switching off | List, owner, date | In the plan from the beginning |



<a id="sec_b_13"></a>

## B.13 Pilot Sheet

One page before the start, and one at the end (Sections <a href="../chapters/ch03-what-the-evidence-says.md#sec-building-local-evidence">3.5</a> and <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-pilots-communities">23.2</a>).

<a id="tbl-b-14"></a>



Table B.14: Template for a pilot

| Section | What to write | Quality check |
|:---|:---|:---|
| Question | One, with an answer that could be “no” | Leads to a decision |
| Measure and counterpart | Two figures, with the state before | From existing data |
| Threshold | For continuing, changing and stopping | Written before the start |
| Participants | Teams with different conditions | One is sceptical |
| Duration | Beginning and end | Six to eight weeks |
| Must not be concluded | What the result will not prove | On the first page |
| Result | One page, also if it is negative | Published |



<a id="sec_b_14"></a>

## B.14 A Completed Example

The following excerpt shows the dependency rule of the reference retailer that led to nine copies, after its correction (<a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-stopping-erosion">Section 17.6</a>).

<a id="tbl-b-15"></a>



Table B.15: Completed template for a dependency rule

| Section | Entry |
|:---|:---|
| Intention | Prices are calculated in one place, so that the web shop, the stores and invoices agree (decision 0009) |
| Check | No module except `checkout` imports `pricing` |
| Message | “Prices are supplied with the order. If you need rounding, use `money.rounding`. If you need something else, ask the pricing team before you build it.” |
| Way around | Copying the class. Second check: new code that resembles an existing class is reported with its original |
| Exceptions | None at present; two have expired |
| Trend | 0 violations, 0 new duplicates, 3 requests in the last quarter, all for the same function |



The last line is the most interesting one. Three requests for the same function mean that a door is missing. The pricing team built it a week later.

---

← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-engineering-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
