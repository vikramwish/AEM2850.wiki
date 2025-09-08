# Introduction to Core `dplyr` Functions

This page introduces essential `dplyr` functions for data analysis. These functions are widely used for business analytics tasks such as cleaning data, generating new metrics, and summarising results.

---

## 1. `select()`
**Purpose:** Choose specific columns from a dataset.  

**Usage:**
```r
flights |>
  select(arr_delay, dep_time, carrier)



***

Key Takeaways
1. `select()` → choose variables
2. `mutate()` → create new metrics
3. `arrange()` → sort results
4. `group_by() + summarize()` → aggregate data
5. `slice_max()` → find top performers
Together, these form the backbone of business data analysis workflows in R.