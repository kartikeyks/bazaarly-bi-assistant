# Failures found

| # | Question | What failed | Cause | Fix |
|---|---|---|---|---|
| 1 | Total GMV in 2025 | Query error (could not cast text to BIGINT) | order_date_key is an integer yyyymmdd, but the assistant compared it to a date string | Rule 9: join dim_date and filter on d.year |
| 2 | Top 5 categories by net revenue | Column `category` not found | Category lives only in dim_product; join missing | Rule 10 and a worked example |
| 3 | Top 5 categories by net revenue | Wrong net revenue logic | Refunded items were filtered out instead of subtracting the refund | Rule 11 |
| 4 | Month-on-month GMV growth (H1) | Wrong numbers, signs flipped, month column missing | LAG formula reversed (previous minus current); the query ran without error | Rule 13 (growth = (current - previous) / previous) |
| 5 | Total refunds (S6) | Explanation said "$" | Model default; the data is in INR | Rule 14 |
| 6 | Month-on-month % change in orders | Signs flipped and month column missing, same bug as H1 | A written rule fixed only the original question; the model repeated the mistake on a new metric | Added a worked example with the correct LAG pattern; retest matched the key |
| 7 | How did orders grow month over month | Returned counts, not percentages | Vague wording was answered literally | Ask for "percentage change" explicitly |

Guardrails worked as designed: profit, churn, age and marketing questions were refused, and failed queries returned an error instead of a guessed number.
