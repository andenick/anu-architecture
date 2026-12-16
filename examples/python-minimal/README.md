# python-minimal example

A minimal Anu Architecture project demonstrating the full pipeline on one
public series: FRED INDPRO (Industrial Production Index).

## Run

```bash
python run.py
```

The example downloads the current revision from FRED's public CSV service.
It needs a network connection and works without an API key. To reproduce
a result later, keep the raw download and record its retrieval date and hash.
If the download fails, the example leaves loading incomplete.

The example covers execution and basic validation. For independent
review, see the [execution and evidence requirements](../../docs/SPEC.md#execution-and-evidence-requirements).

## What runs

| Phase | Script | Purpose |
|---|---|---|
| L | `L01_load_indpro.py` | Download from `fred.stlouisfed.org` |
| P | `P01_annual_avg.py` | Monthly → annual averages |
| V | `V01_validate.py` | Completeness + plausibility |
| A | `A01_growth.py` | Long-run geometric growth rate |
| O | `O01_table.py` | Markdown summary table |

## Outputs

- `outputs/analysis/A01_growth.json` — growth rate result
- `outputs/deliverables/tables/growth_summary.md` — human-readable summary
