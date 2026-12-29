---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch15-code-review-and-ownership-of-generated-code.qmd
language: en
target_seconds: 90
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 15, 15. Code Review and Ownership of Generated Code

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Divide changes by risk and spend human attention where judgement is needed.

Code review and ownership of generated code. Changes are divided by risk, so human attention goes
where judgment is needed.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch15-landscape-light.svg`)
- card: ch15
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: machines check what they can
first, and a change merges when someone who did not write it can explain it. In short, with
generated code, the reviewer may be the first person who looks at it. The key ideas: the queue is
shortened at the entrance, the best question is whether this is the right thing, and an invented
package name is always plausible. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 15.6); the answer in Section 15.6
- screen: *Which policy rules existed but were not enforced? @rules | Answer: the size limit and new
  package review @size | More questions in the chapter review @more

A question from the chapter review: which rules of the policy existed and were not enforced? Think
about it. The size limit, still only a warning, and the review of new packages. A suggested package
had been registered by an attacker and sent session data abroad. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 15.6) and Study this chapter
- screen: Worked example: a review policy by risk @example | Practice: flashcards, quiz, mind map,
  infographic @practice | *Study this chapter @study

To see it applied, the worked example classes each change by folder, kind and reach, and lets only a
second person lower it. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
