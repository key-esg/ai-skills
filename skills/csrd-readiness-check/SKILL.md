---
name: csrd-readiness-check
description: Show what is filled versus missing across a company's CSRD/ESRS datapoints on the KEY ESG platform, via the MCP, so they know where they stand before filing or sharing. Use whenever a user asks how complete their CSRD data is, what is still outstanding, what is left to collect, whether they are ready to file, or for a coverage or readiness view across ESRS topics (E1-E5, S1-S4, G1). Trigger on "what's missing", "are we ready to file", "how complete is our report", "what still needs filling in", "completeness check", "gaps in our ESRS data". Distinguishes answered, outstanding, opted-out and not-applicable, and prioritises what to complete.
---

# CSRD readiness check

## What this solves

Before a company files or shares its CSRD disclosures it needs to know, quickly, what is done and what is still open. The platform holds that status; this skill turns it into a clear coverage picture across the ESRS topics and a prioritised list of what to finish. The output is client-facing and is used to plan the run-up to filing, so it must separate genuine gaps from items that are intentionally excluded.

## Working with the data

- CSRD groups come back with category `csrd-v2`. That is a label in the results, not a filter: the `category` input only accepts environment, social, governance or general.
- Status is held per data point group (for example "E1-8 – Gross scope 1, 2, 3 GHG emissions"), entity and period, not per individual question.
- Each row has one of four statuses: `submitted`, `outstanding` (including drafts), `opted_out` or `not_applicable`. Treat these as distinct. An opted-out or not-applicable item is not a gap.
- `submitted` means a final submission exists. It does not prove every question inside it was answered.
- Do not use `get_metric_value` to judge completeness. CSRD disclosure metrics only say Yes or No to whether a disclosure applies.
- This reads only the signed-in organisation. A fund manager cannot use it to check a portfolio company.

## Workflow

1. **Confirm the company and year.** Call `who_am_i` for the signed-in organisation and `availableReportingYears`. Default to the latest reporting year unless the user names one.

2. **List the CSRD groups.** Call `list_datapoint_groups` for the year and follow `pagination.nextCursor` until `hasMore` is false. Keep only the groups with category `csrd-v2`. If there are none, say CSRD is not set up for that year and stop.

3. **Pull the status for those groups only.** Call `get_data_collection_status` with their IDs in `dataPointGroupIds`, and read every page. Without that filter the totals also count everything else the company collects. Use the filtered `totals` for the overall figures, and the rows for each group and entity. Then roll up by standard using the code in the group title (E1-E5, S1-S4, G1, and ESRS 2 for BP, GOV, SBM, IRO and GDR groups):
   - **complete**: every applicable row is submitted
   - **partial**: some are submitted and some outstanding
   - **gap**: none are submitted
   - **excluded**: every row is opted out or not applicable

   If the user is about to file, offer to check inside submitted groups for blank answers: call `list_datapoint_groups` with `includeSections: true`, then `list_raw_activity_entries`, matching values by the column `key`. A blank may be fine where a question depends on an earlier answer, so list blanks as "to confirm", not as gaps.

4. **Apply the materiality caveat.** Completeness should be judged against the company's material datapoints, which the double materiality assessment sets. If the platform exposes the material set, scope the check to it. If it does not, report raw coverage and state clearly that what is actually required depends on the DMA, so a topic shown as "gap" may be out of scope if it was assessed as not material. Do not overstate readiness.

5. **Prioritise.** Put outstanding material datapoints first, then everything else, so the user sees what to finish before filing.

## Output format

```
Completeness - [company], [year]

Overall (CSRD only, counted per group, entity and period): [submitted] submitted | [outstanding] outstanding | [opted-out] opted out | [n/a] not applicable

By ESRS topic
Topic | Status | Notes
E1 Climate | complete / partial / gap / excluded | ...
...
G1 Business conduct | ... | ...

To complete before filing (priority order)
1. [datapoint / topic] - [state]
...

Note: coverage is measured against the data point groups configured for this company, and submitted groups may still contain blank answers; what is strictly required depends on the double materiality assessment.
```

## Edge cases

- **Opted-out or not-applicable items**: list them separately; never count them as missing.
- **A topic with nothing submitted**: likely either not yet started or not material; flag it as "confirm materiality" rather than asserting it is a failure.
- **Entity-level gaps**: where a group reports by entity, note which entities are incomplete, using the per-entity status from `get_data_collection_status`.
- **No materiality data available**: say so once, plainly, and present raw coverage; do not guess which topics are material.
