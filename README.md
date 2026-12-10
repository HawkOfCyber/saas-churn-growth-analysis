# SaaS Churn & Growth Analysis

An analysis of **50,000 SaaS customers** covering revenue concentration, churn, churn risk, seat utilization and acquisition trends. The project turns the numbers into clear findings, practical recommendations and a client-ready report.

## Overview

| Item | Detail |
|---|---|
| Dataset | SaaS customer base (50,000 customers, 18 fields, no missing values, no duplicate rows) |
| Period | Signups from Nov 2022 to Jan 2026 |
| Total MRR | 33,267,908 (source units; currency not stated) |
| Churned customers | 916 (1.83%) |
| MRR at risk | 1,417,721 (4.26% of MRR) across 2,054 customers |
| Dimensions analysed | 3 plan tiers, 8 industries, 8 countries, 5 account managers, risk signals, seat utilization, signup month |
| Goal | Understand where revenue comes from, what threatens it and where growth can come from |
| Deliverables | 5-page PDF report and 5 presentation-ready charts |

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | **Revenue is concentrated in Enterprise** | 5,051 Enterprise customers (10.1%) generate 25.21M MRR (75.8%); ARPU is 4,991 vs 89 for Starter |
| 2 | **Failed payments are the main risk** | 2,054 customers and 1.42M MRR at risk; 99.9% of at-risk MRR has a failed payment; the risk score adds only 25 accounts |
| 3 | **Churn is low and similar across groups** | Industry churn 1.62% to 2.05% and manager churn 1.63% to 1.96%; chi-square tests show no significant difference (p = 0.77 and p = 0.37) |
| 4 | **Churned customers are smaller** | Churned customers pay 432 on average vs 665 overall; churned MRR is 1.19% of total MRR vs 1.83% of customers |
| 5 | **Seat expansion opportunity** | 7,765 accounts (15.5%) use over 85% of seats and hold 7.95M MRR (23.9%); MRR correlates 0.83 with seats allowed |
| 6 | **Acquisition has plateaued** | Signups: 15,476 (2023), 15,693 (2024, +1.4%), 15,727 (2025, +0.2%), about 1,300 a month |

## Visual Highlights

### Revenue concentration by plan tier
![Plan tier MRR vs customers](charts/chart1_plan_tier_mrr_vs_customers.png)

### Industry MRR and churn
![Industry MRR and churn](charts/chart2_industry_mrr_and_churn.png)

### Churn risk and MRR at risk
![Churn risk](charts/chart3_churn_risk_mrr_at_risk.png)

### Seat utilization and expansion targets
![Seat utilization](charts/chart4_seat_utilization_upsell_targets.png)

### Signup growth trend
![Signup growth](charts/chart5_signup_growth_trend.png)

## Detailed Results

<details>
<summary><b>Plan tier</b></summary>

| Plan tier | Customers | Customer share | Total MRR | MRR share | ARPU |
|---|---|---|---|---|---|
| Starter | 30,008 | 60.0% | 2,666,682 | 8.0% | 88.87 |
| Pro | 14,941 | 29.9% | 5,390,159 | 16.2% | 360.76 |
| Enterprise | 5,051 | 10.1% | 25,211,067 | 75.8% | 4,991.30 |

The median customer pays 129 a month while the average is 665 (maximum 8,499), because a few large accounts lift the mean.

</details>

<details>
<summary><b>Industry</b></summary>

| Industry | Total MRR | Churned MRR | Customers | Churned customers | Churn rate |
|---|---|---|---|---|---|
| FinTech | 4,222,265 | 36,900 | 6,183 | 110 | 1.78% |
| CyberSecurity | 4,346,064 | 42,513 | 6,375 | 112 | 1.76% |
| HealthTech | 4,152,494 | 39,733 | 6,264 | 111 | 1.77% |
| EdTech | 4,265,324 | 66,608 | 6,259 | 128 | 2.05% |
| DevTools | 4,011,427 | 57,015 | 6,272 | 121 | 1.93% |
| E-Commerce | 4,034,063 | 39,054 | 6,288 | 102 | 1.62% |
| MarTech | 3,948,763 | 67,748 | 6,093 | 113 | 1.85% |
| Logistics | 4,287,508 | 46,469 | 6,266 | 119 | 1.90% |

Churn differences between industries are not statistically significant (chi-square p = 0.77).

</details>

<details>
<summary><b>Churn risk signals</b></summary>

| Risk signal group | Customers | MRR |
|---|---|---|
| Failed payment only | 1,583 | 1,211,441 |
| Both signals | 446 | 204,265 |
| Medium/High risk only | 25 | 2,015 |
| Not flagged | 47,946 | 31,850,187 |

At risk = failed payment OR Medium/High churn risk score, counted once (2,054 customers, 1,417,721 MRR).

