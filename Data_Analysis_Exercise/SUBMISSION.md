# BrightLearn (Pty) Ltd — Data Analyst Assessment
**Candidate:** Zandile Tracy Ngema  
**Scope:** Synthetic South African retail pharmacy group | 40 stores | 1 January 2025–1 July 2026  
**Currency:** South African rand (ZAR)  
**Screen recording:** [ADD YOUR THREE-MINUTE SCREEN-RECORDING LINK HERE BEFORE SUBMISSION]  
**Assistance disclosure:** Prepared with AI assistance based on the candidate's confirmation that BrightLearn permitted it; candidate must review the calculations and explain the decisions in the walkthrough.

## How to run

1. Extract this ZIP into one folder. The ten original CSVs are in `data/` (filenames normalised; contents unchanged).
2. The included `assessment.duckdb` contains all ten source tables and analytical views. DuckDB 1.1+ is required by the brief; this database was built/tested with DuckDB Python 2.0.1. If an older database client cannot open it, rebuild from the CSVs.
3. From this directory, use the CLI:

   ```bash
   duckdb assessment.duckdb < load_data.sql
   duckdb assessment.duckdb < views.sql
   duckdb assessment.duckdb -c "SELECT COUNT(*) FROM fact_sales_line;"
   ```

   On PowerShell, use `duckdb assessment.duckdb -c ".read load_data.sql"` and then `duckdb assessment.duckdb -c ".read views.sql"`. The expected count is 315,182. The supplied assessment did not include its loader, so this is a replacement loader.
4. Alternatively, run `python -m pip install duckdb` then `python build.py`. This rebuilds the tables, runs the views top to bottom, performs reconciliation checks and regenerates the CSV results and dashboard.
5. Open `dashboard/dashboard.html` directly in any modern browser. It is a self-contained, offline HTML/JavaScript dashboard with no server or BI licence required. Select year, fiscal period, store or category; export the filtered rows with the CSV button. Growth, membership, profitability, campaign and reporting sections use clearly marked fixed scopes. It contains aggregated view outputs, not live queries; regenerate using `build.py` when source data changes.
6. The `results/` directory includes the actual outputs of the named views. Query the database to inspect any calculation (for example, `SELECT * FROM q6_r01_bridge ORDER BY category;`).

`views.sql` uses ordinary CTEs, joins, window functions, CASE expressions, standard aggregates and explicit dates (no DuckDB-only SUMMARIZE, PIVOT, EXCLUDE or list comprehensions). The loader uses DuckDB's CSV ingestion; the analysis views are written for DuckDB and Databricks SQL portability. DuckDB execution was tested; Databricks execution was not independently tested. In Databricks first create equivalent tables with typed dates and amounts in the current schema.

## Executive decision summary

- Report **gold-layer signed net sales**, not the Marketing extract or absolute till activity. FY2026 achieved R141.89m; FY2027 P01–P04 achieved R53.60m, +18.57% against the equivalent four periods. P05 is incomplete.
- The Wellness Club has **6,000 distinct email identities** versus 6,240 accounts; FY2026 average annual member net spend is **R22,305.17**. Validate shared emails with the CRM owner before certifying true individual headcount.
- H1 2026 calendar net sales rose **R9.82m (+14.27%)** over H1 2025; volume was the largest component, Beauty the biggest category contributor, and S026 the largest store contributor.
- Beauty leads net revenue and the latest-cost covered contribution, but **true profitability is not supportable** without governed cost and reimbursement data. Only 16.55% of absolute sales has a dated cost observation available by sale date.
- The campaign is promising relative to the selected holdout, not the misleading 189% headline. Conditional pre-adjusted incremental revenue: **R4.29m**, 95% approximate interval **R2.76m–R5.81m**. Do not claim incremental profit or approve the larger rollout until design and expense data are validated.

## 1. Net sales, by category and fiscal period

Views: `q1_fiscal_category_sales`, `q1_year_summary`. Grain: one category × fiscal year × fiscal period. Sum net amount = signed gross less signed discount plus signed dispensing fee; negative return lines reduce the total. Use `dim_date` fiscal fields, not calendar month. All six categories are included. FY2026 runs 24 February 2025–22 February 2026 (12 complete periods); FY2027 begins 23 February 2026. The last observed period, P05, runs 22 June–1 July so far (10/28 days); no annualisation or invented P06–P12.

| Fiscal-year scope | Net sales |
|---|---:|
| FY2026, full | R141,892,832.34 |
| FY2027, observed P01–P05 | R57,770,458.57 |
| FY2026, P01–P04 | R45,205,557.61 |
| FY2027, P01–P04 | R53,597,984.60 |
| Like-for-like P01–P04 growth | 18.57% |
| FY2027 P05, partial | R4,172,473.97 |

The complete period-by-category table is exported to `results/fiscal_category_sales.csv` at cent precision. The table below is in R millions for readability.

