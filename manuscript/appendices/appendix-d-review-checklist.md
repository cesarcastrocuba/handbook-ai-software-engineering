← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — AI Engineering Review Checklist

This appendix turns the review criteria of the chapters into one checklist. It serves three kinds of review: of a component with a model, of a repository in which agents work, and of the practice of a team. D.1 and D.2 decide how deep a review should be. D.3 to <a href="#sec_d_10">D.10</a> examine the parts. <a href="#sec_d_11">D.11</a> lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence and not for confirmation. The second column names something that would exist if the answer were yes. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Somebody who did not build it. An agent can collect the evidence and mark what is missing. The judgement on what matters stays with people (<a href="../chapters/ch16-architecture-work-with-agents.md#sec-architecture-reviews">Section 16.4</a>).

**Combined reviews.** The system around a component is examined with <a href="#sec_app_d">Appendix D</a> of the *AI Systems Architecture Handbook*. Secure delivery is examined with the checklists of the *Secure Software Delivery Handbook*. A team should answer each question once.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New component with a model | D.3, D.4, D.5 | Two hours, before real users |
| New tool with an effect | D.4 | One hour with the owner of the service |
| Repository before delegated work | D.6, D.7 | One hour |
| After a quarter with agents | D.6 to <a href="#sec_d_8">D.8</a> | Half a day with the team |
| Platform for agents | D.9 | Half a day with security |
| Once a year | D.10, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Eight Questions for the First Ten Minutes

<a id="tbl-d-2"></a>



Table D.2: Questions for the first ten minutes

| Question | A good sign | Section |
|:---|:---|:---|
| Where are models, and who else commits here? | A map with a date | <a href="../chapters/ch01-ai-software-engineering-foundations.md#sec-mapping-ai-checkout-teams">1.6</a> |
| What happens if the model does not answer? | Somebody shows it | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-availability-fallback">9.3</a> |
| What does the code do with an unknown value? | “It says so” | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_3">7.2.3</a> |
| How long does the quick check take? | Less than a minute | <a href="../chapters/ch14-verification-first-development.md#sec_14_2_1">14.2.1</a> |
| Who can explain this module? | Two names | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-ownership-comprehension">15.5</a>, <a href="../chapters/ch22-teams-skills-and-careers.md#sec-team-structures">22.1</a> |
| Which rule was last violated, and who noticed? | A check | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| What may an agent do here at three in the morning? | A short list | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-credentials">19.2</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| When did you last delete an instruction? | This quarter | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |



<a id="sec_d_3"></a>

## D.3 Component and Boundary

<a id="tbl-d-3"></a>



Table D.3: Checklist for component and boundary

| Item | Evidence | Section |
|:---|:---|:---|
| A solution without a model was tried | Result of the comparison | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_1_4">5.1.4</a> |
| The supplier’s library is imported in adapters only | Rule in the pipeline | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-ports-adapters-models">5.2</a> |
| The port speaks the language of the domain | Names of operations and outcomes | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_2_1">5.2.1</a> |
| All outcomes are types, including unavailable | Definition of the port | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_4_3">5.4.3</a> |
| Amounts, rights and limits are decided in code | Tests with the wording of the guarantee | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-domain-logic-outside">5.3</a> |
| Identity comes from the session | List of parameters | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec_5_3_3">5.3.3</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_4_3">7.4.3</a> |
| Unknown reasons for the end are failures | Test with an invented reason | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-port-order-assistant">5.6</a> |
| Discarded information is listed | List in the adapter | <a href="../chapters/ch05-model-backed-components-and-boundaries.md#sec-port-order-assistant">5.6</a> |
| Prompt, model, schema and parameters have one number | Record of an answer from today | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec-prompts-version-control">6.1</a> |
| Each rule in the prompt has a case that fails without it | Run without the rule | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_2_2">6.2.2</a> |
| Shared fragments have versions and known users | Search for the reference | <a href="../chapters/ch06-prompts-and-context-as-software-artifacts.md#sec_6_2_3">6.2.3</a> |



<a id="sec_d_4"></a>

## D.4 Output, Tools and Runtime

<a id="tbl-d-4"></a>



Table D.4: Checklist for output, tools and runtime

