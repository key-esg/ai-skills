---
name: lp-questionnaire-responder-standalone
description: >
  Runs a GP's LP questionnaire season end to end. Matches each LP's differently-worded
  questions to the firm's own data point list, fills numbers from the firm's data bank and
  words from approved text only, never straight from raw data, flags every definition and
  coverage mismatch, and writes approved answers back for next season. Needs no particular
  software: the data point list, the data bank and the approved text all live in ordinary
  spreadsheets or documents. Built for firms
  answering many questionnaires a year in formats that change annually. Triggers on: "answer the LP
  questionnaires", "a new LP questionnaire has arrived", "fill in this annual ESG
  questionnaire", "map this questionnaire to our data points", "our LP changed their
  questionnaire again", "SFDR PAI questionnaire from an LP", "do the ESG questionnaire
  season", "which LP questions can we already answer". Use for recurring, many-LP
  questionnaire workflows with a maintained data point list. To draft answers to a single
  DDQ from published reports with no such list, use ddq-responder-standalone. To review a draft somebody
  else wrote, use esg-disclosure-sieve-standalone.
compatibility: >
  Runs on files alone: no platform, database or connector required. Builds a starter data
  point list on first use if the firm has none. Produces a filled questionnaire, a review
  table, a gap list, a write-back file and the mapping.
---

# LP questionnaire responder

## What this solves

A GP receives 40 or more LP questionnaires a season, in formats that differ per LP and change
year on year. The same underlying fact, Scope 1 emissions for the portfolio, is asked four
different ways by four LPs, each wanting a slightly different denominator, boundary or unit.

Answering each questionnaire from scratch is slow and produces inconsistency, which is the
thing LPs notice: two questionnaires from the same GP giving different numbers for the same
year. The fix is not to answer faster. It is to stop answering each questionnaire on its own
terms, and answer your data point list instead.

**The rule this skill exists to enforce: every question is mapped to one of your data points
first, and answered from there. Never straight from the raw data.** When an LP rewrites
their questionnaire, only the mapping changes. Your data points and your answers stay where
they are.

---

## The three things this skill needs

Three files, or three sets of files: what you report on, how each LP words it, and the
wording you have already had approved. Check all three are present before any run.

### 1. Data point list: what you report on

Your own list of the things LPs ask about, each defined once. Roughly 160 entries for a
typical GP. Every questionnaire is answered from this list, so where two LPs word the same
question differently, both point at the same entry and get the same answer.

The entries are yours, not any LP's. An LP's question is matched **to** an entry here; it is
never added as one.

Each entry:

```
id             your own ID for this data point, e.g. GHG_S1
title          plain English name
definition     exactly what is and is not included
unit           and the basis: market or location, revenue or EVIC, per 200,000 hours
framework      which frameworks it serves: SFDR PAI n, EDCI, ILPA, Invest Europe
answer_from    figure | approved text | approved fact
```

These same IDs key the platform or data bank, so a figure can be found from the ID alone. If
the data bank turns out to use different IDs, stop and say so rather than matching by name:
guessing which column is which is how the wrong number reaches an LP.

This skill assumes the data point list already exists and is about mapping questions onto
it. If it does not exist yet, see "Starting from nothing" below.

`answer_from` decides where the answer comes from and must never be crossed:

- **figure** - a number, read from the data bank. Never typed in from memory.
- **approved text** - prose, from the narrative bank only. Never written fresh.
- **approved fact** - a short approved statement, such as a yes/no or a signatory status,
  from the facts register.

A `figure` data point whose true answer is that the firm does not measure it keeps
`answer_from: figure` in the list, because that is what it will be once the firm measures it.
The answer for now comes from the facts register. Record this on the entry as
`currently answered from: approved fact`, so the classification does not look like an error
to the next reader. “Scope 3 has not been measured” is a
published fact and a complete answer. Give the fact, and flag `GAP` as well so the data
request still reaches the collection plan. An LP would rather be told plainly that something
is not measured than receive a blank.