| Period | Baby | Beauty | Dispensary | Front shop | Pharmacy OTC | Wellness food | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| FY2026 P01 | 1.59 | 2.75 | 2.72 | 2.21 | 1.07 | 0.33 | 10.68 |
| FY2026 P02 | 1.51 | 2.80 | 2.80 | 2.13 | 1.05 | 0.31 | 10.59 |
| FY2026 P03 | 1.89 | 3.44 | 3.60 | 2.69 | 1.31 | 0.43 | 13.36 |
| FY2026 P04 | 1.49 | 2.80 | 2.81 | 2.09 | 1.03 | 0.36 | 10.58 |
| FY2026 P05 | 1.60 | 2.95 | 2.80 | 2.07 | 1.04 | 0.34 | 10.81 |
| FY2026 P06 | 1.90 | 3.57 | 3.59 | 2.61 | 1.32 | 0.45 | 13.44 |
| FY2026 P07 | 1.49 | 3.02 | 3.06 | 2.09 | 1.06 | 0.35 | 11.06 |
| FY2026 P08 | 1.73 | 3.06 | 2.99 | 2.10 | 1.08 | 0.38 | 11.34 |
| FY2026 P09 | 1.87 | 3.60 | 3.34 | 2.54 | 1.32 | 0.44 | 13.12 |
| FY2026 P10 | 1.58 | 3.18 | 3.09 | 2.18 | 1.10 | 0.38 | 11.51 |
| FY2026 P11 | 1.65 | 3.24 | 3.00 | 2.14 | 1.09 | 0.37 | 11.49 |
| FY2026 P12 | 1.99 | 3.90 | 3.67 | 2.56 | 1.33 | 0.48 | 13.93 |
| FY2027 P01 | 1.86 | 3.46 | 3.05 | 2.25 | 1.19 | 0.41 | 12.23 |
| FY2027 P02 | 2.10 | 3.89 | 3.13 | 2.44 | 1.31 | 0.42 | 13.30 |
| FY2027 P03 | 2.54 | 4.83 | 3.92 | 3.07 | 1.61 | 0.58 | 16.54 |
| FY2027 P04 | 1.70 | 3.34 | 3.00 | 2.02 | 1.08 | 0.39 | 11.53 |
| FY2027 P05 (partial) | 0.62 | 1.23 | 1.02 | 0.77 | 0.40 | 0.14 | 4.17 |

## 2. Wellness Club size and annual member spend

Views: `q2_membership_summary`, `q2_member_annual`, `q2_annual_spend_summary`, `q2_historical_tier_spend`.

The customer dimension is type-2 history (8,474 version rows, not members). 6,240 current active account keys map to 6,000 distinct email hashes, with 240 hashes shared by two accounts and 154 with conflicting current tiers. A shared email hash is a plausible duplicate-person indicator, not conclusive identity evidence; ask the CRM owner to confirm. Count identities once, combine spending across their account keys without joining every historical tier row, and keep ambiguous tier assignments in a separate group. All current identities joined before FY2026 started; 5,997 transacted in the year, so the denominator includes three non-transacting identities.

FY2026 full-year identifiable-member net sales were R133,830,992.21; average = R133,830,992.21 / 6,000 = **R22,305.17**.

| Current tier | Identities | Net spend (R) | Average (R) | Transacting identities |
| --- | ---: | ---: | ---: | ---: |
| All members | 6,000 | 133,830,992.21 | 22,305.17 | 5,997 |
| Blue | 2,848 | 18,322,306.34 | 6,433.39 | 2,845 |
| Conflicting tiers | 154 | 8,177,540.93 | 53,100.92 | 154 |
| Gold | 869 | 42,824,077.85 | 49,279.72 | 869 |
| Platinum | 235 | 27,377,510.51 | 116,500.04 | 235 |
| Silver | 1,894 | 37,129,556.58 | 19,603.78 | 1,894 |

Tier segmentation is current tier as of the extract, not the historical tier at each transaction; this is explicitly a current-cohort view. The separate historical tier sales view uses inclusive validity-date joins, which can count a person in multiple tiers during the year; these tier counts should not be added. Walk-ins (25,669 sale lines) are excluded from member spending, not company sales. Legacy R03 and R12 count account keys, so they reproduce their original figures but do not measure deduplicated people.

## 3. Growth by category and store: price versus volume

Views: `q3_monthly_store_category`, `q3_half_year_trend`, `q3_sku_store_growth`, `q3_growth`. For the 18 complete calendar months, exclude 1 July 2026 (one additional observed day). Compare Jan–Jun 2025 with Jan–Jun 2026 (181 days each, same calendar months), rather than a 12-month period against a 6-month period or FY2027 P05 against a complete period. The intervening half-year is included for the trend. All 40 stores appear in both comparison windows.

| Complete half-year | Net sales | Net units |
|---|---:|---:|
| Jan–Jun 2025 | R68,822,078.98 | 124,720 |
| Jul–Dec 2025 | R72,373,356.09 | 128,243 |
| Jan–Jun 2026 | R78,640,798.21 | 133,960 |

