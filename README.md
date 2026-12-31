# Bank Transaction & Fraud Pattern Detection (SQL)

Banks monitor large volumes of transactions to catch suspicious activity. This project uses MySQL, CTEs and window functions to flag accounts showing unusual behaviour.

## What it does
1. Adds PRIMARY KEY and FOREIGN KEY constraints to the Accounts and Transactions tables
2. Calculates running and last-3-transaction totals per account
3. Detects sudden spikes with `LAG()` (amount at least 3x the previous one and at least 500)
4. Scores each account and flags those with a score of 3 or more

## Dataset
| File | Rows | Main columns |
|---|---|---|
| `data/accounts.csv` | 400 | customer ID, age, credit score, account age, balance, country, city |
| `data/transactions.csv` | 2,592 | transaction ID, customer ID, date, time, amount, merchant category, payment method, device, failed attempts, fraud labels |

Transactions run from January 2020 to December 2024. `accounts.customer_id` is the primary key, referenced by `transactions.customer_id`.

## Scoring rules
| Signal | Points |
|---|---|
| Spikes | 2 per spike, maximum 4 |
| Highest failed attempts is 3 or more | 1 |
| 3 or more international transactions | 1 |
| Any 3-transaction total above 3,000 | 2 |

## Results
| Measure | Value |
|---|---|
| Spike transactions found | 171 |
| Accounts flagged | 77 of 400 |
| Flagged accounts with a labelled fraud | 30 (39%) |
| All accounts with a labelled fraud | 120 (30%) |

## Limitations
The rules do only modestly better than picking accounts at random (39% against 30%), and they catch 30 of the 120 accounts with labelled fraud (25%). The thresholds are hand-picked. The fraud labels are used only for checking, not for scoring.

## Author
**Drashti Raghuvanshi**
