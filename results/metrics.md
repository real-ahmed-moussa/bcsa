# Model Results — Bank Campaign Subscription Analysis

These are the original published results. Do not replace with re-run output.

## Rule Mining Summary

| Metric | Value |
|---|---|
| Algorithm | Apriori (arules package) |
| Minimum Support | 0.40 |
| Minimum Confidence | 0.80 |
| Rule Length | 1–6 items |
| RHS Constraint | `Has_Subscribed=yes` or `Has_Subscribed=no` |
| Rules Generated (non-trivial LHS) | 13 |
| High-Interest Rules (std. lift > 0.40) | 6 |
| Highest Standardized Lift | 0.602 |
| Lift Ranking Metric | Standardized lift (McNicholas, Murphy & O'Regan, 2008) |

## Key Result

| Finding | Value |
|---|---|
| Strongest rule | Married clients + no prior contacts → non-subscription |
| Highest Standardized Lift | **0.602** |
| High-interest rules retained | 6 (std. lift > 0.40) |

Full rule output with per-rule support, confidence, and lift values is available in the rendered `analysis.html`.

## Variable-Level Findings

| Variable | Signal | Notes |
|---|---|---|
| Marital Status | Strong | Appears in rules #1, #2, #3, #10; married = 60.6% of dataset |
| Prior Contact Count | Strong | Prev_Contacts=0 in rules #1, #5, #6, #7, #8, #10 |
| Loan Status | Moderate | Loan=no contributes in rules #2, #6, #9, #13 |
| Housing Loan | Moderate | Housing_Loan=yes in rules #4 and #7 |
| Contact Method | Moderate | Cellular in rules #5, #9, #12 |
| Job Type | None | No rules met thresholds |
| Education | None | No rules met thresholds |
| Contact Month | None | No rules met thresholds |
| Day of Week | None | No rules met thresholds |

## Dataset Context

| Property | Value |
|---|---|
| Records | 38,245 |
| Non-Subscription Rate | 88.9% (33,987 clients) |
| Subscription Rate | 11.1% (4,258 clients) |

## Reference

McNicholas, P. D., Murphy, T. B., & O'Regan, M. (2008). Standardising the lift of an association rule. *Computational Statistics & Data Analysis*, 52(10), 4712–4721.