Net sales change R9,818,719.23 (+14.27%); net units +9,240 (+7.41%). The bridge is calculated for each SKU × store: if both windows have positive net units, let (P_0=S_0/Q_0), (P_1=S_1/Q_1). Volume effect = ((Q_1-Q_0)P_0). Realised-price effect = (Q_1(P_1-P_0)), including the interaction term. When either period has non-positive units, no meaningful price can be calculated; allocate the entire sales difference to assortment/zero-unit effect. Sum components to store/category/total. The bridge is exact, not a causal estimate of price elasticity. Net price is realised revenue per net unit, so discounts, dispensing fees and returns influence it. SKU/store calculation controls much of product/location mix; assortment effects also include sparse-store SKU activity.

| Category | H1 2025 Rm | H1 2026 Rm | Growth Rm | Growth % | Volume Rm | Price Rm | Assortment Rm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Beauty | 18.03 | 22.63 | 4.60 | 25.52% | 2.33 | 2.16 | 0.11 |
| Baby | 9.83 | 11.80 | 1.97 | 20.09% | 0.81 | 0.90 | 0.26 |
| Dispensary | 18.11 | 19.57 | 1.46 | 8.08% | 1.33 | -0.00 | 0.14 |
| Pharmacy OTC | 6.83 | 7.59 | 0.76 | 11.13% | 0.37 | 0.37 | 0.01 |
| Wellness food | 2.10 | 2.66 | 0.56 | 26.73% | 0.24 | 0.21 | 0.12 |
| Front shop | 13.93 | 14.39 | 0.46 | 3.30% | 0.39 | 0.05 | 0.01 |
| All stores and categories | 68.82 | 78.64 | 9.82 | 14.27% | 5.47 | 3.69 | 0.65 |

Volume contributes approximately R5.47m (55.7%), realised-price R3.69m (37.6%), assortment/zero-unit R0.65m (6.7%). Beauty delivers R4.60m, nearly 47% of total growth, with both price and volume meaningful; Dispensary has essentially zero SKU-level realised-price change, consistent with regulated script economics, and grows through units and assortment. Front shop grows modestly. Wellness food has the fastest category percentage growth but a small base. Do not infer unrestricted script pricing from aggregate average revenue per unit.

