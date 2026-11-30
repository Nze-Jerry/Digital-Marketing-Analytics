# Marketing dashboard build guide

Import the CSV into Excel (as a table) or Power BI. Set date, integer and currency types. Use date, channel and campaign as filters. Calculate ratios from totals rather than averaging row-level percentages.

| Metric | Formula |
| --- | --- |
| CTR | clicks / impressions |
| CPC | spend / clicks |
| Conversion rate | conversions / clicks |
| CPA | spend / conversions |
| ROAS | attributed revenue / spend |

Format rates as percentages, CPA and CPC as currency, and ROAS as a multiplier. For zero denominators return blank rather than a fabricated zero. In Power BI use measures with DIVIDE; e.g. `CTR = DIVIDE(SUM(campaigns[clicks]), SUM(campaigns[impressions]))`. In Excel use ratios of summed values or measures in the Data Model.

Suggested layout: headline spend/conversions/CPA/ROAS, campaign comparison bar charts, daily trend lines, and a channel breakdown. Display a prominent “Synthetic campaign data” label. Use the SQL reference results to validate overall metrics.

Create a dashboard in your preferred tool and add your own screenshots and written interpretations only after validation.
