# Day 11 - Year-to-Date (YTD) Calculation

## 📌 Problem:

Your CFO opens the dashboard and asks: "How much have we sold so far this financial year, as of today?"

Not just this month or last year, but the accumulating total from 1 April up to the current date.

Monthly sales won't answer this. You need a running total that keeps adding up throughout the financial year.

### ❓ The question is:

Which single DAX function turns Total Sales into a running total from the start of the financial year to the current date?

**Bonus Question:**

India's financial year starts in April, not January. How do you tell the function that?

## 💡 Solution:

**YTD: The Running Total in One Function**

The answer is **TOTALYTD()**.

`TOTALYTD()` takes Total Sales and accumulates it from the beginning of the year up to the latest date in the current context.

For example:

- April → April sales
- May → April + May sales
- June → April + May + June sales

The total keeps increasing as the year progresses.

**The bonus:**

Add `"31-03"` as the third argument to specify that the financial year ends on 31 March.

This makes the accumulation reset every April instead of January.

### 📝 Query:

**YTD Measure**

```dax
Sales YTD =
TOTALYTD(
    [Total Sales],
    'Date'[Date]
)
```

**YTD Measure for India's Financial Year**

```dax
Sales YTD =
TOTALYTD(
    [Total Sales],
    'Date'[Date],
    "31-03"
)
```

## ⭐ Key Takeaways:

- `TOTALYTD()` calculates cumulative sales from the beginning of the year to the current date in context.
- YTD means Year-to-Date.
- The calculation accumulates month by month.
- Use `"31-03"` to set 31 March as the financial year-end.
- `TOTALQTD()` calculates Quarter-to-Date.
- `TOTALMTD()` calculates Month-to-Date.
- `TOTALYTD()`, `TOTALQTD()`, and `TOTALMTD()` are shorthand for time-intelligence calculations using date filters.
