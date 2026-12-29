---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch20-multi-agent-development-workflows.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 20, 20. Multi-Agent Development Workflows

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Parallelize what is truly independent, and keep the rest in one hand.

Multi agent development workflows. Parallelize what is truly independent, and keep the rest in one
hand.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch20-landscape-light.svg`)
- card: ch20
- reveal: main @result | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, a result to reach, the evidence, what must not
change, a boundary, a limit, and what to do if blocked. In short, twenty agents finish twenty tasks
only if the tasks are unrelated. The key ideas: examine independence before starting, forty green
parts are not a green whole, and more agents lengthen the queue when judging is the bottleneck. Six
sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 20.6); the answer in Section 20.6
- screen: *What would have prevented the duplicate parcels? @parcels | Answer: the dependency graph
  in the service catalog @graph | More questions in the chapter review @more

A question from the chapter review: which information would have prevented the duplicate parcels?
Think about it. The dependency graph in the service catalog, one query away. A shared module kept
the old library version, so messages were processed twice. Campaigns now start with that graph. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 20.6) and Study this chapter
- screen: Worked example: a parallel dependency upgrade @example | Practice: flashcards, quiz, mind
  map, infographic @practice | *Study this chapter @study

To see it applied, the worked example upgrades a library in forty repositories with nine agents in
parallel, after three by hand. Then practice the chapter with its flashcards, quiz, mind map and
infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
