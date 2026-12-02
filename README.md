# SA Used Mac Market

Interactive explorer for second-hand Apple Silicon Macs (M1 onwards) advertised on a South African tech forum, from the M1 launch (Nov 2020) to Nov 2026: specs, asking and latest prices, damage severity, Geekbench 6 scores, depreciation per year, and a statistics section (means, medians, SD, variance, CV, confidence intervals, percentiles, skewness, correlations, damage discounts and composition percentages). Everything follows the page's filters.

The data holds no seller usernames, locations, thread titles, links or free-text notes.

- `docs/index.html`: the page (Chart.js from cdnjs)
- `docs/data.json`: 2,130 listings, stripped to specs, prices, damage and benchmark fields

Live at https://ashfaak.saldulker.co.za/mac/. To view it locally, serve the folder (the page fetches `data.json`):

```
python -m http.server 8765 --directory docs
```

Then open http://localhost:8765.
