# Prompt and Guardrail Notes

## How the assistant works
1. The manager asks a question in English.
2. The question plus a data dictionary (the prompt) goes to an LLM (Databricks `ai_query`, Llama 3.3 70B).
3. The LLM returns JSON: answerable (true or false), a reason, and one SQL query.
4. The code checks the SQL (guardrails), runs it on the gold layer, and asks the LLM to explain the result.
5. The manager sees the SQL, the table and a short explanation.

## Prompt design
- **Schema:** all six gold tables, columns and join keys.
- **Business rules:** exclude cancelled orders from revenue, returns come from completed refunds, GMV is before returns, seller tier is the tier at order date, no double counting when joining facts.
- **Refusal list:** profit and margin, customer demographics, forecasts, marketing spend, any data change.
- **Fixed output format:** JSON only, so the reply can be parsed safely.
- **Rules added after failures:** integer date keys, category only in dim_product, item-level net revenue, growth formula, INR currency.
- Rule 13 and the worked growth example were added after the month-on-month failures.

## Guardrails
| # | Guardrail | Enforced in |
|---|---|---|
| 1 | Only a single SELECT or WITH query runs | Code (`check_sql`) |
| 2 | Write and admin commands blocked | Code |
| 3 | Only workspace.gold tables; bronze and silver blocked | Code |
| 4 | LIMIT 100 added when missing | Code |
| 5 | SQL shown with every answer | Code |
| 6 | Unanswerable questions refused, not guessed | Prompt (answerable flag) |
| 7 | Failed queries return an error message, never an invented number | Code |
| 8 | Explanation may only use numbers from the result | Prompt |

## Guardrail tests
Drop table, delete rows, a silver table, and two statements in one query were all blocked. A normal SELECT was allowed with LIMIT 100 added. After the delete request, fact_orders still had 53,206 rows.

## Limits
- The model can write SQL that runs but is wrong (see H1). The SQL is always shown so it can be checked.
- Guardrail 6 depends on the model; guardrails 1 to 4 do not.
- Accuracy was measured on 20 questions, a small sample.
