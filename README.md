# bank-loan-sql-analysis
SQL analysis of 38,576 bank loan records to study lending, repayment and bad loans.
# Bank Loan Analysis Using SQL

## Business problem
A bank needs to know how many loans it gives, how much money it lends and collects, and which loans become losses.

## Data
- One table: `bank_loan_data`, with 38,576 loan records.
- Main columns: loan ID, issue date, loan amount, total payment, interest rate, DTI, loan status, state, term, job length, purpose, home ownership and grade.
- The data file is not included in this repository.

## Steps
1. Calculated the main KPIs (key numbers used to track performance).
2. Compared December with November.
3. Compared good loans (Fully Paid or Current) with bad loans (Charged Off: the bank treats unpaid money as a loss).
4. Studied month, state, term, job length, purpose and home ownership.
5. Wrote findings and recommendations.

## Tools
SQL Server (a system that stores data and runs SQL, a language for asking questions about data).

## Results
| Measure | Result |
|---|---|
| Total loans | 38,576 |
| Amount lent | 435.76M |
| Amount received | 473.07M |
| Good loans | 86.18% |
| Charged-off loans | 13.82% |
| Money received back on charged-off loans | 56.9% |

- Applications grew 85% and lending grew 116% from January to December.
- Charged-off loans had a higher average interest rate than fully paid loans (13.88% vs 11.64%).
- Their average DTI (share of income used to pay debt) was also higher (14.00 vs 13.17).
- Small business was the only loan purpose where money received was below money lent.

## Recommendations
- Check high-DTI borrowers more carefully.
- Review small business lending.
- Keep watching loans issued in December.

## Limitations
- "Current" loans are still being repaid, so calling them good is an assumption.
- There is no year column in the analysis, so seasonal patterns cannot be confirmed.
- The state ranking covers only states from A to RI in the output.
- The differences between groups do not prove what causes default.
- Money received minus money lent is not the same as profit.

## How to run
1. Load your copy of the data into SQL Server as a table named `bank_loan_data`.
2. Open `sql/bank_loan_analysis.sql`.
3. Run the queries one at a time.

## Credit
The SQL queries come from a Data Tutorials learning document. My work is the interpretation, extra calculations, risk analysis, data-quality review and suggested query improvements.
