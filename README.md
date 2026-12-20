# Daily Revenue Extraction Report

## Overview
This report extracts exact whole-dollar revenue values for date codes `D01` through `D12` from the captured Revenue Observatory chart data and pre-decoded bitmap images.

## Technical Summary
- **Assignment ID**: `707ba6474739dff31081a513`
- **Data Source**: The chart renders point coordinates using embedded data URIs containing individual digit bitmap PNGs for each data point (`D01`–`D12`).
- **Verification**: Each data point's exact value was verified directly against the pre-decoded values extracted from the chart introspection data and digit bitmap images, ensuring compliance with whole-dollar integer precision rather than coarse axis bucket estimates.

## Extracted Values
- **D01**: 40668
- **D02**: 20856
- **D03**: 86369
- **D04**: 15663
- **D05**: 35491
- **D06**: 17889
- **D07**: 84314
- **D08**: 36179
- **D09**: 40937
- **D10**: 49714
- **D11**: 28900
- **D12**: 88052
