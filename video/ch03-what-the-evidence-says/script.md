---
book: ai-software-engineering-handbook
book_commit: 85b58513aca8be8edf38adfe2aadecf00d891d33
subject:
  kind: chapter
  source: manuscript/chapters/ch03-what-the-evidence-says.qmd
language: en
target_seconds: 85
voice: owner-clone
status: approved
---

# AI Software Engineering Handbook: chapter 3, 3. What the Evidence Says

Each scene has a layout, what is shown, the book passage it is based on (`source`), and the spoken
text. Only the spoken text is narrated and captioned. The `card` scene shows the chapter's reference
card and reveals its parts (`reveal`) as the narration names them. Building it needs the `card`
layout of MediaForge and the edition's site (`book-html.zip`) unpacked into `_site/`.

## 1. Title

- layout: title
- visual: the book's name, the chapter heading and the card's subtitle
- source: the chapter card's header and the first Key Takeaway
- caption: The effect of AI on development is real, uneven and smaller for the whole than for the
  single step.

What the evidence says. The effect on development is real, uneven, and smaller for the whole than
for the single step.

## 2. The chapter at a glance

- layout: card
- visual: the chapter's reference card, revealed part by part while the camera moves in on each: the
  main block, What it is, Key takeaways, then the section chips
- source: the chapter's reference card (edition 1.9.0,
  `handbook-render/cards/web/ch3-landscape-light.svg`)
- card: ch3
- reveal: main @weight | panel-info @short | panel-takeaways @ideas | panel-when sections @sections

Here is the chapter at a glance. At its center, how much weight a study gets: a basis for the
decision, a hypothesis for your own experiment, or background only. In short, contradictory
headlines are useless without the rest of the story. The key ideas: people feel faster than they
are, a gain in writing disappears in queues, and these tools amplify what an organization already
does well or badly. Six sections cover it.

## 3. A question and its answer

- layout: list
- visual: one review question, its answer from the chapter, and a pointer to the other review
  questions
- source: Chapter Review, Review Questions (question 5, Section 3.6); the answer in Section 3.6
- screen: *How could a correct report lead to a wrong decision? @correct | Answer: a welcome number
  was misread @appendix | More questions in the chapter review @more

A question from the chapter review: how could a correct report lead to a wrong decision? Think about
it. Its appendix listed forty percent more merged pull requests, only because work was split
smaller, and seven positions were cut. A number that can be misunderstood will be, if it is welcome.
The chapter review has more questions, each naming the section that answers it.

## 4. See it, then practice it

- layout: list
- visual: the worked example in one line, then the chapter's study page: flashcards, quiz, mind
  map and infographic
- source: the worked example (Section 3.6) and Study this chapter
- screen: Worked example: an internal experiment on pull requests @example | Practice: flashcards,
  quiz, mind map, infographic @practice | *Study this chapter @study

To see it applied, the worked example runs an internal experiment where a coin decides which tasks
get an agent. Then practice the chapter with its flashcards, quiz, mind map and infographic, in
Study this chapter.

## 5. Closing

- layout: closing
- visual: the book's name and address
- source: the chapter

The full chapter, with its tables and its sources, is in the Artificial Intelligence Software
Engineering Handbook.
