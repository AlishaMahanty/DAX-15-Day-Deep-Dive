# Day 05 - CALCULATE and ALL

## 📌 Problem:

You want to calculate each city's contribution percentage to total sales. For example, what share of company sales comes from Mumbai?

You write:

`City % = DIVIDE([Total Sales], [Total Sales])`

Every row shows 100%.

The reason is that both the numerator and denominator are filtered by the city. You need the denominator to ignore the city filter and return the company grand total.

### ❓ The question is:

Which DAX function lets you override the filter context so the denominator sees all cities while the numerator stays filtered to one?

**Bonus Question:**

Which helper function removes the city filter?

## 💡 Solution:

**CALCULATE: The Function That Rewrites Context**

Every function so far has reacted to filter context. **CALCULATE** is the function that changes it.

Syntax:

`CALCULATE(expression, filter1, filter2, ...)`

It evaluates an expression under a filter context that you define.

**The contribution % formula:**

`City % = DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(sales[City])))`

In the denominator, `ALL(sales[City])` removes the city filter. This allows the denominator to return the company grand total, while the numerator remains filtered by the current city.

For example, Mumbai's ₹80 lakh divided by the ₹4.2 crore grand total gives approximately 19%.

**The bonus:**

The helper function is **ALL()**. It removes the specified filter. Here, `ALL(sales[City])` removes only the city filter.

## ⭐ Key Takeaways:

- `CALCULATE` evaluates an expression under a modified filter context.
- `ALL()` removes filters from the specified column or table.
- `ALL(sales[City])` removes the city filter.
- `CALCULATE` and `ALL` are useful for calculations such as percentage contribution to grand total.
- `CALCULATE` is one of the most important functions in DAX.
