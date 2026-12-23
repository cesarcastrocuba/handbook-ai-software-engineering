# Editorial brief — *AI Software Engineering Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 1 |
| Version | 0.1 |
| Date | 2026-12-23 |
| Repository | `handbook-ai-software-engineering` |
| Catalog slug | `ai-software-engineering-handbook` |
| Cross-book key | `AIE` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner chose the titles of the AI trilogy and created its three repositories on 2026-12-23, and asked for
the books to be written. Merging the pull request that adds this brief and its outline approves both (Gates
1 and 2). It approves no chapter text.

## 2. Purpose

This is the third book of an AI trilogy that follows the architecture and security trilogies. Its subtitle
is *Building with Models and Coding Agents*. Chapter 25 of the *Software Architecture Handbook* gives AI one
chapter with two halves: software that contains models, and software written with their help. Each half has
become a discipline. This book covers both, at the level of the component, the repository and the team,
because the same engineers now do both and the same architecture has to survive them.

The *Enterprise AI Governance Handbook* (key `AIG`) sets the policy and the platform. The *AI Systems
Architecture Handbook* (key `AIS`) designs the system around the component. This book writes, tests, reviews
and maintains the code.

The trilogy has one book per level: enterprise, solution and software. This one works at the software level,
beside the *Software Architecture Handbook*. The level orders the trilogy; it is not part of the title.

## 3. Reader and reader promise

**Primary readers:**

- software architects, staff engineers and technical leads;
- software engineers who build model-backed features;
- engineers and teams who work with coding agents;
- engineering managers and platform teams;
- security engineers who review generated code.

Readers know the basics of software delivery and have used an AI assistant. No machine learning background,
vendor, cloud provider or industry is assumed.

**After reading, the reader can:**

1. explain how models and coding agents behave and what the evidence supports;
2. design model-backed components with clear boundaries, contracts and tests;
3. treat prompts, context and tools as software artifacts;
4. choose between assistance, delegation and specification-driven work;
5. review generated code and guard the architecture against erosion;
6. equip, measure and develop teams that work with agents.

**Reader promise.** *This book teaches how to build dependable software with models inside it and coding
agents beside it.*

## 4. Scope

**In scope:**

- Foundations: AI Software Engineering Foundations, How Models and Coding Agents Behave, What the Evidence
  Says, Principles and an Engineering AI Stance;
- Designing Model-Backed Software: Model-Backed Components and Boundaries, Prompts and Context as Software
  Artifacts, Structured Output, Tools and Contracts, Agent Runtime Design, Quality Attributes of
  Model-Backed Components, Testing and Evaluation in Code;
- Agentic Development Methods: From Assistance to Delegation, Specification-Driven Development, Context
  Engineering for Codebases, Verification-First Development, Code Review and Ownership of Generated Code;
- Guarding the Architecture: Architecture Work with Agents, Guarding the Architecture Against Generated
  Code, Modernizing Legacy Systems with Agents, The Developer Platform for Agents;
- Teams, Measurement and Evolution: Multi-Agent Development Workflows, Measuring Impact and Economics,
  Teams, Skills and Careers, Adopting and Evolving the Practice.

**Out of scope** (linked where another book covers it):

- AI strategy, policy and regulation — *Enterprise AI Governance Handbook*;
- system-level retrieval, agent topologies, serving and operation — *AI Systems Architecture Handbook*;
- the security of AI-assisted delivery in depth — *Secure Software Delivery Handbook*, Chapter 10;
- software architecture in general — *Software Architecture Handbook*;
- tutorials for a specific assistant, editor or framework.

## 5. Editorial stance

- **Vendor-neutral.** Products, models and providers appear only as labelled examples.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, protocols and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
  Back-links from the published books arrive in their next review edition.
- **Evidence over assertion.** No invented sources, measurements or validation claims. Where studies
  disagree, the book says so and gives the limits of each.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations | 1–4 | What changes in software engineering, and what does not? |
| II — Designing Model-Backed Software | 5–10 | How is a model built into software that must be reliable? |
| III — Agentic Development Methods | 11–15 | How does a team work when agents write code? |
| IV — Guarding the Architecture | 16–19 | How does the architecture survive code written at speed? |
| V — Teams, Measurement and Evolution | 20–23 | How do teams adopt this and know it is working? |

The first edition is planned to the level of the six published books, measured on their `main` branches
on 2026-12-23.

| Measure | Range of the six books | Target for this book |
| --- | --- | --- |
| Words | 167,644 to 207,369 | 170,000 or more |
| Words per chapter | 5,500 to 14,000 | 6,500 to 8,000 |
| Figures | 122 to 147 | 125 or more |
| Tables | 175 to 307 | 190 or more, at most five columns |
| Callouts | 299 to 371 | 300 or more |
| References | 111 to 205 | 160 or more |

Each chapter has five content sections of four to five units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure from the first draft.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other two trilogies, unnamed in the books: about
150 applications, 180 stores, a web storefront and marketplaces. The AI facts already published are
inherited. EA 22.2 records 47 AI systems, 19 of them inside purchased products and 9 employee tools used
without approval; of 31 proposed use cases, 12 were funded and 6 were stopped. The knowledge assistant of
SA 19.9 and the order-support assistant of SW 25.6 are the same systems here. New facts are fixed in a
canonical table in Appendix A.

## 8. Sources

The trilogy starts from a catalogue of 246 references, with at least three for every chapter; they are
listed per chapter in [`outline.md`](outline.md). Each source is opened before it is cited, its edition is
checked, and one that cannot be confirmed is dropped. Standards behind a paywall are cited by number and
public abstract, never paraphrased as if they had been read. Quotations and figures need a rights check.

## 9. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-23 | Titles of the three AI books; the enterprise, solution and software level is a label, not part of a title | Owner's answer on the decision card in the project thread |
| 2026-12-23 | Public repositories, created by the owner; writing starts | Owner's messages in the project thread |
