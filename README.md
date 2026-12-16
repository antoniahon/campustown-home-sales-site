# College Town Home Sales

This site compares home sale prices across college towns using the College-Town Home Sales dataset.

## Live site

https://antoniahon.github.io/campustown-home-sales-site/

## Typography

The site uses the self-hosted Inter variable font from [Google Fonts](https://github.com/google/fonts/tree/main/ofl/inter).
Inter is licensed under the SIL Open Font License 1.1; the license is included at `fonts/OFL.txt`.

## Data and calculations

The page calculates results from `data/college_town_home_sales.csv`, grouping each city with its state.

- **Q1:** Excludes sale prices below $10,000 and above $5,000,000; both endpoints are included. The page shows each city's median and qualifying sale count.
- **Q2:** Uses all rows without a price filter to show each city's mean, median, and mean-above-median percentage.
- **Q3:** Compares each city's mean-price rank using all rows against its rank using only prices from $10,000 to $5,000,000, inclusive. It shows both means and ranks, all rank changes, and a chart comparing the rankings.
- **Q7:** Uses an exact bedroom count and sale prices from $10,000 to $5,000,000, inclusive. It groups by city and state, shows each city's median and qualifying sale count, and identifies the lowest median or every tie.
- **Q8:** Uses visitor-entered inclusive minimum and maximum sale prices, clipped to the overall $10,000–$5,000,000 valid-price scope. It excludes sales missing either valid listing or contract date, groups by city and state, and shows each city's median days on market, qualifying sale count, and the shortest median or every tie.
- **Q9:** Uses visitor-selected city and state together and a year from valid `sale_date` values. It counts every row with a valid sale date by calendar month, regardless of sale price, displays all 12 months, and identifies every month tied for the highest count.
- **Q10:** Lets visitors select a campus area, inclusive maximum sale-price budget, and minimum bedroom count. It reports the median valid `miles_to_campus` and the number of sales used, applying the inclusive $10,000–$5,000,000 price scope and `beds >=` the selected minimum.
- Q1 and Q2 whole-dollar values are displayed without cents. Q3 means and median values ending in 50 cents retain cents.

Sale prices are reported by the collection source and have not been independently verified.

## Dataset attribution

College-town home sales dataset, version 1.0 (2026). University of Illinois-Deloitte Foundation Center for Business Emerging Technologies. Data collected March 2026.
