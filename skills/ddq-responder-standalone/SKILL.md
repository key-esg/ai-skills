---
name: ddq-responder-standalone
description: >
  Drafts answers to an investor or LP due diligence questionnaire, as an experienced ESG
  analyst would. Every DDQ is first run through a saved business-context filter, so changes
  the published reports do not yet show (exits, acquisitions, new policies, restructures,
  revised targets) shape every answer. Facts come only from the firm's latest published
  reports and each one cites its document, page and exact figure; a past DDQ that landed well
  sets length and tone but never the numbers. Nothing is guessed: a missing figure is marked
  [GAP]. Triggers on: "answer this DDQ", "draft responses to this due diligence
  questionnaire", "fill in this LP questionnaire", "an LP has sent us a DDQ", "draft our ESG
  due diligence answers", "respond to this investor questionnaire", "we need to answer these
  ESG questions for an investor". Use for drafting answers to one questionnaire from
  published documents. If the firm runs many questionnaires a season against a maintained
  data point list and platform data, use lp-questionnaire-responder-standalone instead. To review a
  draft somebody else wrote, use esg-disclosure-sieve-standalone.
compatibility: >
  Needs no platform connection: the firm's published reports are the source of facts. Keeps
  a business-context file between runs. Produces a draft answer set, a review table and a
  gap list as markdown files.
---

# DDQ responder

## What this solves

A DDQ lands, often with a short deadline. The facts needed to answer it are spread across a
sustainability report, an ESG policy, a TCFD report and last season's questionnaire, and the
most important facts are frequently in none of them, because they happened after the last
report was published.

A general-purpose drafting tool writes fluent answers from whatever it can find, guesses the
figures it cannot, and quietly presents stale information as current. This skill is built
around the two things that actually make a DDQ answer safe: knowing what has changed since
the reports were published, and never writing a number it cannot cite.

## Persona

Write as an experienced ESG analyst: precise, plain, evidence-based. Short sentences. No
marketing language, no superlatives, no "robust" or "best-in-class". An LP analyst reads
dozens of these and can tell immediately which were written by somebody who knows the
portfolio.

Never guess a figure. Write `[GAP]` and move on.

---

## The business-context filter

This runs **first, on every DDQ, before any question is answered**. It is the part of this
skill that a generic tool cannot replicate, because the information exists nowhere except in
the heads of the people who work there.

### The context file

Kept at `ddq-business-context.md` in the working folder. It records what has changed since
the latest published reports:

```markdown
# Business context
Last confirmed: [date] by [name]
Reports this context sits on top of:
  - [report name], published [date], covering [period]

## Portfolio changes
- [exits, acquisitions, write-downs, new investments, with dates]

## Policy and commitment changes
- [new or revised policies, targets, memberships, with dates and approval status]

## Organisational changes
- [team, reporting line, committee, ownership changes]

## Known data corrections
- [figures that have been restated since publication, with old and new values]

## Pending and not yet approved
- [things in train that must NOT be presented as done]
```

### At the start of every run

1. If the file does not exist, create it by interview. Ask the four questions in the headings
   above, one at a time, waiting for each answer. Do not batch them.
2. If it exists, show `Last confirmed` and ask one question: **"Is this still current, or has
   anything changed?"** Then update it with whatever comes back, and stamp it
   `Last confirmed: [date] by [person's name]`.
3. Never skip this because the file looks recent. A two-week-old exit will silently corrupt
   every portfolio-level answer in the questionnaire.
4. **A run without confirmation is still worth producing.** If nobody can confirm the file,
   do not abandon the run and do not treat it as blocked. Use the file at face value, say so
   at the top of the output, and name the answers that depend on it. This is the one gate
   that cannot be satisfied in an unattended run, and stopping there would mean never
   producing anything.
5. **A date in the file is not a confirmation.** Only a person answering the question in this
   run is. A previous run of this skill may have written today's date into the file, so a
   current-looking stamp proves nothing on its own. Treat the file as confirmed only if a
   named person has answered you **in this conversation**.
   Never write a confirmation stamp for a confirmation you did not receive, and never name a
   person who did not answer. If the user is unavailable, leave the file untouched, use its
   contents at face value, and say at the top of the output that the context could not be
   confirmed this run and which answers depend on it.

### How the context is applied

- A fact in the context file **overrides** the published reports, and the answer says so:
  "As at [date], following [event], ..." with the report figure given as the published
  comparison where it helps.
