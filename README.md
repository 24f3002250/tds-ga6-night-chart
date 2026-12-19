# Revenue chart extraction (TDS GA6)

This repo contains `report.json`: the exact daily revenue (whole US dollars) for every
date code (D01–D12) shown on the interactive "Daily revenue" chart for assignment
`51b441e34ab12ca8726311dd`.

## How it was produced

- The chart page embeds its dataset inline in a JavaScript module. Each point's exact value
  is not stored as a number; it is a small base64-encoded PNG that the tooltip displays when
  a point is selected.
- Each PNG was decoded and its digits read. To check the readings, each image was split
  into glyph bitmaps by script: identical bitmaps always map to the same digit, and there
  are exactly 10 distinct glyphs, one per digit. Each value also matches the height of its
  point on the chart.
- `extract.txt` contains the exact scripts and steps. The private chart URL is replaced by
  `<CHART_URL>`.
