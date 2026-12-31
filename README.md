# 📌 Bank Campaign Subscription Analysis

> Applies Apriori association rule mining to 38,245 bank marketing records to extract client attribute combinations that predict term deposit non-subscription, ranked by standardized lift.

## 📖 Overview
 - Applies the Apriori algorithm to a Portuguese bank's direct marketing campaign dataset (41,188 clients, 10 categorical variables) to identify attribute combinations that predict term deposit subscription rejection.
 - Uses standardized lift (McNicholas, Murphy & O'Regan, 2008) as the ranking metric, correcting for the marginal probability dependency that makes raw lift incomparable across rules at different support levels.
 - Built entirely in R as a reproducible R Markdown report, with preprocessing, rule mining, variable-level sub-analyses, and all four visualizations contained in a single `analysis.Rmd` file.
 - Addresses severe class imbalance (88.9% non-subscription rate) by constraining the Apriori RHS to `Has_Subscribed` and applying standardized lift to rank rules fairly at high-support thresholds.

## 🏢 Business Impact

Campaign managers at retail banks waste significant outreach budget contacting clients unlikely to convert to term deposits. By extracting association rules linking client attributes to non-subscription at support ≥ 0.40 and confidence ≥ 0.80, this analysis delivers six actionable exclusion rules that identify low-conversion client segments to deprioritize. The strongest rule — married clients with no prior campaign contact (standardized lift = 0.602) — provides an immediately deployable targeting filter that reduces wasted calls and improves overall conversion rates without requiring a predictive model or additional technical infrastructure.

## 🚀 Features
✅ **Apriori Rule Mining:** Extracts association rules with RHS constrained to the subscription outcome variable, ensuring all rules are directly predictive of campaign results.  
✅ **Standardized Lift Ranking:** Rescales raw lift to [0, 1] using theoretically achievable bounds per McNicholas et al. (2008), enabling fair cross-rule comparison despite differing marginal probabilities.  
✅ **Variable-Level Sub-Analyses:** Runs targeted Apriori models for marital status, contact method, prior contact count, and loan status to isolate individual variable signal contributions.  
✅ **Reproducible HTML Report:** Single `analysis.Rmd` renders a self-contained report with embedded code, output, and all visualizations via R Markdown with the `flatly` theme.  
✅ **Class Imbalance Handling:** Applies high-support thresholds and standardized lift rather than accuracy-based metrics to extract meaningful signal from an 88.9% majority-class dataset.  
✅ **Complete-Case Preprocessing:** Removes ~7% of records with `"unknown"` values, preserving rule interpretability without introducing imputation artifacts that could distort association patterns.  

## ⚙️ Tech Stack
| Technology    | Purpose                                                         |
| ------------- | --------------------------------------------------------------- |
| `R`           | Primary analysis language; all code written in R Markdown       |
| `arules`      | Apriori algorithm execution, rule extraction, and inspection    |
| `ggplot2`     | All four visualizations (bar charts, scatter plot, facet plots) |
| `dplyr`       | Data manipulation, filtering, and slice operations              |
| `tidyr`       | Pivoting predictor variables for EDA facet bar charts           |
| `scales`      | Axis label formatting for percentage and comma notation         |
| `rmarkdown`   | Reproducible HTML report rendering with floating TOC            |

## 📂 Project Structure
<pre>
📦 Bank Campaign Subscription Analysis
 ┣ 📂 data
 ┃ ┗ 📂 raw
 ┃   ┣ 📜 dataset.csv
 ┃   ┗ 📜 README.md
 ┣ 📂 figures
 ┃ ┣ 📜 01_target-distribution.png
 ┃ ┣ 📜 02_variable-frequencies.png
 ┃ ┣ 📜 03_rule-scatter.png
 ┃ ┗ 📜 04_top-rules-lift.png
 ┣ 📂 results
 ┃ ┗ 📜 metrics.md
 ┣ 📜 analysis.Rmd
 ┣ 📜 LICENSE
 ┗ 📜 README.md
</pre>

> **Why `analysis.html`?** The rendered HTML report is committed alongside `analysis.Rmd` so the full output — including all figures, rule tables, and inline statistics — is viewable without requiring an R installation or re-running the document.

## 🛠️ Installation

1️⃣ **Install R Dependencies**
<pre>
install.packages("renv")
renv::restore()
</pre>

2️⃣ **Render the Report**
<pre>
rmarkdown::render("analysis.Rmd")
</pre>

The rendered report opens as `analysis.html`. Results are reported as originally obtained; `set.seed(42)` is used throughout.

## 📂 Figures

### Class Imbalance: Term Deposit Subscriptions

  ![Target variable distribution showing 88.9% non-subscription rate](figures/01_target-distribution.png)

### Predictor Variable Distributions

  ![Faceted bar charts for all nine categorical predictor variables](figures/02_variable-frequencies.png)

### Association Rules: Support vs. Confidence

  ![Scatter plot of all 13 rules — point size represents lift, color intensity represents standardized lift](figures/03_rule-scatter.png)

### Top 6 Rules by Standardized Lift

  ![Horizontal bar chart of the six rules exceeding the 0.40 standardized lift threshold](figures/04_top-rules-lift.png)

## 📊 Results
 - **Task:** Association rule mining on 38,245 bank marketing records to identify client attribute combinations predicting term deposit non-subscription.
 - **Rules generated:** 13 non-trivial rules at support ≥ 0.40 and confidence ≥ 0.80; 6 retained above the standardized lift threshold of 0.40.
 - **Strongest rule:** Married clients with no prior campaign contact → non-subscription (standardized lift = 0.602), the clearest single exclusion signal.
 - **Key predictors:** Marital status appears in the top three rules; prior contact count (`Prev_Contacts=0`), contact method, and loan status contribute signal in combination rules.
 - **Variables without rules:** Job type, education level, contact month, and day of week produced no rules at these thresholds, because no single value covers 40% of clients. Month and job still matter: subscription runs from 6.5% (May) to 50.7% (March), and from 7.0% (blue-collar) to 30.2% (students).

## 📝 License
This project is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use needs my permission. The dataset keeps its own license.