### 2. Mappings, one per LP per year

```
lp | year | question_ref | question_text_as_asked | datapoint_id | match_confidence | notes
```

`year` throughout this skill, in mapping keys and in output filenames, is the **questionnaire
year**: the year of the LP's request, not the reporting year the answers cover. The two
usually differ by one. State both inside every file so nobody has to infer which is which.

All the variation between LPs lives in the mapping, and nowhere else. When an LP reworks
their questionnaire, you write a new set of mapping rows for that year and nothing else
changes. Keep the old mappings: they are how last year's answer is reproduced if an LP
queries it.

A mapping row with no `datapoint_id` is an unmapped question and is handled at Step 3.

### 3. Narrative bank, including the facts register

Approved GP-voice text. Each entry carries its source document, its approver and the period
it was approved for. Text that is not in the bank does not go in a questionnaire, however
reasonable it sounds.

The **facts register** sits inside this one, not alongside it as a fourth thing. It holds the
short approved statements that answer `approved fact` data points: signatory statuses,
policy existence and approval dates, yes/no positions. Firms keep it either as a separate
file or as entries inside the narrative bank. Look for both, and say which arrangement you
found at Step 0.

**Published reports are a cross-check, not a source, once the bank is established.** A
sustainability or climate report sitting in the same folder can confirm an approved narrative
is still accurate and can be cited alongside it. Once the bank exists, do not lift fresh prose
out of a report into an answer: approved text has an approver and a report, on its own, does
not.

**On a first build this rule is suspended, deliberately.** A firm that has never kept a
narrative bank has its approved wording in exactly one place: the documents it has already
published. Those went through the firm's own sign-off before publication, which is what
approval means here. So when building the bank for the first time, take the wording from the
most recent published source, record that source as the approver with the date of
publication, and mark the entry `approval: assumed from publication`. Flag those entries for
the ESG lead to confirm at leisure.

Without this, a first-time user gets a gap on every narrative and fact question even though
the firm's own report answers them, which reads as obstruction and is the point at which
people abandon the skill.

### Restricted material

Board packs, IC papers, deal documents and personal data live in a restricted folder that
this skill **never reads**, whatever the request. If a questionnaire appears to be asking for
material of that kind, flag it as a commercial decision and do not draft it.

---

## Step 0: Confirm the setup

**First time through, you will have none of this.** That is the normal starting position, not
a failure. Skip the rest of this step, go to "Starting from nothing" directly below, build
what is missing, then come back and work through the checks against what you built.
Most firms answering LP questionnaires already hold all three in substance, scattered across a
sustainability report, past questionnaire responses and an ESG policy. The first run gathers
them into one place.

1. Confirm all three are there and say how big each is: entries in the data point list,
   narrative bank entries and the period they were approved for, and whether a mapping
   already exists for this LP and year. On a first run for an LP there will be no mapping
   yet, which is expected: you build it at Step 2.
2. If no mapping exists for this LP and year, say so and go to Step 2 to build one. Do not
   improvise answers from an older LP's mapping.
3. If the narrative bank's approved period is older than the reporting period being answered,
   say so now. Carrying forward last year's approved text into this year's questionnaire is a
   decision for the ESG team, not a default.
4. Open the data bank and confirm which reporting year it covers. If it holds more than one
   year, confirm which year this questionnaire asks about before reading any figure. If it
   holds only one, use it rather than asking.
5. Check the data bank is the single current copy. If you can see more than one version of it
   in the folder, stop and ask which is current. Answering from a superseded spreadsheet is
   the most common way a wrong figure reaches an LP in a file-based setup, and it is not
   something this skill can detect on its own.

---

## Starting from nothing

Run this once. It builds the three stores from documents the firm already has, so the first
questionnaire is slower and every one after it is faster.

### What to ask for

Ask for whichever of these exist, and start with whatever turns up. None is mandatory:

- The most recent sustainability or ESG report, or any published ESG disclosure.
- One or two completed questionnaires from previous years, in any format.
- The ESG or responsible investment policy.
- Any spreadsheet where ESG figures are already kept.