| Store | H1 2025 Rm | H1 2026 Rm | Growth Rm | Growth % | Volume Rm | Price Rm | Assortment Rm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| S026 · Western Park 026 | 5.70 | 7.44 | 1.74 | 30.58% | 1.25 | 0.50 | -0.01 |
| S017 · Western Park 017 | 5.44 | 6.53 | 1.09 | 19.98% | 0.72 | 0.35 | 0.03 |
| S009 · Gauteng Crossing 009 | 2.02 | 2.78 | 0.77 | 37.97% | 0.51 | 0.24 | 0.02 |
| S010 · Gauteng Mall 010 | 1.79 | 2.22 | 0.43 | 24.27% | 0.22 | 0.11 | 0.10 |
| S035 · Mpumalanga Park 035 | 1.23 | 1.65 | 0.42 | 33.75% | 0.14 | 0.19 | 0.08 |
| S036 · Gauteng Mall 036 | 1.99 | 2.33 | 0.34 | 16.88% | 0.22 | 0.14 | -0.02 |
| S006 · Gauteng Park 006 | 2.00 | 2.32 | 0.31 | 15.71% | 0.21 | 0.11 | -0.00 |
| S003 · Gauteng Square 003 | 2.15 | 2.43 | 0.28 | 13.17% | 0.15 | 0.18 | -0.05 |
| S022 · North Plaza 022 | 0.98 | 1.26 | 0.27 | 27.79% | 0.12 | 0.11 | 0.04 |
| S028 · Eastern Park 028 | 1.21 | 1.48 | 0.27 | 22.01% | 0.15 | 0.07 | 0.04 |
| S023 · Mpumalanga Village 023 | 1.20 | 1.45 | 0.26 | 21.31% | 0.12 | 0.09 | 0.04 |
| S015 · Gauteng Park 015 | 2.04 | 2.29 | 0.25 | 12.23% | 0.07 | 0.17 | 0.01 |
| S025 · Gauteng Square 025 | 2.05 | 2.30 | 0.25 | 12.11% | 0.17 | 0.12 | -0.04 |
| S027 · KwaZulu-Natal Village 027 | 1.39 | 1.62 | 0.22 | 16.13% | 0.09 | 0.09 | 0.04 |
| S016 · Gauteng Junction 016 | 2.03 | 2.25 | 0.22 | 10.71% | 0.08 | 0.16 | -0.02 |
| S033 · North Plaza 033 | 0.84 | 1.06 | 0.21 | 25.30% | 0.05 | 0.07 | 0.10 |
| S008 · Mpumalanga Square 008 | 1.16 | 1.38 | 0.21 | 18.28% | 0.21 | -0.00 | 0.01 |
| S014 · KwaZulu-Natal Park 014 | 1.63 | 1.84 | 0.21 | 12.96% | 0.16 | 0.10 | -0.04 |
| S007 · Gauteng Mall 007 | 2.02 | 2.23 | 0.21 | 10.38% | 0.11 | 0.06 | 0.04 |
| S024 · Eastern Village 024 | 1.06 | 1.27 | 0.21 | 19.71% | 0.07 | 0.07 | 0.07 |
| S021 · Mpumalanga Junction 021 | 1.12 | 1.30 | 0.18 | 16.31% | 0.03 | 0.12 | 0.04 |
| S011 · Gauteng Plaza 011 | 2.03 | 2.20 | 0.17 | 8.53% | 0.05 | 0.10 | 0.02 |
| S020 · KwaZulu-Natal Junction 020 | 1.43 | 1.60 | 0.17 | 11.94% | 0.04 | 0.07 | 0.06 |
| S004 · North Mall 004 | 0.95 | 1.10 | 0.15 | 15.79% | 0.07 | 0.01 | 0.07 |
| S038 · Eastern Junction 038 | 1.12 | 1.27 | 0.15 | 12.90% | 0.11 | 0.06 | -0.02 |
| S040 · Eastern Square 040 | 1.10 | 1.21 | 0.11 | 10.22% | 0.11 | -0.04 | 0.04 |
| S019 · Gauteng Mall 019 | 1.96 | 2.06 | 0.11 | 5.38% | 0.01 | 0.09 | 0.01 |
| S031 · KwaZulu-Natal Central 031 | 1.36 | 1.45 | 0.09 | 6.36% | 0.05 | 0.03 | -0.00 |
| S029 · Mpumalanga Mall 029 | 1.06 | 1.14 | 0.08 | 7.91% | 0.06 | 0.05 | -0.02 |
| S034 · Eastern Park 034 | 1.19 | 1.27 | 0.08 | 6.31% | -0.01 | 0.03 | 0.05 |
| S037 · North Square 037 | 0.96 | 1.03 | 0.07 | 7.37% | 0.02 | 0.04 | 0.01 |
| S039 · Free Square 039 | 3.33 | 3.40 | 0.07 | 2.06% | 0.02 | 0.02 | 0.02 |
| S030 · KwaZulu-Natal Square 030 | 1.45 | 1.51 | 0.06 | 4.15% | 0.09 | 0.01 | -0.04 |
| S001 · North Square 001 | 0.90 | 0.96 | 0.06 | 6.24% | 0.06 | 0.02 | -0.03 |
| S018 · KwaZulu-Natal Crossing 018 | 1.50 | 1.55 | 0.06 | 3.71% | 0.01 | 0.07 | -0.02 |
| S005 · Gauteng Mall 005 | 2.03 | 2.07 | 0.04 | 2.11% | 0.01 | -0.01 | 0.05 |
| S012 · Eastern Plaza 012 | 1.08 | 1.11 | 0.03 | 3.16% | -0.01 | 0.03 | 0.02 |
| S002 · KwaZulu-Natal Village 002 | 1.55 | 1.57 | 0.03 | 1.73% | -0.07 | 0.09 | 0.01 |
| S013 · Eastern Mall 013 | 1.21 | 1.23 | 0.02 | 1.65% | -0.01 | 0.01 | 0.02 |
| S032 · KwaZulu-Natal Plaza 032 | 1.55 | 1.48 | -0.07 | -4.64% | 0.02 | -0.04 | -0.06 |

S032 (KwaZulu-Natal Plaza 032) fell R72,026.32 (-4.64%): investigate stock availability, transaction traffic, category mix and local competition before prescribing interventions. The results CSV contains all forty stores with full-cent figures and the dashboard has a store/category toggle.

## 4. Category economics and Marketing reconciliation

Views: `q4_cost_quality`, `q4_cost_extract_quality`, `v_sales_cost`, `q4_category_profitability`, `q4_marketing_reconciliation`, `q4_marketing_month_bridge`. Scope for profitability comparisons is the same 18 complete calendar months as Marketing.

**Revenue is not profit.** Beauty is the revenue leader (R60.36m), followed by Dispensary (R56.88m); revenue is defensible from the gold layer. The hand-maintained cost file contains 621 rows for 575 of 798 products, 46 repeated product keys and 20 missing observation dates. The latest dated record per product avoids many-to-many fanout. There are 223 products with no dated cost; do not assume zero COGS. For the latest-cost scenario, apply that observation to historic units (signed quantity × cost, reversals signed). Restrict the covered contribution to lines with a cost. This is a proxy, not accounting COGS. As a stricter historical scenario, use latest dated cost on or before each transaction; the date is a reported snapshot, not an independently verified effective-from date.