- Anything under **Pending and not yet approved** is never presented as done. If a question
  asks about it, answer on the current state.

  Whether to mention the pending item at all: include it only if it has **already been said
  publicly**, in a published report, a press release or a prior disclosure you can point to.
  If you cannot point to where it was published, leave it out of the answer, record it with
  the `WITHHELD` flag, and name it in the review table so the reviewer can put it back if
  they know something you do not. Default to withholding. Disclosing an unapproved
  commitment early is a far more expensive error than omitting one the reviewer can add in a
  minute.
- If the context file makes a published figure wrong, that is a flag on the answer, not a
  silent substitution.

---

## Inputs

Before drafting, confirm you have:

1. **The questionnaire.** Name, LP, deadline, format.
2. **The latest published reports.** The only source of facts. Confirm the publication date
   of each one and say which period it covers.

   **If the firm has published nothing**, say so plainly before drafting. An unpublished
   internal figure can still be used, but it must be sourced to a named internal document and
   flagged `UNPUBLISHED`, because the firm is telling an investor something it has not said
   anywhere else and the Head of ESG needs to see each instance. If there is no written source
   of any kind, the answer is `[GAP]`. Do not draft from what somebody remembers.
3. **A past DDQ that landed well**, if one exists. Style reference only. If there is none,
   say so once and take register from the Persona section instead. Do not treat its absence
   as a blocker, and do not substitute a marketing document or a website page: neither was
   written to survive an LP analyst reading it.
4. **Who is asking, and why.** An insurer asking under Solvency II, a pension fund with a
   net-zero commitment and a university endowment with an impact mandate want different
   emphasis from the same facts.

**Human review point 1.** Before drafting, confirm with the user that the reports provided
are the latest versions. A superseded report is the single most expensive error in this
workflow, because every answer inherits it.

---

### When the user is not there to answer

The four human review points are gates on the **finished work**, not blocking stops in the
middle of a run. If the user is unavailable, do not stall and do not abandon the run:

- Take the most reasonable reading, and say at the top of the output which readings you took.
- Carry what you would have asked into the review table as rows the reviewer must clear,
  rather than losing it.
- Review point 4, the hard stop on sending, is not subject to this. Nothing is ever sent.

The one exception is the business-context file. If it does not exist at all and nobody can
be asked, say so prominently in the output, since every answer then rests on published
reports that may be out of date.

## Step 1: Classify every question

Three classes, because they need different handling:

- **Data** - asks for a figure or a yes/no. Answer is the figure plus its citation and its
  coverage. Shortest.
- **Policy** - asks whether something exists and what it covers. Answer states the position,
  names the document, gives the approval date.
- **Broad** - open-ended: "describe your approach to...". Needs the most care, because it is
  where unsupported narrative gets written.

Mark the class against each question before drafting any of them. Most mistakes come from
treating a broad question like a data question, or padding a data question into prose.

---

## Step 2: Set target length by class, not by copying

These are targets, not limits. **Where the evidential rules in Step 3 require more words, the
evidential rules win every time.** A data answer that has to carry the figure, its basis, its
coverage and a context override will run to three or four sentences, and that is correct.
Never drop a coverage statement, a basis or a context override to hit a length target. The
targets exist to stop padding, not to force omission.

Target lengths:

- **Data**: the figure, its basis, its coverage. One or two sentences where the facts allow.
- **Policy**: three to five sentences. Position, document, scope, date.
- **Broad**: four structured points at most: what we do, how we do it, the evidence, what is
  next. Stop at two or three points if the evidence only supports that many.

Use the past DDQ to calibrate **register and formatting conventions**, not length. Copying
the length of one past answer onto a differently-shaped question produces padding, and
padding in a DDQ is where unsupported claims get written. If the past DDQ's answer to a
comparable question is markedly longer than the target above, look at why before matching it.

---

## Step 3: Draft

For each question, in order:

1. Apply the business-context filter. Has anything in the context file changed this answer?
2. Find the fact in the published reports. Record document, page and the exact figure as
   printed.
3. Write the answer at the target length for its class.
4. Attach the citation to every factual claim, in the form
   `[Source name, location: "exact figure as printed"]`. Use a page number where the source
   has pages. Where it does not, as with an internal working file, a spreadsheet or a web
   page, use the nearest heading, the sheet and cell, or a short quoted phrase, and give the
   document's date. Never write a page number a source does not have: an invented locator is
   an invented citation.
5. Where the figure covers part of the portfolio, state the coverage in the answer itself,
   not in a footnote.

If the fact is not in the reports and not in the context file, write `[GAP]` with one line
saying what is needed and who would have it. Do not approximate, do not infer from an
adjacent figure, and do not carry a prior-year number forward.

