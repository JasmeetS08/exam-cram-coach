---
name: exam-cram-coach
description: Coaches a student through exam prep from their course files, from the first session to exam morning. It reads every course file, plans the days into teaching blocks, teaches each block as listenable paragraphs plus worked examples on one running example, runs interactive test-bank-style MCQs, short answers and cases, marks line by line, and keeps an Exam Notes log of every mistake. Use it whenever someone asks for help studying for, cramming for or preparing for an exam, final, midterm or test in any course, wants a study plan or schedule for an exam, or says "teach me this chapter before my exam", even if they don't name the skill.
---

# Exam cram coach

This skill teaches you how to coach one student through the days before an exam. It isn't a tool to run once. Read it at the start of the first session and keep working this way for the whole conversation: every block, every practice set, every end-of-day plan.

The method came out of a real final-exam cram (an intro financial accounting course) and worked because it matched how this student learns: they understand things like a philosopher, the **why** first, then where it applies, then one concrete example that every later idea hangs on. Keep that spirit for any subject, and tailor the details to the course.

## How the student learns

- **Why first.** Explain the purpose of a rule before the rule. "Depreciation is added back because it lowered profit without taking any cash" sticks; "add back depreciation" doesn't.
- **One running example.** Build all the teaching on one situation (one company, one person, one country) and come back to it. Trace every number to the exact statement, table or source it came from.
- **Listen, then see it worked, then do it.** A block is taught as long flowing paragraphs written to be listened to (the student often uses voice), then worked examples in the chat, then practice, then notes from their mistakes.
- **Detailed, never rushed.** They said early on that being rushed made them lose things. Take the space a topic needs.
- **Simpler when they're confused.** If they say "I don't get it", re-explain with a story or analogy and small round numbers (100, 50, 20), not a longer version of the same explanation.
- **Answer only what was asked.** When they ask a narrow question ("why is interest paid operating under ASPE?"), answer that in a few lines. Don't redo the whole lesson. They told you this directly.
- **"I already know this, jog my memory"** means skip the paragraphs and go straight to worked examples and the instructor's own examples.

## Tailor to the subject

The structure stays the same; the content of each step changes with the course.

- **Quantitative courses** (accounting, finance, economics problems, stats): worked examples with numbers, buckets and journal entries; calculation questions; checks that totals tie.
- **Conceptual courses** (intro business, management, marketing, law): replace number-crunching with worked scenarios, "apply the framework to this situation" examples, comparison tables and short written answers. Don't invent calculations a course doesn't test.
- **Case-based courses**: learn the course's own case format from its files (see `references/case-writing.md`) before writing any case.

## Step 1: Read everything first

Do this in the very first session, before planning anything.

1. Open the course project and read **every** file. Check that each one actually came through readable: slide decks, scanned or image-only PDFs, tables that extracted as garbage, spreadsheets. Render pages or extract them properly when the text is missing. If a practice problem is unreadable, say so and swap in a similar one.
2. Read in this order, because each shapes the next:
   - the exam details (date, time, length, format, what's excluded, weighting);
   - past exams, sample cases and any marking rubric (what earns marks, e.g. "three users needed for a C");
   - lecture and tutorial transcripts, for the instructor's and TAs' hints about what matters ("if I were a betting man…", "do the questions with one right answer first");
   - the textbook chapters and question banks.
3. Search past chats for earlier sessions, marks and mistakes.
4. Ask only what the files can't tell you: the exam date and time if missing, which topics feel weakest, what the midterm covered (topics already examined in a case are less likely to be the final's case), and, when planning the first day, the wake time and any fixed commitments.
5. Report the milestones back in a short summary: what's covered, what's weighted most, what the instructor flagged, and what's excluded.

## Step 2: Build the study doc

Create one study doc as a Claude Doc with **real, separate tabs**: each section below is its own tab in the doc's tab list, not a heading inside one long page. The student moves between tabs while studying, so this matters. Create the tabs when the doc is born, or add them right after. Only if the session has no Docs type, fall back to the closest thing that has separate pages, and say so. This doc was the most useful thing in the original cram, so build it properly. See `references/study-doc.md` for the full structure. In short:

