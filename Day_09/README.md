# Day 09 - Year-over-Year (YoY) Sales Growth

## 📌 Problem:

This is a common interview question:

"Write a measure for year-over-year sales growth %."

Many candidates overcomplicate it by using calculated columns or manual date calculations.

The solution requires just two measures and a division.

### ❓ The question is:

Using a marked Date table, write the two measures needed:

1. Sales for the same period last year.
2. YoY growth % comparing this period with last year.

**Bonus Question:**

Which single time-intelligence function does the main work in the first measure?

## 💡 Solution:

**YoY Growth Using Two Measures**

**1. Sales for the same period last year:**

```dax
Sales LY =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Date'[Date])
)
```

**2. YoY Growth %:**

```dax
YoY Growth % =
DIVIDE(
    [Total Sales] - [Sales LY],
    [Sales LY]
)
```

`SAMEPERIODLASTYEAR` shifts the dates in the current context back by one year, and `CALCULATE` retrieves sales for that period.

The second measure compares current sales with last year's sales. `DIVIDE` safely handles cases where last year's sales are zero.

These measures are dynamic: when used by month or quarter, they automatically compare the same period from the previous year.

**The bonus:**

`SAMEPERIODLASTYEAR` is the time-intelligence function that does the heavy lifting.

**Important:** These measures require a marked, continuous Date table. Without it, the result may return blank.

## ⭐ Key Takeaways:

- YoY growth requires two measures: Sales LY and YoY Growth %.
- `SAMEPERIODLASTYEAR` shifts the current date context back one year.
- `CALCULATE` retrieves sales for the shifted period.
- Use `DIVIDE` to safely handle division by zero.
- YoY calculations adapt automatically to the selected month, quarter, or date range.
- A marked, continuous Date table is required for time-intelligence calculations.
