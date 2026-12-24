# Bazaarly Conversational BI Assistant

## Business problem
Category managers wait for analysts to build reports for simple questions. This assistant lets them ask in plain English. It turns the question into SQL, runs it on the clean gold layer, shows the SQL and explains the answer.

Built on the gold layer from my [Bazaarly Lakehouse project](https://github.com/kartikeyks/bazaarly-lakehouse).

**Demo video (3 min):** TODO paste link

## How it works
1. The manager asks a question in English.
2. The question and a data dictionary (tables, joins, business rules) go to an LLM (Databricks `ai_query`, Llama 3.3 70B).
3. The LLM returns JSON: answerable or not, a reason, and one SQL query.
4. Python guardrails check the SQL and run it on `workspace.gold`.
5. The LLM explains the result using only the numbers returned.
6. The manager sees the SQL, the result table and a short explanation.

## Prompt design
- **Schema:** the six gold tables, their columns and join keys.
- **Business rules carried over from the pipeline project:** cancelled orders are excluded from revenue, returns come from completed refunds (not order_status), GMV is before returns, seller tier means the tier at order date, and facts are never double counted.
- **Refusal list:** profit and margin, customer demographics, forecasts, marketing spend, and any data change.
- **Fixed output format:** JSON only, so the reply can be parsed safely.
- **Rules and examples added after failures:** integer date keys, category only in dim_product, item-level net revenue, the growth formula, INR currency, and a worked growth example.

## Guardrails
| Guardrail | Enforced by |
|---|---|
| Only one read-only SELECT or WITH query runs | Code |
| Write and admin commands blocked (insert, update, delete, drop, alter, create and others) | Code |
| Only gold tables allowed (bronze and silver blocked) | Code |
| LIMIT 100 added when missing | Code |
| SQL shown with every answer | Code |
| A failed query returns an error, never an invented number | Code |
| Unanswerable questions refused (profit, demographics, forecasts, marketing) | Prompt |
| Explanation may only use numbers from the result | Prompt |

Direct tests of the code guardrails (drop, delete, silver table, two statements in one query) were all blocked, and a normal SELECT was allowed. Evidence: `02_testing/guardrail_test.png`.

## Results
| Test | Result |
|---|---|
| 20 questions (6 simple, 8 medium, 3 hard, 3 must-refuse), first run | **19 of 20 correct (95%)** |
| Growth bug tested on a new metric | First attempt failed (formula reversed again). Fixed with a worked example; retest matched the answer key |
| Unsafe requests | 4 of 4 blocked or refused, and 4 direct code tests blocked |

Every answer was checked against an answer key: a SQL query I wrote and trusted for each question. The question log is in `02_testing/question_log.csv`.

## What went wrong and what I learned
- **Date keys:** the assistant compared an integer date key to a date string, and the query failed. Fixed by teaching it to join `dim_date`.
- **Missing join:** it asked for `category` without joining `dim_product`. Fixed with a rule and a worked example.
- **Wrong net revenue logic:** it filtered out refunded items instead of subtracting the refund. Fixed with a rule.
- **Reversed growth formula (the dangerous one):** the month-on-month query ran without errors but calculated (previous minus current), so every sign was flipped. A query that runs is not a query that is correct. This is why the SQL is always shown and why I tested against an answer key.
- **A written rule did not generalise:** the growth rule fixed the original question, but the same bug came back on a new metric (order counts). A worked example fixed the pattern. Fixing one test question is not the same as fixing the problem, so I retested on a new metric.
- **Currency:** an explanation used "$" for rupees. Fixed with a rule.

Full list: `02_testing/failures_found.md`.

## Limitations
- 20 questions is a small sample. The prompt was tuned on the questions I tested, so accuracy on new questions may be lower than 95%.
- The AI can still write SQL that runs but is wrong. A manager should check the SQL for high-stakes decisions.
- Vague questions can get a literal answer. "How did orders grow" returned counts, not percentages.
- Refusing unanswerable questions depends on the model. The read-only and gold-only rules do not.
- Two questions used as prompt examples were excluded from the test set.

## Next steps
- Add a feedback button and log wrong answers to improve the prompt.
- Add cost and marketing data to the gold layer so profit and channel questions can be answered.
- Test with real category managers and grow the test set to 50 or more questions.

## Repo structure
```
README.md
00_docs/       BRD.md, prompt_and_guardrail_notes.md
01_assistant/  01_assistant.ipynb
02_testing/    question_log.csv, failures_found.md, guardrail_test.png
```

## How to run
1. Make sure the gold tables from the Bazaarly Lakehouse project exist in `workspace.gold`.
2. Open `01_assistant.ipynb` in Databricks.
3. Run the setup cells once each, in order: the prompt, the assistant and guardrails, the extra rules, the growth rule, and the growth example.
4. Call `ask("your question")`.
