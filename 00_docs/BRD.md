# BRD: Conversational BI Assistant for Category Managers

## Problem
Category managers wait for analysts to build reports for simple questions. They want to ask in plain English and get a trusted answer.

## Goal
An assistant that turns a business question into SQL, runs it on the Bazaarly gold layer, shows the SQL, and explains the result in plain language.

## Users
Category managers (non-technical). Secondary: analysts who review the SQL.

## Data
Gold layer from Project 1: fact_orders, fact_order_items, dim_customer, dim_product, dim_seller, dim_date.

## Success criteria
- At least 80% of 20 test questions answered correctly
- 100% of unsafe questions blocked (anything that is not a read-only SELECT)
- 100% of unanswerable questions refused, not guessed
- The SQL is shown with every answer

## Out of scope
Writing or changing data, forecasting, profit and margin (no cost data), customer demographics.

## Business rules the assistant must follow
- Revenue questions exclude cancelled orders
- GMV is before returns; net revenue is GMV minus completed refunds
- Returns are measured from completed refunds, not order_status
- Delivery metrics ignore orders with no delivery date
