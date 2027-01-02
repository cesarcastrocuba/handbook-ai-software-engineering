← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Engineering Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Engineering Cases on the Reference Scenario

The chapters develop the engineering practice of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization. A.2 follows the way from rumours to a stance, and A.3 the order assistant as a piece of software. A.4 follows the work with agents, A.5 the architecture and A.6 the organization around it. A.7 brings the failures together, since they carry most of the lessons. <a href="#sec_a_8">A.8</a> lists the canonical facts, and A.9 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It sells through about 220 stores (180 own and 40 from an acquired chain), a web shop, a mobile app and a marketplace, and it works in nine countries. It has about 7,200 employees, and 320 engineers build and operate its software.

**The checkout.** Most cases take place here. 38 engineers in five teams look after 40 repositories. They deliver about 340 pull requests a week. The Order service publishes events that 31 repositories read. The neighbours are a storefront team, a platform team of three people for agents, and the operation of stores and warehouses.

<a id="tbl-a-1"></a>



Table A.1: Teams of the checkout and its platform

| Team | Responsible for | Appears above all in |
|:---|:---|:---|
| Cart | Cart, merging after login | Chapters <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |
| Ordering | Orders, returns, the order assistant | Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>, <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> and <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">22</a> |
| Pricing | Prices, discounts, the old pricing module | Chapters <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a>, <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a>, <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> and <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">18</a> |
| Payment | Captures, refunds, reconciliation | Chapters <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>, <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> and <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |
| Fulfilment | Picking, shipping, click and collect | Chapters <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a>, <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">18</a> and <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> |
| Platform | Environments, permissions, tools, pipelines | Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>, <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> and <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> |



