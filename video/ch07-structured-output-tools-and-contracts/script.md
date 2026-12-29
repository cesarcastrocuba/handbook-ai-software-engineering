---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch07-structured-output-tools-and-contracts.qmd
language: en
target_seconds: 80
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 7, 7. Structured Output, Tools and Contracts

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Describe outputs and tools as contracts with types, meanings and versions.

Structured output, tools and contracts. Outputs and tools are contracts, with types, meanings and
versions.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch7-landscape-light.svg`)
- card: ch7
- reveal: main @tools | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, tools for order status and changes, from three
designs compared to a failure with a new state. In short, once a program reads the text, a small
deviation stops being harmless. The key ideas: a schema guarantees form, not content, silent repair
is a business decision nobody made, and a counter that falls to zero deserves attention. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 7.6); the answer in Section 7.6
- screen: *Which two signals could have shown the wrong state? @signals | Answer: a counter stuck at
  zero, and the announced new state @counter | More questions in the chapter review @more

A question from the chapter review: which two signals could have revealed the wrong state earlier?
Think about it. The unknown value counter falling to zero, and the newsletter announcing partially
shipped orders. A helper had mapped the new state to shipped. Unknown values now stay unknown and
raise an alert. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 7.6) and Study this chapter
- screen: Worked example: tools for order status and changes @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example divides seven typed tools into three classes, with keys
against double execution. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
