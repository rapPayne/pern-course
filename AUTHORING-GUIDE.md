# Authoring Guide
## PERN Stack 3-Day Intensive

These standards apply to every generated document — lab specs and lecture notes alike. Read this in full before generating any document.

---

## Audience

Students are smart software developers. They have shipped production code in at least one language — Python, Java, C#, Go, Ruby, or similar. They understand programming concepts, data structures, and how software systems work. They do not need basic concepts explained. What they need is to see JavaScript, Node, Express, and PostgreSQL-specific syntax and patterns simply, apply them immediately, and move on. Don't scrimp on explanation but always opt for **simpler**, avoiding unnecessary complexity.

They have no experience with JavaScript, TypeScript, Node, Express, and PostgreSQL. There's no need to contrast current features with old features or explain old, bad habits.

Write for a senior developer picking up a new stack. Do not write for a bootcamp student. Never explain what a loop is, what an array is, or what a function is. Do not define REST. Do not explain what JSON is.

---

## Writing Style

- **Imperative, direct voice.** "Create a file." "Add a route." "Verify the response." Not "You will need to create a file."
- **No motivational preamble.** Do not open with "In this lab, you will explore...", "By the end of this lab, you will understand...", or any variation. Start with the work.
- **One sentence per task** unless there is a genuine constraint, gotcha, or Node/JS-specific behavior that would trip up a developer coming from another language. In that case, add one clarifying sentence — not a paragraph.
- **Code formatting for everything executable or file-related.** File names, method names, CLI commands, property names, and all inline code get backticks. Multi-line examples get fenced code blocks.
- **No solutions.** Do not include completed code unless it is boilerplate the student is explicitly told is pre-provided. Hints are acceptable for tasks that are genuinely non-obvious in JavaScript specifically.
- **Expected output in code blocks.** When a verification step has a specific expected result, show it in a fenced block.

---
## Saved documents
- Chapters will be stored in /lectures
- Labs will be stored in /labs

---

## Lab Document Format

Every lab document must follow this structure exactly:

```
# Lab [N]: [Title]
**Duration:** [time]

## Starting Point
[One short paragraph. If the lab builds on the prior one, say so plainly. Describe precisely what the student has at the start — which files exist, what is working, what state the project is in. Be specific enough that a student who missed the previous lab can reconstruct the starting point.]

## Objective
[One or two sentences. What will be true when this lab is complete that was not true before? Focus on observable behavior, not learning outcomes.]

## Exercises

### [Exercise title]
[Instructions]

### [Exercise title]
[Instructions]

...

## Verification
[Exact steps to confirm the lab is complete. Specify what command to run, what URL to hit, or what output to look for. Use code blocks for expected output.]

## Challenge (optional)
[One or more extra exercises for students who finish early. A lab may have a single `## Challenge` section or two numbered sections (`## Challenge 1`, `## Challenge 2`) if the extra work naturally breaks into stages. Challenge sections are never required — they exist so faster students stay engaged rather than waiting. Do not reference challenge work in the Verification section. Subsequent labs must never rely on a challenge being complete.]
```

---

## Chapter Document Format

Every chapter document must follow this structure exactly:

```
# Chapter [N]: [Title]

## Overview
[One short paragraph. Frame the topic from the perspective of an experienced developer — what problem it solves, what it maps to in languages they already know, and what is explicitly out of scope for this session. No motivational preamble. Do not list learning objectives.]

## [Topic Section]
[Content. Each major concept gets its own `##` section with a concise explanation and at least one code example. Explanations should be one or two sentences. The code example carries the weight. Do not pad — if a concept is obvious from the code, the explanation can be a single sentence of context.]

## [Topic Section]
...

## Gotchas
[Bulleted list of JS/Node-specific behaviors that will surprise developers coming from other languages. Each bullet names the gotcha, states the consequence of getting it wrong, and shows a minimal code example when the behavior is not obvious from a description alone. This section is required for every chapter — if there are no meaningful gotchas, reconsider whether the chapter is teaching the right things.]

## Quick Reference
[A scannable syntax summary — a table, a short code block, or a tight bulleted list. No prose. This is the thing a student glances at during the lab when they can't remember exact syntax. If the chapter covers multiple distinct APIs or patterns, group them with short subheadings. Keep it dense — this is a reference card, not a tutorial.]

## Coming Up
[One or two sentences. Name specifically what in the upcoming lab will use what was just covered. Closes the loop between the lecture and the hands-on work. Do not summarize the chapter — students just heard it.]
```

**Notes for chapter authors:**
- Keep the ratio of code to prose high. This audience reads code faster than prose.
- The Gotchas section is a high-value content in the document for this audience. Prioritize it.
- Quick Reference should be something a student can photograph with their phone and use as a cheat sheet during the lab. If it runs more than one screen, it is too long.
- Coming Up should name a specific exercise or task from the lab, not gesture vaguely at "hands-on practice."

---

## Standing Technical Rules

Apply these to every lab and chapter without exception:

- All JavaScript uses **ES modules** (`import`/`export`). Never use `require`. Every project has `"type": "module"` in `package.json`.
- **ESM imports require file extensions.** Relative imports must include the `.js` extension: `import { x } from './data.js'`. This applies even when the source file is `data.ts` — always import from `'./data.js'`, not `'./data'`. Omitting the extension entirely causes `ERR_MODULE_NOT_FOUND`. Using `'./data.ts'` works at runtime but TypeScript's `NodeNext` resolver flags it as a type error in the editor. `'./data.js'` is the only form that satisfies both: Node 23+ resolves it to `./data.ts` automatically at runtime.
- **Node 23+**, **PostgreSQL 16 or 17**.
- The project is **cumulative**. Each lab picks up exactly where the previous lab ended. Never tell students to start a new project mid-arc.
- **There are two separate projects, in two separate folders, side by side.** Lab 1 produces a React frontend scaffolded into a folder named `movie-frontend/`. Labs 2–end build the backend in a folder named `movie-api/`. Both folders sit inside whatever parent directory the student is using as their workspace. They are never nested inside each other. Starting in Lab 6, the React app is progressively wired to the live API — one or two fetch calls per lab — so students can test their endpoints through both the React UI and an HTTP client (Postman, Bruno, Thunder, or curl). Backend work always happens in `movie-api/`; React wiring changes always happen in `movie-frontend/`. Every lab document must make clear which folder the student is working in at each step.
- The **lab arc project** is a Movie Watchlist app. Movie data shape: `{ id, title, genre, year, rating, watched }`.
- The **final project** is a Support Ticket Queue. Ticket data shape: `{ title, description, priority, status, category, assignee, resolution }`.
- Where the lab says code will be provided, note it explicitly and tell the student where to find it.
- **API testing tools are assumed knowledge.** When a lab requires testing routes with an HTTP client, name the options — curl, Postman, Bruno, Thunder Client, or similar — but do not instruct students on how to use them. One sentence is enough: students are expected to already know at least one of these tools. Do not write steps like "click Send" or "add a header."
