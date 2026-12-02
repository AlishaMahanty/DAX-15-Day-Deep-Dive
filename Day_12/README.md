# Day 12 - VAR and RETURN in DAX

## 📌 Problem:

The YoY measure calculates last year's sales twice using `CALCULATE()` and `SAMEPERIODLASTYEAR()`. This makes the formula harder to read and may cause the same calculation to be evaluated more than once.

### ❓ The question is:

Which DAX keyword stores a value under a name so it can be reused in a measure? And which keyword returns the final result?

**Bonus Question:**

Does using a variable make the measure faster, slower, or the same?

## 💡 Solution:

**The keywords are `VAR` and `RETURN`.**

- `VAR` stores a value under a name.
- `RETURN` gives the final result.

Using a variable, the YoY measure becomes cleaner. Last year's sales are calculated once, stored as `SalesLY`, and reused in the formula.

**The bonus:**

Using a variable is usually faster because DAX evaluates the variable once and reuses the stored result instead of repeating the same calculation.

### 📝 Query:

**YoY % using VAR and RETURN:**

```dax
YoY % =
VAR SalesLY =
    CALCULATE(
        [Total Sales],
        SAMEPERIODLASTYEAR('Date'[Date])
    )
RETURN
    DIVIDE([Total Sales] - SalesLY, SalesLY)
```

## ⭐ Key Takeaways:

- `VAR` stores a value under a meaningful name.
- `RETURN` provides the final result.
- Variables help avoid repeating the same calculation.
- A variable's value stays fixed once it is set.
- Use meaningful names and build complex measures with small variables to make DAX easier to read and maintain.
