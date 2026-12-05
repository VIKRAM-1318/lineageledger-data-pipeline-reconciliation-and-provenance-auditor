# LineageLedger — sample output

> **This is an illustrative example only.** It shows the shape of a LineageLedger audit report. It is not a customer result, and the numbers below are invented for illustration.

## Example scope

- Pipeline: 3 source tables → 1 curated target table
- Check: row counts, key totals, and provenance records for one load

## Example reconciliation

| Check | Source | Target | Result |
|---|---|---|---|
| Row count | 48,210 | 48,198 | 12 rows missing |
| `order_total` sum | 1,204,500 | 1,199,682 | Differs by 0.4% (86 rows) |
| Distinct `order_id` | 48,210 | 48,198 | 12 missing |

## Example findings

1. **High — 12 rows missing in target.** Suspected cause: a filter on `status = 'active'` applied during load, not documented in the transform. Action: document or remove the filter and re-run.
2. **Medium — `order_total` differs for 86 rows.** Suspected cause: rounding in a currency conversion step. Action: confirm the rounding rule and apply it consistently.
3. **Medium — provenance gap.** One intermediate transform has no owner or version recorded. Action: record the owner and version before sign-off.

## Example verdict

**Do not sign off** — resolve the 12 missing rows and document the filter before release.

## How to get a real report

Use the LineageLedger skill on Agensi ($29): https://agensi.io/skills/lineageledger-data-pipeline-reconciliation-and-provenance-auditor
