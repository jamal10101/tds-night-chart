# TDS GA6 Revenue Report

This repo contains exact daily revenue values extracted from an interactive chart (assignment `69fd5186f561f78bbfa63331`).

The chart page embeds a JSON array in a `<script>` block where each data point includes a base64-encoded PNG image showing the precise whole-dollar revenue value as rendered digits. Each image was decoded and the digit values were read directly from the PNG.

Values cover date codes D01–D12 and are reported as whole-dollar integers in `report.json`.
