---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch17-guarding-the-architecture-against-generated-code.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 17, 17. Guarding the Architecture Against Generated Code

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Turn the few rules that matter into executable checks with messages that show the right
  way.

Guarding the architecture against generated code. The few rules that matter become executable
checks, with messages that show the right way.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch17-landscape-light.svg`)
- card: ch17
- reveal: main @violations | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the violations of seven rules at the start, and how
templates made the correct way shorter. In short, no architecture is destroyed by one change; it is
worn down. The key ideas: agents imitate what they find, a rule without an alternative invites going
around it, and zero violations can hide skilled avoidance. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 17.6); the answer in Section 17.6
- screen: *Why did the rule cause what it should prevent? @rule | Answer: no alternative, so agents
  copied the code @copied | More questions in the chapter review @more

A question from the chapter review: why did the rule cause what it was meant to prevent? Think about
it. It forbade importing pricing and offered no alternative, so agents copied the rounding class
nine times. When tax rounding changed, the copies stayed old. The message now names a shared module.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 17.6) and Study this chapter
- screen: Worked example: stopping erosion in the checkout @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example introduces seven rules with messages, and agents remove a
hundred forty three violations in small changes. Then practice the chapter with its flashcards,
quiz, mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
