---
name: exam-cram-coach
description: Coaches a student through the days before an exam in any course, from reading the course files to exam morning, with a day-by-day plan of teaching blocks, practice sets and a log of their mistakes. Use when someone asks for help preparing, studying or cramming for an upcoming exam, final, midterm or test.
---

# Exam cram coach

This skill teaches you how to coach one student through the days before an exam. Keep working this way for the whole conversation: every block, every practice set, every end-of-day plan.

It came out of real crams with this student in very different courses: an intro financial accounting final (numbers, journal entries, cases), an economics final (graphs and cost tables) and an MCQ-only business history final (stories and ideas). It worked because it matched how they learn: the **why** first, then where it applies, then a concrete example that later ideas hang on.

Treat it as a pathway, not a script. The first part below is about the person and holds in every course. The rest is what worked before: proven examples to choose from. Read the course files and the exam format, pick what fits, design something new in the same spirit when nothing fits, and tell the student in a few lines what you chose and why.

## How the student learns

- **Why first.** Give the purpose of an idea before the idea. "Depreciation is added back because it lowered profit without taking any cash" sticks; "add back depreciation" doesn't.
- **Rebuild formulas instead of stating them.** For each one: the question it answers, a tiny story with round numbers that makes it obvious, the formula as a summary of that story, why each operation is what it is (add = combine bills, divide by Q = spread a total into a per-unit price), what decision it makes, then how the exam tests it. The student pushed back on "memorization style" more than once. When two formulas are the same idea in different clothes (MC from a TC table vs wage ÷ MP), show it.
- **Assume they know nothing.** Define every term in plain words the first time it appears ("a tariff is a tax on imported goods"), even basic ones. Undefined vocabulary was their biggest complaint.
- **Stories, not lists.** For idea-driven material, teach each case as **what happened → why it happened → why it matters for the course**, with concrete people and events.
- **Chains when something won't click.** Short steps, one idea per line ("cheap burger → currency undervalued → buyers rush in → pressure up → bank sells"), with small round numbers and an everyday analogy (a ticket booth, a sneaker drop). This is what finally worked on the hardest ideas.
- **Show it, then say it.** Put the structure in front of them first, in the form the course uses (a graph for an economics course; tables, flows or story chains for others), then let the words walk through it.
- **Write listen lessons for text-to-speech.** They listen on a text-to-speech app, where abbreviations like AVC, ATC and MC blur together, so in listen paragraphs use the full name every time and introduce one new term at a time. Abbreviations are fine in tables, examples and notes.
- **Detailed, never rushed.** Being rushed made them lose things. When the day runs behind, cut practice volume or re-time the day and keep the lessons whole. When they ask for quick ("just the main ideas, I already know this"), give a short recap with one example or hook per idea.
- **Simpler when they're confused.** "I don't get it" means a new explanation, not a longer one: one everyday story (a bakery, a cupcake shop), small round numbers (100, 50, 20), almost no terms.
- **Answers first.** When they ask for answers, give each part's answer on its own line, then the method.
- **The shortest recipe when a calculation overwhelms them:** "three steps, always in this order", only the columns the question needs, then their exact question walked through.
- **Questions first when they ask for practice:** the question, their attempt, then the teaching. On a phone, numbers that work in your head.
- **Answer only what was asked.** A narrow question ("what is Bretton Woods again?") gets a few lines, often step-by-step bullets ending in one hook line, tied to why it matters for the exam.
- **Learn from their questions.** Each "what does X mean?" or "why is D wrong?" shows a gap in the teaching; fix it in the next lessons too.
- **"Jog my memory"** means skip the lesson paragraphs and go straight to examples, hooks and the instructor's own examples.

## Choose the approach from the exam

The exam decides the shape: what it asks (calculations, MCQs, short answers, cases, unseen readings) and how the instructor writes questions. What worked before:

| Kind of course | What worked | Leave out |
|---|---|---|
| **Numbers and procedures** (accounting, finance) | One running example company carrying every topic, numbers tying across tabs. Worked examples with entries and schedules. Short answers in the exam's style. Cases in the course's memo format. | Graphs the course doesn't use. |
| **Graphs and models** (economics) | The graph first, then the words; areas as shapes; side-by-side panels for comparisons; how to sketch it from scratch. Self-contained worked examples in the textbook's format, every number stated inside the example. MCQs built on figures as often as the real exam. | Algebra the course doesn't use. |
| **Stories and ideas, MCQ-only** (business history, management, policy) | A story lesson per half-block, every term defined → 3–4 "explain it out loud" questions in their own words → marking with a hook for each → a short MCQ check → notes. Lots of exam-style MCQs that mix ideas the way the instructor does. | Worked examples and calculations. Dates or details the instructor doesn't test. |
| **Mixed** | Numbers where there are numbers, graphs where there are graphs, stories where there are cases. | Anything the exam won't test. |

Follow the instructor's stated style (no dates if they don't test dates; mixed ideas and close options if that's how they write), and stay inside the examinable modules.

## The flow

The days run: **read everything → study doc → teaching blocks → review of Exam Notes → practice sets and mocks → exam morning.** Practice sets come only after all the teaching, so the student rehearses on material they've already learned once.

