---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch10-testing-and-evaluation-in-code.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 10, 10. Testing and Evaluation in Code

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Test everything deterministic without a model, quickly and strictly.

Testing and evaluation in code. Everything deterministic is tested without a model, quickly and
strictly.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then When to use this chapter
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch10-landscape-light.svg`)
- card: ch10
- reveal: main @sections | panel-info @short | panel-takeaways panel-when @ideas

Here is the chapter at a glance. At its center, the sections in order, from the test pyramid with
models to an evaluation gate for pull requests. In short, a model ends the agreement that the same
input gives the same output. The key ideas: keep my code is broken apart from the model is not good
enough, small differences are usually noise, and a gate without a rule for red becomes a
negotiation.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 10.6); the answer in Section 10.6
- screen: *How likely was green after four attempts? @green | Answer: likely; repeating until green
  measures persistence @persistence | More questions in the chapter review @more

A question from the chapter review: how likely was a green result after four attempts? Think about
it. Very likely: the change made each critical case pass seven times in ten, so all three passed
about one run in three. Repeating until green measures persistence. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 10.6) and Study this chapter
- screen: Worked example: an evaluation gate for pull requests @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example runs a hundred twenty cases on every pull request, where
critical cases block one by one. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
