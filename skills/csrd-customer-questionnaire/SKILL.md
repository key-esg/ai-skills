---
name: csrd-customer-questionnaire
description: Answer external ESG questionnaires from the CSRD/ESRS data a company already holds in the KEY ESG platform, via the MCP, citing the ESRS reference for each answer. Use when a company reporting under CSRD needs to respond to a bank, lender, customer, supplier, CDP or EcoVadis request and wants its ESRS disclosures reused. Trigger on "answer this from our CSRD data", "reuse our ESRS data for this questionnaire", "our bank / customer is asking for CSRD information", "respond to CDP / EcoVadis from our CSRD report". Flags anything not covered. For LP, investor or portfolio questionnaires, or companies not reporting under CSRD, use esg-questionnaire instead.
---

# CSRD customer questionnaire

## What this solves

A company enters its ESG data once for CSRD, then gets asked for the same things again and again by banks, customers, suppliers, investors and ratings schemes (CDP, EcoVadis, SFDR, EDCI). Re-answering each form by hand is slow and risks inconsistent numbers across audiences. This skill maps each incoming question to the company's existing ESRS datapoints and answers from live platform data, so the same number is reused everywhere, with the ESRS source cited so the client can defend each answer.

The output goes to third parties, so accuracy and provenance are paramount. One number, reused faithfully. Never invent a value to fill a cell.

## Working with the data

- Resolve everything at runtime; never hardcode IDs, because the in-scope set varies by company and year.
- CSRD groups come back with category `csrd-v2`. That is a label in the results, not a filter: the `category` input only accepts environment, social, governance or general.
- Take the ESRS code from `dataPointGroupTitle` (for example "E1-8 – Gross scope 1, 2, 3 GHG emissions"). Do not supply codes from memory: numbering differs between versions of ESRS. In the current platform set, energy is E1-7, GHG emissions are E1-8, and E1-6 is climate targets.
- **Do not use the `metricId` that `search_questions` returns for a CSRD question to get its answer.** It usually points to a Yes/No metric for the whole disclosure, which only says whether the disclosure applies. Any metric titled with an ESRS code and measured in "Yes/No" is this kind; never report it as a figure or as proof that a policy, target or action exists.
- A `null` or missing answer means not answered, not applicable or opted out. Mark it as needing input, never as zero and never as "No".
- `list_metrics`, `get_metric_value`, `list_policies`, `list_targets` and `list_action_plans` need a company admin or fund manager login. If a tool is missing, say which part could not be answered.
- `list_raw_activity_entries` reads only the signed-in organisation. A fund manager cannot use it to read a portfolio company's answers; the company needs to run this skill from its own account.
- Preserve units and keep Scope 1/2/3 and market/location-based distinct. Where an external scheme defines a metric differently from ESRS (for example gross vs net, or a different intensity denominator), answer with the ESRS figure and flag the definition difference so the client does not misreport.

## Workflow

1. **Confirm the company and year.** Call `who_am_i` and confirm the signed-in organisation is the one the questionnaire is about. Default to the latest completed reporting year unless the request specifies one.

2. **Take in the external questionnaire.** The user pastes it, uploads it, or names the scheme. Break it into individual questions.

3. **Map each question to the company's ESRS datapoints.** Use `search_questions` with several wordings, keep the matches in category `csrd-v2`, and use judgement. Common mappings: emissions by scope to E1-8; energy to E1-7; climate targets to E1-6; pollution, water, biodiversity and circularity to E2, E3, E4 and E5; own-workforce metrics (pay gap, diversity, safety) to S1; value-chain labour to S2; business conduct and anti-corruption to G1. Confirm every code against `dataPointGroupTitle` before citing it. If the external form cites ESRS codes, check them by topic, because it may use a different version's numbering.

   Then read each answer from the right place:
   - **Entered answers** (text, Yes/No, dropdowns, tables, typed numbers): call `list_datapoint_groups` with `includeSections: true` and a `titleSearch` for the group, to get its `sectionKey` and columns. Then call `list_raw_activity_entries` with the `dataPointGroupId`, `sectionKey` and year. Match each value in `data` to its question using the column `key` from `list_datapoint_groups`, not the `questionKey` from `search_questions`. Turn dropdown IDs into labels using the column `options`. Follow `pagination.nextCursor` until `hasMore` is false.
   - **Calculated figures** (column type `metric`, such as emissions, energy and water totals): call `list_metrics` for the year, pick the metric that measures the figure itself, and call `get_metric_value`. Match on meaning, unit and basis, and ignore the Yes/No disclosure metrics. Batch up to 50 IDs per call.

4. **Answer each question.** Translate the framing to suit the external form, but never change the number. For each answered item give: the answer, the source ESRS reference, and the reporting year.

5. **Use the records for policy, target and action questions.** Pull the records with `list_policies`, `list_targets` and `list_action_plans` and reference them.

6. **Flag everything not covered.** Where the external form asks for something the company holds no datapoint for, or the datapoint has no answer, list it under "needs manual input". Do not fabricate.

## Output format

A completed response the client can transfer into the external form:

```
Answered from CSRD data
External question | Answer | Source (ESRS ref) | Year
...

Needs manual input (not held as a CSRD datapoint, or not yet answered)
- [question] - [why: no matching datapoint / not answered / opted out]

Definition notes
- [any external metric whose definition differs from the ESRS figure supplied]
```

Keep it clean and professional; this is read by the requesting institution.

## Edge cases

- **Scheme uses a different boundary or basis** (location vs market, gross vs net): supply the ESRS figure and state the basis explicitly in a definition note.
- **The same question appears in multiple sections**: answer once and reference it, do not re-derive.
- **The external form wants a narrative, not a number** (for example a policy summary): draw it from the stored policy/target records, not from general knowledge.
- **Confidential or out-of-scope asks**: surface them for the user to decide; do not answer beyond the company's own disclosed data.
