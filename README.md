# College Town Home Sales

This site compares home sale prices across college towns using the College-Town Home Sales dataset.

## Live site

https://antoniahon.github.io/campustown-home-sales-site/

## Data and calculations

The page calculates results from `data/college_town_home_sales.csv`, grouping each city with its state.

- **Q1:** Excludes sale prices below $10,000 and above $5,000,000; both endpoints are included. The page shows each city's median and qualifying sale count.
- **Q2:** Uses all rows without a price filter to show each city's mean, median, and mean-above-median percentage.
- Whole-dollar values are displayed without cents. Median values ending in 50 cents retain the cents.

Sale prices are reported by the collection source and have not been independently verified.

## Dataset attribution

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
