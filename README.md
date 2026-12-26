# Checkout A/B Test Analyzer

Statistical and SQL evaluation of a checkout page A/B test (Control vs. Variant_B) built in Google Colab with Python, pandas, SQLite, and matplotlib.

## What it does
- Generates 4,000 simulated checkout sessions split evenly between Control and Variant_B across Mobile and Desktop.
- Aggregates conversion rate and revenue per session in SQLite, both overall and segmented by device to check for Simpson's paradox.
- Runs a two-proportion z-test (z-score, two-sided p-value) and computes the 95% confidence interval for the conversion lift in Python.
- Plots conversion rates by device with matplotlib.

## Key Results
- Control: 9.90% conversion rate (198 / 2000 sessions), 8.09 revenue per session.
- Variant_B: 13.35% conversion rate (267 / 2000 sessions), 11.66 revenue per session.
- Lift & significance: +3.45 percentage points (95% CI: [+1.47 pp, +5.43 pp], z = 3.404, p = 0.00066) — statistically significant at alpha = 0.05 (SHIP Variant_B).

## Run
Open checkout_ab_test_analyzer.ipynb in Google Colab and run the cell.
