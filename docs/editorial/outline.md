# Outline — *AI Software Engineering Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 2 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books. A ⚠ marks a topic with a counterpart in a published book: this book
treats it in more depth and links to it.

The sources are the starting catalogue of the trilogy. Each one is opened and checked before a chapter cites
it, and a source that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the three trilogies, audience, how to use this handbook, conventions, reference scenario
- **The Software Architect's Role in AI Software**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Foundations

*What changes in software engineering, and what does not?*

### Chapter 1 — AI Software Engineering Foundations ⚠ SW 25

1.1 Software with Models and Software by Agents · 1.2 What Stays the Same · 1.3 What Changes · 1.4 The AI
Software Lifecycle · 1.5 Roles of Engineer and Architect · 1.6 Worked Example — Mapping AI in Five Checkout
Teams

**Sources:** Hassan, A. E. et al. "Agentic Software Engineering: Foundational Pillars and a Research
Roadmap". 2025; Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025;
Brooks, F. *The Mythical Man-Month* (with "No Silver Bullet"). Addison-Wesley, 1995; Ozkaya, I. "What Is
Really Different in Engineering AI-Enabled Systems?". IEEE Software, 2020; Amershi, S. et al. "Software
Engineering for Machine Learning: A Case Study". ICSE-SEIP, 2019; Lewis, G., Ozkaya, I. and Xu, X. "Software
Architecture Challenges for ML Systems". ICSME, 2021; Hou, X. et al. "Large Language Models for Software
Engineering: A Systematic Literature Review". ACM TOSEM, 2024.

### Chapter 2 — How Models and Coding Agents Behave ⚠ SW 25.1, SW 25.3

2.1 Tokens, Context and Sampling · 2.2 Nondeterminism and Its Consequences · 2.3 Failure Modes of Generated
Code · 2.4 How Coding Agents Work · 2.5 Benchmarks and Their Limits · 2.6 Worked Example — Predicting Where
an Agent Will Fail

**Sources:** Huyen, C. *AI Engineering*. O'Reilly, 2025; Berryman, J. and Ziegler, A. *Prompt Engineering
for LLMs*. O'Reilly, 2025; Campesato, O. *Large Language Models for Developers*. Mercury Learning, 2024;
Jimenez, C. et al. "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?". ICLR, 2024; Yang, J.
et al. "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering". NeurIPS, 2024; Chen, M.
et al. "Evaluating Large Language Models Trained on Code". 2021; Kwa, T. et al. "Measuring AI Ability to
Complete Long Tasks". METR, 2025.

### Chapter 3 — What the Evidence Says ⚠ SW 25.3

3.1 Reading Productivity Studies · 3.2 Effects on Speed · 3.3 Effects on Quality and Security · 3.4 Effects
on Delivery and Teams · 3.5 Building Local Evidence · 3.6 Worked Example — An Internal Experiment on Pull
Requests

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; DORA,
*Accelerate State of DevOps Report*, 2024; DORA, *Impact of Generative AI in Software Development*, 2025;
Becker, J. et al. "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity".
METR, 2025; METR, "We Are Changing Our Developer Productivity Experiment Design", February 2026; Cui, Z. K.
et al. "The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with
Software Developers". Management Science; Peng, S. et al. "The Impact of AI on Developer Productivity:
Evidence from GitHub Copilot". 2023; Pearce, H. et al. "Asleep at the Keyboard? Assessing the Security of
GitHub Copilot's Code Contributions". IEEE S&P, 2022; Perry, N. et al. "Do Users Write More Insecure Code
with AI Assistants?". ACM CCS, 2023; Jimenez, C. et al. "SWE-bench: Can Language Models Resolve Real-World
GitHub Issues?". ICLR, 2024; Hou, X. et al. "Large Language Models for Software Engineering: A Systematic
Literature Review". ACM TOSEM, 2024; Stack Overflow, *Developer Survey 2025*.

### Chapter 4 — Principles and an Engineering AI Stance ⚠ SW 2, SW 25.3

4.1 Principles for AI in Engineering · 4.2 A Clear AI Stance · 4.3 Accountability for Generated Work · 4.4
Data, Licences and Confidentiality · 4.5 What Not to Delegate · 4.6 Worked Example — The Retailer's
Engineering AI Stance

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; Forsgren,
N., Humble, J. and Kim, G. *Accelerate*. IT Revolution, 2018; NIST, *SSDF Community Profile for Generative
AI*, SP 800-218A, 2024; Farley, D. *Modern Software Engineering*. Addison-Wesley, 2022.

