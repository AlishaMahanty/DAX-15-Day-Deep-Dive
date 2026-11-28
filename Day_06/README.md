# Day 06 - Context Transition

## 📌 Problem:

You build a measure:

`Avg Customer Sales = AVERAGEX(customers, [Total Sales])`

You expect it to calculate each customer's total sales and then average the results.

But how does `[Total Sales]` know which customer's sales to calculate when a measure has no row context?

### ❓ The question is:

When you call a measure inside a row-by-row iterator, something silently converts that row into a filter. What is this hidden conversion called, and which function performs it?

**Bonus Question:**

Which function from Day 5 does this behind the scenes?

## 💡 Solution:

**Context Transition: The Magic Inside Every Iterator**

The hidden conversion is **Context Transition**.

When you call a measure inside a row context, DAX automatically wraps it in `CALCULATE`. `CALCULATE` converts the current row into a filter.

For example, inside:

`AVERAGEX(customers, [Total Sales])`

When the iterator reaches customer Asha, DAX effectively evaluates:

`CALCULATE([Total Sales])`

This converts the current row for Asha into a filter for Asha. As a result, `[Total Sales]` returns only Asha's sales.

That's why the measure works for each customer even though it does not have row context by itself.

**The bonus:**

The function is **CALCULATE**. It performs the context transition behind the scenes.

## ⭐ Key Takeaways:

- Context transition converts row context into filter context.
- When a measure is called inside row context, DAX automatically applies `CALCULATE`.
- `CALCULATE` converts the current row into a filter.
- This allows measures to return values for each row inside iterators such as `SUMX` and `AVERAGEX`.
- A measure reference inside row context carries an implicit `CALCULATE`.
