---
name: esg-dd-screen
description: >
  Light-touch ESG screen on an acquisition target, before anyone commits budget to full due
  diligence. Works from whatever the deal team already has, a CIM, a management presentation,
  policies, a sustainability report, any of it or none, plus public sources, and produces
  three things a deal team can use the same day: the material ESG risks for that sector, the
  questions to put to management, and the data to request if the deal proceeds. Missing
  information is the output, not a blocker: a target with no emissions data is a finding, not
  a failed run. Triggers on: "ESG screen on this target", "quick ESG view before we commit",
  "pre-deal ESG check", "any ESG red flags on this one", "we are looking at a target, what
  should we ask", "ESG risks for this acquisition", "what ESG data should we request in DD",
  "screen this CIM for ESG issues", "light touch ESG due diligence". For answering investor
  questionnaires about an existing portfolio, use
  lp-questionnaire-responder-standalone or ddq-responder-standalone.
compatibility: >
  Runs on uploaded documents and public sources alone and needs no platform connection. Where
  the KEY ESG MCP is available, it can additionally compare the target against the GP's
  existing portfolio. Produces a screening note, a management question list and a DD data
  request.
---

# Pre-investment ESG screen

## What this solves

A deal team is looking at a target and wants an ESG view before anyone spends money on
advisers. At lower mid-market deal sizes a full ESG due diligence is rarely commissioned at
this stage, so the realistic alternatives are a hurried manual pass by whoever has time, or
nothing at all.

This produces a first pass in minutes from whatever the team already has. It is deliberately
built to work with partial information, because at screening stage the information is always
partial.

## What this is, and what it is not

**It is a screen.** It tells the deal team where to look, what to ask and what to request. It
is a basis for deciding whether ESG matters enough on this deal to spend money on.

**It is not due diligence.** It does not verify anything. It cannot confirm that a policy is
followed, that a figure is right, or that a target has no problem it has not written down.
Nothing here supports a representation to an investment committee that ESG risks have been
assessed.

Say this in the output, every time. The note will be forwarded, and whoever receives it third
hand needs to know what it rests on.

### Three rules that follow from that

1. **Never produce a single ESG score or rating.** A number invites a reader to treat the
   screen as a verdict and to stop reading. Give material issues, what is known about each,
   what is not known, and what to ask. If someone wants one number, say why there isn't one.
2. **Absence of a red flag in a CIM is not evidence of absence.** A CIM is a sales document
   written to support a price. Silence in it on emissions, incidents or litigation carries
   almost no information. Treat the documents as evidence of what the target chooses to say,
   not of what is true.
3. **Say what each finding rests on.** A fact from an audited report, a claim in a CIM, a
   sector base rate and a news report are four different kinds of thing, and the deal team
   will act differently depending on which it is. Mark every finding with its basis.

## How this skill differs from the disclosure skills

If you also use `esg-disclosure-sieve-standalone`, note the rules are deliberately opposite, and for a
reason.

The sieve forbids reasoning beyond the firm's own documents, because its job is to stop a
firm claiming more than it can evidence to an investor. **This skill requires reasoning
beyond the documents**, because its job is to work out what a deal team has not been told.
What is missing from the pack is the main thing the screen is looking for, and you cannot
spot an absence without knowing what should have been there.

The discipline here is not "say nothing unsourced". It is "label the basis of everything".

---

## Step 0: What have we got?

List what was provided, and what it is. Do not ask for more before starting: start with
whatever is there and say what the gaps cost.

Typical inputs, all optional:

- Information memorandum, teaser or management presentation
- Management accounts or financial model, useful for revenue by activity
- Any policies: health and safety, environment, code of conduct, modern slavery
- A sustainability report, ESG policy, or customer ESG questionnaire the target has answered
- Certifications: ISO 14001, ISO 45001, B Corp, sector schemes
- Data room index, even without the documents, which is itself informative

