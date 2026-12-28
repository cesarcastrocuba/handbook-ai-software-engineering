---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch08-agent-runtime-design.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 8, 8. Agent Runtime Design

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: The model proposes and the runtime disposes.

Agent runtime design. The model proposes, and the runtime disposes.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch8-landscape-light.svg`)
- card: ch8
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: store each step before and after
it runs, give each effect a key, and limit every loop by code. In short, the loop takes twenty
lines, and the runtime around it is the work. The key ideas: a timeout says nothing about whether
something happened, a process lasting days meets a release, and a default when reading old state
turns ignorance into a statement. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 8.6); the answer in Section 8.6
- screen: *Why did tests pass while processes went wrong? @tests | Answer: tests never resumed old
  stored states @default | More questions in the chapter review @more

A question from the chapter review: why did all tests pass although three hundred eighty processes
behaved wrongly? Think about it. Tests created and resumed states with the new code, but stored
processes used an old field name, read as false by default. Missing fields are now errors. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 8.6) and Study this chapter
- screen: Worked example: a runtime for the order agent @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example builds a runtime where every process is a versioned row and
every step an entry that is only added. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
