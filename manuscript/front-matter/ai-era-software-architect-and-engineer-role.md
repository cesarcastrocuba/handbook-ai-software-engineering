← [Introduction](introduction.md) · [Contents](../../README.md) · [1. AI Software Engineering Foundations](../chapters/ch01-ai-software-engineering-foundations.md) →

<a id="B_sec_the_ai_era_software_arc_d975fee10b"></a>

# The AI-Era Software Architect and Engineer Role

For a long time, it was possible to describe the work of software engineers by its most visible part: they wrote code. The architects among them drew the lines between which the code was written. Both descriptions were always incomplete. Now they have become misleading. A growing part of the code is written by something that has no memory of yesterday and will not be there tomorrow. What remains with people is what was always the difficult part. Somebody must know what is needed, divide it sensibly, recognize whether the result is right and answer for it.

This section describes how the two roles change and how they work together. It does not describe a new profession. Whoever was good at the old one has most of what is needed.

<a id="B_sec_responsibilities_and_ac_c6e97f79bb"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Intention.** Clarify with the business what is needed, and write it down so that people and agents can build from it (Chapters <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-assistance-to-delegation">11</a> and <a href="../chapters/ch12-specification-driven-development.md#sec-specification-driven-development">12</a>).
2.  **Boundaries.** Decide where a model belongs, what it may see and do, and what stays in ordinary code (Chapters <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-model-backed-components">5</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-structured-output-tools">7</a> and <a href="../chapters/ch08-agent-runtime-design.md#sec-agent-runtime-design">8</a>).
3.  **Proof.** Determine before the work how a result will be recognized as right, and build the checks (Chapters <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-evaluation-code">10</a> and <a href="../chapters/ch14-verification-first-development.md#sec-verification-first-development">14</a>).
4.  **Environment.** Shape repositories, instructions and tools so that good results become likely (Chapters <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-context-engineering-codebases">13</a> and <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents">19</a>).
5.  **Judgement.** Read, question and approve changes according to their risk (<a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-code-review-ownership">Chapter 15</a>).
6.  **Structure.** Keep the architecture coherent, through rules that a machine enforces and decisions that people sign (Chapters <a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-work-agents">16</a> and <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-guarding-architecture">17</a>).
7.  **Operation.** Understand what runs, find causes and restore the service, including without help (Chapters <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-quality-attributes-model-backed">9</a> and <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">22</a>).
8.  **Development of others.** Pass on experience, and arrange work so that people learn from it (Chapters <a href="../chapters/ch22-teams-skills-and-careers.md#sec-teams-skills-careers">22</a> and <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-adopting-evolving">23</a>).

</div>

The engineer is accountable for each change that carries their name, whoever or whatever has written it. The architect is accountable for the consequences of the structure and for the rules under which many can change it. Neither can pass this on to a tool. An agent cannot be called at night, and it does not remember the last time.

<a id="B_sec_what_changes_in_the_dai_a0db6d7848"></a>

## What Changes in the Daily Work

<a id="tbl-0-7"></a>



Table 0.7: Shifts in the daily work

| Activity | Before | Now |
|:---|:---|:---|
| Writing code | The largest visible part of the day | Selected parts, by choice or for practice |
| Clarifying and specifying | Often in passing, while writing | Before the work, in text and examples |
| Testing | After the code, when time remains | Before the code, as part of the task |
| Reviewing | A few changes, by colleagues who think alike | Many changes, by an author who cannot be asked |
| Designing | Large decisions by few | Small decisions every day by everybody |
| Tidying up | In passing, out of annoyance | Planned, since nobody is annoyed any more |
| Learning | Through simple tasks | Through chosen tasks and explanations |



Three habits help with the change. The first is to think for oneself for ten minutes before asking. The second is to state what would prove the opposite. The third is to stop when a result cannot be explained.

<a id="B_sec_working_with_agents_man_c5d6ba4b8a"></a>

## Working with Agents

An agent is neither a colleague nor a simple tool. It behaves most like a very quick temporary worker with a great deal of general knowledge. It knows nothing about the company and wants to finish. Such a person needs a clear task, a tidy place of work, rules that do not depend on goodwill, and an acceptance of the result. They do not need praise, titles or a seat at the table where decisions are made.

What can be handed over depends less on the difficulty of a task than on whether its result can be checked. A conversion of 300 tests is tedious and easy to check. A single threshold for suspicious payments is quickly written and can hardly be checked by anybody. The first is delegated, and the second is a decision (Sections <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-what-not-to-delegate">4.5</a> and <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a>).

<a id="B_sec_working_with_other_peop_b090f3f400"></a>

## Working with Other People

The following table shows a typical allocation (R responsible, A accountable, C consulted, I informed). A/R means that the same role does the work and answers for it.

<a id="tbl-0-8"></a>



Table 0.8: Typical allocation of activities

| Activity | Architect | Engineer | Product owner | Platform and security |
|:---|:---|:---|:---|:---|
| Specification of a feature | C | R | A | I |
| Boundary of a component with a model | A | R | C | C |
| Prompts, tools and evaluation cases | C | A/R | C | I |
| Repository instructions | C | A/R | I | C |
| Dependency rules and exceptions | A | R | I | I |
| Review of critical changes | R | A | I | C |
| Environments and permissions of agents | C | C | I | A/R |
| Choice of tools and models | C | C | I | A/R |
| Measures and their use | A/R | C | C | C |



**Product owners** can now try out ideas themselves with a prototype. This improves conversations. It also creates the expectation that the rest is almost finished. The honest explanation of the distance between a prototype and a product belongs to the role (<a href="../chapters/ch11-from-assistance-to-delegation.md#sec-prototyping-throwaway">Section 11.5</a>).

**The AI systems architect**, described in the *AI Systems Architecture Handbook*, supplies goals, limits and cases for components with models. The engineer returns what the code reveals about them. In small companies, this is one person.

**Colleagues** remain the most important source of contradiction. An agent agrees too easily. Teams that only talk to agents become polite, quick and gradually wrong.

<a id="B_sec_competencies_and_career_0e003b2ad9"></a>

## Competencies and Career Paths

- **Clear language.** Whoever can write down a rule without ambiguity has the most useful skill of these years.
- **Suspicion.** Finding the missing case in a tidy result, and enjoying it.
- **Design.** Seeing a whole that no single change shows.
- **Foundations.** Data, concurrency, networks and operating systems, since the difficult errors live there.
- **Statistics for everyday use.** Rates, ranges, small samples, and the ability to say “we do not know yet”.
- **Calm.** Working on the cause while everybody asks how much longer it will take.
- **Generosity.** Explaining things to people who could also ask a machine.

<a id="tbl-0-9"></a>



Table 0.9: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Experienced software engineering | Design, suspicion, operation | Delegating, writing before building |
| Testing and quality | Doubt, cases, properties | Structure, building of tools |
| Data science | Evaluation, experiments | Contracts, delivery, maintenance |
| Product and business analysis | Language of the business, examples | Technical consequences, operation |
| Recent studies | Curiosity, ease with new tools | Everything that needs consequences to learn |



There is no separate career for “AI engineers” that lasts. The knowledge spreads, as it did with databases and the web. What lasts is the combination of a field that one really understands and the ability to put new means at its service. <a href="../chapters/ch22-teams-skills-and-careers.md#sec-hiring-careers">Section 22.5</a> describes levels and interviews.

<a id="B_sec_anti_patterns_manuscrip_b805c49823"></a>

## Anti-Patterns

- **The forwarder.** Passes the task to the agent and its answer to the reviewer. Would not be missed.
- **The conductor.** Runs twelve agents at once and has read the result of none.
- **The refuser.** Has tried it once, two years ago, and knows since then that it does not work.
- **The believer.** Explains every failure by saying that the prompt was not good enough.
- **The architect of instructions.** Writes 1,000 lines of rules for agents and not one check.
- **The lonely expert.** Is the only one who understands the core, and secretly likes it.
- **The accountant.** Reports a share of generated code each month, and nobody knows whether it should rise.

The roles are successful when a team can change its software quickly, on an ordinary Tuesday, and can still say why it works. The following chapters describe what this takes.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. AI Software Engineering Foundations](../chapters/ch01-ai-software-engineering-foundations.md) →