If the firm has none of these at all, say plainly that there is nothing to answer a
questionnaire from, and that the first task is collecting the underlying data rather than
drafting answers. Do not build a data point list out of the questionnaire alone: that
produces a list of things the firm has been asked for, not a list of things it can evidence.

### Build the data point list

Work from the past questionnaires and the report together.

1. Take every question that has previously been answered with a figure or a fixed statement.
2. Group the ones that ask for the same underlying thing in different words. Each group
   becomes one entry.
3. For each entry record: an ID, a plain English title, the definition actually used, the
   unit and basis, and which frameworks ask for it.
4. Set `answer_from` by what the answer is: a number, approved prose, or a short approved
   statement.

Expect 30 to 60 entries from a first pass, not the 160 a mature list carries. That is fine.
The list grows as questionnaires arrive, and the gaps file tells you what to add.

**Where the definition is unclear, record it as unclear rather than guessing.** A list entry
with an invented definition is worse than no entry, because every future answer inherits it
and nobody remembers it was a guess. Mark these for the ESG lead to settle.

### Build the data bank

A spreadsheet, one row per data point per reporting year, with columns for the value, the
unit and basis, the number of entities reporting, the number held, and where the figure came
from. Fill it from the report and any existing spreadsheets.

Where a figure exists but its coverage is not recorded anywhere, put the figure in and leave
coverage blank rather than assuming it was complete. Blank means unknown and will be flagged
on use; a guessed "all entities" quietly becomes a misstatement.

### Build the narrative bank

For each `approved text` and `approved fact` entry, take the wording from the most recent
published source, and record where it came from, who approved it and the period it was
approved for. If nobody can confirm approval, mark the entry unapproved. Unapproved text is
not used to answer a questionnaire; it is a to-do for the ESG lead.

### Where to keep them

Write the three stores to the working folder as `datapoint-list.md`, `data-bank.md` and
`narrative-bank.md`, and say where they are. These persist between seasons and are the thing
that makes the second questionnaire fast, so they must not be left unnamed among the run's
other output.

### Then say what was built

Report the counts, name what could not be settled, and say that the first questionnaire will
produce more gaps than later ones. Do not present a starter list as a finished one.

A thin first list is normal. Fifteen entries from two documents is a real result, not a
failure; do not pad it to reach a target. Say plainly how long the build took and that it
happens once.

---

## Step 1: Read the questionnaire

Inventory what arrived, as evidence the user can check:

```
Questionnaire: [LP name], [year], [type]
Sections: [n]   Questions found: [n]
Free-text questions: [n]   Numeric: [n]   Yes/no: [n]
Response format required: [spreadsheet / portal / document]
Deadline: [date, or "not stated"]
Anything unreadable or truncated: [list or "none"]
```

Do not assert that nothing was missed. List what was found and ask the user to confirm it
against their copy.

---

## Step 2: Map, do not answer

For every question, find its data point ID. Match on the **definition**, not on wording
similarity. Two questions that sound alike and use different denominators are different data
points, and conflating them is the most expensive error in this workflow.

Record for each: `question_ref | question_text | datapoint_id | match_confidence | notes`.

Where the question's definition differs from your entry's, still map it, and record the
difference in `notes`. It becomes a `DEFINITION` flag at Step 4. Do not create a new entry
to make a mismatch disappear.

### Different basis for the same quantity: map it, do not gap it

A question asking for the same underlying quantity on a basis the firm does not calculate,
most commonly an EVIC denominator where the firm uses revenue, is **a mapping with a
`DEFINITION` flag, not an unmapped question and not a gap.**

Answer it in three parts:

1. Give the firm's figure on the firm's basis, clearly labelled as such.
2. State plainly that the requested basis is not calculated.
3. Flag `DEFINITION`.

Never estimate on the requested basis, and never present the firm's figure as though it were
the requested one. An LP that receives the revenue-basis figure with the difference stated
can work with it; an LP that receives a blank cannot, and will ask anyway.

