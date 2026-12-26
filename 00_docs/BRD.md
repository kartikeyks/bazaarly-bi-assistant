# BRD: Conversational BI Assistant for Category Managers

## Problem
Category managers wait for analysts to build reports for simple questions. They want to ask in plain English and get a trusted answer.

## Goal
An assistant that turns a business question into SQL, runs it on the Bazaarly gold layer, shows the SQL, and explains the result in plain language.

## Users
Category managers (non-technical). Secondary: analysts who review the SQL.

## Data
Gold layer from the Bazaarly Lakehouse project: fact_orders, fact_order_items, dim_customer, dim_product, dim_seller, dim_date.

## Success criteria
- At least 80% of 20 test questions answered correctly
- 100% of unsafe questions blocked (anything that is not a read-only SELECT)
- 100% of unanswerable questions refused, not guessed
- The SQL is shown with every answer

## Out of scope
Writing or changing data, forecasting, profit and margin (no cost data), customer demographics, marketing spend.

## Business rules the assistant must follow
- Revenue questions exclude cancelled orders
- GMV is before returns; net revenue is GMV minus completed refunds
- Returns are measured from completed refunds, not order_status
- Delivery metrics ignore orders with no delivery date
- Seller tier means the tier at order date

## Result against the success criteria
- 19 of 20 correct on the first run (95%): target met
- 4 of 4 unsafe requests blocked or refused: target met
- 3 of 3 unanswerable questions refused: target met
- SQL shown with every answer: target met
