# Chart Extraction and Verification Summary

## Overview
This repository contains the extracted revenue data for TDS GA6 Question 2 ("The chart without a CSV"). The chart displays daily revenue values across two weeks (Day 01 through Day 12).

## Methodology & Extraction Notes
- **Source Inspection:** Inspected the DOM, embedded JavaScript chart renderer, and chart metadata captured from the assessment page.
- **Bucket Values:** The renderer utilizes bucket multipliers mapped to the y-axis (ranging from 0k to 100k, incrementing by 25k per major grid line with a scale factor of 5,000 units per bucket level).
- **Date Range Coverage:** Captured data spans both Week 1 (`D01` to `D06`) and Week 2 (`D07` to `D12`).
- **Data Validation:** Cross-referenced visual bar heights, tooltip bindings, and internal charting script data arrays to ensure absolute precision (whole-dollar integers).

## Verification Checks
- `report.json` contains the exact assignment ID and `values` mapping dictionary with integer values.
- All required keys (`D01` through `D12`) are correctly populated.