## Part II — Designing Model-Backed Software

*How is a model built into software that must be reliable?*

### Chapter 5 — Model-Backed Components and Boundaries ⚠ SW 5, SW 25.1

5.1 The Model as an Unreliable Dependency · 5.2 Ports, Adapters and Anti-Corruption Layers · 5.3 Domain
Logic Outside the Model · 5.4 Deterministic Shells Around Probabilistic Cores · 5.5 Design Patterns for
Model-Backed Components · 5.6 Worked Example — A Port for the Order Assistant

**Sources:** Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025; Bass,
L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems*. Addison-Wesley, 2025; Lu, Q., Zhu, L., Whittle,
J. and Xu, X. *Responsible AI* (pattern catalogue). Addison-Wesley, 2023; Hulten, G. *Building Intelligent
Systems*. Apress, 2018; Evans, E. *Domain-Driven Design*. Addison-Wesley, 2003; Martin, R. C. *Clean
Architecture*. Prentice Hall, 2017; Amershi, S. et al. "Software Engineering for Machine Learning: A Case
Study". ICSE-SEIP, 2019; Washizaki, H. et al. "Software-Engineering Design Patterns for Machine Learning
Applications". IEEE Computer, 2022; Sculley, D. et al. "Hidden Technical Debt in Machine Learning Systems".
NeurIPS, 2015; Parnin, C. et al. "Building Your Own Product Copilot: Challenges, Opportunities, and Needs".
2023.

### Chapter 6 — Prompts and Context as Software Artifacts ⚠ SW 25.1

6.1 Prompts Under Version Control · 6.2 Structure and Modularity · 6.3 Assembling Context in Code · 6.4
Prompt Optimization and Programming · 6.5 Reviewing Prompt Changes · 6.6 Worked Example — Refactoring a
Six-Hundred-Line Prompt

**Sources:** Anthropic, "Effective Context Engineering for AI Agents", 2025; Huyen, C. *AI Engineering*.
O'Reilly, 2025; Berryman, J. and Ziegler, A. *Prompt Engineering for LLMs*. O'Reilly, 2025;
Zamfirescu-Pereira, J. D. et al. "Why Johnny Can't Prompt". CHI, 2023; Khattab, O. et al. "DSPy: Compiling
Declarative Language Model Calls into Self-Improving Pipelines". 2023.

### Chapter 7 — Structured Output, Tools and Contracts ⚠ SW 12, SW 25.1

7.1 Schemas for Model Output · 7.2 Validation and Repair · 7.3 Designing Tools for Models · 7.4 Building MCP
Servers · 7.5 Versioning Tool Contracts · 7.6 Worked Example — Tools for Order Status and Changes

**Sources:** OWASP GenAI Security Project, *Top 10 for LLM Applications*, 2026 edition; Agentic AI
Foundation, *Model Context Protocol specification*, version 2026-07-28; Anthropic, "Writing Effective Tools
for Agents", 2025; Caelen, O. and Blete, M.-A. *Developing Apps with GPT-4 and ChatGPT*. O'Reilly, 2023;
JSON Schema, Draft 2020-12.

### Chapter 8 — Agent Runtime Design ⚠ SW 15, SW 25.1

8.1 The Agent Loop in Code · 8.2 State, Checkpoints and Resumption · 8.3 Sandboxes and Permissions · 8.4
Retries, Idempotency and Compensation · 8.5 Budgets and Termination · 8.6 Worked Example — A Runtime for the
Order Agent

**Sources:** OWASP GenAI Security Project, *Top 10 for Agentic Applications for 2026*; OpenAI, "Harness
Engineering: Leveraging Codex in an Agent-First World", 2026; Anthropic, "Building Effective Agents", 2024;
Yang, J. et al. "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering". NeurIPS, 2024.

### Chapter 9 — Quality Attributes of Model-Backed Components ⚠ SW 3, SW 25.2

9.1 Latency and Streaming Tactics · 9.2 Cost Tactics in Code · 9.3 Availability and Fallback Tactics · 9.4
Modifiability and Model Change · 9.5 Observability in Code · 9.6 Worked Example — Tactics for the Order
Assistant

**Sources:** OWASP GenAI Security Project, *Top 10 for LLM Applications*, 2026 edition; OpenTelemetry,
*Semantic Conventions for Generative AI*; Kästner, C. *Machine Learning in Production: From Models to
Products*. MIT Press, 2025; Bass, L., Lu, Q., Weber, I. and Zhu, L. *Engineering AI Systems*.
Addison-Wesley, 2025; Richards, M. and Ford, N. *Fundamentals of Software Architecture*, 2nd ed. O'Reilly,
2025; Lewis, G., Ozkaya, I. and Xu, X. "Software Architecture Challenges for ML Systems". ICSME, 2021.