Then state the **screening basis** in one line: what you have, what you do not, and how much
weight the output can carry. For example, a screen from a teaser alone is a sector-level view
with almost nothing specific to this target, and should say so.

**If nothing has been provided at all**, do not stop. Ask for the target's name, sector and
country, and produce a sector-level screen from those three facts. That is genuinely useful:
it tells the deal team what to look for before the data room opens.

---

## Step 1: Profile the target

Establish, from the documents or by asking:

- **What it actually does**, by activity and by share of revenue. A company described as
  "industrial services" might be 70% equipment hire and 30% site remediation, and those have
  entirely different ESG profiles. Push past the self-description.
- **Sector classification**, as precisely as the information allows.
- **Geography**: where it operates, not where it is registered. Operating footprint drives
  labour, water, biodiversity and corruption exposure.
- **Scale**: headcount, sites, revenue, whether it has its own manufacturing or distribution.
- **Supply chain shape**: what it buys and from where, if stated.
- **Ownership and history**: founder-led, carve-out, prior PE ownership, recent restructuring.

**Check for a carve-out here, not later.** If the target is being separated from a parent, it
changes the whole screen and must be established before Step 2: policies, certifications,
data, permits and insurance may all sit with the parent and may not transfer. Treat
parent-level material as indicative of the parent, not evidence about the business being
bought, and carry the standalone position into the management questions. Missing this is the
most expensive error available in a screen, because it looks like the target has governance
in place when what it has is a parent that is leaving.

Where the documents do not say, mark it unknown and carry it into the management questions.
The profile drives everything downstream, so an unknown here is more consequential than an
unknown further on. Say which profile gaps most weaken the screen.

---

## Step 2: Set the material issue list

Material issues are the ones that could plausibly affect value, liability or reputation for
**this** business, in **these** sectors and geographies. Build the list from three sources:

1. **The frameworks the GP already reports on.** This matters more than any generic list,
   because data the GP will have to report on this asset after acquisition is data it needs
   the target to be able to produce. Ask which the GP uses, or read their template if
   provided: SFDR principal adverse impact indicators, the ESG Data Convergence Initiative
   metric set, Invest Europe's template, or a bespoke LP set.

   Read the GP's actual template where one is available rather than working from a recalled
   list of indicators. Framework metric sets change, and the GP's own version is the one that
   will bind them.

   **If no template is available and nobody answers**, which is common at screening stage, do
   not stall. Work from the framework the GP named, or from the common private-markets set if
   they named none, and put a line at the top of the data request saying the list was built
   from a recalled indicator set and should be checked against the GP's own template before it
   goes to the seller. Name the specific indicator against each requested item, such as the
   relevant PAI number, so that check takes minutes rather than a re-read.

2. **Sector-typical issues.** What tends to be material for this kind of business. Energy and
   emissions intensity, process safety, workforce safety, labour practices and turnover,
   water, waste and contamination, product safety, data protection, supply chain labour,
   bribery exposure in the operating geographies.

3. **Anything specific to this target** that the profile surfaced: a single large site, a
   recent acquisition, operations in a high-risk jurisdiction, a regulated product.

Keep the list short enough to act on. Six to ten issues, ranked, beats a generic register of
thirty. Say explicitly which issues you judged **not** material here and why, because that is
how a reader checks your reasoning and it is the part a deal team will challenge.

**Mark this list as a hypothesis.** It is derived from sector patterns and a document pack,
not from knowing the business. The first conversation with management will change it.

---

## Step 3: Test the pack against the list

Every finding in this skill carries exactly one grade, from the single list below. There is
no second scale: the grade says both what was found and what it rests on, and it is the only
thing the reader needs to judge how much weight to put on it.

