# TDS GA6 Revenue Report

Assignment ID: `69fd5186f561f78bbfa63331`

This repo contains exact daily revenue values extracted from an interactive line chart (TDS Revenue Observatory assessment).
Each data point (D01–D12) had its exact revenue encoded as a small PNG image embedded in the page's JavaScript.
The base64 PNG images were decoded and read visually to obtain whole-dollar revenue figures.
Results are published in `report.json` as a mapping of date codes to integer dollar values.
