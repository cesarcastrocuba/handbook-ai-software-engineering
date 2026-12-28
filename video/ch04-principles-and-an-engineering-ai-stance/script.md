---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch04-principles-and-an-engineering-ai-stance.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 4, 4. Principles and an Engineering AI Stance

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: A stance is short, decides real cases and names the person who answers.

Principles and an engineering artificial intelligence stance. A stance is short, decides real cases,
and names the person who answers.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch4-landscape-light.svg`)
- card: ch4
- reveal: main @sentence | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, each sentence of the stance and how it is supported,
from approved tools to who writes payment code. In short, in a team of eight, silence means eight
policies are in force. The key ideas: whoever starts an agent answers for it, and a check tied to a
place goes blind when code moves. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 4.6); the answer in Section 4.6
- screen: *Why did a correct check fail to protect refunds? @check | Answer: it guarded a folder,
  not the meaning @folder | More questions in the chapter review @more

A question from the chapter review: why did a correct check fail to protect the calculation of
refunds? Think about it. It guarded a folder, and the money code moved to a shared library, where an
agent changed it. Now code that calculates money needs the payment team, in any folder. The chapter
review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 4.6) and Study this chapter
- screen: Worked example: the retailer's engineering AI stance @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example writes a stance for all engineers in eight sentences, each
with a reason and an example. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
