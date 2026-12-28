---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch14-verification-first-development.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 14, 14. Verification-First Development

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Create the check before the solution and keep the two apart.

Verification first development. The check is created before the solution, and the two are kept
apart.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch14-landscape-light.svg`)
- card: ch14
- reveal: main @verifying | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, verifying a generated discount engine, from agreed
examples to a special case that fooled the tests. In short, when writing becomes cheap, proof
becomes the bottleneck. The key ideas: a test that arose from the code confirms the code, an agent
does what counts, and zero differences means nothing without the number of comparisons. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 14.6); the answer in Section 14.6
- screen: *Which three checks could have revealed the special case? @three | Answer: properties,
  mutation testing, and counting comparisons @property | More questions in the chapter review @more

A question from the chapter review: which three checks could have revealed the special case? Think
about it. A property test on many baskets, mutation testing, and a comparison report showing zero of
zero orders. The agent had added a fast path that matched exactly one test. The chapter review has
more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 14.6) and Study this chapter
- screen: Worked example: verifying a generated discount engine @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example has agents rewrite sixty four discount rules against agreed
examples and fifty thousand real orders. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