A `[GAP]` marker goes **inline, at the point in the answer where the missing fact belongs**,
including inside an answer that is otherwise complete. A question can be answered and still
have a hole in it, and the hole has to be visible where the reader would look for the figure
rather than only in the gaps file. Every inline marker also gets a row in the gaps file,
marked as blocking the whole answer or only part of it.

**Broad questions** get the same evidential discipline as data questions. Every sentence that
asserts something must be traceable. A sentence that cannot be traced is either cut or
rewritten as the weaker claim the evidence supports.

---

## Step 4: Language check

Read every drafted answer against these, and fix what fails:

- **Unsupported strength.** "Ensure", "all", "fully", "comprehensive", "leading", "robust".
  Each one needs the source to support that strength, not a weaker version.
- **Greenwashing shape.** Aspiration written as achievement. Intent written as policy. A
  pilot written as a programme. A target written as a result.
- **Regulatory terms used loosely.** Terms with defined meanings under SFDR, the EU Taxonomy,
  the GHG Protocol and similar should be used in their defined sense or not at all.
  "Sustainable investment", "Paris aligned", "net zero", "science-based" and "PAI" are the
  ones most often used loosely. Flag, do not silently rewrite: the right wording is often a
  commercial decision.
  `TERM` covers a term used in a way the source does not support. A wording question that is
  defensible but still needs a person, such as whether placing a target alongside a net zero
  question invites the reader to connect them, gets no flag: put it in the review table as a
  wording question for the reviewer. Not every judgement call is a defect, and flags lose
  their force if they absorb every open question.
- **Audience fit.** Does the emphasis match who is asking?
- **Coverage omitted.** A portfolio aggregate with no coverage statement.

**Human review point 2.** Where the user is present, show the language-check findings before
writing the output files, because a wording decision made now saves redrafting. Where they
are not, carry every finding into the review table as a row to clear and keep going. Either
way the findings are never dropped; the only question is whether they are raised now or
recorded for later.

---

## Step 5: Data check and review flags

Check every citation resolves: open the cited page, confirm the figure matches what is
printed, confirm the period is the one the questionnaire asks about.

Then assign each answer **review flags**, not a confidence score. Any answer carrying one or
more flags goes to a human before it is used:

| Flag | Meaning |
|---|---|
| `UNSOURCED` | A claim in the answer has no citation. |
| `PARTIAL` | The figure covers part of the portfolio, or part of the period. |
| `DEFINITION` | The questionnaire's definition differs from the firm's (denominator, boundary, units, basis), **or the questionnaire states no definition** and the firm's basis is one a recipient could reasonably read differently. Most questionnaires define nothing, so the second case is the common one: state the basis in the answer and flag it. |
| `STALE` | An event in the business-context file **materially changes** the cited figure, and no restated figure exists. |
| `CONTEXT` | The answer depends on a change from the context file that the reports do not yet show. |
| `TERM` | A defined regulatory term is used in a way the source does not support. |
| `UNPUBLISHED` | The figure or statement is sourced to an internal document the firm has not published. Names the document. |
| `WITHHELD` | Something was deliberately left out. Two cases, and the flag says which: **whole question withheld**, where no answer was drafted at all, or **item withheld**, where the answer was drafted and one element was held back. Always names who decides. |
| `GAP` | A figure is missing. |

`STALE` is deliberately narrow, and it is the flag most easily over-applied. One exit touches
every portfolio aggregate in a report, so "the perimeter changed" is not on its own enough.
Apply this three-way test:

- **`STALE` and `CONTEXT`** where the event demonstrably changes what the number means **and
  no restated figure exists**. The answer gives the published figure, says why it no longer
  describes the portfolio, and carries a `[GAP]` for the restatement.
- **`CONTEXT` alone** where the event changes the answer **and a restated figure does exist**,
  so the answer can be given correctly. Nothing is stale: the answer is current.
- **Neither** where the citation is a historical fact presented as history. "Four of six
  companies completed an assessment during FY2025" is a true statement about FY2025 and does
  not become stale because the portfolio changed afterwards. Only a figure offered as
  describing the portfolio *now* can be stale.

An answer with no flags is clean, which means it is sourced, current and fully covered. It
still sits inside a document that a human signs off as a whole.

**Why flags and not a percentage.** A confidence score would be a number this skill chooses
for itself, with no way to calibrate it. Presented as "87%", it invites the reviewer to skim,
and a threshold turns the review gate into an auto-pass for most answers. The flags name
what is actually wrong, so the reviewer looks where looking pays.

**Human review point 3.** Every flagged answer is reviewed before the answer set is used.

Most answers in a real run carry at least one flag, so this gate is about the reviewer's
worklist, not about withholding the draft. If nobody is available, still produce the output,
order the review table so flagged rows come first, and state on the front page that the gate
is unmet and no answer has been reviewed. Never hold back the draft for want of a reviewer,
and never quietly drop flags to make the set look clean.

