# SQL Join Fundamentals

## INNER JOIN

An INNER JOIN returns only rows that have matching values in both tables.

When to use it:
- When you only want data that exists in both tables

What data it returns:
- Customers that have orders
- Orders that belong to customers

Example explanation:
If a customer has no orders, they will not appear in the result.

## LEFT JOIN

A LEFT JOIN returns all rows from the left table and matching rows from the right table.

When to use it:
- When you want all records from the main table, even if there is no match

What data it returns:
- All customers
- Orders if they exist
- NULL values if they do not

Difference from INNER JOIN:
- LEFT JOIN keeps unmatched rows
- INNER JOIN removes unmatched rows

## Why joins are powerful but risky

Joins are powerful because they:
- Combine data from multiple tables
- Enable complex analysis

Risks include:
- Poor performance on large datasets
- Duplicate rows if joins are incorrect
- Incorrect results due to bad data quality
