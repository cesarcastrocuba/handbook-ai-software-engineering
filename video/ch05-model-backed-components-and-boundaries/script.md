---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch05-model-backed-components-and-boundaries.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 5, 5. Model-Backed Components and Boundaries

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Treat the model like any unreliable external service, with one addition: it can answer
  punctually, politely and wrongly.

Model backed components and boundaries. A model is an unreliable external service that can answer on
time, politely and wrongly.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch5-landscape-light.svg`)
- card: ch5
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from the model as an
unreliable dependency to a port for the order assistant. In short, the first version takes an
afternoon, and later nobody can change it. The key ideas: the most dangerous failure looks like a
success, the model formulates while code decides, and a small core with a thick shell can be tested
and replaced.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 5.6); the answer in Section 5.6
- screen: *Why did monitoring improve while answers were cut off? @monitoring | Answer: the reason
  for ending was thrown away @reason | More questions in the chapter review @more

A question from the chapter review: why did monitoring show an improvement while answers were being
cut off? Think about it. The adapter dropped the supplier's reason for ending, so answers cut at the
length limit counted as answered. Unknown reasons are now failures, and reviews ask what outside
information is thrown away. The chapter review has more questions, each naming the section that
answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 5.6) and Study this chapter
- screen: Worked example: a port for the order assistant @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example puts the order assistant behind a port with one operation and
four outcomes, so models can change. Then practice the chapter with its flashcards, quiz, mind map
and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
