# GA6 – Interactive chart revenue extraction

This repo has the exact daily revenue values taken from an interactive "Daily revenue" line chart
(assignment `2c00f9cdcf95c5f98bce734c`, dates D01–D12).

- `report.json`: the assignment ID and each date code mapped to an exact whole-dollar revenue.
- `extract.txt`: the scripts and steps used to produce it.

## How it was produced
The page's script includes the chart points inline. Each exact value appears only as a base64
PNG image of digits, which the chart shows as its hover/click tooltip. I decoded these images,
read the digits, and then checked the readings by machine:
- every digit glyph is pixel-identical wherever the same digit appears;
- each value matches the point's plotted height on the chart.
