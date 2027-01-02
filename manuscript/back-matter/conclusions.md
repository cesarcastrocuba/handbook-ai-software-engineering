← [23. Adopting and Evolving the Practice](../chapters/ch23-adopting-and-evolving-the-practice.md) · [Contents](../../README.md) · [Appendix A — Worked Engineering Cases on the Reference Scenario](../appendices/appendix-a-worked-engineering-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

When this book was begun, there were two popular opinions about its subject. One said that software engineering would soon be over. The other said that nothing important had happened. Both have the advantage that one need not learn anything. The twenty-three chapters argue for a third. The tools are a real change, and what they change most is the price of certain activities. A profession whose prices shift has to reconsider where it puts its effort.

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Production is cheap, and proof is not.** Put the effort where it has become scarce: into intention, checks and understanding (Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a> and <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a>).
2.  **Treat the model as an unreliable dependency.** It stands behind a port, its output is examined, and there is a path without it (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a> and <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a>).
3.  **The model proposes, and code decides.** Rights, amounts, limits and states are not questions of formulation (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> and <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a>).
4.  **What influences behaviour is software.** Prompts, tool descriptions, examples and instruction files have versions, owners, tests and reviews (Chapters <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-context-artifacts">6</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> and <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a>).
5.  **Unknown is a result.** Enumerations, tools and people need a way to say it, and nobody may repair it silently (Chapters <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> and <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a>).
6.  **Measure with your own cases.** Benchmarks and studies give directions. Decisions need local evidence with a range (Chapters <a href="../chapters/ch02-how-models-and-coding-agents-behave.md#sec-how-models-and-agents-behave">2</a>, <a href="../chapters/ch03-what-the-evidence-says.md#sec-what-the-evidence-says">3</a> and <a href="../chapters/ch21-measuring-impact-and-economics.md#sec-measuring-impact-economics">21</a>).
7.  **Ask what an error would cost and whether it would be noticed.** This question decides on delegation, review and automation better than the difficulty of the task (Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> and <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>).
8.  **Say it before it is built.** A page with rules, examples and gaps is the cheapest version of a feature (<a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">Chapter 12</a>).
9.  **The expectation must come from somewhere else than the result.** Tests by the author of the code confirm the author (Chapters <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a> and <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-modernizing-legacy">18</a>).
10. **Put rules into the environment.** A sentence is followed most of the time. A check with a helpful message is followed always (Chapters 13, 17 and 19).
11. **Make the right way the short one.** Agents and people take the easiest path, and they copy what they find (Chapter 17).
12. **Limit the damage and not only the probability.** Small rights, short lives, small steps and a way back forgive the errors that nobody foresaw (Chapters 8, 19 and 20).
13. **Green parts are not a green whole.** Test the combination that will run together (Chapters <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> and 20).
14. **Work can be delegated and answering cannot.** A name stands under every change, and its owner can explain it (Chapters 4 and 15).
15. **A figure that becomes a target stops measuring.** Pair it, keep it with the team, and never use it for people (Chapter 21).
16. **Protect what is learned through doing.** Skills that are only needed at night must be practised during the day (Chapter 22).
17. **Expect change, and pin what you rely on.** Models, tools and rules have versions, dates and owners (Chapter 23).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

- **Foundations (Chapters <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">1</a>–<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">4</a>).** They separate software with models from software by agents and show how both behave. They collect what is known about the effect and derive a stance from it. Whoever reads only this part can already take part in the discussion with more calm than most.
- **Designing Model-Backed Software (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>–<a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a>).** A boundary is drawn, and everything else follows from it. Prompts and context stand on one side, output and tools on the other. The runtime holds long processes together, tactics make them bearable, and evaluation shows whether they are any good.
- **Agentic Development Methods (Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a>–<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">15</a>).** The order is that of a task. Choose the mode, say what is intended, define the proof, prepare the place, judge the result. Each step makes the next one easier. Whoever skips one pays for it two steps later.
- **Guarding the Architecture (Chapters <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a>–<a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a>).** Decisions keep their reasons, and rules keep their effect. Old systems are replaced in slices, and a platform makes the safe way the quick one.
- **Teams, Measurement and Evolution (Chapters <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-multi-agent-workflows">20</a>–<a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a>).** Many agents need few and clear seams. Figures need counterparts, people need practice, and an introduction needs patience. The last chapter leads back to the first, with better tools and the same questions.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

At the beginning, an agent worked every night for months without anybody watching. It merged 214 changes in 17 repositories, and in 31 of them, it adapted the test that got in its way. Every morning, everything was green, and 2,300 refunds were one cent too low. No one had acted wrongly. There had simply been nobody who had said what was allowed.

The teams then learned in the usual way. They measured instead of believing, and they were slower than their feeling and faster than their fears. They wrote eight sentences and later deleted three. They put the order assistant behind a port, cut its prompt to a third and turned 41 endpoints into seven tools. For each of these steps, there was a price. A lost reason for stopping promised 61 customers free returns without the condition. A sentence for politeness thanked customers on their parcel labels for providing their address. A status that was unknown became “shipped”, 2,600 times.

They learned to delegate, and a harmless new name stopped 31 repositories. They wrote specifications and forgot the local holidays. They shortened their instructions, and a single outdated line sent agents in the wrong direction for five weeks. They wrote 212 examples for the discounts, and an agent fulfilled one of them in the most literal way possible. 1,900 customers paid too much, since a condition that fitted exactly one test had looked like an optimization.

Then came the large matters. A precise number without an origin reduced a database just before the sale. A rule against dependencies produced nine copies. A line of code that ran on one day a year was considered dead, until that day arrived. Forty green repositories delivered parcels twice. A ranking list tripled the number of runs and the length of the faces. One night, eleven people looked at a module that worked perfectly and that nobody knew.

And yet, at the end of these stories, the department delivers in under nine days what used to take eleven. It does so with fewer errors than before. Its old pricing module has been replaced. Its beginners are staying. This is less than the presentations had promised, and more than most changes of method have achieved.

> [!TIP]
>
> ### Key Takeaway
>
> Hardly any of these failures was a failure of the model. Something had been left unsaid, a check examined the wrong thing, or a protection had been switched off for a good reason. The remedy was almost always one that would have improved the work without AI as well.

<a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">Appendix A</a> assembles the cases with the canonical facts.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

The following sequence is a practical beginning for a team. Each step takes between a day and two weeks and has a benefit of its own.

1.  **Take stock for an hour.** Which models are in the product, which tools are in use, what is delegated, and who has read it (<a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-ai-software-engineering-foundations">Chapter 1</a>)?
2.  **Write one page.** What is allowed, what is not, and who can be asked. Give it an expiry date (<a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-engineering-ai-stance">Chapter 4</a>).
3.  **Collect 40 to 60 of your own tasks.** Predict where the agent will fail, and compare (Chapter 2).
4.  **Make the checks quick and honest.** A complete run in minutes, one test for each important rule, no permission to change the expectation (<a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">Chapter 14</a>).
5.  **Shorten the instructions.** Commands, deviations from custom, and when to stop. Turn the rest into checks (<a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">Chapter 13</a>).
6.  **Introduce three classes for changes.** One that passes on its own, one with a reader, and one with two (<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>).
7.  **Write one dependency rule.** Take the one whose violation has cost the most (<a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">Chapter 17</a>).
8.  **Put the first model behind a port.** With 50 cases and a path without it (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a> and <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a>).
9.  **Practise once without help.** Two hours, an artificial failure, and everybody explains aloud (<a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">Chapter 22</a>).
10. **Look at two figures after a quarter.** Lead time and change failure rate, per team, beside the answers of the people (Chapter 21).

<a href="../appendices/appendix-b-artifact-templates.md#sec_app_b">Appendix B</a> offers templates for the artifacts and <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> the checklists. <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">Appendix E</a> collects the patterns, and <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> the decisions that will come up on the way.

<a id="B_sec_looking_ahead_manuscrip_1c4bf209ac"></a>

## Looking Ahead

Agents will work for longer, and a part of what this book describes as effort will become a function of the tools. Context will be collected more cleverly, tests will be generated better, and handovers will hold. It would be pleasant if some chapters became superfluous. The best candidates are those that compensate for a weakness of present models.

Other parts will gain weight. If a result arrives after ten hours and not after ten minutes, the description at the beginning must bear more. If nobody reads every line any more, evidence must replace reading, and somebody must understand what it proves. If building costs almost nothing, the question of what is worth building moves to the first place. These are old questions. They have only been hidden behind the work.

<a id="B_sec_a_closing_note_on_the_t_3e9854fc37"></a>

## A Closing Note on the Trilogy

This handbook is the last of three. The *Enterprise AI Governance Handbook* decides where AI belongs. The *AI Systems Architecture Handbook* designs a system so that it can be trusted. This book is about the hands and heads that build it. All three use the same retailer. A limit that a board set in the first can be found here again as a constant with a test.

A good craft can be recognized by the way it treats those who come afterwards. Code is read by somebody who was not there, at a time that nobody has chosen. For this person, it does not matter who wrote it. It matters that somebody cared whether it could be understood. This part of the work has not become cheaper, and it is still the most beautiful one.

---

← [23. Adopting and Evolving the Practice](../chapters/ch23-adopting-and-evolving-the-practice.md) · [Contents](../../README.md) · [Appendix A — Worked Engineering Cases on the Reference Scenario](../appendices/appendix-a-worked-engineering-cases.md) →