| Item | Evidence | Section |
|:---|:---|:---|
| Every list of values has an entry for “unclear” | Schema | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_1_3">7.1.3</a> |
| No code replaces unknown values | Daily test with an invented value | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_3">7.2.3</a>, <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-tools-order-status">7.6</a> |
| Facts in the output are compared with real data | Validation | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_2_4">7.2.4</a> |
| Each tool belongs to exactly one class of effect | Tool contracts (<a href="appendix-b-artifact-templates.md#sec_b_4">Appendix B.4</a>) | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_3_4">7.3.4</a> |
| Limits hold when the tool is called directly | Test without a model | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec_7_3_4">7.3.4</a>, <a href="../chapters/ch08-agent-runtime-design.md#sec-sandboxes-permissions">8.3</a> |
| New values and fields reach all known callers | Contract tests | <a href="../chapters/ch07-structured-output-tools-and-contracts.md#sec-versioning-tool-contracts">7.5</a> |
| Permitted tools depend on the state | Table D.4 code | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_1_3">8.1.3</a> |
| The intention is stored before the effect | Test with an interruption | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_2_2">8.2.2</a> |
| Unknown outcomes are clarified and not repeated | State in the record | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_4_1">8.4.1</a> |
| Old stored states can be continued | Folder with real states | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_2_4">8.2.4</a> |
| Limits apply to the whole process | Configuration | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_5_1">8.5.1</a> |
| One tool can be stopped in seconds | Date of the last exercise | <a href="../chapters/ch08-agent-runtime-design.md#sec_8_5_5">8.5.5</a> |



<a id="sec_d_5"></a>

## D.5 Qualities and Evaluation

<a id="tbl-d-5"></a>



Table D.5: Checklist for qualities and evaluation

| Item | Evidence | Section |
|:---|:---|:---|
| Each quality has a number and an owner | Table D.5 goals | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">9.6</a> |
| One deadline is passed on through all layers | Trace of a slow call | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_1">9.3.1</a> |
| Retries happen in one place | Test that counts calls | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_2">9.3.2</a>, <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec-tactics-order-assistant">9.6</a> |
| Fallbacks have their own quota and an alert | Last exercise with slowness | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_3">9.3.3</a>, <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_3_5">9.3.5</a> |
| Costs are known per solved concern | Report | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_2_1">9.2.1</a> |
| Model versions are exact and have an end date | Calendar | <a href="../chapters/ch09-quality-attributes-of-model-backed-components.md#sec_9_4_2">9.4.2</a> |
| Unit tests run without a model | Duration and result offline | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-test-pyramid-models">10.1</a>, <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec-testing-deterministic">10.2</a> |
| Cases were confirmed by specialists | Field in the case (<a href="appendix-b-artifact-templates.md#sec_b_5">Appendix B.5</a>) | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_3_1">10.3.1</a> |
| Automatic judges were compared with people | Agreement, date | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_3_3">10.3.3</a> |
| Changed answers are read | Report in the pull request | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_4_4">10.4.4</a> |
| Repetitions are added and do not replace | Rule of the gate | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_5_2">10.5.2</a> |
| The cases do not appear in prompts and examples | Automatic comparison | <a href="../chapters/ch10-testing-and-evaluation-in-code.md#sec_10_5_5">10.5.5</a> |



<a id="sec_d_6"></a>

## D.6 Repository and Verification

<a id="tbl-d-6"></a>



Table D.6: Checklist for repository and verification

| Item | Evidence | Section |
|:---|:---|:---|
| The complete check runs in a fresh environment | Run without help | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_1_2">19.1.2</a> |
| Instructions have fewer than 100 lines and an owner | File, history | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-repository-instructions">13.1</a>, <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-maintaining-context">13.5</a> |
| Plugins come from an examined catalogue with fixed versions | Central settings, one refused installation | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_4_6">13.4.6</a> |
| Named files and commands exist | Check in the pipeline | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_5_3">13.5.3</a> |
| Temporary lines carry a date | Search in the file | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec-agents-md-works">13.6</a> |
| Important terms are the same in text and code | Glossary, sample | <a href="../chapters/ch13-context-engineering-for-codebases.md#sec_13_2_4">13.2.4</a> |
| Agents of all providers use the same tasks, workspaces and checks | One task moved to a second agent | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_2_6">20.2.6</a> |
| Goals for agents name evidence, protected parts and a limit | Last three goals and their pipeline runs | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_7">20.4.7</a> |
| Tests come from rules and not from code | Reference in the test | <a href="../chapters/ch14-verification-first-development.md#sec-tests-before-generation">14.1</a> |
| Expectations of the business are protected | Rights to the folder | <a href="../chapters/ch14-verification-first-development.md#sec_14_1_4">14.1.4</a> |
| Some cases are hidden from the author | Separate storage | <a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">14.6</a> |
| Messages of checks name the way out | Last three messages | <a href="../chapters/ch14-verification-first-development.md#sec_14_2_2">14.2.2</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_2">17.2.2</a> |
| Complex rules have properties or mutation tests | Rate and trend | <a href="../chapters/ch14-verification-first-development.md#sec-property-mutation">14.4</a> |
| Metrics limit new and changed code | Limits in the pipeline, last stopped change | <a href="../chapters/ch14-verification-first-development.md#sec_14_3_6">14.3.6</a> |
| Blocking checks match how much of the code is still read | Table D.6 checks per way of working | <a href="../chapters/ch14-verification-first-development.md#sec_14_5_6">14.5.6</a> |
| Reports count how often a rule was tested | Zero is shown in red | <a href="../chapters/ch14-verification-first-development.md#sec-verifying-discount-engine">14.6</a> |



