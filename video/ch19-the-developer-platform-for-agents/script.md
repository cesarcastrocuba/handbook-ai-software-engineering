---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch19-the-developer-platform-for-agents.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 19, 19. The Developer Platform for Agents

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Give every run a fresh, isolated environment, credentials of its own that are narrow and
  short-lived, and a known way out to the network.

The developer platform for agents. Every run gets a fresh, isolated environment, short lived narrow
credentials, and a known way out.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch19-landscape-light.svg`)
- card: ch19
- reveal: main @checklist | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the review checklist: fresh environments, limited
networks, agents with their own identity, and a tested stop for all runs. In short, a coding agent
often works with the computer and rights of whoever started it. The key ideas: whatever an agent may
do it will do, secrets it never sees cannot leak, and a fallback is a second way in. Six sections
cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 19.6); the answer in Section 19.6
- screen: *Which decisions limited the damage, and which caused it? @decisions | Answer: a fallback
  caused it; short lived tokens limited it @fallback | More questions in the chapter review @more

A question from the chapter review: which decisions limited the damage, and which caused it? Think
about it. A fallback to the public package register caused it. Short lived tokens, no permanent
secrets, the network list, and the stop for all runs limited it. The chapter review has more
questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 19.6) and Study this chapter
- screen: Worked example: a platform for forty repositories @example | Practice: flashcards, quiz,
  mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example moves forty repositories onto one platform with a credential
broker, an image per type, and a network list. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
