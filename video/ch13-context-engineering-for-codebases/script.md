---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch13-context-engineering-for-codebases.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 13, 13. Context Engineering for Codebases

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Write down what cannot be learned from the code and what differs from custom.

Context engineering for codebases. Write down what cannot be learned from the code and what differs
from custom.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch13-landscape-light.svg`)
- card: ch13
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: an instruction file under a
hundred lines, rules turned into checks, and temporary rules with a date. In short, every morning a
new colleague joins who knows every language and nothing about you. The key ideas: agents imitate
what surrounds them, and a true sentence without an end becomes a false one that is obeyed. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 13.6); the answer in Section 13.6
- screen: *Which two measures would have prevented the return? @measures | Answer: a date on
  temporary rules, and a check on the file @date | More questions in the chapter review @more

A question from the chapter review: which two measures would have prevented the return to the old
client? Think about it. A date and condition on the temporary line, and a pipeline check for things
the file names. Agents obeyed an outdated rule and moved code back to the old payment client. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 13.6) and Study this chapter
- screen: Worked example: an agents.md that works @example | Practice: flashcards, quiz, mind map,
  infographic @practice | *Study this chapter @study

To see it applied, the worked example shrinks an instruction file of eleven hundred lines to seventy
four, turning past mistakes into checks. Then practice the chapter with its flashcards, quiz, mind
map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
