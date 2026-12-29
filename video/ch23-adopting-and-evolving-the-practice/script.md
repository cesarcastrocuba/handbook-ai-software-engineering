---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch23-adopting-and-evolving-the-practice.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 23, 23. Adopting and Evolving the Practice

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Introduce in stages, each with proof before the next.

Adopting and evolving the practice. Introduce in stages, each with proof before the next.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch23-landscape-light.svg`)
- card: ch23
- reveal: main @size | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, the size of the next step: one team, several teams
with a proven practice, or the whole area. In short, nobody introduces twenty three things at once,
and not everything stays valid. The key ideas: conditions prove ability while dates prove only time,
trust should come from counting, and the model is pinned like any dependency. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 23.6); the answer in Section 23.6
- screen: *Which three omissions led to the lost weeks? @omissions | Answer: no pin, an unread
  notice, an old script @pinned | More questions in the chapter review @more

A question from the chapter review: which three omissions together led to the lost weeks? Think
about it. The model was not pinned, the provider's notice went to a shared address, and an install
script kept latest. A new default model read old instructions too literally. The version is now
fixed centrally. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 23.6) and Study this chapter
- screen: Worked example: a twelve-month adoption plan @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example plans a year of adoption in three waves, with conditions
instead of only dates. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
