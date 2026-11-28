# Day 08 - Time Intelligence and Date Tables

## 📌 Problem:

You write your first time-intelligence measure:

`Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(sales[order_date]))`

It returns blank. Every row. No error, just blank.

You double-check the formula. It's correct. You have years of data. And still: blank.

The problem isn't the formula. You're using a date column inside your sales table instead of a proper, separate date table.

### ❓ The question is:

Why do time-intelligence functions need a dedicated date table, and what two things must that table have for `SAMEPERIODLASTYEAR` to work?

**Bonus Question:**

What menu action tells Power BI, "This is my calendar"?

## 💡 Solution:

**Why Time Intelligence Needs a Date Table**

Time-intelligence functions like `SAMEPERIODLASTYEAR` take the dates currently in context, shift them, and look at the corresponding period in the past.

For this, they need a continuous, gap-free list of dates.

A sales table cannot reliably provide this because it only contains dates when sales happened. Dates with no sales are missing.

A proper date table needs two things:

1. Continuous dates: One row for every single date in the range, without gaps, including days with zero sales.
2. Marked as a Date Table: Use `Table tools → Mark as date table` and select the date column.

Then connect the Date table to the sales table and use the Date table's column in the measure:

`Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))`

Now the function can shift the dates back one year and calculate the corresponding sales.

**The bonus:**

Go to `Table tools → Mark as date table` and select the Date column.

## ⭐ Key Takeaways:

- Time-intelligence functions need a dedicated date table.
- A date table must contain continuous dates without gaps.
- Mark the table using `Table tools → Mark as date table`.
- Connect the Date table to the sales table.
- Use the Date table's date column in time-intelligence functions.
- Every model that performs time comparisons should have a dedicated, marked Date table.
