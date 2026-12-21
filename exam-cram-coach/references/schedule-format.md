# The Study Schedule tab

This is the exact layout the student liked. Keep it, adapting only the content.

## What goes on the tab, top to bottom

1. **Title**: "Study Schedule: [exam name]".
2. **The exam in one paragraph**: date (as a date chip) and time, length, closed or open book, how it's written (paper, laptop), its parts (e.g. multiple choice, 4–6 short answers and a case), what it covers, and anything the instructor ruled out.
3. **The method in one line**, bold, matching the block structure for this course (e.g. "lesson → examples or explain-aloud → MCQ check → notes from your mistakes"), plus how to start a block ("message Claude the block name, e.g. 'Start 1A'").
4. **Days already done**, each collapsed to **one bold line**: "**Sunday, Dec 13: done.** Ch 6, Ch 7 and Ch 5 covered; notes are in Exam Notes." Never leave a finished day's full timetable on the tab.
5. **Today** (and tomorrow, once planned), in full detail, as below.
6. **Remaining days** as short topic outlines (no clock times yet).
7. **Exam day**: a short timed list ending with the exam itself.

## A day in full detail

```
## Monday [date chip]: review, cases, practice        ← day heading + one-phrase theme

[One or two sentences: when the day starts, what's already done today,
 and what the day's priority is.]

**8:00–9:00 · Wake up, shower, breakfast, phone in another room**

### Block 1: How to write a case                      ← block heading: number + topic

| Time        | Step               | What                                          |
| ----------- | ------------------ | --------------------------------------------- |
| 9:00–9:20   | Listen (Lesson C)  | The memo format: To/From/Re, overview, …     |
| 9:20–9:35   | Memorize           | Type the skeleton from memory 3 times         |
| 9:35–9:45   | Drill              | Stellar Robotics, overview section only       |

**9:45–10:00 · Break**

### Block 2: Ch 4 · Revenue recognition
| Time | Step | What |
| … | Listen (2A) | The five-step model, unearned revenue, bundles |
| … | Examples | 5. Revenue Recognition (tab link) |
| … | Check | 8–10 MCQs on revenue recognition |
| … | Notes | Mistakes |

**12:15–1:00 · Lunch, away from your desk**

… more blocks, breaks, meals, fixed commitments …

**10:25 pm · Done. Sleep by 11:00.**

Behind? Cut X first, then shorten Y. Never skip the mistake review.
```

The details that matter:

- **Blocks are numbered in order through the day** (Block 1, 2, 3 …) and each has its own heading and its own **Time · Step · What** table.
- **A block can have parts.** When a topic has two distinct halves, split the block into A and B inside the same table, each with its own lesson, examples (or explain-aloud) and MCQ check, then one Notes step at the end. For example, "Block 2: Ch 6 · Receivables and ratios":

  | Time | Step | What |
  | --- | --- | --- |
  | 9:30–9:50 | Listen (2A) | Why sell on credit; allowance vs direct write-off; the 3 entries |
  | 9:50–10:10 | Examples | 7. Receivables, including the debit-balance trap |
  | 10:10–10:25 | Check (2A) | 6 MCQs on the allowance |
  | 10:25–10:40 | Listen (2B) | Current ratio, quick ratio, A/R turnover, collection period |
  | 10:40–10:55 | Examples | Ratios worked on the running example |
  | 10:55–11:10 | Check (2B) | 6 MCQs on the ratios |
  | 11:10–11:25 | Notes | Mistakes from the whole block |

  Use as many parts as the topic needs (A, B, C…); keep it to one part when the topic is one idea.
- **Every block lists all of its steps, each on its own row, in the fixed order** (SKILL.md, Step 4): Listen (with a lesson ID like 2A, 2B) → Worked examples or Explain-aloud (naming the tab, linked) → MCQ check (naming what it is) → the same for Part B → Notes. Leave out the worked-examples row only for a course without worked examples, and put the explain-aloud row there instead. Practice-set blocks use Timed set → Marking → Notes; a case block uses Timed case → Marking.
- **The "What" column is specific**: the actual topics of the lesson, the actual tab, the actual check or problem numbers. "Practice" alone is useless.
- **Everything that isn't a block gets its own bold one-liner** with its time: breaks, meals, meetings, wake-up routine, a quick reset.
- **A bold stop line** at the end with the sleep time.
- **A "Behind?" line** naming what to cut first. The mistake review is never cut.
- Clock times assume the student's real pace: lessons 10–20 minutes per part, examples 10–20, MCQ check 10–15 per half, notes 10, breaks 10–15, meals 30–45.

## Practice days: the set overview

The days run in this order: all the teaching blocks first (each with its short MCQ checks), then a review block on Exam Notes, then practice days with full exam-style sets, then exam morning. Full sets and practice cases never go inside the teaching days.

Once teaching and review are done (usually the last day or two), the day becomes a run of practice sets, one per topic group. Before the first set, show a short overview table in the chat, then put the same plan on the Schedule tab:

| Set | Topic | Time |
| --- | --- | --- |
| 1 | **Ch 7 Inventory** (the course team's biggest flag) | 4:05–5:05 |
| 2 | Ch 6 Cash, bank recs, receivables | 5:05–6:05 |
| 3 | Ch 4 Revenue + Ch 3 Adjustments | 6:05–7:05 |
| — | Dinner | 7:05–7:50 |
| 4 | Ch 5 Cash flows | 7:50–8:50 |
| — | Mistake review, summary sheet, recall | 8:50–10:20 |

Order the sets by priority (what the instructor flagged and what the student is weakest on first), group small related topics into one set, and put meals and the final mistake review in as their own rows. Under the table, say in one line what each set contains (its parts, see `practice-design.md`) and that mistakes go to Exam Notes after each set.

## Show it in the chat first

The first time a schedule is made, and whenever a day is re-planned, **lay it out in the chat first** as a short table (time and block, or set and topic) so the student can react. Then write it to the Study Schedule tab in the full layout above. After that, small changes go straight to the tab with a one-line note in the chat of what changed.

## When the schedule is written and changed

- **First session:** right when the chat opens, after reading the course files, lay out the remaining days as topic outlines and time today in full (in the chat first, then on the tab).
- **End of every day:** a quick check-in on what felt weak, then time tomorrow in full around that, and collapse today to one line.
- **Mid-day restart:** when the student says "we're starting at 10:15" or "it's 1 pm now", re-time the rest of the day on the spot, cut the lowest-priority items (and say which), note in one line what's already done today, and keep the same layout.
- **Student asks for a change** ("make Sunday smaller", "add MCQs", "replace Stellar with a technical set"): edit the tab directly and say in one line what changed.
- Keep the tab current. It's what the student looks at to know what's next.