### Chapter 10 — Testing and Evaluation in Code ⚠ SW 16, SW 25.2

10.1 The Test Pyramid with Models · 10.2 Testing the Deterministic Parts · 10.3 Evaluations as Tests · 10.4
Evaluations in Continuous Integration · 10.5 Flakiness, Cost and Test Data · 10.6 Worked Example — An
Evaluation Gate for Pull Requests

**Sources:** Kästner, C. *Machine Learning in Production: From Models to Products*. MIT Press, 2025; Huyen,
C. *AI Engineering*. O'Reilly, 2025; Parnin, C. et al. "Building Your Own Product Copilot: Challenges,
Opportunities, and Needs". 2023; Shankar, S. et al. "Who Validates the Validators?". UIST, 2024; Ribeiro, M.
T. et al. "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList". ACL, 2020; Breck, E. et al.
"The ML Test Score". IEEE Big Data, 2017.

## Part III — Agentic Development Methods

*How does a team work when agents write code?*

### Chapter 11 — From Assistance to Delegation ⚠ SW 25.3

11.1 Completion, Conversation and Delegation · 11.2 Choosing the Mode for the Task · 11.3 Sizing and Framing
Tasks · 11.4 Supervising an Agent · 11.5 Prototyping and Throwaway Code · 11.6 Worked Example — Choosing
Modes for a Sprint

**Sources:** Hassan, A. E. et al. "Agentic Software Engineering: Foundational Pillars and a Research
Roadmap". 2025; Thoughtworks, *Technology Radar*, April 2026; Kim, G. and Yegge, S. *Vibe Coding*. IT
Revolution, 2025; Osmani, A. *Beyond Vibe Coding*. O'Reilly, 2025; Barke, S., James, M. and Polikarpova, N.
"Grounded Copilot: How Programmers Interact with Code-Generating Models". OOPSLA, 2023; Liang, J. T., Yang,
C. and Myers, B. "A Large-Scale Survey on the Usability of AI Programming Assistants". ICSE, 2024.

### Chapter 12 — Specification-Driven Development ⚠ SW 25.4

12.1 The Specification as Source · 12.2 From Specification to Plan and Tasks · 12.3 Writing Specifications
Agents Can Use · 12.4 Keeping Specification and Code Aligned · 12.5 Limits of the Method · 12.6 Worked
Example — Specifying Click and Collect Changes

**Sources:** Piskala, D. B. "Spec-Driven Development: From Code to Contract in the Age of AI Coding
Assistants". 2026; Böckeler, B. "Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl".
martinfowler.com, 2025; GitHub, "Spec-driven development with AI: Get started with a new open source
toolkit", 2025; Thoughtworks, *Technology Radar*, April 2026.

### Chapter 13 — Context Engineering for Codebases ⚠ SW 22, SW 25.4

13.1 Repository Instructions · 13.2 Documentation Agents Can Use · 13.3 Codebase Structure and
Discoverability · 13.4 Skills, Rules and Reusable Context · 13.5 Maintaining Context Files · 13.6 Worked
Example — An AGENTS.md That Works

**Sources:** OpenSSF, *Security-Focused Guide for AI Code Assistant Instructions*, 2025; *AGENTS.md* open
format; Chatlatanagulchai, W. et al. "Agent READMEs: An Empirical Study of Context Files for Agentic
Coding". 2025; OpenAI, "Harness Engineering: Leveraging Codex in an Agent-First World", 2026; Anthropic,
"Effective Context Engineering for AI Agents", 2025; Gentle, A. *Docs Like Code*. Just Write Click, 2017.

### Chapter 14 — Verification-First Development ⚠ SW 16, SW 25.4

14.1 Tests Before Generation · 14.2 Feedback Loops for Agents · 14.3 Fitness Functions and Static Checks ·
14.4 Property-Based and Mutation Testing · 14.5 Evidence of Done · 14.6 Worked Example — Verifying a
Generated Discount Engine

**Sources:** Kim, G. and Yegge, S. *Vibe Coding*. IT Revolution, 2025; Ford, N. et al. *Building
Evolutionary Architectures*, 2nd ed. O'Reilly, 2022; Beck, K. *Test-Driven Development: By Example*.
Addison-Wesley, 2002; Farley, D. *Modern Software Engineering*. Addison-Wesley, 2022; Humble, J. and Farley,
D. *Continuous Delivery*. Addison-Wesley, 2010.

