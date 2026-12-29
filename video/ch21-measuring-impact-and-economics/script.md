---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch21-measuring-impact-and-economics.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 21, 21. Measuring Impact and Economics

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Begin with the question to be decided and not with the data that are available.

Measuring impact and economics. Measurement begins with the question to be decided, not with the
data at hand.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch21-landscape-light.svg`)
- card: ch21
- reveal: main @dashboard | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, a dashboard for five teams, from its constraints to
a failure when a figure became a target. In short, writing code is faster, and whether the company
is faster depends on much more. The key ideas: every figure needs a counterpart that would betray
cheating, people's time is most of the bill, and a figure that becomes a target measures obedience.
Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 21.6); the answer in Section 21.6
- screen: *Where would the agreement have prevented the damage? @agreement | Answer: it forbids
  evaluating people @ranking | More questions in the chapter review @more

A question from the chapter review: at which point would the agreement have prevented the damage?
Think about it. Before the ranking of runs per person: it forbade evaluations by person. Runs rose
two hundred ten percent, merged changes only three. Such evaluations are now technically disabled.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 21.6) and Study this chapter
- screen: Worked example: a dashboard for five teams @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example builds one page per team and quarter, each figure with its
counterpart. Then practice the chapter with its flashcards, quiz, mind map and infographic, in Study
this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
