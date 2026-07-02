# Mortgage Payment Calculator

An interactive mortgage payment calculator built with HTML, CSS, and JavaScript. The application models fixed-rate and adjustable-rate mortgage scenarios while accounting for principal and interest, PMI, property taxes, homeowners insurance, HOA fees, extra monthly payments, amortization schedules, CSV export, and balance visualization.

## 📸 Calculator Interface

### Fixed-Rate Mortgage View
![Fixed-rate mortgage calculator](screenshots/fixed-rate-view.png)

### Adjustable-Rate Mortgage View
![Adjustable-rate mortgage calculator](screenshots/arm-view.png)

### Amortization Schedule
![Amortization schedule](screenshots/amortization-schedule.png)

## Key Features

- Fixed-rate mortgage payment calculations
- Adjustable-rate mortgage calculations with intro period, index rate, margin, adjustment frequency, and rate caps
- Monthly payment breakdown including principal, interest, taxes, insurance, HOA, and PMI
- PMI calculation when down payment is below 20%
- PMI removal once loan-to-value reaches 80%
- Extra monthly payment analysis
- Total interest and interest savings calculations
- Payoff timeline estimation
- Amortization schedule generation
- CSV export for amortization data
- Balance-over-time visualization
- Realistic scenario generator
- Input validation and error handling
- Responsive layout for different screen sizes

## Business Problem

Mortgage payments are often more complex than a simple principal and interest estimate. Homebuyers may also need to account for property taxes, insurance, HOA fees, PMI, loan type, and optional extra payments. These variables can significantly change the true monthly cost of homeownership and the total cost of a loan.

This calculator was designed to give users a more complete view of mortgage affordability and long-term loan cost. It combines financial calculation logic with a clean user interface so users can compare how different loan structures, down payments, rates, and extra payments affect monthly payments, total interest, and payoff time.

## Calculator Inputs

The calculator accepts the following user inputs:

- Home price
- Down payment amount or percentage
- Loan type
- Fixed APR
- ARM intro rate
- ARM intro period
- ARM adjustment frequency
- ARM index rate
- ARM margin
- ARM cap per adjustment
- ARM lifetime cap
- Loan term
- Annual property tax
- Annual homeowners insurance
- Monthly HOA
- Annual PMI rate
- Extra monthly payment

## Calculator Outputs

The application returns several mortgage cost and repayment outputs:

- Loan amount
- Monthly principal and interest payment
- Monthly total payment including escrow, HOA, and PMI
- Total interest paid
- Payoff time
- Interest saved from extra payments
- Month-one payment breakdown
- Full amortization schedule
- Remaining balance over time
- Downloadable CSV amortization file

## Supported Loan Types

### Fixed-Rate Mortgage

For fixed-rate loans, the calculator uses a consistent annual percentage rate across the full loan term. Monthly principal and interest payments remain stable unless extra payments shorten the payoff timeline.

### Adjustable-Rate Mortgage

For adjustable-rate mortgages, the calculator uses an introductory APR for the initial fixed period. After the intro period, the rate adjusts based on the index rate plus margin. Rate changes are limited by the cap per adjustment and the lifetime cap above the introductory rate.

## Technologies Used

- HTML
- CSS
- JavaScript
- Canvas API
- DOM manipulation
- CSV file generation
- Responsive design

## Repository Structure

```text
mortgage-loan-calculator/
├── index.html
├── mortgage-calculator.css
├── mortgage-calculator.js
├── README.md
└── screenshots/
    ├── fixed-rate-view.png
    ├── arm-view.png
    └── amortization-schedule.png