| Category | Net sales Rm | Latest covered sales Rm | Latest proxy contribution Rm | Proxy margin % | Latest coverage % | As-of coverage % | Illustrative full contribution Rm |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Beauty | 60.36 | 41.51 | 22.17 | 53.42 | 68.69 | 15.56 | 32.24 |
| Dispensary | 56.88 | 39.21 | 10.79 | 27.50 | 68.96 | 17.26 | 15.64 |
| Front shop | 42.11 | 31.90 | 17.39 | 54.51 | 75.79 | 17.83 | 22.96 |
| Baby | 31.93 | 21.58 | 12.64 | 58.55 | 67.48 | 15.25 | 18.70 |
| Pharmacy OTC | 21.42 | 14.98 | 8.44 | 56.38 | 69.90 | 16.25 | 12.08 |
| Wellness food | 7.12 | 5.27 | 2.97 | 56.45 | 73.72 | 18.61 | 4.02 |

Across R219,836,233.28 of complete-month gold sales, latest dated observations cover R154,448,872.89 signed sales and 70.22% of absolute sales (227,528 of 314,577 lines). Covered proxy contribution = R74,402,443.52. As-of dated observations cover R36,377,899.24 signed sales, 16.55% of absolute sales (51,466 lines), with covered proxy contribution R17,957,934.75. The full-margin illustration assumes uncovered products have the same margin percentage as covered products within category; this is a sensitivity, not a defensible estimate. I would defend the gold sales ranking and arithmetic on the explicitly covered proxy subset only, **not** a full-category profit ranking. Beauty appears strongest by covered contribution. Dispensary's high sales do not imply high contribution; script SEP and fee are economically distinct from discretionary front-shop prices.

Additional uncertainties: vendor and partner-bank funded discounts may be reimbursed, but there is no reimbursement ledger or confirmed treatment. Covered and illustrative margins currently use net tender revenue and do not add assumed reimbursements. No labour, rent, wastage, tax basis, rebate settlement or campaign cost data means neither gross-margin certification nor operating profit is available. Ask Merchandise (Greg) and Finance for governed dated SKU/store cost history, cost effective dates, return COGS rules, verified funding settlement and other operating costs; ask Pharmacy/Finance to validate regulated SEP/dispensing-fee accounting.

### Marketing: account for every rand

Gold definition: calendar-month/category signed gross − signed discounts + fees = gold net. Align on 108 calendar-month/category pairs (Jan 2025–Jun 2026). The extract contains no July rows, while gold includes 1 July sales; do not treat this as a like-for-like variance. The month/category bridge retains all raw sales, returns, walk-in net and fee/discount components for troubleshooting. Marketing has no documented lineage or definition and no store/product/customer grain, so the matched residual cannot be causally attributed. It is not legitimate to invent a discount, an excluded store or tax explanation.

| Bridge | ZAR |
|---|---:|
| Marketing extract, 18 calendar months | 201,775,346.52 |
| Add matched month/category unexplained residual | 18,060,886.76 |
| Gold net, 18 complete calendar months | 219,836,233.28 |
| Add 1 July gold (missing Marketing scope) | 412,342.52 |
| **All observed gold net** | **220,248,575.80** |
| **Total gold less Marketing** | **18,473,229.28** |

| Calendar month | Marketing (R) | Gold (R) | Missing scope (R) | Matched residual (R) |
| --- | ---: | ---: | ---: | ---: |
| 2025-01 | 11,016,888.52 | 11,661,172.20 | 0.00 | 644,283.68 |
| 2025-02 | 10,305,642.38 | 10,916,662.45 | 0.00 | 611,020.07 |
| 2025-03 | 11,019,446.36 | 11,738,009.94 | 0.00 | 718,563.58 |
| 2025-04 | 10,625,476.23 | 11,283,610.30 | 0.00 | 658,134.07 |
| 2025-05 | 11,285,014.82 | 11,947,213.76 | 0.00 | 662,198.94 |
| 2025-06 | 10,485,441.18 | 11,275,410.33 | 0.00 | 789,969.15 |
| 2025-07 | 11,327,145.57 | 12,134,866.33 | 0.00 | 807,720.76 |
| 2025-08 | 11,091,895.89 | 11,840,186.31 | 0.00 | 748,290.42 |
| 2025-09 | 11,083,835.21 | 11,835,705.48 | 0.00 | 751,870.27 |
| 2025-10 | 11,652,445.69 | 12,336,141.31 | 0.00 | 683,695.62 |
| 2025-11 | 11,331,399.22 | 11,455,765.33 | 0.00 | 124,366.11 |
| 2025-12 | 11,963,416.40 | 12,770,691.33 | 0.00 | 807,274.93 |
| 2026-01 | 11,626,633.41 | 12,444,862.71 | 0.00 | 818,229.30 |
| 2026-02 | 10,681,673.04 | 11,344,161.70 | 0.00 | 662,488.66 |
| 2026-03 | 12,702,231.43 | 13,649,137.64 | 0.00 | 946,906.21 |
| 2026-04 | 12,688,716.40 | 14,810,060.58 | 0.00 | 2,121,344.18 |
| 2026-05 | 13,075,007.70 | 13,987,761.33 | 0.00 | 912,753.63 |
| 2026-06 | 7,813,037.07 | 12,404,814.25 | 0.00 | 4,591,777.18 |
| 2026-07 | 0.00 | 412,342.52 | 412,342.52 | 0.00 |

