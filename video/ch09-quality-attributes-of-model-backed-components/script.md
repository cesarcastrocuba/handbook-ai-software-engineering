---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch09-quality-attributes-of-model-backed-components.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 9, 9. Quality Attributes of Model-Backed Components

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: State each quality as a number with a scenario, choose few tactics and measure their
  effect.

Quality attributes of model backed components. Each quality is a number with a scenario, met by a
few tactics whose effect is measured.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch9-landscape-light.svg`)
- card: ch9
- reveal: main @tactic | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the first tactic against long waits: shorten the
output, load in parallel, or use a smaller model for the step. In short, a component with a model
can be correct and still useless. The key ideas: the shortest way to speed is less output, compare
cost per solved concern, and repeated attempts in several layers multiply. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 9.6); the answer in Section 9.6
- screen: *Which three changes would have shortened the outage? @changes | Answer: one retry layer,
  slowness as error, separate quotas @layer | More questions in the chapter review @more

A question from the chapter review: which three changes would have shortened the disturbance? Think
about it. One layer of repeated attempts instead of three, a breaker that counts slowness as an
error, and a separate quota per function. One question had become twenty seven calls. The chapter
review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 9.6) and Study this chapter
- screen: Worked example: tactics for the order assistant @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example prepares the order assistant for three times the load, with
one number and a few tactics per quality. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
