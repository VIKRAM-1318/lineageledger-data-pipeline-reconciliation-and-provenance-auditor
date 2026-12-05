# LineageLedger — Data Pipeline Reconciliation and Provenance Auditor

> Audit data pipelines for reconciliation gaps and incomplete provenance — before a bad number reaches a dashboard or a downstream team.

## The problem

Data pipelines move data through many steps — extracts, transforms, loads, and downstream models or dashboards. When a row count, total, or field value changes silently between source and target, the error is usually discovered late, after a report has already been shared. Provenance is often just as patchy: it is not clear which source, transform, or version produced a given output.

LineageLedger is a structured audit workflow for checking that problem systematically, instead of spot-checking one table at a time.

## Who it is for

- Data analysts and analytics engineers who own pipelines feeding reports or dashboards
- Data engineers responsible for reconciliation checks between source and target systems
- Data governance and compliance reviewers who need evidence of where data came from and how it changed

## What you get

This repository is the public companion to the LineageLedger skill on Agensi. It documents what the skill does, how to use it, and what its output looks like. It does not contain the paid skill instructions themselves.

| Deliverable | Format |
|---|---|
| Reconciliation audit workflow | Agensi skill — structured checklist and evidence prompts |
| Provenance review: source, transforms, and output lineage | Structured audit output (see example below) |
| Reconciliation findings, ranked by severity | Markdown report |
| Worked example output | `examples/sample-output.md` in this repo |

## Worked sample output — example only

The following is an illustrative example, not a customer result:

> **Example — Reconciliation summary**
>
> - Scope: 3 source tables → 1 curated target table
> - Row counts: source 48,210 rows; target 48,198 rows; difference 12 rows
> - Finding (high): 12 rows missing in target; suspected filter on `status = 'active'` applied during load, not documented in the transform
> - Finding (medium): `order_total` differs by 0.4% between source and target for 86 rows; suspected rounding in a currency conversion step
> - Provenance: source system and extract date recorded; one intermediate transform has no owner or version recorded
> - Verdict: **Do not sign off** — resolve the 12 missing rows and document the filter before release
>
> See the fuller worked example in [examples/sample-output.md](examples/sample-output.md).

## How to use it via Agensi

Use the LineageLedger skill on Agensi: https://agensi.io/skills/lineageledger-data-pipeline-reconciliation-and-provenance-auditor

- **Price:** $29
- **What to supply:** the pipeline scope (sources, transforms, and targets), the reconciliation checks you need, and access to the row counts / totals / lineage information you want audited. The skill guides the audit step by step and produces a structured report with findings and a sign-off verdict.

## Project structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── SKILL.md
├── CHANGELOG.md
└── examples/
    └── sample-output.md
```

## Links

- GitHub: https://github.com/VIKRAM-1318
- LinkedIn: https://www.linkedin.com/in/vikram1318
- Agensi creator page: https://www.agensi.io/creators/agensi-io-creators-vikram-r
- Agensi skill: https://agensi.io/skills/lineageledger-data-pipeline-reconciliation-and-provenance-auditor

## Author

Vikram R — Data Analyst & AI Tools Builder | Python, SQL, Power BI

## License

MIT — see [LICENSE](LICENSE).
