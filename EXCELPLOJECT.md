# Loan vs Using Own Funds Calculator

An Excel calculator that helps you decide whether it is better to take a loan while putting you saving in FD or pay from your own savings.

The idea is simple: if the interest you earn by keeping your money invested is higher than the interest you pay on the loan, taking the loan can leave you better off. This sheet compares both sides month by month so you can see the actual numbers instead of guessing.

## Dataset used
- <a href="https://github.com/UPADHYAYSHREYA/Excel-Projects/blob/main/loan-vs-own-funds-calculator.xlsx">Dataset view</a>
  
- dashboard <a href="https://github.com/UPADHYAYSHREYA/Excel-Projects/blob/main/Screenshot%202026-12-21%20142855.png">Dashboard view</a>

## Features

- Compare **total loan interest paid** vs **total FD interest earned**
- Instant verdict: **"Take Loan"** or **"Use your own funds"**
- Shows the net **benefit / loss** amount
- Full month-wise loan amortisation schedule with:
    - Interest paid
    - Principal paid
    - EMI
- Full month-wise FD growth schedule with:
    - Maturity value
    - Interest earned
- Supports tenure up to **35 years** (420 months)

## How to Use

1. Download and open `loan-vs-own-funds-calculator.xlsx` in Excel or Google Sheets.
2. Enter your inputs in the calculator section:
      - **Total Amount**: the amount you need / have available
      - **Tenure (years)**: loan and FD duration, maximum 35 years
      - **Loan Interest**: annual loan interest rate
      - **FD Interest**: annual FD/RD interest rate
3. Check the **Result** and **Benefit / loss** cells.
4. Scroll down to see the complete month-wise breakdown for both options.

## Excel Functions Used

- `IPMT` for monthly loan interest
- `PPMT` for monthly principal repayment
- `FV` for FD maturity value
- `IF` for tenure-based calculations and the final verdict
- `SUM` and `MAX` for totals

## Assumptions and Disclaimer

- FD returns are calculated **before tax**
- Both interest rates are assumed to remain **fixed** for the full tenure
- Loan processing fees, prepayment charges, inflation, and tax benefits on loan interest are not included
- This is an educational tool for comparison only and is **not financial advice**