The matched residual is R18.06m (8.22% of matched gold). All 108 matched figures are lower than gold; typical ratios cluster around 93–95%, but November 2025 is unusually close (R124,366.11 gap), April 2026 has R2,121,344.18 gap, and June has R4,591,777.18 gap. A June cutoff or other changing definition is a hypothesis, not a finding. These patterns are not evidence of a verified source formula. The complete calendar/category view reconciles to the cent using missing scope plus unexplained residual. Report gold and label Marketing uncertified; ask its owner for extraction SQL, date cutoffs, VAT basis, store scope, discount-funder logic, returns and dispensing-fee treatment; request sample line-level lineage and a sign-off.

## 5. March activation and next campaign holdout

Views: `q5_naive_uplift`, `q5_account_audience_summary`, `q5_audience_summary`, `q5_campaign_effect`, `q5_pretrend`, `q5_placebo_effect`, `q5_power`, `q5_fixed_population_power`.

Use 84 days (12 weeks) before (8 Dec 2025 inclusive–2 Mar 2026 exclusive) and after (2 Mar inclusive–25 May exclusive). Retain customers with zero purchases via left join. The account-level all-not-mailed headline: 2,422 mailed accounts average R9,961.80 post vs 3,818 non-mailed accounts at R3,446.32 = **189.06%** uplift, close to legacy R07's 189.40 (0.34 percentage-point unexplained difference); even before send they averaged R8,010.13 vs R3,297.46. Non-selected accounts are not a valid control. In the eligible account audience, 2,422 treatment and 1,054 holdout; after grouping by email hash there are 2,334 clean treatment, 978 clean holdout and 72 mixed treatment/holdout identities. Exclude 72 conflicts from primary comparison, include their spend in identity reporting and document contamination. The 2,616 non-selected people are a descriptive group, not controls.

| Identity cohort | People | Pre mean R | Post mean R | Change R | Post SD R |
| --- | ---: | ---: | ---: | ---: | ---: |
| conflict | 72 | 12,532.91 | 16,333.60 | 3,800.69 | 14,269.63 |
| holdout | 978 | 8,401.68 | 8,570.70 | 169.02 | 9,310.19 |
| not_selected | 2,616 | 1,447.99 | 1,515.60 | 67.60 | 1,808.01 |
| treatment | 2,334 | 8,176.12 | 10,181.05 | 2,004.93 | 10,980.88 |

Eligible clean treatment post mean R10,181.05 vs holdout R8,570.70: R1,610.36 difference (+18.79%), approximate 95% CI R876.23 to R2,344.48. Holdout and treatment start at somewhat different average levels. Difference-in-differences (DiD) at person level = (treatment post − treatment pre) − (holdout post − holdout pre) = R1,835.91 per clean treated identity. Control-adjusted counterfactual R8,345.14; relative effect approximately 22.00%. Multiply by 2,334 treatment identities for estimated incremental revenue **R4,285,024 (approx.)**, with 95% normal-approximation interval **R2,756,407–R5,813,641**. The CI uses individual change SDs, independent groups and 1.96 × sqrt(s_T²/n_T + s_H²/n_H). The estimate is for clean treated identities, not extrapolated to all recipients. It is not incremental profit; campaign and reimbursement costs are unknown.

A 12-week prior placebo window (15 Sep–8 Dec 2025) gives treatment earlier average R8,075.13 and holdout R8,079.47; placebo DiD −R221.22 with CI [−R812.00, R369.55] includes zero. This is supportive but does not prove parallel trends or randomisation. Assignment mechanism, actual mail delivery, other contemporaneous promotions and interference are unknown. An observational positive CI is not proof of causality. Request Marketing's randomisation/eligibility logic, delivery logs, identity-level assignment, campaign expense and contribution margins. A measured lift supports a controlled repeat, not blanket scaling with higher budget.

### Sample size

Use clean holdout 12-week post mean μ = R8,570.70 and sample SD σ = R9,310.19. A relative 5% uplift means δ = R428.53. Assume independent identities, equal variance, two-sided α=0.05 and 80% power, normal approximation, significance on mean net revenue (not conversion rate).

