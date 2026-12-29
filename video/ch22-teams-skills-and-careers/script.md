---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch22-teams-skills-and-careers.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 22, 22. Teams, Skills and Careers

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: Size teams according to what they can understand, not what they can generate.

Teams, skills and careers. Teams are sized by what they can understand, not by what they can
generate.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch22-landscape-light.svg`)
- card: ch22
- reveal: main @takeaway | panel-info @short | panel-takeaways @ideas | panel-when sections
  @sections

Here is the chapter at a glance. At its center, the key takeaway: practice the skills needed when
the agent fails, and invest in beginners. In short, it becomes visible who has mastered the
profession on a night on call. The key ideas: judging limits the benefit of every other skill, good
code no longer proves understanding, and what is rarely needed must be practiced. Six sections cover
it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 22.6); the answer in Section 22.6
- screen: *What saved the ten thousand orders? @saved | Answer: knowing he did not understand @queue
  | More questions in the chapter review @more

A question from the chapter review: what saved the ten thousand orders? Think about it. The engineer
on call did not clear the queue, because he knew he did not understand it. A newcomer spotted the
queue limit in the configuration. Modules now go live only when two people can explain them. The
chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 22.6) and Study this chapter
- screen: Worked example: growing engineers in the checkout teams @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example agrees four habits, including two hours of practice a month
and two people who can explain each module. Then practice the chapter with its flashcards, quiz,
mind map and infographic, in Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