### Chapter 15 — Code Review and Ownership of Generated Code ⚠ SW 17, SSD 10

15.1 Review at Agent Speed · 15.2 What Reviewers Must Check · 15.3 Automated and AI-Assisted Review · 15.4
Security Risks of Generated Code · 15.5 Ownership and Comprehension · 15.6 Worked Example — A Review Policy
by Risk

**Sources:** Pearce, H. et al. "Asleep at the Keyboard? Assessing the Security of GitHub Copilot's Code
Contributions". IEEE S&P, 2022; Perry, N. et al. "Do Users Write More Insecure Code with AI Assistants?".
ACM CCS, 2023; Spracklen, J. et al. "We Have a Package for You! A Comprehensive Analysis of Package
Hallucinations by Code Generating LLMs". USENIX Security, 2025; Osmani, A. *Beyond Vibe Coding*. O'Reilly,
2025; Winters, T., Manshreck, T. and Wright, H. *Software Engineering at Google*. O'Reilly, 2020; Sadowski,
C. et al. "Modern Code Review: A Case Study at Google". ICSE-SEIP, 2018; Bacchelli, A. and Bird, C.
"Expectations, Outcomes, and Challenges of Modern Code Review". ICSE, 2013; Bainbridge, L. "Ironies of
Automation". Automatica, 1983.

## Part IV — Guarding the Architecture

*How does the architecture survive code written at speed?*

### Chapter 16 — Architecture Work with Agents ⚠ SW 22, SW 25.5

16.1 Exploring Options with Agents · 16.2 Decision Records and Agents · 16.3 Diagrams and Documentation ·
16.4 Architecture Reviews with AI · 16.5 Decisions That Stay Human · 16.6 Worked Example — Deciding the
Pricing Cache

**Sources:** Lu, Q., Zhu, L., Whittle, J. and Xu, X. *Responsible AI* (pattern catalogue). Addison-Wesley,
2023; Richards, M. and Ford, N. *Fundamentals of Software Architecture*, 2nd ed. O'Reilly, 2025; Nygard, M.
"Documenting Architecture Decisions", 2011, and MADR 4.0.0.

### Chapter 17 — Guarding the Architecture Against Generated Code ⚠ SW 6, SW 25.5

17.1 How Generated Code Erodes Architecture · 17.2 Executable Dependency Rules · 17.3 Duplication, Dead Code
and Debt · 17.4 Architecture Checks in the Pipeline · 17.5 Guiding Agents Toward the Design · 17.6 Worked
Example — Stopping Erosion in the Checkout

**Sources:** Martin, R. C. *Clean Architecture*. Prentice Hall, 2017; Ford, N. et al. *Building Evolutionary
Architectures*, 2nd ed. O'Reilly, 2022; Fowler, M. *Refactoring*, 2nd ed. Addison-Wesley, 2018; Sculley, D.
et al. "Hidden Technical Debt in Machine Learning Systems". NeurIPS, 2015.

### Chapter 18 — Modernizing Legacy Systems with Agents ⚠ SW 23

18.1 Understanding Legacy Code with Agents · 18.2 Characterization Tests and Safety Nets · 18.3 Batch
Migrations · 18.4 Incremental Replacement · 18.5 Economics and Limits · 18.6 Worked Example — Migrating the
Pricing Module

**Sources:** Feathers, M. *Working Effectively with Legacy Code*. Prentice Hall, 2004; Fowler, M.
*Refactoring*, 2nd ed. Addison-Wesley, 2018; Newman, S. *Monolith to Microservices*. O'Reilly, 2019.

### Chapter 19 — The Developer Platform for Agents ⚠ SSD 10

19.1 Agent Environments and Sandboxes · 19.2 Credentials and Permissions for Coding Agents · 19.3 Tools and
Internal Knowledge · 19.4 Supply Chain Controls for Agents · 19.5 Observability and Cost of Coding Agents ·
19.6 Worked Example — A Platform for Forty Repositories

**Sources:** Spracklen, J. et al. "We Have a Package for You! A Comprehensive Analysis of Package
Hallucinations by Code Generating LLMs". USENIX Security, 2025; OpenSSF, *Security-Focused Guide for AI Code
Assistant Instructions*, 2025; NIST, *SSDF Community Profile for Generative AI*, SP 800-218A, 2024; OWASP
GenAI Security Project, *Top 10 for Agentic Applications for 2026*; Agentic AI Foundation, *Model Context
Protocol specification*, version 2026-07-28; OpenAI, "Harness Engineering: Leveraging Codex in an
Agent-First World", 2026; Humble, J. and Farley, D. *Continuous Delivery*. Addison-Wesley, 2010; Salatino,
M. *Platform Engineering on Kubernetes*. Manning, 2024.

