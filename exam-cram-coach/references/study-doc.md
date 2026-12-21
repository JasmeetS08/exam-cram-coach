# The study doc

The study doc is the student's home base, and in the original cram it was the single most useful thing built. It was a Claude Doc called "Maya's Bikes Ltd. — One Company, All of Accounting (Ch 1–7)": one fictional bike shop followed through one full year, with every topic in the course happening to that one business. This file explains exactly how it was built, so the next one can be just as good. Read all of it before creating the doc.

This file describes the running-example doc that worked for a numbers course. For graph, conceptual or fact-based courses, keep the same tabs, layout and care, but choose the backbone that fits (see "Tailor it to the subject" at the end).

## The core idea: one example that carries everything

Every rule the student learns needs "a real place to live". So the doc isn't organized as notes on chapters. It tells **one story**, and each topic is a moment in that story. When the student meets a new rule (the allowance method, FIFO, the cash flow statement), it's already happening to a business they know, with numbers they've seen in earlier tabs.

What made it work:

- **Full data up front.** The example starts with complete facts: who the business is, what it owns and owes on day one, and a numbered list of everything that happens during the period (19 events, plus year-end facts lettered A–J). Every later tab draws from those facts.
- **Every number ties.** The balance sheet balances, the closing entries clear the temporary accounts, the cash flow statement explains the exact change in cash, the ratios use the finished statements. Check all of it with code before publishing; a number that doesn't tie breaks the student's trust in the whole doc.
- **Every number is traced.** Whenever a figure appears, say where it came from: "the 3,000 of wages from event 14", "net income from 9. Financial Statements". Link the tabs to each other by name, so the student can click back to the source.
- **Simple, round, realistic numbers.** Big enough to feel real, simple enough to follow by eye.
- **It covers the course's real twists.** The bike shop also sold e-bikes on commission as an agent, so the agent-vs-principal rule had a home; it had a US-dollar account, a customer who went bankrupt, a bounced cheque, slow-moving stock. Design the example so each important rule in the course has a situation where it naturally comes up.

## Where the example comes from (use judgment)

There are two good sources, and the chat should choose, or combine them:

1. **An example from the course itself.** If the course has a case, a running problem, a company the instructor keeps using, or a sample exam scenario that the exam is clearly built around, tailor the doc to that example: build the tabs out of its facts so the student's studying rehearses exactly the situation they'll face.
2. **The chat's own example.** When the course has no such example, or its examples are too thin to carry every topic, invent one, as with Maya's Bikes. The invented example can sit alongside the course's examples: teach on your own example, then practise on the course's.

Either way, the student should be able to say "show me where this happens in our example" for any topic and get an answer.

## The tabs

Use **real, separate tabs**: each one below is its own tab in the doc's tab list (shown on the left), not a heading inside one long page. The student clicks between them while studying. Read the Docs guide's tabs topic before building, create the planned tabs when the doc is born where possible, and add new tabs as the cram goes on rather than appending to an old one.

**Tabs follow the example, not necessarily the chapters.** Maya's tabs were ordered "in the order an accountant works": opening balance sheet → the year's events → journal entries → adjusting and closing → revenue recognition → bank reconciliation → receivables → inventory → financial statements → cash flows → ratios → practice case. That's roughly the textbook's order too, but the principle is the example's own natural flow (what you'd do first, what depends on what). One tab can cover parts of several chapters, and one chapter can spread over several tabs. Decide what reads best for this course and this example; chapter-by-chapter is fine when it's genuinely the clearest.

Fixed tabs, at the top:

1. **Start Here.** Title, date and the student's name. Then:
   - one paragraph introducing the example ("one fictional company followed through one full year…") and that every number ties across tabs;
   - **a table of every tab**: tab (linked), what's in it, which chapter(s), and which study day it's for;
   - **how to use it with the plan** (read the matching tab before practising; when a problem is confusing, find the same situation in the example and compare);
   - **the one idea behind everything**: one or two sentences that tie the whole course together;
   - an introduction to the example that also teaches the course's opening material (for accounting: the business, its form of organization, the three types of activity, who reads its statements and what each wants, which standards it uses, the statements it prepares), with tables wherever things are compared.
2. **Study Schedule.** See `schedule-format.md`.
3. **Exam Notes.** See `exam-notes.md`. Near the top because it's reread most.

Then the **content tabs**, numbered in reading order (1., 2., 3. …). Each content tab:

- opens with one sentence on what it shows and where it sits in the story;
- teaches the topic **through the example**, step by step: the rule, then the example's version of it, then the numbers worked in full;
- traces every number to its source (an event number, an earlier tab);
- uses tables for anything with a shape (ledgers, schedules, comparisons, a rule set against its exceptions);
- flags where an alternative rule would change the answer (e.g. "under IFRS this line would move to investing");
- ends with the result that later tabs use.

Then **practice tabs** where they help, named after the tab they support (e.g. "10a. Cash Flow Practice"): a second, smaller example with simpler numbers for a topic the student found hard. And a **practice case tab** in the course's case format, if the course has cases.

## Tailor it to the subject

The running example above is what worked for a numbers course. Other courses need a different backbone:

- **Quantitative courses** (accounting, finance): the example carries numbers end to end (statements, schedules, models), and the tabs are worked calculations.
- **Graph courses** (economics): the example is one market or firm followed through each model; every tab leads with its graphs, then the tables and numbers behind them.
- **Conceptual courses** (management, marketing): the example is a company or situation followed through each framework; tabs apply each framework to it in prose and tables. Don't add calculations the course doesn't test.
- **Story and history courses** (business history, management, policy): the backbone is usually the course's own cases and themes, in the order the course teaches them, rather than one invented example. Each tab tells its cases as chains (setup → what happened → why → why it matters for the course), defines every term in plain words, and puts look-alike ideas side by side. Dates only where the exam tests them. No worked calculations.
- **Mixed courses:** combine what each part needs.

## Small interactive tools

When a topic is about sorting or classifying (which section an account goes in, which method applies), a small interactive page can help more than prose: e.g. a sorter where the student tags items and gets checked, or a map of every item showing where to find its number and which line it becomes. Build one only when it fits.
