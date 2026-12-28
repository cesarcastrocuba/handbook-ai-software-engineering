---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch18-modernizing-legacy-systems-with-agents.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 18, 18. Modernizing Legacy Systems with Agents

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Regain the knowledge first, then stretch a net of recorded behaviour, then replace in
  small steps that can be taken back.

Modernizing legacy systems with agents. Regain the knowledge, stretch a net of recorded behavior,
then replace in small steps.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch18-landscape-light.svg`)
- card: ch18
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from understanding legacy
code with agents to migrating the pricing module. In short, every company has a module that earns
the money and nobody touches. The key ideas: the old behavior is the specification, errors included,
code that runs once a year looks dead for the rest, and modernization pays only when the old is
switched off.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 18.6); the answer in Section 18.6
- screen: *What would have revealed the yearly campaign in time? @campaign | Answer: asking the
  business about unexplained branches @branch | More questions in the chapter review @more

A question from the chapter review: what would have revealed the once a year campaign in time? Think
about it. Asking the business about each unexplained branch, instead of an appendix nobody read. A
limit used one day a year was dropped, and a dealer bought forty espresso machines below cost. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 18.6) and Study this chapter
- screen: Worked example: migrating the pricing module @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example extracts four hundred twelve rules, records real requests, and
replaces the module in eight slices. Then practice the chapter with its flashcards, quiz, mind map
and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
