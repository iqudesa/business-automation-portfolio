# Reporting Automation

## Context

A medium enterprise with growing transaction volume needed to automate its financial reporting. Manual data consolidation from multiple sources was error-prone and time-consuming.

## Problem

- Manual data entry led to errors and reconciliation issues
- Reports were produced once a month with a 10-day lag
- No drill-down capability — variances could not be investigated
- Management received static PDFs, not interactive dashboards

## Solution

### Architecture
```
1C:УТ/УНФ → ETL (Python) → Analytical DB → Power BI Dashboard
                                    ↓
                            Telegram Bot (daily digests)
```

### Key features
- Automated data extraction from 1C via REST API
- Transformation and loading into PostgreSQL analytical database
- Power BI dashboards with role-based access (CFO, business owners, department heads)
- Daily Telegram digest with key metrics
- Automated variance analysis with alert thresholds

### Result
- Data latency reduced from 10 days to real-time
- Zero manual data entry for reports
- Drill-down from dashboard to source transaction (in 1C)
- CFO saves 15+ hours per month on reporting

## My Role

Business Analyst: requirements specification, data model design, dashboard prototyping, user acceptance testing.
