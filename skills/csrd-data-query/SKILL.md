---
name: csrd-data-query
description: Answer any plain-English question about a company's own CSRD/ESRS data using the KEY ESG MCP, returning the value, the unit, the ESRS datapoint reference, and what the datapoint asks for. Use whenever a user asks what their figure is for any ESRS datapoint or topic (GHG emissions by scope, energy, water, waste, own workforce, pay gap, board diversity, governance, policies, targets), or asks "what did we report for...", "what's our...", "do we have a policy on...", "show me our E1 / S1 / G1 data", even when they do not name the ESRS code. This is the foundation skill for working with CSRD data on the platform; prefer it over answering from memory whenever a user wants a number or a disclosure from their own ESRS data.
---

# CSRD data query

## What this solves

A company's CSRD data already lives in the platform as ESRS datapoints, but getting a specific answer means knowing which datapoint holds it and clicking to the right screen. This skill lets a user ask in plain English ("what were our Scope 2 market-based emissions last year?", "do we have a pollution policy?", "what's our gender pay gap?") and returns the answer straight from live data, with the ESRS reference and definition so the user can trust and cite it.

The output is client-facing, so every figure must be traceable and correct. Never estimate, infer, or calculate a number the platform does not hold.

## Working with the data

- Resolve everything at runtime; never hardcode IDs, because the in-scope set varies by company and year.
- CSRD groups come back with category `csrd-v2`. That is a label in the results, not a filter: the `category` input only accepts environment, social, governance or general.
- Take the ESRS code from `dataPointGroupTitle` (for example "E1-8 – Gross scope 1, 2, 3 GHG emissions"). Do not supply codes from memory: numbering differs between versions of ESRS. In the current platform set, energy is E1-7, GHG emissions are E1-8, and E1-6 is climate targets.
- **Do not use the `metricId` that `search_questions` returns for a CSRD question to get its answer.** It usually points to a Yes/No metric for the whole disclosure, which only says whether the disclosure applies. Any metric titled with an ESRS code and measured in "Yes/No" is this kind; never report it as a figure or as proof that a policy, target or action exists.
- A `null` or missing answer means not answered, not applicable or opted out. It never means zero, and it never means "No".
- `list_metrics`, `get_metric_value`, `list_policies`, `list_targets` and `list_action_plans` need a company admin or fund manager login. If a tool is missing, say which part could not be answered.
- `list_raw_activity_entries` reads only the signed-in organisation. A fund manager cannot use it to read a portfolio company's answers; the company needs to run this skill from its own account.
- Keep Scope 1, 2 and 3 distinct, and keep market-based and location-based distinct. These are different datapoints with different meanings; never substitute one for another.
- Report units exactly as returned. Do not convert currencies or restate denominators.

## Workflow

1. **Confirm the company and year.** Call `who_am_i` for the signed-in organisation and `availableReportingYears`. Default to the latest completed reporting year unless the user names one, and say which year you used.

2. **Find the datapoint.** Call `search_questions` with a few wordings of the user's question and the year, and keep the matches in category `csrd-v2`. Map the user's phrasing to the right ESRS datapoint. If several could fit, pick the closest and name the alternatives in the answer. If nothing matches, follow the `noMatchHint` once; if there is still no match, say the datapoint is not configured for this company rather than inventing one.

3. **Read the answer from the right place.**
   - **Entered answers** (text, Yes/No, dropdowns, tables, typed numbers): call `list_datapoint_groups` with `includeSections: true` and a `titleSearch` for the group, to get its `sectionKey` and columns. Then call `list_raw_activity_entries` with the `dataPointGroupId`, `sectionKey` and year. Match each value in `data` to its question using the column `key` from `list_datapoint_groups`, not the `questionKey` from `search_questions`. Turn dropdown IDs into labels using the column `options`. Follow `pagination.nextCursor` until `hasMore` is false.
   - **Calculated figures** (column type `metric`, such as emissions, energy and water totals): call `list_metrics` for the year, pick the metric that measures the figure itself, and call `get_metric_value`. Match on meaning, unit and basis, and ignore the Yes/No disclosure metrics.
   - **Whether a policy, target or action exists**: also check `list_policies`, `list_targets` or `list_action_plans`.

4. **Compose the answer.** Lead with the plain answer, then give: the value and unit, the ESRS reference (the code in `dataPointGroupTitle`, for example E1-8), a one-line definition of what the datapoint asks for, the reporting year, and the company. Where the datapoint has market-based and location-based variants, report whichever was asked and name the other.

5. **Handle gaps honestly.** If there is no answer, call `get_data_collection_status` for that `dataPointGroupId` and say whether it is outstanding, opted out or not applicable for that year. If it is submitted but this question is blank, say so. Offer to check another year or a related datapoint. Do not fill the gap with an estimate.

## Output format

For a single question, a short, client-ready answer:

```
[Plain answer, one sentence.]
Value: [value] [unit]
ESRS reference: [code] - [datapoint title]
What it covers: [one-line definition]
Reporting year: [year]   Company: [name]
```

For several datapoints, a compact table with columns: ESRS reference, datapoint, value, unit, year. Keep it concise.

## Edge cases

- **Ambiguous question** (could map to several datapoints): answer the most likely and list the alternatives rather than guessing silently.
- **Datapoint not configured for this company**: state that plainly; do not answer from general knowledge.
- **Several entries for one datapoint** (more than one entity or period, or a table): show each one, and do not add them up.
- **Details per policy, action or target**: the raw entry may show only one of them. Use the matching list tool for the full set, and say if details could not be confirmed.
- **Stale data** (`isFresh` false): report the value and note it may not reflect the latest entry.
- **User asks for a calculated figure the platform does not hold** (for example an intensity the platform does not compute): say it is not a stored datapoint, and offer the stored inputs rather than computing and presenting a new number as if it were reported.
