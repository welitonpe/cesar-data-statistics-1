# Global Mental Health Crisis Tracker (2000–Present)

Cross-country longitudinal dataset covering depression/anxiety prevalence, suicide mortality,
mental health system capacity, policy quality, and derived burden scores.
Sources: WHO Global Health Observatory (GHO) OData API + IHME Global Burden of Disease.

## Files

| File | Description | Rows (approx) |
|------|-------------|---------------|
| prevalence.csv | IHME GBD depression + anxiety age-std prevalence % by country × year | ~3,000 |
| suicide_rates.csv | WHO age-std suicide rate per 100k, sex breakdown, YoY change | ~4,000 |
| system_capacity.csv | Psychiatrists, psychologists, beds, outpatient facilities per 100k | ~4,000 |
| policy_financing.csv | Policy flag, legislation flag, MH expenditure % health, policy score | ~4,000 |
| mental_health_panel.csv | Merged panel + all derived metrics — primary analysis file | ~4,000 |
| ml_features.csv | ML-ready: lags, rolling windows, YoY, targets | ~4,000 |

## Key Columns (mental_health_panel.csv)

| Column | Source | Description |
|--------|--------|-------------|
| country_code | ISO-3166 | 3-letter country code |
| country_name | WHO GHO | Country display name |
| year | — | Calendar year |
| depression_prevalence_pct | IHME GBD | Age-std depressive disorders prevalence % |
| anxiety_prevalence_pct | IHME GBD | Age-std anxiety disorders prevalence % |
| combined_prevalence_pct | Derived | Sum of above two (capped at 100%) |
| suicide_rate_per_100k | WHO GHO SDGSUICIDE | Age-std suicide mortality per 100k (SDG 3.4.2) |
| suicide_rate_male_per_100k | WHO GHO | Male age-std suicide rate |
| suicide_rate_female_per_100k | WHO GHO | Female age-std suicide rate |
| suicide_male_female_ratio | Derived | Male rate / female rate |
| psychiatrists_per_100k | WHO GHO MH_12 | Psychiatrists working in mental health per 100k |
| psychologists_per_100k | WHO GHO MH_13 | Psychologists working in mental health per 100k |
| mh_hospital_beds_per_100k | WHO GHO MH_6 | Mental hospital beds per 100k |
| mh_outpatient_fac_per_100k | WHO GHO MH_7 | Outpatient MH facilities per 100k |
| psychiatrist_gap | Derived | max(0, 1 − psychiatrists_per_100k); 0 = at/above WHO minimum |
| mh_policy_flag | WHO GHO MH_1 | 1 = stand-alone national MH policy exists, 0 = no |
| mh_legislation_flag | WHO GHO MH_2 | 1 = stand-alone MH legislation exists, 0 = no |
| mh_expenditure_pct_health | WHO GHO MH_17 | Govt MH spend as % of total health budget |
| policy_implementation_score | Derived | 0-3 composite: policy + legislation + adequate expenditure |
| burden_score_0_100 | Derived | Composite z-score index (prevalence + suicide + psych gap), scaled 0-100 |
| crisis_flag | Derived | 1 if burden_score >= 70 OR suicide_rate >= 15 per 100k |
| treatment_gap_proxy_pct | Derived | Crude % of prevalent cases not reached by services |

## ML Targets (in ml_features.csv)

| Column | Type | Description |
|--------|------|-------------|
| target_burden_next1y | float | Next-year burden score (regression) |
| target_burden_chg_next1y | float | Next-year change in burden score (regression) |
| target_crisis_next1y | int | 1 if crisis_flag = 1 next year (classification) |
| target_suicide_next1y | float | Next-year suicide rate per 100k (regression) |
| target_suicide_up_next1y | int | 1 if suicide rate increases next year (classification) |

## Key Milestones in Global Mental Health (2000-Present)

| Year | Event | Impact |
|------|-------|--------|
| 2001 | WHO World Health Report: Mental Health | First global MH report; estimated 450M people affected |
| 2013 | WHO Comprehensive Mental Health Action Plan | 2013-2030 targets: 20% reduction in suicide rate |
| 2015 | SDG 3.4.2 adopted | Suicide rate included as UN sustainable development indicator |
| 2019 | WHO World Mental Health Report | Global treatment gap estimated at 75-85% in low-income countries |
| 2020 | COVID-19 pandemic | 25-27% increase in depression and anxiety worldwide (WHO, 2022) |
| 2022 | WHO World Mental Health Report | Called for urgent transformation of global mental health systems |

## Sources
WHO Global Health Observatory OData API: https://ghoapi.azureedge.net/api/
IHME Global Burden of Disease: https://ghdx.healthdata.org/
No API key required for either source.

## License
CC0 - Public Domain