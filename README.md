# Bank Loan Approval Analysis

## Project Overview

This project analyzes a bank loan approval dataset to identify factors associated with loan approval and rejection.

The analysis was performed using SQL and Python, with Pandas, Matplotlib, and Seaborn for data analysis and visualization.

## Dataset

The dataset contains 4,269 loan applications and 13 columns.

| Property            |         Value |
| ------------------- | ------------: |
| Rows                |         4,269 |
| Columns             |            13 |
| Numerical Columns   |            10 |
| Categorical Columns |             3 |
| Missing Values      |             0 |
| Target Column       | `loan_status` |

## Columns

| No. | Column                     | Data Type | Description                |
| --: | -------------------------- | --------- | -------------------------- |
|   0 | `loan_id`                  | int64     | Unique loan application ID |
|   1 | `no_of_dependents`         | int64     | Number of dependents       |
|   2 | `education`                | object    | Education level            |
|   3 | `self_employed`            | object    | Self-employment status     |
|   4 | `income_annum`             | int64     | Annual income              |
|   5 | `loan_amount`              | int64     | Requested loan amount      |
|   6 | `loan_term`                | int64     | Loan repayment term        |
|   7 | `cibil_score`              | int64     | CIBIL credit score         |
|   8 | `residential_assets_value` | int64     | Residential asset value    |
|   9 | `commercial_assets_value`  | int64     | Commercial asset value     |
|  10 | `luxury_assets_value`      | int64     | Luxury asset value         |
|  11 | `bank_asset_value`         | int64     | Bank asset value           |
|  12 | `loan_status`              | object    | Approved or Rejected       |

## Tools and Technologies

* Python
* Pandas
* Matplotlib
* Seaborn
* SQL
* MySQL
* Jupyter Notebook

## Analysis

The project analyzes:

* Loan approval and rejection rates
* Average income by loan status
* Average loan amount by loan status
* CIBIL score by loan status
* Approval rate by education
* Approval rate by self-employment status
* Approval rate by education and self-employment
* CIBIL score distribution
* Loan amount compared with annual income

## Key Insights

### CIBIL Score

CIBIL score shows the strongest difference between approved and rejected applicants.

| Loan Status | Average CIBIL Score |
| ----------- | ------------------: |
| Approved    |              703.46 |
| Rejected    |              429.47 |

This indicates a strong association between credit score and loan approval.

### Education

| Education    | Approval Rate |
| ------------ | ------------: |
| Graduate     |        62.45% |
| Not Graduate |        61.98% |

The difference is small, indicating that education level has a limited relationship with loan approval.

### Education and Self-Employment

| Education    | Self Employed | Approval Rate |
| ------------ | ------------- | ------------: |
| Graduate     | No            |        62.53% |
| Graduate     | Yes           |        62.37% |
| Not Graduate | Yes           |        62.10% |
| Not Graduate | No            |        61.84% |

The approval rates are very similar across the groups, suggesting that education and self-employment have limited influence on approval in this dataset.

### Loan Amount

The average loan amount is approximately:

| Loan Status | Average Loan Amount |
| ----------- | ------------------: |
| Approved    |              15.25M |
| Rejected    |              14.95M |

The small difference suggests that loan amount alone is not a strong indicator of approval.

## Conclusion

The analysis of 4,269 loan applications shows that **CIBIL score is the strongest factor associated with loan approval** among the variables examined.

Education, self-employment status, and loan amount show relatively small differences between approved and rejected applicants.

Overall, the results indicate that loan approval is more closely associated with the applicant's credit and financial profile than with basic demographic characteristics.

## Project Structure

```text
Bank-Loan-Analysis/
|
|-- Bank Loan Analysis.ipynb
|-- README.md
|-- dataset/
    |-- loan_approval_dataset.csv
```

## Author

Tayiba Abdul Rasool
