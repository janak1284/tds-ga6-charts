# TDS GA6 Question 2 — "The chart without a CSV"

## Chart summary

The page is a self-contained daily-revenue line chart ("Revenue Observatory / Confidential Assessment"). It renders entirely in the DOM using an inline `<canvas>`; no external CSV or network data source is used (`network_capture.json` is empty `[]`).

- Chart type: line chart with point markers.
- X axis: date codes D01 through D12.
- Y axis: revenue in whole dollars, gridlines at 0k / 25k / 50k / 75k / 100k.
- Each point carries an exact whole-dollar value, shown as a digit image on hover/click ("Exact revenue shown in digits"). Axis positions are rounded estimates; the exact values come from the canvas data model and the per-point digit images.

## Assignment ID

`b4e27a1a27f2b4f483f72d2f` (shown in `page_text.txt`, `dom.html`, and every hover tooltip body).

## Extracted values (whole dollars, int)

| Date code | Value | Cross-check evidence |
|-----------|-------|----------------------|
| D01 | 90000 | bucket 18 × 5000; digit image "90,000"; visual ≈ 90k |
| D02 | 45000 | bucket 9 × 5000; digit image "45,000"; visual ≈ 45k |
| D03 | 65000 | bucket 13 × 5000; digit image "65,000"; visual ≈ 65k |
| D04 | 20000 | bucket 4 × 5000; digit image "20,000"; visual ≈ 20k (trough) |
| D05 | 95000 | bucket 19 × 5000; digit image "95,000"; visual ≈ 95k (peak) |
| D06 | 35000 | bucket 7 × 5000; digit image "35,000"; visual ≈ 35k |
| D07 | 30000 | bucket 6 × 5000; digit image "30,000"; visual ≈ 30k |
| D08 | 25000 | bucket 5 × 5000; digit image "25,000"; visual ≈ 25k |
| D09 | 20000 | bucket 4 × 5000; digit image "20,000"; visual ≈ 20k (trough) |
| D10 | 40000 | bucket 8 × 5000; digit image "40,000"; visual ≈ 40k |
| D11 | 65000 | bucket 13 × 5000; digit image "65,000"; visual ≈ 65k |
| D12 | 85000 | bucket 17 × 5000; digit image "85,000"; visual ≈ 85k |

## How the value scale is derived

Canvas drawing math (from `chart_introspection.json` / `dom.html`):

- Point Y: `y = 310 - bucket * 13`
- Gridlines: `y = 310 - j * 65` labelled `j * 25k` for j = 0..4
- So 65 px = 25,000 dollars → 1 px = 25,000 / 65 dollars
- One bucket = 13 px → value = 13 × 25,000 / 65 = 5,000 dollars

Therefore `value = bucket * 5000`.

## Verification checks performed

1. Canvas introspection: `points[].label` and `points[].bucket` read for all 12 points; converted via bucket × 5000.
2. Per-point digit images (`D01.png` … `D12.png` and the base64 `image` fields) decoded pixel-by-pixel; every rendered digit string matches the computed whole-dollar value.
3. Visual chart (`chart.png`, `screenshot.png`): peak at D05 (~95k), troughs at D04/D09 (~20k), end at D12 (~85k) — all consistent with the extracted values.
4. Hover tooltips (`hover_tooltips.json`): pointer sweep across all 12 date codes returns the expected labels; body text confirms "Values are whole dollars, not rounded axis estimates."
5. Network capture: empty `[]` — confirms no external CSV; data is embedded in the page.
6. All values are JSON integers (`int`), not floats or strings.
