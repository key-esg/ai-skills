---
name: csrd-data-audit
description: Audit a company's CSRD/ESRS data for contradictions and errors before it is filed or shared, using the KEY ESG MCP. Use whenever a user wants to check, validate, sanity-check or quality-assure their ESRS data, or before any CSRD filing, assurance or external sharing. Trigger on "check our data", "is our ESRS data consistent", "audit before filing", "find errors", "does this reconcile", "sanity-check our numbers", "anything wrong with our CSRD data". Re-derives totals and ratios by hand, reconciles scopes and entity breakdowns, checks market vs location, target configuration, and narrative-versus-data contradictions, then returns a ranked list of issues with the evidence and a suggested fix.
---

# CSRD data audit

## What this solves

CSRD disclosures are assured and read by regulators, auditors and investors, so a contradiction in the data is expensive once it is out. This skill checks the company's ESRS data for the errors that assurance and stakeholders catch: totals that do not add up, ratios that do not match their inputs, market and location figures that are wrongly identical, targets configured against the wrong metric, and narrative claims that the numbers do not support. It re-derives each figure by hand and returns a ranked list of issues with the evidence and a suggested fix. It flags; it never silently changes the data.

## Working with the data

- The ESRS framework sits under category `csrd-v2`; datapoints are addressed by `metricId`, resolved at runtime.
- Re-derive every check from the raw values and show the arithmetic, so the finding is verifiable.
- Distinguish a genuine error from an explainable nuance (an acquisition, a restatement, a definition difference). Flag the latter for confirmation rather than asserting it is wrong.
- A `null` value is "not disclosed", not zero; do not treat a gap as a contradiction (completeness is a separate check).

## Checks to run

1. **Scope reconciliation.** Scope 1 + Scope 2 + Scope 3 should equal the reported total; Scope 1+2 should equal Scope 1 plus Scope 2. Pull the components and the totals with `get_metric_value` and reconcile.
2. **Entity reconciliation.** Entity values should sum to the organisation total. Use `get_metric_entity_breakdown` and check the sum ties to the `total`.
3. **Market vs location.** Scope 2 and Scope 3 market-based should differ from location-based where the company has contractual instruments. Flag if a market-based figure is identical to its location-based figure (possible missing differentiation) or if one basis is absent.
4. **Intensity vs components.** Any reported intensity should equal its numerator over its denominator (for example emissions over revenue). Recompute and flag mismatches.
5. **Derived social rates.** Rates such as LTIFR, injury rates and turnover should derive from their inputs (injuries, hours worked, headcount). Recompute from the stored inputs and flag mismatches, and flag where different people-metrics use different headcount bases (year-end vs average vs opening), which breaks comparability.
6. **Target configuration.** Each target's current value should match its live metric; a percentage goal should not be attached to a count metric; an "achieved" status should be consistent with the direction of travel (for a lower-is-better metric, a value above the target is not achieved). Use `list_targets` plus `get_metric_value`.
7. **Narrative vs data.** Policy, action-plan and target claims should be consistent with the metric values. A completed "100% renewable" action plan sitting against a renewable-consumption metric well below 100% is the classic case. Use `list_policies`, `list_action_plans`, `list_targets` and `get_metric_value`.
8. **Year-on-year anomalies.** Large swings against the prior year should be explainable. Pull both years and flag big moves for review, noting that an acquisition or restatement may be the cause rather than an error.

## Workflow

1. Confirm the company and year(s) with `who_am_i`; if more than one company is reachable, confirm which one.
2. Pull the datapoints the checks need and run every check above that the available data supports.
3. Rank findings by reporting risk: top tier is anything that would put a wrong number in front of a regulator, auditor or investor; then comparability and target-logic issues; then minor or data-entry items.
4. Present the ranked findings with the evidence, and also list the checks that passed, so the reader sees the audit was thorough.

## Output format

```
CSRD data audit - [company], [year]

Reconciliations that held
- [check] - [the figures that tie out]

Issues found (ranked by reporting risk)
[severity] [title]
  Evidence: [the figures / the arithmetic that fails]
  Likely cause: [error vs explainable nuance]
  Suggested fix: [what to reconcile or confirm]
```

Keep it precise and calm; this is used to get the data right before it goes out, not to alarm.

## Edge cases

- **Explainable movement** (acquisition, disposal, methodology change): flag for confirmation, do not assert an error.
- **Missing inputs**: if a derived rate's inputs are not all present, say the check could not run rather than guessing.
- **Never auto-correct**: this skill reports and recommends; changing data stays with the user.
