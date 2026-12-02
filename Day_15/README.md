# Day 15 - DIVIDE and Common DAX Mistakes

## 📌 Problem:

Last question of the series. Three measures, one bug each. Can you spot all three?

**Measure 1:**

`Profit Margin = [Total Profit] / [Total Sales]`

**Measure 2:**

`Profit = sales[Revenue] - sales[Cost]`

(Written as a measure.)

**Measure 3:**

`Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(sales[order_date]))`

Each one looks reasonable. But each one breaks or misleads in a way we covered over the last 14 days.

### ❓ The question is:

Name the bug in each measure and explain how to fix it.

**Bonus Question:**

Which safe-division function should replace the slash in Measure 1, and what does it protect you from?

## 💡 Solution:

**The Three Bugs and Their Fixes**

**Bug 1: Using the division operator (`/`)**

`[Total Profit] / [Total Sales]` can return an error when Sales is zero.

**Fix:** Use `DIVIDE()`.

`DIVIDE([Total Profit], [Total Sales])`

It returns BLANK (or a specified alternative result) when the denominator is zero.

**Bug 2: No Row Context**

`Profit = sales[Revenue] - sales[Cost]` written as a measure produces an error because a measure cannot directly access individual row values without row context.

**Fix:** Use:

`Profit = SUM(sales[Revenue]) - SUM(sales[Cost])`

Or use `SUMX` for row-by-row calculations.

**Bug 3: No Date Table**

Using `SAMEPERIODLASTYEAR` with the fact table's date column can return BLANK when a proper date table is missing.

**Fix:** Use a marked, continuous date table with the `SAMEPERIODLASTYEAR` function.

**The bonus:**

The function is **DIVIDE()**.

It protects against division by zero by returning BLANK or a specified alternative result instead of producing a division error.

## ⭐ Key Takeaways:

- Use `DIVIDE()` instead of `/` for safe division.
- `DIVIDE()` handles zero denominators by returning BLANK or an alternative result.
- Measures cannot directly access individual row values without row context.
- Use `SUM()` for column aggregation or `SUMX()` for row-by-row calculations.
- Time-intelligence functions such as `SAMEPERIODLASTYEAR` require a proper, marked, continuous date table.
- DAX measures calculate within a context, and `CALCULATE` is used to modify that context.
- Understanding context is fundamental to writing correct DAX measures.