Balanced allocation: n_arm = ceil(2 × [(1.96 + 0.841621) × σ / δ]²) = 7,410 per arm, **14,820 total**. For 30% holdout / 70% treatment use n_H = ceil((1 + 0.3/0.7) × [(z_alpha + z_power) × σ / δ]²) = 5,293 and n_T = 12,350, 17,643 total. Both exceed the 6,000 available identities and the current clean eligible audience (3,312); with even all 6,000 and a 50:50 split, detectable effect is approximately 7.86%. Holdout 978 is underpowered for 5%. Verify variance in the next target audience, deduplicate before random allocation, stratify by prior spend/tier, use pre-spend as a prespecified covariate if it demonstrably reduces variance, avoid cross-arm spillovers, hold the experimental window fixed and consider a longer observation window or multiple independent campaigns. Do not promise the 5% target is detectable with the current population.

## 6. Report governance and reconciliation of R01

Views: `q6_report_review`, `q6_other_report_reconciliation`, `q6_r01_bridge`, `q6_r01_total_bridge`.

**Retire first:** R09 (0 views; owner confirm no obligations); R10 (4 views, largely a Front Shop filter of R05; migrate users after validating cadence); R08 (19 views, duplicate category sales; redirect to certified category/fiscal reporting). Do not retire R01 by usage alone (412 views), but correct and migrate its definition before eventual consolidation. Preserve R06 (1,340 views) because its alert serves a distinct operational need. Confirm downstream subscriptions/exports, owner approval, replacement parity and retirement notice before disabling.

| Report | 90-day views | Definition assessment and action |
|---|---:|---|
| R01 Category Sales Monthly | 412 | Conflicts with signed net/fiscal metric; absolute gross, calendar month. Certify net and retain explicitly labelled till activity only if needed. |
| R02 Net Sales by Store | 655 | Aligned fiscal net sales; verify signed returns. Keep. |
| R03 Loyalty Member Count | 88 | Current key count 6,240 reproduces source; conflicts with deduplicated member definition (6,000 identities); naive version count worse. Correct. |
| R04 Dispensary Revenue | 210 | Valid distinct script SEP+fee; discounts absent on scripts. Keep, certify return scope. |
| R05 Discount Spend by Category | 143 | Valid calendar/funder view; distinguish assigned funding from settled reimbursement. Keep. |
| R06 Store Trading Daily | 1,340 | Distinct operational net metric/alert; validate weekday, window and returns. Keep. |
| R07 Campaign Uplift | 64 | Mailed vs all not mailed is biased; conflicts with audience holdout design, 0.34 percentage-point figure residual. Rebuild. |
| R08 Category Sales Monthly v2 | 19 | Net description closer to gold, but grain/calendar, fee and return treatment ambiguous; duplicate, retire after migration. |
| R09 Baby Range Performance | 0 | Calendar net/units legitimate but unused; retire first. |
| R10 Front Shop Promo Tracker | 4 | Subset of discount report; retire second after cadence/lineage check. |
| R11 Script Volume by Fee Band | 158 | Legitimate calendar signed quantity, all March figures reproduce exactly. Keep. |
| R12 Member Spend by Tier | 236 | Published values reproduce current account-tier spending, but person aliases and 154 conflicting tiers distort true per-member reporting; revise definition. |

### R01: line-by-line reconciliation

The March 2026 legacy values reproduce **exactly** as `SUM(ABS(gross_amount))` per category: returns are counted as positive till activity, not simply included as signed sales. Gold uses signed returns, net discounts and dispensing fees. Gold FY2027 P01 is 23 February–22 March 2026, not 1–31 March. To convert, reverse positive return contributions twice (once to remove the positive amount, again to include negative return), subtract signed discount, add signed fees, remove March 23–31 signed net, add February 23–28 signed net.

| Category | Legacy R | Return adj R | Discount adj R | Fees R | March net R | Remove Mar R | Add Feb R | Fiscal net R | Residual R |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Baby | 2,249,005.00 | -84,042.18 | -55,604.87 | 0.00 | 2,109,357.95 | -587,673.97 | 342,899.40 | 1,864,583.38 | 0.00 |
| Beauty | 4,602,737.88 | -160,006.16 | -516,547.64 | 0.00 | 3,926,184.08 | -1,156,295.39 | 691,739.42 | 3,461,628.11 | 0.00 |
| Dispensary | 2,646,973.04 | -91,458.42 | 0.00 | 757,127.57 | 3,312,642.19 | -914,662.84 | 653,745.69 | 3,051,725.04 | 0.00 |
| Front shop | 2,777,620.33 | -126,251.76 | -132,827.25 | 0.00 | 2,518,541.32 | -757,230.81 | 484,804.11 | 2,246,114.62 | 0.00 |
| Pharmacy OTC | 1,413,663.25 | -43,668.68 | -29,562.84 | 0.00 | 1,340,431.73 | -406,526.80 | 256,811.30 | 1,190,716.23 | 0.00 |
| Wellness food | 492,547.99 | -15,633.72 | -34,933.90 | 0.00 | 441,980.37 | -107,513.09 | 76,342.33 | 410,809.61 | 0.00 |

