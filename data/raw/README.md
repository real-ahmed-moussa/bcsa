# Dataset: Bank Campaign Subscription

## Source

UCI Machine Learning Repository — Bank Marketing Dataset  
S. Moro, P. Cortez, P. Rita (2014). *A data-driven approach to predict the success of bank telemarketing.* Decision Support Systems, 62, 22–31.  
[https://archive.ics.uci.edu/dataset/222/bank+marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing)

## Description

Records from a Portuguese bank's direct phone marketing campaigns (2008–2010) for term deposit subscriptions. The raw `bank-additional-full.csv` (41,188 rows) was preprocessed via complete-case analysis, removing approximately 7% of rows with missing values, yielding the 38,245-row `dataset.csv` used here.

## File

| Property | Value |
|---|---|
| Filename | `dataset.csv` |
| Rows | 38,245 |
| Columns | 10 |
| Size | ~2.3 MB |
| Missing Values | None (complete-case preprocessing applied) |

## Variables

| Variable | Type | Description |
|---|---|---|
| `Job` | Categorical | Client occupation (11 levels) |
| `Marital_Status` | Categorical | Marital status (divorced / married / single) |
| `Education` | Categorical | Education level (7 levels) |
| `Housing_Loan` | Categorical | Has housing loan (yes / no) |
| `Loan` | Categorical | Has personal loan (yes / no) |
| `Contact_Method` | Categorical | Contact communication type (cellular / telephone) |
| `Month` | Categorical | Last contact month (mar–dec) |
| `Day_of_Week` | Categorical | Last contact day of week (mon–fri) |
| `Prev_Contacts` | Categorical | Number of contacts before this campaign (0–7) |
| `Has_Subscribed` | Categorical | Subscribed to term deposit — **target** (yes / no) |

## License

This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).  
Citation required: Moro et al. (2014) as above.