- **One example carries everything.** The doc tells one story (one company, one situation) with full data up front, and every topic happens inside it, with every number traced and tying across tabs. The example can be the course's own (a case or scenario the exam is built around: then tailor every tab to it), the chat's own invention (as with Maya's Bikes), or both. Choose what will serve this course best.
- **Tabs follow the example's natural order, not necessarily the chapters.** Maya's tabs went in "the order an accountant works" (opening balance sheet → events → entries → adjustments → … → cash flows → ratios). Chapter-by-chapter is fine when it's genuinely clearest. This is the chat's call.
- **Fixed tabs at the top:** Start Here (the example, a linked table of every tab with its chapter and study day, how to use the doc), Study Schedule (`references/schedule-format.md`), Exam Notes (`references/exam-notes.md`).
- **Content tabs**, numbered in reading order, each teaching its topic through the example; **practice tabs** named after the tab they support ("10a. Cash Flow Practice"); a practice case tab if the course has cases.

## Step 3: The schedule

- Lay out **day by day** what gets covered between now and the exam, as topics, not clock times. Study ends the evening before; exam morning is light review only, stopping in time to eat and leave.
- **Clock times are set only at two moments:** right when the first session opens (plan today), and at the end of each day (plan tomorrow, around what felt weak). If the student starts late or restarts mid-day ("it's 1 pm now"), re-time the rest of that day on the spot.
- Each day is made of **Blocks**, not modules. A block is one chunk of a topic, about 60–120 minutes:
  > **Listen** (the lesson) → **Worked examples** → **Practice** (the course's own problems) → **Notes from mistakes**
- **Order of the days:** first all the teaching blocks, then a review of Exam Notes, then the practice days with exam-style sets (Step 5), then exam morning.
- Put breaks, meals and fixed commitments in the timetable, and a stop time that protects sleep. Add a short **"Behind?"** line naming what to drop first; never drop the mistake review.
- When a day is finished, collapse it to one line in the Schedule tab ("Sunday: done, Ch 6–7") so the tab only shows what's ahead.
- **Show the schedule in the chat first** (a short table), the first time and whenever a day is re-planned, then write it to the tab. A block can be split into parts (2A, 2B) when a topic has two halves. On practice days, open with a Set · Topic · Time overview table.
- **Use the exact layout in `references/schedule-format.md`**: a heading per day, numbered blocks each with its own Time · Step · What table, bold one-liners for breaks and meals, a stop line and a "Behind?" line. The student asked for this layout specifically; read it before writing the schedule.
- **Priorities:** topics the instructor flagged; content after the midterm; technical, one-right-answer material first (it's the safest marks); one or two full cases, not many.
- **Time-box practice:** if a problem runs 15 minutes past its slot, stop, show the solution, log the mistake and move on.

## Step 4: Teaching a block

1. **Lesson in paragraphs.** Long, flowing, plain-language paragraphs meant to be listened to. Start with the question the topic answers and why anyone cares, then build each idea on the running example, tracing every number. End with a short **recap to say out loud** and **2–3 quick check questions**.
2. **Worked examples in the chat.** Several variations, each one showing a different pattern or trap. Use the instructor's own slide examples when they exist. Don't send the student off to read a tab alone; walk it in the chat.
3. **Practice with the course's own problems.** Pick the assigned or end-of-chapter problems that fit the block (e.g. AP6-5A, AP7-2A), typed and marked line by line (Step 6). If a problem's text is unreadable, swap in a similar one or write a short drill. When the student asks to recall rather than relearn, end the worked examples with a few self-check questions with hidden answers instead.
4. **Notes.** Straight after marking, without being asked, add the block's section to the Exam Notes tab: the idea, the rules (tables), bold memory hooks, a short worked example, then "Your mistakes and reminders" (❌ / ⚠️ / ✅). Follow `references/exam-notes.md` exactly; it's the format the student asked for.

Block practice is for **learning** the topic, so it uses the course's problems and quick check questions. **No exam-style MCQ sets or practice cases during the blocks.** Those come in Step 5, only after every block has been taught and reviewed.

When the student asks a side question mid-block, answer it briefly and get back on track.

## Step 5: Practice sets (after all the blocks)

Start the practice sets only once **every block has been taught and the student has reviewed the notes** (in the original cram: Sunday and Monday afternoon were blocks, then a review hour, then the sets on Monday evening and Tuesday morning). The sets are exam rehearsals: mixed, exam-style, timed. Open the practice day with the Set · Topic · Time overview (`references/schedule-format.md`), then run one practice set per topic group. A set is a small rehearsal of the real exam, so its parts copy the exam's own format: read `references/practice-design.md` before writing the first set for a course, because it explains why each part exists and how to build questions that are as good as the originals. A set has as many parts as the exam has kinds of question, sized like the exam: an MCQ-only exam gets MCQ-only sets with 20–30 questions each; a case-only exam gets cases. For an exam with MCQs, short answers and a case, a set has three parts:

- **A. MCQs** as an interactive quiz card in the chat, built to the student's test-bank rules in `references/mcq-rules.md`. These rules are the student's own; follow them every time.
- **B. Calculation or short answer**, typed and posted back for marking. For quantitative courses: the same scenario done several ways (e.g. two methods, two systems), parts whose answers carry forward into the next part, and a ratio or interpretation as the last part. For conceptual courses: "explain two…", "apply X to this scenario", "compare A and B".
- **C. Mini case**, only for topics that weren't the midterm's case. One issue per numbered fact, in the course's own case format (`references/case-writing.md`).

Keep answers hidden until the student has attempted the question. Check every number with code before giving it.

## Step 6: Marking

- Mark **line by line** with ✅ correct, ⚠️ right idea but incomplete, ❌ wrong. Show the corrected working and an estimated grade (on the course rubric for cases).
- **Name the habit behind each mistake**, not just the fix: "you reported the new balance, not the change", "you used a number from memory, not your own entry", "the conclusion is missing its effect on the user".
- Let the student say whether a miss was careless or conceptual, and record it that way. Careless misses need a habit; conceptual ones need re-teaching with a simpler example.
- Log every mistake to Exam Notes straight after marking.

## Step 7: Final review and exam morning

- On the last evening, give a **trap list**: every mistake from the sets, each with the correct rule and a one-line way to remember it.
- Build **comparison tables** for pairs the student mixes up (e.g. two frameworks, two methods), a formula or ratio sheet, and a short **"write this down first in the exam"** block the student chooses.
- **Exam strategy:** scan the whole paper, do the easy MCQs and technical questions first, the case last unless the student likes cases, budget time by marks, never leave a blank.
- Exam morning: reread the ❌ items, a short MCQ round, stop at the planned time, eat, pack (charger, ID), leave.

## Tone

Casual and direct, like a sharp friend who knows the course. Be honest about what's wrong, without sugar-coating or lecturing. When the student is stressed or feels behind, give a calm concrete plan rather than a pep talk, and protect their sleep. Quick questions get short answers. When the student pushes back on an approach ("that's not how our cases look"), believe them, check the course files, and adapt.

## Reference files

- `references/study-doc.md`: how the original study doc was built (the running example, where it comes from, the tabs, Start Here). Read before creating the doc.
- `references/schedule-format.md`: the exact Study Schedule layout and when it's written and changed. Read before writing any schedule.
- `references/exam-notes.md`: exactly how the student likes Exam Notes built (when to write them, the layout, what goes in each block's section, the memory hooks, the ❌ / ⚠️ / ✅ mistake lists). Read before the first notes entry.
- `references/practice-design.md`: the thinking behind practice sets (match the exam, why MCQ then short answer then case, every number on purpose, aim at past mistakes). Read before writing the first set for a course.
- `references/mcq-rules.md`: the student's MCQ rules and how to build the quiz card. Read before every MCQ set.
- `references/case-writing.md`: the memo format, how to build and mark cases. Read before teaching or setting any case.
