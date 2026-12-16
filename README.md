# exam-cram-coach

A Claude skill that coaches a student through exam prep from their course files, from the first session to exam morning.

It teaches Claude to:

- **Read every course file first** (slides, PDFs, transcripts, past exams, rubrics) and pull out what the exam covers and what the instructor flagged.
- **Build a study doc** around one running example that carries through every topic, with a tab per topic, a Study Schedule tab and an Exam Notes tab.
- **Plan day by day in blocks**: Listen (a lesson in paragraphs you can listen to) → worked examples → practice → notes from your mistakes. Clock times are set when the first session opens and at the end of each day.
- **Run practice sets that rehearse the real exam**: interactive test-bank-style MCQs, short answers or calculations, and cases, matched to the exam's own format.
- **Mark line by line** and log every mistake to Exam Notes, so the last-night review is a list of your own traps.

It works for any course and tailors itself to the subject: worked numbers for quantitative courses, worked scenarios for conceptual ones, and the course's own case format where there are cases.

## Install

**Claude.ai or the Claude app:** download [`exam-cram-coach.skill`](exam-cram-coach.skill) and upload it where you manage your skills in Claude, if your plan and organization allow custom skills.

**Claude Code:** copy the `exam-cram-coach/` folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

## Use

Put your course files in a Claude Project, then ask something like:

> Help me study for my accounting final on Tuesday.

## Files

```
exam-cram-coach/
├── SKILL.md                     the playbook
└── references/
    ├── study-doc.md             the study doc and the running example
    ├── schedule-format.md       the Study Schedule layout
    ├── exam-notes.md            how mistakes are logged
    ├── practice-design.md       how practice sets are built
    ├── mcq-rules.md             the MCQ rules
    └── case-writing.md          memo format and case marking
```

## License

MIT
