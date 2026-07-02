---
name: clean-and-summarize-dataset
description: Clean a raw weekly sales export and write the house-format summary — drop empty rows, recompute totals, flag outliers. Use whenever a new data/week-NN-raw.csv lands and needs turning into that week's report.
---

## When to use it
A new `data/week-NN-raw.csv` has landed and needs to become that week's summary — before charting or emailing.

## Steps
1. Load `data/week-NN-raw.csv`.
2. Drop any row that's empty or missing a `product` name (see `memory/lessons.md` — a blank row once threw off the totals).
3. Recompute `total` for every row as `units × unit_price` — never trust the export's own `total` column, it's often blank or wrong.
4. Sum the recomputed totals for the headline number.
5. Flag anything that looks off: a `units` value far larger than the others (a likely bulk/returned order), or a missing `unit_price`/`units` that couldn't be recomputed. Call these out explicitly rather than silently dropping them.
6. Write the summary in house format (report_v2 — see `CLAUDE.md`):
   1. Week-over-week change vs. last week's headline number
   2. Headline number (total sales)
   3. Top 3 products by total
   4. Anything unusual (outliers) — from step 5
   5. One-line takeaway
7. Keep the whole thing to one page, USD, whole numbers.

## Example
Input `data/week-42-raw.csv`:
```
product,units,unit_price,total
Notebook,120,2.5,300
Pen,400,0.5,
Stapler,,4.0,
Desk Lamp,15,18.0,270
,,,
Marker,60,1.2,72
Whiteboard,3,45.0,
Sticky Notes,250,1.0,250
```
- Drop the blank row and the `Stapler` row (no `units`, so a total can't be recomputed).
- Recompute totals: Notebook 300, Pen 200, Desk Lamp 270, Marker 72, Whiteboard 135, Sticky Notes 250.
- Headline: **$1,227**.
- Top 3: Notebook ($300), Sticky Notes ($250), Desk Lamp ($270) — re-rank by total: Notebook, Desk Lamp, Sticky Notes.
- Outlier: none extreme this week, but flag that Stapler had to be dropped for missing data.
- Takeaway: one line noting Notebook led the week and Stapler's row needs a data-quality fix upstream.