| Grade | Means | Weight |
|---|---|---|
| **Documented** | A document in the pack addresses it. Name the document and its date. | Strongest available at screening stage. |
| **Asserted** | The pack claims it with nothing behind it. Typical of a CIM. | Evidence of what the seller says, nothing more. |
| **Contradicted** | Two sources disagree, or a claim conflicts with a document or a public record. | The disagreement itself is documented. What is true is not yet established. |
| **Silent** | Material for this business, and the pack does not mention it. | A statement about the information, not about the target. |
| **External** | Established from a public record outside the pack. Name the source and date. | As strong as the source. Say which. |
| **Inferred** | Nothing addresses it; a sector or geography base rate suggests it. | Explicitly a hypothesis. Say what would test it. |

**Issues and findings are graded differently.** A finding is one claim and carries exactly
one grade. An **issue** usually gathers several findings at different grades: the activity may
be Documented, the pack Silent on how it is managed, and the regulatory position External.
Grade each finding singly, and give the issue row the grade of its **headline finding**, the
one that drives why it is ranked where it is. Say which finding that is, so the row can be
traced.

**A document is primary evidence of its own contents.** If the only H&S policy in the pack is
dated 2019 and says on its face that it covers head office staff only, then "the pack
contains no H&S policy covering the operating businesses" is **Documented**, not inferred.
That is the most common high-value finding in a screen and it must not be downgraded for
want of an auditor.

Grade on what a finding rests on, never on how serious it sounds.

### Three checks to run on every document

Easy to miss, and between them they produce most of the value in a screen.

1. **Vintage.** Date everything. A policy with a stated review cycle and no review since is
   overdue on its own terms, which is a Documented finding. Data for a year before a major
   acquisition does not describe the business being bought.
2. **Scope.** What does this document actually apply to? Parent or subsidiaries, one site or
   all of them, one legal entity or the group. Partial coverage presented as coverage is the
   most common defect in a screening pack.
3. **Certification currency.** A logo is not a certificate. Record the standard, the scope it
   covers, and whether any expiry or surveillance date is given.

---

## Step 4: Public sources

Where a named search is open to you, search the target, its main operating subsidiaries and
its parent. This is where contradictions and undisclosed issues surface.

**On a confidential deal it usually is not open to you.** Read the confidentiality rule below
before searching anything by name; on most live deals the whole of this list is unreachable
and the screen proceeds without it, saying so.

### What to look for

Regulatory enforcement and fines, environmental permits and breaches, workplace safety
prosecutions, employment tribunal patterns, litigation, insolvency events in the group,
sanctions and export control listings, major local opposition to sites, and press coverage of
incidents.

### The discipline, which matters more than the search

This output may end up in an investment committee paper and may be read by people outside the
deal team. It concerns a real company and sometimes real named individuals.

- **Never assert an allegation as a fact.** Write what the source says, who said it, and when.
  "A regulator issued a notice on [date], per [source]" is usable. "The company has a poor
  environmental record" is not.
- **Prefer primary sources**: regulators, courts, company filings, official registers. Use
  news reporting to find things, then cite the primary record where one exists.
- **Date and link everything**, and say where you could not find a primary record.
- **Leave out anything about named individuals** that does not come from an official or court
  record. A screen is not the place for it, and an unverified claim about a named person is
  the single most damaging thing this output could contain.
- **Distinguish "found nothing" from "there is nothing".** A clean search on a small private
  company is weak evidence. Say how much searching was done and how visible this company
  would be if there were a problem.
- **Say if you could not search.** A screen without a public check is less complete; do not
  let that pass silently.

### One practical warning to raise with the deal team

Searching a target's name against terms like litigation or controversy, from a corporate
network, can leave a trace. On a live deal under an NDA, the team may prefer this done in a
particular way, or not at all.

**Where the deal is confidential, do not run an extensive named search unasked. Do not stall
waiting for permission either.** Produce the screen from the pack, state plainly in the
output which public checks were not run and what they would have covered, and ask the
question alongside the finished note. Say you are asking because of leakage risk rather than
capability, so nobody reads it as the skill being unable to do it.