</details>

<details>
<summary><b>Seat utilization</b></summary>

| Plan tier | Accounts | Accounts above 85% utilization | Share of plan | Avg utilization | Current MRR of these accounts |
|---|---|---|---|---|---|
| Starter | 30,008 | 3,035 | 10.11% | 60.56% | 270,305 |
| Pro | 14,941 | 3,454 | 23.12% | 68.54% | 1,254,946 |
| Enterprise | 5,051 | 1,276 | 25.26% | 69.68% | 6,427,590 |

The 20 most-utilized accounts are all Enterprise, at 99.6% to 99.9% seat use. The MRR shown is current revenue, not forecast upsell revenue.

</details>

<details>
<summary><b>Country</b></summary>

| Country | Customers | Share | Total MRR | ARPU |
|---|---|---|---|---|
| USA | 6,245 | 12.49% | 4,340,796 | 695.08 |
| UK | 6,178 | 12.36% | 4,262,820 | 690.00 |
| Singapore | 6,312 | 12.62% | 4,291,233 | 679.85 |
| Germany | 6,328 | 12.66% | 4,197,075 | 663.25 |
| India | 6,394 | 12.79% | 4,227,366 | 661.15 |
| Australia | 6,084 | 12.17% | 4,005,049 | 658.29 |
| Canada | 6,277 | 12.55% | 4,044,557 | 644.35 |
| France | 6,182 | 12.36% | 3,899,012 | 630.70 |

Customers are spread evenly across the eight countries (12.2% to 12.8% each). ARPU differences may reflect plan mix more than country.

</details>

<details>
<summary><b>Account manager</b></summary>

| Account manager | Customers | Total MRR | Churned | Churn rate |
|---|---|---|---|---|
| Aisha Khan | 9,936 | 6,329,520 | 162 | 1.63% |
| David Ross | 10,124 | 6,899,951 | 178 | 1.76% |
| Elena Rostova | 9,987 | 6,593,989 | 186 | 1.86% |
| Marcus Vance | 9,983 | 6,664,859 | 195 | 1.95% |
| Sarah Jenkins | 9,970 | 6,779,589 | 195 | 1.96% |

The churn difference between managers is not statistically significant (chi-square p = 0.37).

</details>

<details>
<summary><b>Annual signups</b></summary>

| Year | New customers | New MRR |
|---|---|---|
| 2022 | 1,854 | 1,190,390 |
| 2023 | 15,476 | 10,213,797 |
| 2024 | 15,693 | 10,454,906 |
| 2025 | 15,727 | 10,432,489 |
| 2026 | 1,250 | 976,326 |

2022 covers Nov to Dec only and 2026 covers January only.

</details>

<details>
<summary><b>Monthly signup cohorts</b></summary>

| Signup month | New customers | New MRR |
|---|---|---|
| 2022-11 | 569 | 334,625 |
| 2022-12 | 1,285 | 855,765 |
| 2023-01 | 1,333 | 821,613 |
| 2023-02 | 1,203 | 759,778 |
| 2023-03 | 1,289 | 866,148 |
| 2023-04 | 1,287 | 906,749 |
| 2023-05 | 1,305 | 832,000 |
| 2023-06 | 1,234 | 815,717 |
| 2023-07 | 1,299 | 887,603 |
| 2023-08 | 1,292 | 907,373 |
| 2023-09 | 1,222 | 833,158 |
| 2023-10 | 1,352 | 908,712 |
| 2023-11 | 1,303 | 884,093 |
| 2023-12 | 1,357 | 790,853 |
| 2024-01 | 1,301 | 796,623 |
| 2024-02 | 1,264 | 834,755 |
| 2024-03 | 1,316 | 860,776 |
| 2024-04 | 1,329 | 967,130 |
| 2024-05 | 1,345 | 822,022 |
| 2024-06 | 1,255 | 842,223 |
| 2024-07 | 1,302 | 827,583 |
| 2024-08 | 1,278 | 903,147 |
| 2024-09 | 1,340 | 989,876 |
| 2024-10 | 1,377 | 961,282 |
| 2024-11 | 1,248 | 765,622 |
| 2024-12 | 1,338 | 883,867 |
| 2025-01 | 1,315 | 845,592 |
| 2025-02 | 1,230 | 771,390 |
| 2025-03 | 1,349 | 995,283 |
| 2025-04 | 1,167 | 800,073 |
| 2025-05 | 1,364 | 948,345 |
| 2025-06 | 1,350 | 854,580 |
| 2025-07 | 1,357 | 883,805 |
| 2025-08 | 1,272 | 797,274 |
| 2025-09 | 1,263 | 808,804 |
| 2025-10 | 1,345 | 896,252 |
| 2025-11 | 1,305 | 864,811 |
| 2025-12 | 1,410 | 966,280 |
| 2026-01 | 1,250 | 976,326 |

