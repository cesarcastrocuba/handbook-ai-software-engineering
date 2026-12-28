---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch12-specification-driven-development.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 12, 12. Specification-Driven Development

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Write down behaviour, limits and examples before the code, in a length that people really
  read.

Specification driven development. Behavior, limits and examples come before the code, in a length
people really read.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch12-landscape-light.svg`)
- card: ch12
- reveal: main @rule | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, a rule with its example, what is not included, a
quality target, and an open question with an owner. In short, a specification is now an input that a
tireless reader follows literally. The key ideas: examples are the most precise part, what the text
leaves out is decided by whoever builds it, and nobody hears what is missing. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 12.6); the answer in Section 12.6
- screen: *How could the regional holiday gap have been found? @gap | Answer: ask what is missing,
  and list assumptions @assumptions | More questions in the chapter review @more

A question from the chapter review: how could the gap on regional holidays have been found? Think
about it. By asking an agent what the draft was missing, and by listing its assumptions in the pull
request. It had assumed regular hours, and customers met closed stores. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 12.6) and Study this chapter
- screen: Worked example: specifying click and collect changes @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example specifies same day click and collect in twenty two rules,
three example tables, and nine open questions. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
