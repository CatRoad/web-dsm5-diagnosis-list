# DSM-5 Diagnosis List (46 disorders)

A plain, machine-readable list of the 46 DSM-5 diagnoses used as the answer pool in
[DSMdle](https://dsmdle.net) — a free daily diagnosis guessing game. Each entry has the
English name, the Chinese name, its DSM-5 category, and a one-line plain-language definition.

- 46 diagnoses across 15 DSM-5 categories
- CSV and JSON: same fields, same order
- Written for puzzle players and students — this is not a clinical tool

## Files

| File | Contents |
|---|---|
| `diagnoses.csv` | 46 rows + one header row, UTF-8 |
| `diagnoses.json` | Array of 46 objects, same fields |

## Fields

| Field | Type | Example |
|---|---|---|
| `english_name` | string | `Major depressive disorder` |
| `zh_name` | string | `重性抑郁障碍` |
| `category` | string | `Depressive Disorders` |
| `definition` | string | `Episodes of persistent low mood or loss of interest that disrupt functioning.` |

## Quick start

```python
import csv

with open("diagnoses.csv", encoding="utf-8") as f:
    rows = list(csv.DictReader(f))

depressive = [r["english_name"] for r in rows if r["category"] == "Depressive Disorders"]
print(depressive)
# ['Major depressive disorder', 'Persistent depressive disorder', 'Premenstrual dysphoric disorder']
