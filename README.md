# College Town Home Sales

## What this site is for

This site reports two comparisons across the college towns in the College-Town Home Sales dataset: each city's median among valid sale prices, and each city's all-row mean relative to its median.

## Live site

https://antoniahon.github.io/campustown-home-sales-site/

## Data notes

The page fetches `data/college_town_home_sales.csv` and calculates each result in the browser, grouping each city together with its state.

* The first comparison includes sale prices from $10,000 to $5,000,000, inclusive.

* The second comparison uses every row, with no price rule, to calculate each city's mean, median, and mean-above-median percentage.

* The first comparison displays the number of qualifying sales included in each city's median.

* Prices are displayed to the nearest dollar, retaining cents when the median falls between whole dollars.

The dataset was collected in March 2026 and is provided by the University of Illinois-Deloitte Foundation Center for Business Emerging Technologies.
Sale prices are reported by the collection source and have not been independently verified.

## Tools I used

GitHub Copilot (coding agent)

HTML, CSS, and JavaScript

GitHub for version control and pull requests

GitHub Pages for hosting

## Citation

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