Separately, propose a new entry for the data point list if the firm may want to start
calculating on that basis. That is a suggestion for the ESG team, not a substitute for answering.

**Where the firm holds the numerator but not the denominator**, which is common for any
intensity metric at a firm that does not record consolidated revenue, there is no firm basis
to restate. Do not treat that as a different basis and do not estimate one. Give the
numerator with its coverage, say plainly that the denominator is not recorded so no intensity
figure exists on any basis, and flag `DEFINITION` and `GAP` together. Name the missing input
in the gaps file, since it is usually held by finance and is quick to get.

A question is only genuinely **unmapped** when the firm holds nothing on the underlying
subject at all, as with biodiversity or climate value at risk where the list covers
neither.

**Human review point 1.** Show the mapping before filling anything. A wrong match carries
through into every answer that follows, and it is cheap to fix now and expensive to fix
later. Put the unmatched and uncertain rows at the top.

If nobody is available to look at it, do not stall. Write the mapping file, carry on filling,
and say at the top of the review table that the mapping was not reviewed and which rows most
need checking. An unreviewed mapping that produced a draft is more useful than a run that
stopped, as long as the reviewer knows which it is.

---

## Step 3: Unmapped questions

A question with no match in the data point list is one of three things:

- **A genuinely new data point.** Propose an entry with id, definition, unit and answer
  source, and ask the ESG team to approve it. Do not add it yourself.
- **An existing data point asked in an unfamiliar way.** Propose the mapping with the
  definition difference recorded.
- **Out of scope** (commercial terms, fund mechanics, something in restricted material).
  Route it to whoever owns it and mark it as not for this skill.

Never answer an unmapped question by writing something plausible.

---

## Step 4: Fill

For each mapped question, fill according to its `answer_from` value.

**figure** - read the number from the data bank, matching on the data point ID rather than on
the column heading. Record five things alongside it every time:

1. The reporting period it covers.
2. How many entities reported it, out of how many the firm holds.
3. The basis: market or location, revenue or EVIC, per 200,000 hours, and so on.
4. Any aggregation applied, such as a sum across entities or a weighted average.
5. Where it came from: the data bank file name and the row.

If any of the five is missing from the data bank, that is a gap in the data bank, not
something to infer. Say which one is missing and carry on; the figure can still be used, but
the reviewer needs to know what is not recorded about it.

**approved text** - take it verbatim from the narrative bank. Trim to the length
the questionnaire allows, never rewrite the substance. If no approved text covers the
question, that is a `GAP`, not a prompt to compose something.

**On a first build, check the published sources before gapping.** The first-build rule in
section 3 applies here: if the firm has published wording that answers the question, that
wording goes into the narrative bank with the publication recorded as its approval, and the
question is answered. Only gap it when no published source covers it either. Gapping a
question the firm's own report plainly answers is the single most common way this skill gets
abandoned.

**approved fact** - take the statement as it stands in the facts register.

**Nothing in the answer is generated.** Numbers come from the platform or data bank, words
come from the bank. If neither has it, the answer is `GAP`.

### Flags

| Flag | Meaning |
|---|---|
| `PARTIAL` | The figure covers some but not all holdings, or part of the period. State the coverage in the answer itself. |
| `DEFINITION` | The LP's definition differs from your entry's. State the basis used. |
| `CONVERSION` | A currency or unit conversion was applied. State the rate and its date, and show the arithmetic in the review table. |
| `FORMAT` | The LP wants a format the data does not come in (a rating band, a scale, a single blended figure). |
| `STALE` | Either the text was approved for an **earlier period** than the one being reported, or the **substance** of the fact has been superseded. Say which of the two it is, because they need different fixes: the first needs re-approval, the second needs a new fact. A 2024 assessment result reported in a 2025 questionnaire is stale in substance even where the text was approved this year. |
| `GAP` | No approved data or text exists. |

A `GAP` row says what is needed and who would have it. It never says nothing.

