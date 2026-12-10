# Health Trends Analysis: Hypothesis Testing on CDC Survey Data

![Poor health by income](images/health_by_income.png)

What is linked to poor physical health among adults in Connecticut, New Jersey and New York? This project cleans the CDC's **BRFSS 2017–2018** survey (34,545 respondents, 358 variables) and uses four hypothesis tests to find out, framed for a health insurer deciding where to focus.

**Outcome:** `PHYSHLTH` is the number of days in the past 30 with poor physical health.

## Findings

| Question | Test | Result |
|---|---|---|
| Does poor health differ by **state**? | One-way ANOVA | NJ 4.4 vs CT 3.7 mean bad days. Significant (p < 0.001) but small |
| Do **renters** report more bad days than owners? | Welch's t-test (+ Mann-Whitney check) | 5.2 vs 3.5 days, p < 0.001 |
| Is **nicotine use** linked to **chronic sickness** (15+ bad days)? | Chi-squared | 14.6% vs 9.2% chronically sick, p < 0.001 |
| Is **income** linked to poor health? | ANOVA + Spearman | Falls from ~9 days (<\$15k) to 2.4 days (\$75k+). ρ = −0.19, the strongest pattern |

## Recommendations
1. **Income is the clearest marker of poor health.** Account for it in pricing and outreach.
2. **Smoking-cessation benefits** are well supported. Nicotine users are about 1.6× as likely to be chronically sick.
3. **State alone is a weak segmenting variable.** The differences are real but small.

**Limitations:** self-reported, cross-sectional data, so these are associations, not causes. Income, home ownership and age overlap. Survey weights were not applied.

## Data cleaning highlights
- The BRFSS uses codes inside numeric columns: 88 = "none", 77 = "don't know", 99 = "refused". These were recoded to 0 or dropped using the data dictionary. Left in, they would be read as 77–99 days and wreck every average.
- State FIPS codes were mapped to names, and home ownership and income were restricted to valid answers.

## Repository

```
├── health_trends_hypothesis_testing.ipynb  # Full analysis
├── data/
│   ├── case_study.csv                      # BRFSS extract (3 states)
│   └── data_dictionary.pdf                 # CDC codebook
├── images/
└── requirements.txt
```

## Run it

```bash
pip install -r requirements.txt
jupyter notebook health_trends_hypothesis_testing.ipynb
```

*Originally a Flatiron School / Moringa School cumulative lab, completed and written up as a standalone analysis.*