## Part V — Teams, Measurement and Evolution

*How do teams adopt this and know it is working?*

### Chapter 20 — Multi-Agent Development Workflows ⚠ SW 24, SW 25.3

20.1 Running Agents in Parallel · 20.2 Specialized Agent Roles · 20.3 Branches, Merges and Integration ·
20.4 Background and Scheduled Agents · 20.5 Practical Limits · 20.6 Worked Example — A Parallel Dependency
Upgrade

**Sources:** Hassan, A. E. et al. "Agentic Software Engineering: Foundational Pillars and a Research
Roadmap". 2025; Kim, G. and Yegge, S. *Vibe Coding*. IT Revolution, 2025; Skelton, M. and Pais, M. *Team
Topologies*, 2nd ed. IT Revolution, 2025; Conway, M. "How Do Committees Invent?". Datamation, 1968; Nahar,
N. et al. "Collaboration Challenges in Building ML-Enabled Systems". ICSE, 2022.

### Chapter 21 — Measuring Impact and Economics ⚠ SW 24, SSD 23

21.1 What to Measure and Why · 21.2 Delivery and Quality Metrics · 21.3 Developer Experience · 21.4 Cost per
Change · 21.5 Misuse of Metrics · 21.6 Worked Example — A Dashboard for Five Teams

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; DORA,
*Accelerate State of DevOps Report*, 2024; Becker, J. et al. "Measuring the Impact of Early-2025 AI on
Experienced Open-Source Developer Productivity". METR, 2025; METR, "We Are Changing Our Developer
Productivity Experiment Design", February 2026; Ziegler, A. et al. "Measuring GitHub Copilot's Impact on
Productivity". Communications of the ACM, 2024; Forsgren, N. et al. "The SPACE of Developer Productivity".
ACM Queue, 2021; Noda, A., Storey, M.-A., Forsgren, N. and Greiler, M. "DevEx: What Actually Drives
Productivity". ACM Queue, 2023; Forsgren, N., Humble, J. and Kim, G. *Accelerate*. IT Revolution, 2018.

### Chapter 22 — Teams, Skills and Careers ⚠ SW 24

22.1 Team Structures and Cognitive Load · 22.2 Skills Engineers Need · 22.3 Junior Engineers and Learning ·
22.4 Skill Loss and Overreliance · 22.5 Hiring and Career Paths · 22.6 Worked Example — Growing Engineers in
the Checkout Teams

**Sources:** Cui, Z. K. et al. "The Effects of Generative AI on High-Skilled Work: Evidence from Three Field
Experiments with Software Developers". Management Science; Winters, T., Manshreck, T. and Wright, H.
*Software Engineering at Google*. O'Reilly, 2020; Skelton, M. and Pais, M. *Team Topologies*, 2nd ed. IT
Revolution, 2025; Hunt, A. and Thomas, D. *The Pragmatic Programmer*. Addison-Wesley; Brooks, F. *The
Mythical Man-Month* (with "No Silver Bullet"). Addison-Wesley, 1995; Bainbridge, L. "Ironies of Automation".
Automatica, 1983; Nahar, N. et al. "Collaboration Challenges in Building ML-Enabled Systems". ICSE, 2022;
Dell'Acqua, F. et al. "Navigating the Jagged Technological Frontier". Harvard Business School working paper,
2023.

### Chapter 23 — Adopting and Evolving the Practice ⚠ SW 23, SW 25

23.1 Adoption Stages · 23.2 Pilots and Communities · 23.3 Policies and Guardrails That Evolve · 23.4
Managing Tool and Model Change · 23.5 Emerging Directions · 23.6 Worked Example — A Twelve-Month Adoption
Plan

**Sources:** DORA, *State of AI-assisted Software Development* and *AI Capabilities Model*, 2025; DORA,
*Impact of Generative AI in Software Development*, 2025; Thoughtworks, *Technology Radar*, April 2026; Kwa,
T. et al. "Measuring AI Ability to Complete Long Tasks". METR, 2025; Stack Overflow, *Developer Survey
2025*.

## Back matter and appendices

- Conclusions
- Appendix A — Worked AI Engineering Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: specification, repository instructions, tool contract, evaluation set,
  review record
- Appendix C — Reference Models and Viewpoints
- Appendix D — AI Engineering Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
