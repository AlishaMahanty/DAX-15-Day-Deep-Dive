# Day 07 - FILTER Function

## 📌 Problem:

Your manager asks: "How many customers spent more than the average customer?"

You try:

`CALCULATE([Customer Count], sales[amount] > [Avg Sales])`

Power BI returns an error because a simple CALCULATE filter cannot handle a condition that compares each row with a measure.

### ❓ The question is:

Which DAX function lets CALCULATE filter customers whose sales are above average by checking the condition row by row?

**Bonus Question:**

Why does a plain CALCULATE filter fail here, but this function succeeds?

## 💡 Solution:

**FILTER: When a Simple Condition Isn't Enough**

The answer is **FILTER**.

Simple CALCULATE filters work with fixed conditions, such as:

`CALCULATE([Sales], dim_market[market] = "India")`

But a condition that compares sales with an average measure needs to be evaluated row by row. A simple filter cannot perform this iteration. `FILTER` can.

Syntax:

`FILTER(table, condition)`

It checks each row and returns a table containing only the rows where the condition is true.

**The solution:**

```dax
High Value Customers =
CALCULATE(
    [Customer Count],
    FILTER(customers, [Total Sales] > [Avg Sales])
)
```

`FILTER` checks every customer, compares their total sales with the average, and keeps only customers whose sales are above average. `CALCULATE` then counts those customers.

**The bonus:**

A plain CALCULATE filter fails because it cannot iterate through rows to evaluate a condition involving a measure. `FILTER` succeeds because it checks the condition row by row.

## ⭐ Key Takeaways:

- `FILTER` returns a table containing rows that satisfy a condition.
- It evaluates the condition row by row.
- Use simple CALCULATE filters for fixed conditions.
- Use `FILTER` for conditions involving measures or row-level logic.
- `FILTER` creates row context, and measures inside it undergo context transition.
