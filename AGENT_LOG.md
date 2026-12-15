# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
# Agent log

**## 2026-11-29: Build median home sale price page**

- **Asked:** "Read AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page that shows the median sale price for each city, computed from data/college_town_home_sales.csv. Leave out sales under $10,000 and state that rule on the page."

- **Agent produced:** Replaced the placeholder page with a page displaying median sale prices for 18 cities, excluding sales under $10,000. It also displayed qualifying sale counts and a dataset citation.

- **Checked or changed:** Reviewed the page and confirmed the exclusion rule was displayed. The agent reported that the page's calculations matched an independent calculation for all 18 cities.

**## 2026-11-29: Troubleshoot publishing the first agent changes**

- **Asked:** "The changes are complete, and I have reviewed your response. Please create a pull request for these changes targeting the main branch. Do not make any additional code changes."

- **Agent produced:** The agent attempted to publish its changes but received an HTTP 403 error. Its commit was not available on the remote repository.

- **Checked or changed:** Checked the repository and confirmed that the branch and commit were not available remotely. I caught the publishing issue by verifying the repository rather than assuming the agent had successfully pushed its work. I restarted the task in an authorized repository session.

**## 2026-11-29: Reapply the median sale price page task**

- **Asked:** "My previous Copilot session completed the work but failed to push its changes due to an HTTP 403. Its local commit (0677d65 on copilot/median-sale-price-page) was never published and cannot be recovered remotely.

Please redo the original task from scratch in this repository:

Read AGENTS.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page that shows the median sale price for each city, computed from data/college_town_home_sales.csv. Leave out sales under $10,000 and state that rule on the page.

Follow the repository instructions and data description sheet. Make only the changes necessary to complete this task. Review the changes when finished, but do not create a pull request and do not merge anything.

Ensure your work is committed to a branch and that the branch is successfully pushed to GitHub. Once the branch is published, stop so I can review the changes and manually create the pull request myself."

- **Agent produced:** Rebuilt the page, calculated median sale prices for 18 cities, excluded sales under $10,000, displayed qualifying sales counts, and cited the dataset. It committed and pushed the work to a branch.

- **Checked or changed:** Reviewed the changes, created and merged the pull request manually, and confirmed the published site reflected the merged changes.

**## 2026-11-29: Round median sale prices to whole dollars**

- **Asked:** "Read AGENTS.md first. Update the median sale prices displayed on the page so they are rounded to the nearest whole dollar, with no decimal places. Keep the underlying median calculations unchanged; only change how the median prices are formatted for display. Do not make any other changes. Commit and push the changes to a new branch, but do not create a pull request or merge anything. I'll review the changes and create the pull request myself."

- **Agent produced:** Updated the displayed median sale prices to whole-dollar formatting without changing the underlying calculations.

- **Checked or changed:** Reviewed the changes, created and merged the pull request manually, and reloaded the live site to verify the update.
```

**## 2026-12-14: Add Q8 price-range days-on-market analysis**

- **Asked:** "Q1–Q7 are complete and merged. Do not modify their calculations, written answers, charts, controls, or behavior. This session is for Q8 only." "Q8. For a selected price range, which city has the shortest median days on market? Show every city's median days on market and the number of sales used." "Commit the changes and open a pull request into `main`. Do not merge the pull request."

- **Agent produced:** Added independent minimum and maximum price inputs, a city-and-state median days-on-market summary, counts, a responsive comparison chart, and an empty-range/invalid-input message. Q8 uses valid prices and rows with both dates, without deduplicating repeated addresses.

- **Checked or changed:** Independently recalculated the full valid-price range, $200,000–$425,000, exact $200,000 and $425,000 ranges, and the out-of-scope/no-results cases from the CSV. Browser output matched the independent per-city medians and counts; both exact-price endpoint cases were included. The browser also verified input updates, clamped overall scope, date-missing exclusions, invalid ranges, mobile width, and unchanged Q1–Q7 answers. An initial browser test left a temporary $6,000,000 maximum after its own assertion failed, so its next "minimum-only" case started from that stale value; I caught the setup error, reset both inputs to defaults, and reran the cases successfully.

**## 2026-12-14: Add Q9 monthly sales analysis**

- **Asked:** "Q1–Q8 are complete and merged. Do not modify their calculations, written answers, charts, controls, or behavior. This session is for Q9 only." "Q9. For a selected city and year, how many sales were recorded in each month, January to December? Use all rows with a sale date. Identify the month with the most sales." "Commit the changes and open a pull request into `main`. Do not merge the pull request."

- **Agent produced:** Added independent city/state and sale-year dropdowns, a dynamic monthly answer and 12-month chart, month-highlighting with tie support, zero-sales messaging, and Q9 scope notes in the README. Q9 derives the year/month from valid `sale_date` values, groups by city and state, and counts unique `listing_id` rows without applying a sale-price filter.

- **Checked or changed:** Independently checked 35,436 valid dated rows and confirmed all 35,442 `listing_id` values are unique; 71 dated rows are outside $10,000–$5,000,000. CSV counts matched the answer and chart for Gainesville, FL (2025 and 2024), Madison, WI (2025), and Savoy, IL (2026); Savoy also verified nine zero months and a January/February tie. Browser checks verified both controls update both outputs, an empty-selection message with 12 zero months, accessible labels, no horizontal overflow at 320px and 390px, no console errors, and unchanged Q1–Q8 answers. An initial browser verification script had a misspelled result variable and stopped before checking results; I corrected the test and reran all cases successfully. The inline JavaScript syntax check and `git diff --check` passed.

**## 2026-12-15: Address review findings for Q4 and Q5**

- **Asked:** "Ensure that Q4 only includes genuinely valid calendar dates." "If a campus has no qualifying records, handle that campus individually with a clear no-data message." "Determine whether Q9 is supposed to count CSV records or unique listing IDs." "Do not expand the filter behavior unless the assignment explicitly requires it."

- **Agent produced:** Q4 now applies its existing 2024/2025 and valid-price rules using `getValidSaleDateParts()` rather than a date-string prefix. Q5 now displays a campus-specific no-data value and ranks only campuses with qualifying medians, without throwing when a campus has no valid-price sales with both valid dates. Q9 and the shared dashboard filter scope were left unchanged.

- **Checked or changed:** Confirmed the CSV has no invalid nonblank sale dates, all 35,442 `listing_id` values are unique, and all 11 campuses currently have Q5 qualifying rows. Injected a synthetic `2025-02-31` record into a browser-loaded CSV response and confirmed the Q4 median stayed at $439,000; directly exercised Q5 with one empty campus and with every campus empty. Independently matched Q4 and Q5 calculations and all 12 Gainesville, FL 2025 Q9 monthly row counts. Confirmed dashboard reset, campus/city and combined filters, no-match state, Q7–Q10 controls, all Q1–Q10 headings, Insights, both themes, 390/768/1440px widths, no duplicate IDs, no browser errors, JavaScript syntax, and `git diff --check`.