<a id="sec_d_7"></a>

## D.7 Delegation, Specification and Review

<a id="tbl-d-7"></a>



Table D.7: Checklist for delegation, specification and review

| Item | Evidence | Section |
|:---|:---|:---|
| Mode is chosen by checking and damage | Question in planning | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-choosing-mode">11.2</a> |
| Reach is searched for before the assignment | Result in the task | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec-modes-sprint">11.6</a> |
| Tasks name conditions for stopping | Last five tasks (<a href="appendix-b-artifact-templates.md#sec_b_6">Appendix B.6</a>) | <a href="../chapters/ch11-from-assistance-to-delegation.md#sec_11_3_3">11.3.3</a> |
| Larger features have readable rules and examples | Specification (<a href="appendix-b-artifact-templates.md#sec_b_7">Appendix B.7</a>) | <a href="../chapters/ch12-specification-driven-development.md#sec-writing-specifications">12.3</a> |
| Assumptions are listed and approved | Pull request | <a href="../chapters/ch12-specification-driven-development.md#sec-specifying-click-collect">12.6</a> |
| Open pull requests are limited | Number, trend | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_3">15.1.3</a> |
| Size is limited by the pipeline | Last exceptions | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_2">15.1.2</a>, <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">15.6</a> |
| Classes of risk follow the effect | Sample of ten changes | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_1_4">15.1.4</a> |
| Deleted and changed tests are shown first | View of a pull request | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_2_2">15.2.2</a> |
| New packages turn a change red | Rule and last case | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_4_2">15.4.2</a> |
| Agent reviewers say what they did not examine | Text of a finding | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec-review-policy-risk">15.6</a> |
| Text and code change in the same pull request | Warning of the check, last five cases | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_3_6">16.3.6</a> |
| Agents in the pipeline have no secrets and no open way out | Rights of the step | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_6">20.3.6</a> |
| A person or a fixed rule releases | Last release | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_7">20.3.7</a> |
| Somebody besides the author can explain the change | Question to a colleague | <a href="../chapters/ch15-code-review-and-ownership-of-generated-code.md#sec_15_5_4">15.5.4</a> |



<a id="sec_d_8"></a>

## D.8 Architecture

<a id="tbl-d-8"></a>



Table D.8: Checklist for architecture

| Item | Evidence | Section |
|:---|:---|:---|
| Numbers in decisions carry their origin | Script over all records | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_2_2">16.2.2</a> |
| The real reason is written down | Read three records aloud | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_2_3">16.2.3</a> |
| Decisions carry a name | Field in the record | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_5_5">16.5.5</a> |
| Intention and reality are compared | Last difference | <a href="../chapters/ch16-architecture-work-with-agents.md#sec_16_3_3">16.3.3</a> |
| The most important boundaries are executable | List of rules with messages | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-executable-dependency-rules">17.2</a> |
| Each rule was examined for ways around it | Note in the rule (<a href="appendix-b-artifact-templates.md#sec_b_11">Appendix B.11</a>) | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_3">17.2.3</a> |
| Exceptions expire | List with dates | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_2_4">17.2.4</a> |
| Duplicates of existing code are reported | Last report | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-duplication-dead-code">17.3</a>, <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec-stopping-erosion">17.6</a> |
| Files per feature are observed | Trend over twelve months | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_1_5">17.1.5</a> |
| Common tasks have a prepared way | Time compared with the wrong way | <a href="../chapters/ch17-guarding-the-architecture-against-generated-code.md#sec_17_5_1">17.5.1</a> |
| Old behaviour is recorded before a change | Recordings, period | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-characterization-tests">18.2</a> |
| Unreached branches have an explanation | List “not yet seen” | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_2_3">18.2.3</a>, <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec-migrating-pricing-module">18.6</a> |
| Migrations have a date for switching off | Plan (<a href="appendix-b-artifact-templates.md#sec_b_12">Appendix B.12</a>) | <a href="../chapters/ch18-modernizing-legacy-systems-with-agents.md#sec_18_4_5">18.4.5</a> |



<a id="sec_d_9"></a>