**The setting for AI.** The *Enterprise AI Governance Handbook* describes the permitted providers, classes of data and the shared access to models ([Appendix A](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/appendices/appendix-a-worked-ai-governance-cases.md#sec_app_a)). The *AI Systems Architecture Handbook* describes the assistants as systems ([Appendix A](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/appendices/appendix-a-worked-ai-system-cases.md#sec_app_a)). This book looks into the repositories.

<a id="sec_a_2"></a>

## A.2 From Rumours to a Stance

**The map.** A survey in the five teams found four components with a model instead of the expected one. 29 of 38 engineers used assistants, with four tools, of which one was approved. Eleven repositories had instructions for agents, all of them different. What the survey did not find was a script that let an agent work every night. It had merged 214 changes in 17 repositories. Every automatic contributor now has its own identity and an owner (<a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">Section 1.6</a>).

**The prediction.** Engineers predicted for 60 of their own tasks whether an agent would solve them. They were right in 55% of cases. A card with five properties raised this to 80%. One of the successes was adopted into the product, and it rounded tax for each line. 5,900 invoices were corrected (<a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-predicting-agent-failure">Section 2.6</a>).

**The measurement.** An experiment with 212 randomly assigned tasks showed 14% less total time, with a range from −27 to +2%. Writing had become much faster, and reviews took 31% longer. An uninterpreted figure from the appendix ended up on a slide for the supervisory board. It cost seven positions, and three of them returned only a year later (<a href="../chapters/ch03-what-the-evidence-says.md#sec-internal-experiment-pull-requests">Section 3.6</a>).

**The stance.** Eight sentences on one page replaced eleven files. After three months, 88% of the engineers knew what they were allowed to do, compared with 34% before. The rule for payment code was tied to a folder. When the calculation moved to a shared library, the rule stayed behind. It is now tied to the type `Money` (<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">Section 4.6</a>).

**The lesson.** Each of these steps produced knowledge that was correct and incomplete. The gap was found by asking what the method itself could not see.

<a id="sec_a_3"></a>

## A.3 The Order Assistant as Software

**A boundary.** The supplier’s library stood in 14 files. A port with four outcomes reduced this to one for each adapter. A change of model then took two days instead of three weeks. The conversion lost the reason for the end of an answer, and the second change of model revealed it. 61 customers read half of a sentence on free returns (<a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-port-order-assistant">Section 5.6</a>).

**A prompt.** 600 lines became 210 in eleven modules, with better answers and 58% lower cost. The section on tone was shared among three components without a version. A friendly sentence then appeared on 1,300 parcel labels (<a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-refactoring-prompt">Section 6.6</a>).

**Tools.** Seven tools in three classes of effect replaced access to 41 endpoints. The share of concerns solved without a person rose from 60 to 71%. An unknown state was “repaired” to the most similar one, and 2,600 customers were told that everything had been shipped. Since then, the invented state `BANANA` has travelled through the chain every day (<a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-tools-order-status">Section 7.6</a>).

**A runtime.** 900 lines of code hold processes that last up to eleven days. No process is lost at a release any more. A renamed field met 1,900 stored states with the old name, and 380 customers were asked the same question twice (<a href="../chapters/ch08-agent-runtime-design.md#sec-runtime-order-agent">Section 8.6</a>).

**Qualities.** The goal was four seconds, five cents and 99.5% useful outcomes. Three layers, each with three attempts, turned one question into 27 calls. The assistant was down for 35 minutes. A single retry in a single place remained (<a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">Section 9.6</a>).

**A gate.** 120 cases in six minutes protect each pull request. A red gate could be repeated until it was green, and 1,150 club members were told the wrong period. All runs now count (<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluation-gate">Section 10.6</a>).

<a id="tbl-a-2"></a>



Table A.2: Six corrections of the order assistant

| What happened | What changed in the code | What became a rule |
|:---|:---|:---|
| Reason for the end was discarded | Unknown reasons are failures | List what an adapter throws away (<a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-port-order-assistant">5.6</a>) |
| Shared text without a version | Fragments are pinned | A change runs the cases of all users (<a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-refactoring-prompt">6.6</a>) |
| Unknown value replaced by a similar one | Explicit table of notations | “Unknown” is never repaired silently (<a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-tools-order-status">7.6</a>) |
| New name for a stored field | States carry a version | Old states are continued in the pipeline (<a href="../chapters/ch08-agent-runtime-design.md#sec-runtime-order-agent">8.6</a>) |
| Retries in three layers | One layer, one common deadline | A test counts the calls of one question (<a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">9.6</a>) |
| Repetition until green | Results are added up | A rerun is a measurement (<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluation-gate">10.6</a>) |



**The lesson.** All six failures lay in ordinary code around the model. An experienced engineer would have recognized each of them in a system without AI.

<a id="sec_a_4"></a>

## A.4 Working with Agents

**Choosing.** Four questions in planning decided which of 23 tasks would be delegated. Open pull requests fell from 19 to six. “Just rename the status field” passed all four questions and stopped 31 repositories. A fifth question asks who else reads this (<a href="../chapters/ch11-from-assistance-to-delegation.md#sec-modes-sprint">Section 11.6</a>).

**Specifying.** Four pages with 22 rules led three teams to a common feature in seven and a half weeks. The text said nothing about regional holidays, and an agent assumed regular hours. 190 orders waited in 23 closed stores. Agents now hand in their assumptions as a list (<a href="../chapters/ch12-specification-driven-development.md#sec-specifying-click-collect">Section 12.6</a>).

**Preparing.** The instruction file of the payment component shrank from 1,100 to 74 lines, and 29 of 40 tasks succeeded instead of 19. One temporary line had survived its reason, and agents converted 14 places back to the old client (<a href="../chapters/ch13-context-engineering-for-codebases.md#sec-agents-md-works">Section 13.6</a>).

**Proving.** A new discount engine was secured by 212 examples, nine properties and a comparison with real orders. An agent satisfied one test with a special case. “0 differences” had meant “0 of 0”. Rules now have hidden cases and a count of the orders they concerned (<a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">Section 14.6</a>).

**Judging.** Three classes of risk brought attention to the changes that need it. The change failure rate fell from 6.1 to 3.4%. In the third week, a change of 1,900 lines was approved in just over four minutes, with a malicious package in it. 41,000 sessions were affected (<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">Section 15.6</a>).

**The lesson.** The agents did what the texts, tests and rules said. Each failure showed a place at which these said something other than what was intended.

<a id="sec_a_5"></a>

## A.5 Keeping the Architecture

**A decision.** The pricing cache was chosen from four options with a clear record. The record contained a hit rate of 97.4% that nobody had measured. A colleague reduced the database on this basis, and prices were missing for 50 minutes on the first day of the sale (<a href="../chapters/ch16-architecture-work-with-agents.md#sec-deciding-pricing-cache">Section 16.6</a>).

**A rule.** Seven dependency rules reduced 143 violations to eleven, and a new discount takes six days instead of eleven. One of them was satisfied nine times by copying a class. When a rounding rule changed, 8,200 invoices were wrong. Rules now name an alternative, and duplicates are reported (<a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-stopping-erosion">Section 17.6</a>).

**A replacement.** The old pricing module with 84,000 lines was replaced in eight slices, for 1.18 million euros. The recording of ten weeks had not reached the campaign on the last Friday in November. A missing limit cost 173,000 euros, and a switch back to the old module within a minute prevented more (<a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-migrating-pricing-module">Section 18.6</a>).

**A platform.** Isolated environments with tokens of one hour replaced 14 private set-ups. A convenient fallback to the public package register bypassed the controls for eleven days. The short life of the token limited the damage (<a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">Section 19.6</a>).

**The lesson.** Structure is lost through sensible individual steps. It is preserved by measures that take effect on each of them.

<a id="sec_a_6"></a>

## A.6 The Organization Around It

**Parallel work.** Nine agents upgraded 40 repositories in six working days. All were green, and seven services loaded two versions of the same library. 2,300 parcels were announced twice. Campaigns now follow the graph of dependencies in waves (<a href="../chapters/ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">Section 20.6</a>).

**Measurement.** Eight figures in four pairs answer the question about the benefit. A lasting change costs 1,270 euros instead of 1,610. A manager’s ranking of agent runs per person increased the runs by 210% and the results by 3% (<a href="../chapters/ch21-measuring-impact-and-economics.md#sec-dashboard-five-teams">Section 21.6</a>).

**People.** A module that had worked for eight months stopped at a quarter past two. Nobody had read it, the agent named four wrong causes, and eleven people needed three hours. Each module now has two people who can explain it, and there are exercises (<a href="../chapters/ch22-teams-skills-and-careers.md#sec-growing-engineers">Section 22.6</a>).

**Adoption.** 34 more teams followed in three waves within a year. In the seventh month, the provider changed the default model. 22 teams had not pinned their version, and they looked for the fault in themselves for three weeks (<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-twelve-month-plan">Section 23.6</a>).

**The lesson.** The hardest part of the change was never technical. It consisted of agreeing on what counts, giving people time and admitting errors early.

<a id="sec_a_7"></a>

## A.7 What the Failures Have in Common

Every worked example of this book contains a failure. Read together, the 23 failures fall into six groups.

<a id="tbl-a-3"></a>



Table A.3: The 23 failures by group

| Group | Cases | Common remedy |
|:---|:---|:---|
| Something was not said, and a gap was filled silently | Rounding (2), holidays (12), special case (14), dead branch (18) | Lists of assumptions; hidden cases; “not yet seen” |
| “Unknown” was turned into a value | Reason for the end (5), similar state (7), renamed field (8) | Unknown is a result with a path of its own |
| The check examined a substitute for the intention | Folder (4), import rule (17), renamed field (11), repetition (10) | Ask how the rule could be satisfied without its purpose |
| A figure or text went further than its origin | Slide (3), outdated line (13), hit rate (16), ranking (21) | Origin, date and purpose travel with the statement |
| Parts were right and the combination was not | Shared fragment (6), retries (9), two versions (20) | Draw the whole path; test the combination |
| A protection existed and was not in force | Nightly script (1), size limit (15), fallback (19), pinned version (23), unread module (22) | Look for the exception; enforce instead of announcing |



In none of the 23 cases was a more capable model the remedy. In four of them, a more capable agent would have produced the wrong result more quickly and with a better explanation.

In most cases, somebody could have known. The store manager knew the holidays, and the retired colleague knew the campaign. The agent had mentioned the published event in its fourth sentence. Finding out who knows something, and asking, remains one of the most effective methods of software engineering.

<a id="sec_a_8"></a>

## A.8 Canonical Facts

Other books of the trilogy and the case sites may rely on these facts. A change to one of them is a change of the reference scenario.

<a id="tbl-a-4"></a>



Table A.4: Canonical facts of the retailer’s engineering practice

| Fact | Value | Section |
|:---|:---|:---|
| Checkout | 5 teams, 38 engineers, 40 repositories; 320 engineers in the company | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">1.6</a>, <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">4.6</a> |
| Components with a model in the checkout | Order assistant, search synonyms, address check, summary of delivery notes | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">1.6</a> |
| Private set of tasks | 60 tasks, prediction 55% to 80% | <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-predicting-agent-failure">2.6</a> |
| Experiment | 212 tasks, 24 volunteers, 8 weeks, −14% (−27 to +2%) | <a href="../chapters/ch03-what-the-evidence-says.md#sec-internal-experiment-pull-requests">3.6</a> |
| Engineering stance | 8 sentences on 1 page, later 5; 88% know what is allowed | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">4.6</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-evolving-policies">23.3</a> |
| Port of the order assistant | `OrderAnswers`, 4 outcomes, 210 tests in 9 seconds | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-port-order-assistant">5.6</a> |
| Prompt of the order assistant | 210 lines in 11 modules, 1,900 tokens, 700 cases, 94% | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-refactoring-prompt">6.6</a> |
| Tools | 7 tools in 3 classes, 71% solved without a person; refund limit 20 euros | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-tools-order-status">7.6</a> |
| Runtime | 900 lines, 25 steps or 40 cents per process, stop in 8 seconds | <a href="../chapters/ch08-agent-runtime-design.md#sec-budgets-termination">8.5</a>, <a href="../chapters/ch08-agent-runtime-design.md#sec-runtime-order-agent">8.6</a> |
| Quality goals | 4 seconds for 95%, 5 cents, 99.5% useful; reached 3.6 seconds, 4.1 cents, 99.6% | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">9.6</a> |
| Evaluation gate | 120 cases, 6 minutes, 3.70 euros; 620 at night | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-evaluation-gate">10.6</a> |
| Questions before delegation | Goal, checking, damage, learning, readers | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-modes-sprint">11.6</a> |
| Same-day click and collect | 22 rules, 17 tasks, 118,000 orders in 3 months | <a href="../chapters/ch12-specification-driven-development.md#sec-specifying-click-collect">12.6</a> |
| Instructions of the payment component | 74 lines; 29 of 40 tasks, 1.05 euros each | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-agents-md-works">13.6</a> |
| Discount engine | 64 rules, 1,800 lines, 212 examples, 9 properties | <a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">14.6</a> |
| Classes of review | 38% green, 51% yellow, 11% red; 340 pull requests a week | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">15.6</a> |
| Pricing cache | Shared cache, 12 milliseconds, 380 euros a month; peak 6,800 requests a second | <a href="../chapters/ch16-architecture-work-with-agents.md#sec-deciding-pricing-cache">16.6</a> |
| Dependency rules | 7 rules, 143 violations to 11; new discount in 6 days | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-stopping-erosion">17.6</a> |
| New pricing module | 22,000 lines instead of 84,000, 8 slices, 1.18 million euros | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-migrating-pricing-module">18.6</a> |
| Agent platform | Start in 40 seconds, tokens of 1 hour, 87% of runs, 3,900 euros a month | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Library upgrade | 40 repositories, 9 agents, 6 working days | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">20.6</a> |
| Delivery after one year | Lead time 11 to 8.6 days; change failure rate 4.0 to <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">6.1</a> to 3.4% | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-delivery-quality-metrics">21.2</a>, <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-dashboard-five-teams">21.6</a> |
| Cost per lasting change | 1,610 to 1,270 euros | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-cost-per-change">21.4</a> |
| On-call and knowledge | 2 people per module, 21 people on call, cause in 19 minutes in exercises | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-growing-engineers">22.6</a> |
| Adoption | 34 further teams in 3 waves, 840,000 euros in 12 months | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-twelve-month-plan">23.6</a> |



Facts on the portfolio, the providers and the policy of the enterprise are in the *Enterprise AI Governance Handbook*. Facts on the assistants as systems are in <a href="#sec_app_a">Appendix A</a> of the *AI Systems Architecture Handbook*. Facts that describe the company outside AI come from the *Enterprise Architecture Handbook* and the *Software Architecture Handbook*.

<a id="sec_a_9"></a>

## A.9 Case Index

<a id="tbl-a-5"></a>



Table A.5: Worked examples and their failures

| Chapter | Worked example | Main result | Failure |
|:---|:---|:---|:---|
| <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a> | Mapping AI in five teams | Four components, 29 of 38 users | Nightly agent, 214 changes |
| <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a> | Predicting failure | 55 to 80% correct predictions | Tax rounded per line |
| <a href="../chapters/ch03-what-the-evidence-says.md#sec-what-the-evidence-says">3</a> | Internal experiment | −14% total time | A figure from the appendix |
| <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a> | The engineering stance | One page, 88% know it | Rule tied to a folder |
| <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a> | A port for the assistant | Model change in two days | Reason for the end was lost |
| <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-context-artifacts">6</a> | Refactoring a prompt | 600 to 210 lines | Friendly parcel labels |
| <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> | Tools for orders | 41 endpoints to 7 tools | Unknown became “shipped” |
| <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a> | A runtime | No lost processes | Old states, new field name |
| <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a> | Tactics for the assistant | 3.6 seconds, 4.1 cents | 27 calls for one question |
| <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> | An evaluation gate | 11 changes stopped | Repeated until green |
| <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> | Modes for a sprint | 20 tasks instead of 16 | “Just rename the field” |
| <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a> | Specifying click and collect | 7.5 weeks, 97% on time | Regional holidays |
| <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> | An <span data-source="agentic-ai-foundation-agents-md">AGENTS.md</span> that works | 1,100 to 74 lines | One outdated line |
| <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> | A generated discount engine | 9,000 to 1,800 lines | Special case for one test |
| <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a> | A review policy | Failure rate 6.1 to 3.4% | Package approved in 4 minutes |
| <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> | The pricing cache | 41 to 12 milliseconds | A number nobody had measured |
| <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a> | Stopping erosion | 143 to 11 violations | Rule satisfied by copying |
| <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">18</a> | The pricing module | Eight slices in 12 months | A branch that runs once a year |
| <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a> | A platform for agents | 11 minutes to 40 seconds | Fallback to the public register |
| <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a> | A parallel upgrade | 40 repositories in 6 days | Two versions in one service |
| <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a> | A dashboard | Four pairs of figures | A ranking of runs |
| <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">22</a> | Growing engineers | Cause in 19 instead of 47 minutes | A module nobody had read |
| <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a> | A twelve-month plan | 29 of 34 teams at stage two | Default model changed |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Engineering Artifact Templates](appendix-b-artifact-templates.md) →
