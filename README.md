# Funnel Drop-off Analysis

Quick analysis of a signup/checkout funnel to see where users are dropping off.

## What's in here

- `funnel_analysis.ipynb` – the actual analysis, step by step
- `funnel_events_sample.csv` – the raw data
- `funnel_chart.png` – bar chart of the funnel
- `funnel_summary.csv` – final numbers

## What I found

The data only logs each user's last 2-3 steps, not their whole journey, so a plain groupby by step undercounts people. I fixed this by taking each user's furthest stage reached and assuming they passed everything before it (makes sense since it's a fixed sequence anyway).

| Stage | Users | Conversion |
|---|---|---|
| visited_site | 200 | 100% |
| signup_started | 200 | 100% |
| details_filled | 192 | 96% |
| email_verified | 96 | 50% |
| purchase_completed | 44 | 45.8% |

Biggest drop: **details_filled -> email_verified**, lose half the users right there. Bigger than the actual checkout drop.

## Why I think it's happening

Probably verification emails not landing or the OTP/link step being annoying. Would test adding a "resend email" nudge and check spam delivery rates.