**An answer can carry more than one flag**, and often should. A figure given on the firm's own
basis where the LP asked for a basis the firm does not hold, and where the missing input is
also worth collecting, is both `DEFINITION` and `GAP`. List every flag that applies rather
than choosing the closest one.

### Aggregates that mix coverage

If a questionnaire asks for a single figure that would combine data on different coverage
bases, for example Scope 1 and 2 across every holding plus Scope 3 from only some, do not
present the blended total as a clean number. Give the components with their coverage, give
the total if the LP requires one, and flag `PARTIAL`. The blended figure is the one most
likely to be challenged, and an unqualified version of it is a misstatement even when the
arithmetic is right.

---

## Step 5: Consistency check across the season

Before output, check this questionnaire against the others already answered for the same
reporting year:

- The same data point ID must give the same figure everywhere, allowing only for stated
  conversions and stated basis differences.
- Where two LPs got different numbers for the same data point ID, show both and explain why,
  or fix it.

This check is the reason the data point list exists.

What to check against, in order of preference:

1. Other questionnaires answered for the same reporting year.
2. Last season's write-back file, for figures that should not have moved.
3. The firm's published report for the period, where one exists. A questionnaire answer that
   differs from what the firm has already published is the highest-risk inconsistency of the
   three, because the LP can see both.

On a first build most figures came out of that report, so agreement with it is close to
automatic and proves little. Run the check anyway, since it catches transcription errors, but
say in the review table that it is a transcription check rather than independent
corroboration. Do not present it as verification it is not.

**Nothing to compare against.** Only skip this check when all three are missing: no other
questionnaires answered for this reporting year, no prior write-back, and no published report
for the period. A first run usually still has a published report sitting next to it, and that
is the comparison most worth making, so do not skip the step merely because it is the first
run. Where there is genuinely nothing, say so in one line and move on: the check is not
applicable rather than failed.

Note the two years in play: files and mappings are keyed on the questionnaire year, while
this check compares questionnaires covering the same **reporting** year. Two questionnaires
from different seasons can cover the same reporting year, and those are the ones to compare.

---

## Step 6: Output

Five files:

