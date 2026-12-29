---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch16-architecture-work-with-agents.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 16, 16. Architecture Work with Agents

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Use agents to widen the choice, to argue against you and to keep documents true.

Architecture work with agents. Agents widen the choice, argue against you, and keep documents true.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch16-landscape-light.svg`)
- card: ch16
- reveal: main @options | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how thoroughly options are examined: half a page,
scenarios with a small trial, or a trial with real load. In short, three neatly compared options in
a minute are faster, but not yet a better decision. The key ideas: a question that contains its
solution gets confirmed, a measured and an invented number look the same, and not measured is a
useful sentence. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 16.6); the answer in Section 16.6
- screen: *Where could the invented number have been noticed? @invented | Answer: the draft, the
  signature, the database change @draft | More questions in the chapter review @more

A question from the chapter review: where could the invented number have been noticed? Think about
it. In the draft, at signing, and in the pull request that shrank the database. A hit rate of ninety
seven percent came from a vague note, and the real rate was eighty one. Every number now bears its
origin. The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 16.6) and Study this chapter
- screen: Worked example: deciding the pricing cache @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example decides, before the summer sale, on one shared memory layer
for prices, recorded on one page. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
