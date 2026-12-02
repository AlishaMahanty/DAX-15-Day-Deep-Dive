# Day 10 - DATEADD vs PARALLELPERIOD

## 📌 Problem:

`SAMEPERIODLASTYEAR` (Day 9) only moves exactly one year back. But business questions can also involve comparing sales with last month, three years ago, or the full previous quarter.

For these comparisons, two other functions are useful: `DATEADD` and `PARALLELPERIOD`. They may look similar, but they return different date ranges.

### ❓ The question is:

You select 1 January to 5 December 2023. With a -1 year offset, `DATEADD` returns one date range and `PARALLELPERIOD` returns a different one. What's the difference?

**Bonus Question:**

If `SAMEPERIODLASTYEAR` is the King in chess, which piece is `DATEADD`, and why?

## 💡 Solution:

**DATEADD vs PARALLELPERIOD: The Chess Metaphor**

Think of the three time-intelligence functions as chess pieces:

- **SAMEPERIODLASTYEAR = King:** Moves exactly one year back, keeping the same period.
- **DATEADD = Queen:** Moves in any direction, by any unit and number of steps, while following your selected date range exactly.
- **PARALLELPERIOD = Queen's cousin:** Ignores the exact selected date range and returns the entire parent period.

**The worked example:**

Selection: 1 January to 5 December 2023

- `DATEADD(date, -1, YEAR)` returns 1 January to 5 December 2022. It shifts the same selected date range back by one year.
- `PARALLELPERIOD(date, -1, YEAR)` returns 1 January to 31 December 2022. It returns the entire previous year.

**How to choose:**

- Need the exact same days from the previous period? Use `DATEADD`.
- Need the full previous parent period? Use `PARALLELPERIOD`.
- Need a simple comparison with last year? Use `SAMEPERIODLASTYEAR`.

**The bonus:**

`DATEADD` is the **Queen** because it can move in any direction, by any unit and number of steps, while following the selected date range.

## ⭐ Key Takeaways:

- `DATEADD` shifts the selected date range by the specified interval.
- `PARALLELPERIOD` returns the entire previous or next period.
- `SAMEPERIODLASTYEAR` shifts the selected period exactly one year back.
- Use `DATEADD` for exact-period comparisons.
- Use `PARALLELPERIOD` for full-period comparisons.