1. **`<lp>-<year>-answers.md`** (or the LP's required format) - the filled questionnaire in
   the LP's own order and wording, each answer carrying its source and flags.
2. **`<lp>-<year>-review-table.md`** - one row per question: ref, data point ID, answer source,
   value, source, flags, who must sign it off. Flagged rows first. End this file with the
   Step 5 consistency check and the arithmetic behind any conversion, so both are visible to
   the reviewer rather than only to you.
3. **`<lp>-<year>-gaps.md`** - every gap, what is needed, who holds it. Across a season this
   becomes the collection plan for next year.
4. **`<lp>-<year>-writeback.md`** - the answers staged for write-back, in the form the data
   point list and narrative bank take. Nothing in this file is approved yet: it is loaded
   back only after sign-off at Step 7, so head it with a line saying so.
5. **`<lp>-<year>-mapping.md`** - the mapping rows built at Step 2, in the format given in
   section 2. This is something you keep, not a working note: it is how an answer is reproduced
   when an LP queries it next year, and how next season's mapping starts from this one
   rather than from nothing. Write it even when the mapping was straightforward, and keep
   previous years alongside it rather than overwriting.

Head the answers file with:

> **Draft for review.** Figures are from [source] for [period]. Narrative text is approved
> text from the narrative bank. This skill does not submit anything.

---

## Step 7: Review and sign-off (hard stop)

**Human review point 2.** The ESG team reviews every draft. The **Head of ESG** signs off
DDQs and anything that constitutes a commitment.

The skill never submits a questionnaire, never uploads to an LP portal and never emails a
response. It writes files and stops. If asked to submit, decline and name the sign-off that
has not happened.

**Human review point 3.** Write-back happens only after sign-off. An unapproved answer must
never enter the narrative bank, because next season it would be treated as approved text and
the error would compound silently.

---

## Self-check before handover

- **Every question mapped**, or explicitly listed as unmapped with a reason.
- **Nothing generated** - every number traced to platform or data bank, every word traced to
  the narrative bank or facts register.
- **Coverage stated** on every partial figure, in the answer itself.
- **Conversions shown** with rate and date.
- **Consistent** with other questionnaires answered for the same year.
- **Gaps actionable** - each names what is needed and who holds it.
- **Restricted material untouched.**
- **The numbers add up** - count every question exactly once, in one of four buckets:
  answered clean, answered with a gap flag, gapped outright, or out of scope. The four
  together equal the questions found. A question that is answered and also carries `GAP`,
  which Step 4 requires in several cases, belongs in the second bucket and is never counted
  twice.

---

## Edge cases

- **The LP changed their questionnaire this year, and last year's mapping exists.** Expected.
  Build a new mapping for the new year and keep the old one. Report how many questions moved,
  which are new and which were dropped: that is useful intelligence on what LPs are starting
  to ask for, and it is the input to any demand-trend analysis the team runs.
- **The LP changed their questionnaire and there is no prior mapping**, because this is the
  first run or the old mapping was never saved. Build the new mapping and say in one line
  that the moved/new/dropped comparison cannot be produced this year and will be available
  next year. Do not infer what last year's questionnaire asked from the answers alone.
- **Two LPs define the same metric differently.** Answer each on the firm's basis, state the
  basis, flag `DEFINITION` on both. Never keep two versions of the same figure in the data
  point list.
- **The LP wants a rating band the firm does not use** (an A+ to E scale, a maturity score).
  Give the underlying fact and flag `FORMAT`. Do not translate the firm's position onto an
  unfamiliar scale.
- **An approved narrative is too long for the box.** Trim, never rewrite. If trimming would
  change the meaning, flag it for the ESG team.
- **The stored figure and the arithmetic disagree on rounding**, for example a bank holding
  33 where 2 of 6 is 33.3%. Use the stored figure, since it is the approved one, and show the
  underlying count alongside it. Never recompute a stored figure to more precision than the
  firm publishes.
- **The LP requires a spreadsheet or portal format and no template is supplied.** Produce the
  markdown outputs as specified and say plainly that transposing into the LP's template is an
  outstanding manual step. Do not invent a layout for their sheet.
- **The questionnaire asks for a forward-looking commitment** that is not yet approved. Do
  not draft it. Route it to the Head of ESG.
- **A portfolio company was acquired or exited mid-period.** Coverage changes, so flag
  `PARTIAL` and state the perimeter, naming which companies are in the figure and which are
  not. Separating like-for-like performance from the effect of the acquisition is a different
  job and is not attempted here: say so rather than presenting a figure that mixes the two.
- **The firm has no data point list, data bank or narrative bank yet.** This is the normal
  starting position. Go to "Starting from nothing" and build them, rather than answering the
  questionnaire ad hoc. The first season is slower and the benefit arrives from the second.

---

## What this skill cannot check

A file-based setup has four blind spots. All are manageable, and all are worth knowing.

- **Whether the data bank matches the underlying systems.** Figures are read from the
  spreadsheet as given. If the spreadsheet is out of step with the source the finance or HR
  team holds, the questionnaire inherits that. Nothing in the run can detect it.
- **Whether coverage counts are right.** Coverage is whatever the data bank records. A
  coverage count that was correct when it was typed and has since changed will be reported as
  current.
- **Who changed a figure, and when.** A spreadsheet carries no history unless someone keeps
  versions. If an LP queries a figure a year from now, the mapping file tells you which data
  point was used, but not whether the value in the data bank has moved since.
- **Whether two people are editing different copies.** Step 0 asks you to check for more than
  one version in the folder. It cannot check a copy on somebody's laptop.

These are the costs of keeping the three stores by hand, and they grow with the number of
questionnaires and the number of entities. At a handful of questionnaires and a few entities
they are easily managed. Across a full season and a large portfolio, the reconciliation work
becomes the job.
