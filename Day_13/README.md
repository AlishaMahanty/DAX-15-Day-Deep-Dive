# Day 13 - SWITCH Function

## 📌 Problem:

You build a KPI card. The user wants a button to switch what it shows: Sales, then Profit, then Quantity, then Orders.

Your first instinct is to use nested `IF` statements.

`IF(selection = "Sales", [Sales], IF(selection = "Profit", [Profit], IF(selection = "Quantity", ...)))`

By the fourth option, it becomes an unreadable staircase of brackets.

There's a function built exactly for this: one input, many possible outputs.

### ❓ The question is:

Which DAX function replaces nested `IF` statements with a clean list of condition-and-result pairs? And what value do you pass as its first argument to use it for free-form conditions?

**Bonus Question:**

At how many conditions should you switch from `IF` to this function?

## 💡 Solution:

**SWITCH: One Measure, Many Outputs**

The function is **SWITCH**.

It replaces nested `IF` statements with a flat list of conditions and results.

```dax
Selected KPI =
SWITCH(
    SELECTEDVALUE(kpi_picker[choice]),
    "Sales", [Total Sales],
    "Profit", [Total Profit],
    "Quantity", [Total Quantity],
    "Orders", [Order Count],
    BLANK()
)
```

It checks the selected value, matches it, and returns the corresponding measure.

`BLANK()` is the default result when nothing matches.

**SWITCH(TRUE()):**

When conditions involve ranges or comparisons instead of simple equality, pass `TRUE()` as the first argument.

```dax
Tier =
SWITCH(
    TRUE(),
    [Total Sales] >= 1000000, "Platinum",
    [Total Sales] >= 500000, "Gold",
    "Standard"
)
```

Each condition is checked from top to bottom, and the first TRUE condition wins.

**The bonus:**

- Two outcomes → Use `IF`.
- Three or more outcomes → Use `SWITCH` because it is easier to read and maintain.

## ⭐ Key Takeaways:

- `SWITCH` replaces multiple nested `IF` statements.
- `SELECTEDVALUE()` retrieves the selected value from a column.
- `BLANK()` provides a default result when no condition matches.
- Use `SWITCH(TRUE())` for conditions involving ranges and comparisons.
- Conditions in `SWITCH(TRUE())` are checked from top to bottom.
- Use `IF` for two outcomes and `SWITCH` for three or more outcomes.