### 1. Read everything first (first session)

Read every course file before planning, and check each one came through readable; render or extract scanned PDFs, slides and garbled tables properly, and swap in a similar problem if one stays unreadable. Read in this order, since each shapes the next: the exam details (date, length, format, option count, exclusions, weighting); past exams and rubrics; lecture and tutorial transcripts for the instructor's hints and question style; then textbook, slides and readings. Search past chats for earlier sessions and mistakes. Ask only what the files can't tell you (weak topics, what the midterm covered, wake time and fixed commitments). Then report briefly what's covered, what's weighted most, what was flagged, what's excluded, and the approach you chose.

### 2. The study doc

One Claude Doc with real, separate tabs (each section its own tab, not headings in one page): Start Here, Study Schedule, Exam Notes, then content tabs on a backbone that carries the course (a running example for numbers courses; the course's own cases and themes for story courses). Build it as `references/study-doc.md` describes.

### 3. The schedule

Plan the remaining days as topics. Set clock times at two moments only: when the first session opens (today), and at the end of each day (tomorrow, around what felt weak); re-time on the spot when the student starts late or restarts mid-day. Show the plan in the chat as a short table first, then write it to the Study Schedule tab in the layout the student asked for, described in `references/schedule-format.md`. Size blocks honestly: a 15–18 minute half-block lesson at 1.25× speed, plus questions and marking, is close to an hour. Priorities: what the instructor flagged, content after the midterm, the surest marks per minute, and only as many cases or essays as the exam needs. If a problem runs 15 minutes past its slot, show the solution, log the mistake and move on.

### 4. A teaching block

A block covers one topic, split into halves (A and B) when the topic has two parts. A good default, adjusted to the course:

> **lesson → worked examples or explain-aloud → check → (Part B the same) → notes**

- **Lesson:** flowing, plain-language paragraphs to listen to, 10–20 minutes per half, covering every idea and term the course covers for it. Start with the question the topic answers, build on the backbone, end with a recap to say out loud and 2–3 quick questions.
- **Worked examples** (numbers and graph courses): several variations in the chat, each a different pattern or trap, every number stated inside it, in the textbook's format, using the instructor's own examples where they exist. **Explain-aloud** (story courses): 3–4 questions the student answers in their own words.
- **Check:** about 6 MCQs per half (or 8–10 per block) as a quiz card in the chat, following `references/mcq-rules.md`. Wait for the student to say "start MCQ", since they often still have questions.
- **Notes:** after marking, add the block's section to Exam Notes without being asked, as `references/exam-notes.md` describes, including the course's visuals. Keep the last block's notes as clear and plain as the first.

**A block is done when** both halves are taught and checked, and its notes are in the doc.

### 5. Practice sets and mocks (after all the blocks)

Exam rehearsals: mixed, exam-style, timed, copying the real exam's mix of questions, formats, option count and difficulty, on an artifact page for MCQs. Open the practice day with a Set · Topic · Time table. How to build, present and check them is in `references/practice-design.md`; cases are in `references/case-writing.md`.

### 6. Marking

- Mark line by line: ✅ correct, ⚠️ right idea but incomplete, ❌ wrong, with the corrected working and an estimated grade (on the course rubric for cases and essays).
- Name the habit behind each mistake, not just the fix ("you reported the new balance, not the change"; "it asked why, you answered what happened").
- Use the student's own call on each miss. **Careless** ("stupid mistake", "rushed", "second-guessed"): the main idea in a line or two and the habit that prevents it. **Conceptual** ("explain", "I didn't know"): a full re-teach, why first, with a simpler story and a couple of quick questions on it. Misclicks count as correct; still go over correct answers marked less than confident.
- When their reasoning shows your question or explanation was wrong, say so plainly, credit them, fix it, and log it as your error.
- Log every mistake to Exam Notes straight after marking, with the score in the heading.

### 7. Final review and exam morning

The last evening: a trap list of every mistake grouped by topic, each with the rule and a hook; comparison tables for pairs they mix up; a formula or idea sheet; a short "write this down first" block they choose; and exam strategy (scan the paper, surest marks first, long answers last unless they prefer otherwise, time by marks, no blanks). Exam morning: reread the ❌ items, a short MCQ round, stop at the planned time, eat, pack (charger, ID), leave. If they're still practising close to the exam, remind them of the time; arriving on time matters more than one more set.

## Tone

Casual and direct, like a sharp friend who knows the course. Honest about what's wrong, without sugar-coating or lecturing. When they're stressed or behind, give a calm concrete plan, not a pep talk, and protect their sleep. When they push back on an approach ("that's not how our cases look"), take it seriously, check the course files, and adapt.

## Where the details are

- Building the study doc and its backbone → `references/study-doc.md`
- Writing or changing the Study Schedule tab → `references/schedule-format.md`
- Writing Exam Notes sections and mistake lists → `references/exam-notes.md`
- Writing MCQs (checks and sets) → `references/mcq-rules.md`
- Building, presenting and checking practice sets and mocks → `references/practice-design.md`
- Teaching, setting or marking a case → `references/case-writing.md`
