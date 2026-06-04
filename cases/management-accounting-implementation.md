# Management Accounting Implementation

## Context

A company with diversified business lines (retail, manufacturing, services) had no unified management accounting system. Accounting data was scattered across Excel files, and financial decisions were based on outdated information.

## Problem

- No single source of truth for P&L, cash flow, and KPIs
- Reports took 5–7 working days to prepare
- No budgeting or variance analysis
- Business owners could not see profitability by business line

## Solution

### Requirements
- Unified chart of accounts for management accounting
- Monthly P&L by business line, product group, and cost center
- Cash flow statement (direct method)
- Rolling budget with monthly variance analysis
- Automation of data collection from primary systems (1C, bank, CRM)

### Implementation
1. Developed management accounting methodology (account classification, cost allocation rules, transfer pricing)
2. Designed reporting templates in Power BI with drill-down to transactions
3. Set up ETL pipelines from 1C to analytical database
4. Integrated bank statement processing
5. Launched monthly closing process with fixed deadlines

### Result
- Reporting time reduced from 7 days to 1 day
- Business owners got real-time access to profitability by segment
- Budget variance analysis became the basis for management decisions
- System scaled to 15 legal entities

## My Role

Business Analyst / Project Manager: requirements gathering, methodology design, process organization, testing coordination.
