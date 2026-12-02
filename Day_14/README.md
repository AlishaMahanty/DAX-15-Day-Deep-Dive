# Day 14 - Disconnected Tables and SWITCH

## 📌 Problem:

A business grows 353% compared to last year, but still misses its target by 20%.

Both facts are true, but they tell different stories. Stakeholders want to switch between Last Year and Target comparisons on the same dashboard with one click.

### ❓ The question is:

How can you build a single benchmark measure that switches between Last Year and Target based on a user's selection? What two things are needed?

**Bonus Question:**

Why must the table be disconnected from the data model?

## 💡 Solution:

To create one toggle for two baselines, we need two things:

1. **Disconnected Table:** Create a table called `Set BM` with two rows:
   - vs Last Year (ID 1)
   - vs Target (ID 2)

   Add it as a single-select slicer. Do not create relationships with other tables. It is only used to capture the user's selection.

2. **SWITCH Function:** Use `SELECTEDVALUE` to read the selected option and `SWITCH` to choose the correct benchmark.

```dax
NS BM =
SWITCH(
    SELECTEDVALUE('Set BM'[ID]),
    1, [NS LY],
    2, [NS Target]
)
```

Now, every KPI and variance column can use `NS BM` instead of a fixed baseline. One click switches the dashboard comparison.

**The bonus:**

The table must be disconnected because it only captures the user's button selection. It should not filter the data model.

**Additional Detail:**

Targets may not exist for every level of data. For example, a country-level target may not be meaningful when a customer is selected. Use `ISCROSSFILTERED` to return `BLANK` and show a "Targets not available" message instead of a misleading value.

## ⭐ Key Takeaways:

- A disconnected table can capture user selections without filtering other tables.
- `SWITCH` selects the benchmark based on the slicer selection.
- `SELECTEDVALUE` reads the selected option.
- `ISCROSSFILTERED` can help prevent misleading target values when targets are not available at a particular level.
