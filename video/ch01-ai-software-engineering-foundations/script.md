---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch01-ai-software-engineering-foundations.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 1, 1. AI Software Engineering Foundations

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Software with models needs engineering because its behaviour varies.

Artificial intelligence software engineering foundations. Software with models needs engineering
because its behavior varies.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch1-landscape-light.svg`)
- card: ch1
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: for models in the product and
agents in the process, the answer is boundaries, executable checks, small steps and a person who
answers. In short, products began to contain models, and code began to be written by them. The key
ideas: writing is cheap and reading is not, text that controls behavior is part of the program, and
only a person can answer for a change. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 1.6); the answer in Section 1.6
- screen: *Which question would have revealed the nightly contributor? @nightly | Answer: ask
  repositories about changes, not people about tools @repositories | More questions in the chapter
  review @more

A question from the chapter review: which question would have revealed the nightly contributor?
Think about it. Asking repositories about changes, not people about tools. A script ran an agent at
night that merged its own updates, and some repaired tests by changing them. Automatic contributors
now have an identity and an owner. The chapter review has more questions, each naming the section
that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 1.6) and Study this chapter
- screen: Worked example: mapping AI in five checkout teams @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example maps where five checkout teams use agents and models, in four
fields. Then practice the chapter with its flashcards, quiz, mind map and infographic, in Study this
chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