Total bridge:
- Legacy absolute gross March: **R14,182,547.49**.
- Reverse returns: −R521,060.92 → signed March gross R13,661,486.57.
- Subtract R769,476.50 in signed discounts and add R757,127.57 in dispensing fees → March gold net **R13,649,137.64**.
- Remove 23–31 March net R3,929,902.90 and add 23–28 February net R2,506,342.25 → fiscal FY2027 P01 gold net **R12,225,576.99**.
- Difference = −R1,956,970.50, unexplained residual **R0.00** for every category.

Both figures can be correct for their different definitions; they are not interchangeable. For merchandise performance report net fiscal revenue with returns reducing sales. Legacy absolute gross may remain an explicitly labelled till-activity metric, not revenue.

## Metrics to certify with the Analytics Engineer

| Metric | Grain | Definition / key guardrail |
|---|---|---|
| Net sales | Sales line; aggregated by store/category/date or fiscal period | Signed gross − signed discount + dispensing fee, ZAR; include walk-ins and signed returns. Authoritative gold line. |
| Gross sales / till activity | Sales line; category × calendar month | Gross signed for sales; absolute gross only for explicitly labelled absolute till activity (not net revenue). |
| Net units | Line; summed by product/store/period | Signed quantity, returns reduce units. |
| Discounts by funder | Line × funder, category × period | Signed discount amount; assigned funder is not a cash reimbursement. |
| Dispensary revenue / fee | Script line; calendar/fiscal period × fee band | Signed SEP amount + signed dispensing fee less any applicable discount; fee separately sum dispensing_fee; certify pharmacy definition. |
| Fiscal calendar | Date | 4-4-5 fiscal year/period/week from dim_date. Partial periods clearly marked. |
| Member identity/headcount | Active person as of extract | Distinct stable CRM identity (email hash provisional); separate account keys, version rows and aliases; validate with CRM. |
| Annual member net spend | Person × complete FY | Total signed net per deduplicated eligible identity, including zero buyers; divide by distinct eligible persons. Tier basis explicit. |
| Realised unit revenue | Product × store × comparable period | Net revenue / signed net units only when units positive; includes promotions and fees, not list price. |
| Sales growth and drivers | Product × store × two matched periods, then aggregate | Current − base; volume at base realised price, price at current units, remainder assortment/zero-unit. |
| Gross contribution | Sales line × effective cost | Signed net less signed quantity × certified effective dated unit COGS, with governed reimbursement and returns policies. Proxy only until fixed. |
| Campaign incremental net revenue | Eligible unique person × fixed pre/post window × assignment | Treatment versus comparable holdout, adjusted by baseline change; zero purchases included; exclude/report mixed assignment; require randomized design for causal certification. |
| Marketing variance | Calendar month × category | Gold net minus extract value; separate missing scope and unresolved residual, with definition lineage and sign-off. |

## Data quality, validation and unresolved issues

`data_quality_checks` confirms 315,182 unique sales lines, zero missing product/store/date joins, zero missing member versions for identified sales, zero overlapping member validity matches at transaction dates, and zero amount formula failures at half-cent tolerance. 6,422 return lines, 25,669 walk-in lines; these are valid records, not deletion candidates. All 315,182 rows survive the dimension joins and cost matching without fanout. 0 unstable customer-key hashes; 0 duplicate campaign assignments at account grain; nonetheless 72 identity-level cross-arm conflicts. No discounts on script lines and no dispensing fees on non-script lines. Cost file diagnostics and marketing missing lineage are detailed in Q4. Source files contain synthetic data; still use least-privilege handling and never publish raw customer hashes in the dashboard.

Validation: fresh loader and all SQL views run end-to-end; expected 102 fiscal category rows (17 observed periods × 6), Q1 dashboard totals agree, Q2 identity count 6,000, price/volume components reconcile within a cent, Marketing bridge residual accounting exact, R01 re-created legacy and bridge residuals zero. CSV outputs use aggregate views, not manually entered values. R07 residual unresolved due to missing definition/lineage. The dashboard's selected year/period/store/category filters affect Sales only, with other page scopes fixed and labelled.

## Recommendations

1. **Certify signed net sales and customer identity.** Analytics Engineering and Finance should publish a single fiscal/calendar semantic model, migrate R01/R03/R12, reconcile Marketing variance monthly, and retire R09/R10/R08 with owner signoff.
2. **Prioritise Beauty volume and realised-price drivers and improve cost governance.** Investigate S026/S017 performance patterns and S032 decline; obtain effective-dated COGS and funded discount settlement from Finance/Merchandise before profitability-led decisions.
3. **Repeat activation as a controlled experiment, not an unconditional scale-up.** Use deduplicated randomized identity assignments, pre-specified window/outcome, realistic power/eligibility and validated margin/campaign costs. Approve further budget only after a well-powered test and positive incremental contribution.

---
**Before submission:** record yourself using the dashboard for three minutes (including changing at least one filter), share the recording link, replace the placeholder at the top of this file, review all numbers, then re-zip this folder.