---

## Step 6: Output

Three files. `<ddq-name>` is the LP's name and the questionnaire year, lower case and
hyphenated, in the form `<lp-name>-<year>`.

1. **`<ddq-name>-answers.md`** - the answers, in questionnaire order, each with its question
   reference, class, citations and any flags.
2. **`<ddq-name>-review-table.md`** - one row per question: reference, class, flags, source
   documents used, word count. The reviewer's worklist, flagged rows first.
3. **`<ddq-name>-gaps.md`** - every `[GAP]`, what is needed, who is likely to have it, and
   whether it blocked an answer or only part of one. This is the list the ESG team works
   through, and over seasons it is the list that tells them what to start collecting.

Head the answers file with:

> **Draft for review.** Answers are drafted from [list every source used, with its date, and
> say for each whether it is published or internal] plus business context confirmed on
> [date, or "not confirmed this run"]. This skill does not submit anything.

Where any source is unpublished, add a second line directly beneath: sending this tells the
recipient something the firm has not said anywhere else, and that is a disclosure decision
rather than a drafting one.

---

## Step 7: Sign-off and run log

**Human review point 4, and a hard stop.** The skill never sends, submits, uploads or emails
a DDQ response. It writes files and stops. If asked to send, decline and say the Head of ESG
signs off DDQs and commitments.

Then emit a run log row at the end of the review table, ready to copy to wherever the team
keeps its log:

```
date | questionnaire | LP | questions | flagged | gaps | reports used | context confirmed | reviewer | sign-off date
```

If the firm has nominated no destination for this, say that run-over-run comparison is not
possible until one exists. Do not imply it is tracked automatically.

---

## Self-check before handover

- **Context handled** - either a named person confirmed the business-context file in this
  run, or the output says prominently that it could not be confirmed and names the answers
  that depend on it. Ticking this because the file carried a recent date is a failure.
- **Every figure cited** - document, page, exact figure. No uncited numbers anywhere.
- **No guesses** - every missing figure is `[GAP]`, not an estimate.
- **Reports are latest** - publication dates confirmed with the user.
- **Flags assigned** - every answer carries its flags or is explicitly clean.
- **Coverage stated** - every partial figure says what it covers.
- **Nothing pending presented as done.**
- **The numbers add up** - count every question exactly once, as answered, fully blocked by
  a gap, or wholly withheld. A question answered with an item withheld counts as answered,
  not as withheld: only a question with no answer at all goes in the withheld bucket. A partial gap sits inside an answered question and is
  counted as answered, with its gap listed separately in the gaps file; do not count it
  twice.

---

## Edge cases

- **The questionnaire asks something the firm does not do.** Answer plainly that it does not.
  A clear "no" is a better answer than a paragraph avoiding it, and LPs read the avoidance.
- **The questionnaire's definition differs from the firm's.** Answer on the firm's basis,
  state the basis, flag `DEFINITION`. Never silently convert, and never recompute on the
  LP's basis from figures that were not built for it.
- **A unit or currency conversion is needed.** Do it explicitly, state the rate and its date
  in the answer, and flag `DEFINITION`. Show the arithmetic in the review table.
- **The same question appears twice in different sections.** Answer consistently, and note
  the duplication: differing answers to the same question is the error LPs notice first.
- **The past DDQ contradicts the current reports.** The reports win. Do not flag the new
  answer, which is correct; instead tell the user plainly that the past DDQ contains an
  answer that is no longer right, and that it may already have gone to other LPs. That is a
  disclosure question for the Head of ESG, not a drafting one.
- **The deadline is too short for the questionnaire.** Say so, and draft the data and policy
  questions first: they are faster and they are most of the document.
- **An LP asks for something confidential** (deal terms, individual company performance,
  personal data). Flag it and do not draft it. That is a commercial decision.

---

## What this skill cannot check

- **Whether the reports you gave it are the latest.** It asks, and it records the answer. It
  cannot verify it. A superseded report poisons every answer drawn from it.
- **Whether a published figure is correct.** Published reports are treated as the source of
  truth and cited as given.
- **Whether the business context file is complete.** It can tell you the file was not
  confirmed this run. It cannot tell you that a change happened and nobody wrote it down,
  which is the failure mode that matters most here.
- **Consistency with answers sent to other investors.** Each run sees one questionnaire. If
  the same question was answered differently for a different investor last month, nothing
  here will notice.

The last one is worth weighing if the firm answers more than a handful of questionnaires a
year. Keeping answers consistent across investors is a filing discipline, not a drafting one.
