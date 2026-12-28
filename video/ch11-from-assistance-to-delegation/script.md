---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch11-from-assistance-to-delegation.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 11, 11. From Assistance to Delegation

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Choose the mode by the cost of checking and the damage of an error, not by the size of
  the task.

From assistance to delegation. The mode depends on the cost of checking and the damage of an error,
not the size of the task.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch11-landscape-light.svg`)
- card: ch11
- reveal: main @modes | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the modes chosen for one sprint: delegation,
conversation, by hand, or back to the product owner. In short, the same tool can write a function
name or run a migration overnight. The key ideas: cheap checking matters more than size, delegation
moves work to the beginning and the end, and attention for checking is the scarce resource. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 11.6); the answer in Section 11.6
- screen: *Where could the renaming have been stopped? @renaming | Answer: planning, the agent's
  summary, and review @planning | More questions in the chapter review @more

A question from the chapter review: at which three points could the renaming have been stopped?
Think about it. At planning, by asking who else reads the field; in the agent's summary, which
warned in its fourth sentence; and in review, where only two sentences were read. The chapter review
has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 11.6) and Study this chapter
- screen: Worked example: choosing modes for a sprint @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example decides by show of hands which of twenty three tasks to
delegate, discuss, or do by hand. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
