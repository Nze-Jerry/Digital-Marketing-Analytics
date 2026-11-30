# Digital Marketing Campaign Analytics — Synthetic Case Study

**Campaign reporting | Excel / Power BI | SQL | Performance marketing KPIs**

A fictional 30-day campaign reporting exercise across search and social channels, with four campaign types and 120 daily campaign records. Designed to explore performance measurement and budget-efficiency questions without disclosing real client data.

## Reference KPIs
| Metric | Synthetic result |
| --- | ---: |
| Impressions | 247,602 |
| Clicks | 7,014 |
| Conversions | 562 |
| Spend (fictional currency units) | 5,601.19 |
| Attributed revenue (fictional currency units) | 21,528.15 |
| CTR | 2.83% |
| CPC | 0.8 |
| Conversion rate | 8.01% |
| CPA | 9.97 |
| ROAS | 3.84x |

## Project files
- [Synthetic campaign data](data/synthetic_campaigns.csv)
- [SQL schema](sql/schema.sql) and [queries](sql/analysis.sql)
- [Reference results](analysis/reference-results.md)
- [Excel / Power BI dashboard build guide](docs/dashboard-spec.md)

## Business questions
Which campaigns attract clicks, convert efficiently and generate stronger attributed revenue relative to spend? How do trends evolve over the reporting period? Use ratios of totals rather than averages of daily ratios.

## Limitations
All records are generated, not actual Google Ads, Meta Ads or client results. Attributed revenue is synthetic; ROAS is not profit and cannot establish incremental impact. No personal identifiers or real campaign accounts are included. SELECT queries were checked using SQLite-compatible syntax; MySQL and dashboard applications have not been tested. The dashboard guide is a specification, not a completed workbook or PBIX file.

**Jerry Patrick | Data Analyst & Digital Marketing Professional**
[GitHub portfolio](https://github.com/Nze-Jerry)