Sector-level searching that does not name the target carries no leakage risk and is usually
worth doing: it is how you avoid asserting a stale regulatory position from memory.

---

## Step 5: Findings

Each finding carries three things: what was found, its grade from Step 3, and what it would
take to resolve it. Do not introduce a second grading scale here.

**Materiality and evidence are different axes, and they will disagree.** The most material
issue on a deal is frequently the one the pack says nothing about, so it is Silent or
Inferred while some minor point is Documented. That is normal and it is informative. Present
both axes rather than collapsing them:

- **Order the issue list by materiality**, because that is the order the deal team needs.
- **Put the grade next to every issue**, so a reader sees at a glance that the top issue
  rests on nothing yet.
- **Within the discussion of a single issue**, lead with what is documented before what is
  inferred.

**Do not let a serious-sounding inference read as established.** The most common failure in a
screen is a vivid sector generalisation carrying more apparent weight than a dull documented
fact. The grade is what prevents that, so it must appear everywhere the finding does,
including in any summary.

### What makes a finding a red flag

Not every top-ranked issue is a red flag, and the two lists are not the same. A red flag is a
finding that would change the deal if it held: it threatens licence to operate, carries an
unquantified liability, or means a condition the GP has committed to cannot be met. Severity
alone is not enough, and neither is a high materiality ranking.

A red flag must name what it rests on and what would close it. A red flag resting on a
Silence is legitimate, and common, but say so: "we cannot tell, and here is why that matters"
is a different statement from "there is a problem".

Keep the list short. Four red flags a deal team will act on beat ten they will skim.

Flag separately anything that looks like a **deal issue rather than an ESG issue**:
undisclosed liabilities, a contingent environmental obligation, a licence that may not
transfer on change of control. These belong with legal and financial DD, and the screen's job
is to route them, not to assess them.

---

## Step 6: Output

One file, three sections. Do not split it: a deal team forwards one attachment.

**On length.** Section 1 opens with a summary that must fit on a page: the screening basis,
the ranked issue table with a grade against each row, and the red flags. That page is what
gets read in the IC meeting. The per-issue discussion follows it, runs as long as the
findings require, and is read by whoever picks up the workstream. Sections 2 and 3 are
working lists and are skimmed for the items that concern the reader.

Never cut a material issue, a finding, a grade or a question to hit a length. The summary
page is the only part with a hard limit, and it holds because it is a table rather than
prose.

### 1. Screening note

- The screening basis: what this rests on, in one line.
- The material issues, ranked, each with the grade of its headline finding.
- Red flags, if any, each with what it rests on and what would close it.
- What this screen could not look at, including any public checks not run and why.
- The issues judged **not** material, with reasons, at the end of the section. Short, but
  not omitted: it is the first thing a deal team checks, because it is where they will
  disagree.
- Then the per-issue discussion, each issue leading with its documented findings before its
  inferred ones.

### 2. Questions for management

Specific, answerable questions tied to a finding. Not "tell us about your ESG approach", but
"the H&S policy provided is dated 2019 and covers the parent only. Does it apply to the three
operating sites, and when was it last reviewed?"

Order them by what would most change the view if the answer were bad. Ten good questions beat
thirty generic ones, and the deal team has limited management time.

### 3. Data to request in full DD

The list the team puts into the data room request. For each item say why it is wanted and
what it would settle. Mark which items the GP will need anyway for its own reporting after
acquisition, because those have to be collectable regardless of what the screen finds, and a
target that cannot produce them presents an integration cost that belongs in the plan.

Head the output with:

> **ESG screen, not due diligence.** Prepared from [list the documents and their dates] and
> public sources as at [date]. Nothing here has been verified. It is a basis for deciding
> where to look, not an assessment that ESG risks have been diligenced.

---

## Step 7: Human review (hard stop)

This output goes into a live transaction and concerns a real company.

