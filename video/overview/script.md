---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: overview
language: en
target_seconds: 120
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: overview

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned.

## 1. Title

- layout: title
- visual: "AI Software Engineering Handbook" and the catalog summary, in the book's theme
- source: Introduction, Purpose (second paragraph)

Producing text and code has become cheap. Saying what is intended, proving that a result is right,
and answering for it have not.

## 2. Purpose

- layout: statement
- visual: two halves meet in one repository: models inside the product, agents beside the engineers
- source: Introduction, Purpose
- screen: Models inside the product @inside | Agents beside the engineers @beside | One repository,
  one person @repository

Models have entered software from two sides: inside the product, as components that write and
decide, and beside the engineers, as agents that write code. They meet in the same repository, so
this handbook treats them together.

## 3. Three books, three questions

- layout: diagram
- visual: three columns, enterprise governance, systems architecture, software engineering, each
  with its question and time horizon; this book's column is highlighted
- source: Introduction, AI Software Engineering and the Three Trilogies (The three books of the AI
  trilogy table)
- shape: columns
- screen: Enterprise governance: where, under which rules @enterprise | Systems architecture: one
  useful, safe system @system | *Software engineering: building with models and agents @software

It is the third book of a trilogy that descends from the enterprise to the code. The enterprise book
sets direction and rules, and the systems book designs one system. This one builds software with
models and coding agents, over hours and iterations.

## 4. What it covers

- layout: list
- visual: the five parts of the book, each lighting up as it is named
- source: Introduction, Structure of the Handbook (Parts of the handbook table)
- screen: Foundations @foundations | Designing software with a model inside @designing | Development
  with agents @development | Guarding the architecture @guarding | Teams, measurement and evolution
  @teams

Five parts. Foundations: what changed, what is known, and what we stand for. Designing software
with a model inside. Development with agents that can still be trusted. Guarding the architecture
at the new speed. Then teams, measurement and evolution.

## 5. Every chapter, the same anatomy

- layout: diagram
- visual: a decision table becomes a worked example with a failure, a review checklist and review
  questions
- source: Introduction, Structure of the Handbook (chapter anatomy)
- shape: flow
- screen: Decision and tradeoffs @decision | Worked example and a failure @worked | Review checklist
  @checklist | Review questions @questions
- caption: Each review question names the section that answers it.

Every chapter has the same anatomy: a decision table with its tradeoffs, a worked example with a
failure, a review checklist, and review questions, each naming the section that answers it.

## 6. One running example

- layout: diagram
- visual: the retailer's checkout: five teams, forty repositories, the order assistant, coding
  agents
- source: Introduction, Reference Scenario
- shape: boxes
- screen: 320 engineers @engineers | Checkout: 5 teams, 40 repositories @checkout | The order
  assistant @assistant | Coding agents, no common rules @agents
- caption: Most rules in the book were derived from a failure.

Examples share one retailer with three hundred twenty engineers. Its checkout, five teams and forty
repositories, is the center. The order assistant has a model inside, and coding agents are in use,
at first with no common idea of what is allowed.

## 7. Who it is for

- layout: list
- visual: reader profiles appear as tags
- source: Introduction, Audience and Prerequisites
- screen: Software architects @architects | Engineers and technical leads @engineers | Engineering
  managers @managers | Platform and security engineers @platform

It is written for software architects, engineers and technical leads. Engineering managers use it
to shape teams and measures, and platform and security engineers to find environments, permissions
and supply chains.

## 8. Close

- layout: closing
- visual: the handbook's web address and its two sibling books
- source: `book.yaml` (licence, repository); Introduction (the three trilogies)
- screen: Enterprise AI Governance Handbook @Governance | AI Systems Architecture Handbook @Systems

The handbook is free to read online, with two siblings: the Enterprise Governance and the Systems
Architecture Handbooks. This voice was generated with artificial intelligence from my own.
