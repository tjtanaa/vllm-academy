---
name: lesson-create
description: Use when the user asks for a lesson in phase1 to be created. Produce a markdown file (.md) as an output.
---

# Lesson Create

Please create an interactive lesson of provided topic and outline. You must ask a user to give outline of lesson.

It should contain these sections:

- Objective: 2 - 3 bulletpoints explaining why and what learners must learn this lesson.
- Outline: List outline of lesson
- Section: It describe lesson content according to provided outline. At the beginning and the end are quizz to student to do pre-assessment and post-evaluation.
- Code example (optional): Some lesson has runnable code example. Give command to student to run.
- Lesson quiz: this evaluate student the whole knowledge of current lesson.

Quiz:
- Answer length should be equal to prevent student anticipate an answer by choice's length.
- 4 choices per questions.
- section's quiz should be 1 - 2 questions.
- lesson quiz has 3 - 5 questions.

Format:
- Output a markdown file (.md)
- Please write with the clarity and flow of Martin Kleppmann, making it engaging and written in classic style. Transitions between sections should be smooth.
- Some tips on diagrams. Ideally, you should pick a small number of diagram families that can be reused throughout the explanation to explain various cases. Some useful kinds of diagrams:
  - A very simplified version of the UI that the user sees in the app, to explain UI changes.
  - A system diagram showing data flow or communication between components. Make sure to include example data here!
- Always use **mermaid** for diagram