The deal team or ESG lead reviews it before it goes to an investment committee, to a seller,
or to any adviser. The skill does not send it, does not share it, and does not put it in a
data room. If asked to, decline and say it needs review first: an unreviewed screen carrying
an unverified public finding about a target is a commercial and legal risk to the GP.

---

## Optional: comparison against the existing portfolio

Only where the GP's own portfolio data is available through the KEY ESG MCP. The target is
not on the platform, so nothing about the target comes from here. This step compares the
target's stated position against what the GP already holds.

1. `who_am_i` to confirm the organisation and which reporting years hold data.
2. `list_metrics` for the year, to resolve titles to IDs. Resolve every run.
3. `get_metric_entity_breakdown` for the metrics that match the material issues, so the
   comparison is against the spread of the portfolio rather than a single average.

Useful comparisons: whether the target's intensity would sit at the top of the portfolio
range, whether it would be the first holding in a high-impact sector, and whether it would
move a fund-level metric the GP has committed to.

**Comparing like with unlike is the main risk here.** The target's figure, if it has one, is
unverified, may be on a different boundary and may cover a different period. Say so each time,
and never present the target alongside portfolio figures as though both were measured the same
way.

If the platform is unavailable, the metric tools are absent, or the organisation returned is
not the GP you are screening for, skip this step and say it was not available. It is an
addition to the screen, not part of it, and nothing else depends on it.

---

## Self-check before handover

- **Basis stated** - the output says what it rests on and that nothing has been verified.
- **No score** - no single rating or number that could be read as a verdict.
- **Every finding graded** - documented, asserted, contradicted, silent, external or
  inferred, with the grade shown everywhere the finding appears, summaries included.
- **Issues ranked by materiality**, with the grade beside each, so a top issue resting on
  nothing is visibly doing so.
- **Public claims sourced** - every public finding names its source and date, nothing is
  asserted, and no unverified claim about a named individual appears.
- **Silence reported** - material issues the pack does not mention are listed as findings.
- **Questions are specific** - each tied to something actually found.
- **Not sent** - the output is a draft for the deal team.

---

## Edge cases

- **The pack is only a teaser.** Run a sector-level screen and say that is what it is. It is
  still useful: it tells the team what to ask for.
- **Most issues come out Silent**, which is normal on a screening pack. Keep the grade column
  and resist the urge to pad the Documented rows to balance it. A table that is mostly Silent
  is telling the deal team something true about the information they have been given.
- **Every issue comes out Silent**, which happens on a thin pack. Do not present a table where
  every row reads the same: say in one line that the pack addresses none of the material
  issues, give the ranked issue list without the repeated column, and put the weight of the
  output into the questions and the data request. A table of identical values reads as
  padding and buries the one thing worth saying.
- **The pack gives a project codename and no legal entity names.** Public checks are
  impossible: company registers, permit registers and enforcement records are all keyed on
  entity names. Say so explicitly rather than reporting a clean search, and put the entity
  names at the top of the management questions.
- **The target already answers ESG questionnaires**, perhaps for a customer. Strong signal:
  it has someone responsible and some data. Ask for the completed questionnaires; they are
  the fastest route to a real picture.
- **The target is a carve-out.** Most ESG data will sit with the parent and may not transfer.
  Treat parent-level data as indicative only, and add the standalone position to the question
  list. This is routinely missed and it drives real integration cost.
- **The target is a holding company with several trading subsidiaries.** Screen the
  subsidiaries by activity. A group-level policy often does not reach them.
- **A finding looks severe.** Say what it rests on and what would confirm it, and resist
  sharpening the language. A screen that overstates once is not trusted again, and the deal
  team may already know about it.
- **The deal is in a sector with an obvious headline issue**, such as fossil fuels or
  defence. Do not spend the whole screen on it. The team knows. The value is in what they
  have not thought of.
- **You are asked whether the GP should do the deal.** Out of scope. The screen informs that
  decision and does not make it, and an ESG screen is one input among many.