## D.9 Platform and Security

<a id="tbl-d-9"></a>



Table D.9: Checklist for platform and security

| Item | Evidence | Section |
|:---|:---|:---|
| Each run has its own disposable environment | Configuration | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-agent-environments">19.1</a> |
| The network is limited, separately for reading and writing | List of hosts | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_1_3">19.1.3</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Agents have an identity that is not a person’s | Log of a commit | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_1">19.2.1</a> |
| Credentials expire with the run and are not visible | Search in an environment | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_2">19.2.2</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_3">19.2.3</a> |
| Agents cannot change their own rules | Owner list | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_2_5">19.2.5</a> |
| Foreign content does not meet secrets and a way out | Types of environments | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_4_3">19.4.3</a> |
| Packages come through a register that fails closed | Test with the register switched off | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_4_1">19.4.1</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Skills, plug-ins and servers are in the inventory | List with owners | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_3_1">19.3.1</a>, <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_4_2">19.4.2</a> |
| Each run leaves a record outside its environment | Record of last night | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_5_1">19.5.1</a> |
| All runs can be stopped | Date and duration of the last test | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_5_4">19.5.4</a> |
| Changes to the image need two people | Protection of the repository | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec-platform-forty-repositories">19.6</a> |
| Agents change infrastructure only through files; a person reads the plan | Test with a deletion | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_8">20.3.8</a> |
| Foreign code runs behind its own kernel, in a micro virtual machine or a remote sandbox | Configuration of the sandbox | <a href="../chapters/ch19-the-developer-platform-for-agents.md#sec_19_1_1">19.1.1</a> |
| A software factory has a budget per item, a plan approved by a person and a record from item to merge | Last month’s report | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_4_8">20.4.8</a> |



<a id="sec_d_10"></a>

## D.10 Teams, Measurement and Evolution

<a id="tbl-d-10"></a>



Table D.10: Checklist for teams, measurement and evolution

| Item | Evidence | Section |
|:---|:---|:---|
| The stance is valid and known | Date, short survey | <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-clear-ai-stance">4.2</a>, <a href="../chapters/ch04-principles-and-an-engineering-ai-stance.md#sec-retailer-engineering-ai-stance">4.6</a> |
| Campaigns follow the graph of dependencies | Last plan | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec_20_3_4">20.3.4</a>, <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-parallel-dependency-upgrade">20.6</a> |
| Background agents have an owner and an expiry | Inventory | <a href="../chapters/ch20-multi-agent-development-workflows.md#sec-background-agents">20.4</a> |
| Each figure has a counterpart | Page of the team | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_1_4">21.1.4</a> |
| It is written what figures are not used for | Agreement | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_5_5">21.5.5</a> |
| Reports say what must not be concluded | First page | <a href="../chapters/ch03-what-the-evidence-says.md#sec-internal-experiment-pull-requests">3.6</a> |
| Understanding of the code is asked about | Trend | <a href="../chapters/ch21-measuring-impact-and-economics.md#sec_21_3_5">21.3.5</a> |
| Exercises without AI take place | Date, findings | <a href="../chapters/ch22-teams-skills-and-careers.md#sec_22_4_3">22.4.3</a> |
| Beginners have a learning area | Name of the area and of the companion | <a href="../chapters/ch22-teams-skills-and-careers.md#sec-junior-engineers">22.3</a> |
| Model and tool versions are pinned | Record of a run, installation script | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_1">23.4.1</a>, <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec-twelve-month-plan">23.6</a> |
| New versions run through own tasks | Last comparison | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_4_2">23.4.2</a> |
| Rules have been deleted | List of the last examination | <a href="../chapters/ch23-adopting-and-evolving-the-practice.md#sec_23_3_1">23.3.1</a> |



<a id="sec_d_11"></a>

## D.11 Sentences That Deserve a Second Question

<a id="tbl-d-11"></a>



Table D.11: Sentences and second questions

| Sentence | Second question |
|:---|:---|
| “It is just a small change.” | Who else reads this? |
| “All tests are green.” | Who wrote them, and what do they not examine? |
| “The agent has checked it.” | What did it not check? |
| “We have zero violations.” | How would one satisfy the rule without its purpose? |
| “The comparison shows no differences.” | In how many cases was this rule used? |
| “This code is dead.” | When does it live? |
| “The value improved after the correction.” | Did we repair the cause or the counter? |
| “We are 40% faster.” | From where to where, and compared with what? |
| “It is only the default setting.” | Who chose it, and do we know it? |
| “It is in the documentation.” | Which check would notice if it were wrong? |
| “Nobody touches this module any more.” | Who could do so tonight? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