New MRR sums each customer's current recorded MRR by signup month.

</details>

## Recommendations

| # | Action | Reason | Priority |
|---|---|---|---|
| 1 | Start a failed-payment recovery programme: smart retries, card-update reminders and dunning emails | 2,029 customers with a failed payment; 1.42M MRR (4.26%) at risk, 99.9% of it from failed payments | High |
| 2 | Run a seat-expansion campaign, starting with accounts above 99% utilization | 7,765 accounts above 85% hold 7.95M MRR; Enterprise has 1,276 such accounts (6.43M) | High |
| 3 | Restart acquisition growth: set a signup target and test new channels, favouring Pro and Enterprise | Signups flat at about 1,300 a month (+0.2% in 2025); Enterprise ARPU is 4,991 vs 89 for Starter | High |
| 4 | Protect Enterprise accounts with dedicated success coverage | 10.1% of customers produce 75.8% of MRR | High |
| 5 | Create an upgrade path from Starter to Pro | Starter is 60% of customers but 8% of MRR; 3,035 Starter accounts already use over 85% of seats | Medium |
| 6 | Improve the early-warning model with usage, support tickets and feature adoption | The risk score flags only 0.9% Medium and 0.0% High, and almost all overlap with failed payments | Medium |
| 7 | Do not rank industries or account managers on churn alone | Differences are small and within random variation | Low |
| 8 | Add churn dates, cancellation reasons, historical MRR and upgrade pricing | Needed to measure monthly churn, retention and real upsell value | Medium |

## Data Quality Notes

- **Churn definition.** The 1.83% is the share of all 50,000 customers ever acquired who are flagged churned (cumulative). There is no churn date, so monthly churn, retention curves and lifetime value cannot be calculated.
- **Currency.** The source does not state the currency, so MRR is shown in source units without a symbol.
- **At-risk definition.** A failed payment or a Medium/High churn risk score, counted once. About 6% of customers with a Pending payment are not included.
- **Cohort MRR.** Uses current recorded MRR by signup month; historical MRR snapshots are not available. Nov 2022 and Jan 2026 are partial months.
- **Label fixes.** Chart titles and the annual table were cleaned (for example, years shown as 2,022 were corrected to 2022).

## Methodology

1. **Data source:** aggregated results from the SaaS Churn executive analysis (50,000 customers, 18 fields).
2. **Validation:** plan, industry, country, account manager, risk-group and signup totals were checked against 50,000 customers and 33,267,908 MRR. All totals match.
3. **Analysis:** revenue and customer share by plan, industry churn and MRR, risk-signal groups, seat-utilization targets, country ARPU, account manager scorecard and signup cohorts.
4. **Statistical check:** chi-square tests on churn counts by industry and by account manager to see whether differences exceed random variation.
5. **Visualisation and reporting:** five presentation-ready charts with insight-style titles and a 5-page PDF with executive summary, recommendations and data notes.

## Reports

| Report | Pages | Link |
|---|---|---|
| SaaS Churn & Growth Analysis Report | 5 | [Open PDF](reports/SaaS_Churn_Growth_Analysis_Report.pdf) |

If the PDF preview does not load in the browser, open the file and use the **Download raw file** button, or clone the repository and open it locally.

## Repository Structure

```
saas-churn-growth-analysis/
├── README.md
├── reports/
│   └── SaaS_Churn_Growth_Analysis_Report.pdf
└── charts/
    ├── chart1_plan_tier_mrr_vs_customers.png
    ├── chart2_industry_mrr_and_churn.png
    ├── chart3_churn_risk_mrr_at_risk.png
    ├── chart4_seat_utilization_upsell_targets.png
    └── chart5_signup_growth_trend.png
```

## Limitations

- **No churn dates.** Monthly churn, retention and lifetime value cannot be measured.
- **No cost data.** MRR is revenue, not profit.
- **Seat-target MRR is existing revenue,** not incremental upsell; upgrade pricing is not available.
- **Small differences.** Industry and account manager churn gaps are within random variation.
- **Partial periods.** Nov 2022 and Jan 2026 are incomplete months.

## Next Steps

- Add churn dates and cancellation reasons to measure monthly churn and retention.
- Add historical MRR and upgrade pricing to size the real expansion opportunity.
- Build a churn prediction model using usage, support tickets and feature adoption.
- Pilot the failed-payment recovery and seat-expansion campaigns and compare results.

## Tools Used

Python,Sql , Numpy , Pandas , matplotlib, ReportLab

## Author

**[Muhammad Hamza]**
Aspiring Data Analyst
[Email](muhammadhamza47301@gmail.com)
