# Do Countries Spending More on Housing Support Have Better Housing Conditions?

Cross-country analysis of public housing expenditure and housing conditions of low-income households in 37 OECD countries.

Course project, Urban & Real Estate Economics, Housing Policies (M2 Economics, Data and Transition, CY Cergy Paris Université, 2026). Instructor: Guillaume Chapelle.
Authors: Crystal FIANLA WETE, Manuela NGAFFO PESINIE, Sandra DJOUKOUE NOUMI.

## Research question

Do OECD countries that spend more on housing support (mainly housing allowances) have fewer low-income households facing housing cost overburden or overcrowding?

## Key findings

- **Higher spending is not associated with better affordability.** Countries that spend more have a higher share of low-income private tenants spending over 40% of their income on housing: about **+1.5 percentage points for every additional 0.1% of GDP** (coefficient +14.7, robust p = 0.005, R² = 0.12, 28 countries). The sign and size are stable across specifications, but the significance depends on the United Kingdom and New Zealand.
- **No robust link with overcrowding.** The weak negative association (−7.9, p = 0.09, 33 countries) disappears once the United Kingdom and New Zealand are excluded.
- **Interpretation.** The positive association is consistent with **reverse causality**: governments facing high rents and affordability problems tend to spend more on housing allowances. The data cannot identify a causal effect of spending.

| Housing spending, % of GDP (2021) | Spending and cost overburden | Spending and overcrowding |
|---|---|---|
| ![](outputs/fig1_spending.png) | ![](outputs/fig2_overburden.png) | ![](outputs/fig3_overcrowding.png) |

## Method

- Cross-section of OECD countries, one observation per country.
- OLS regressions of each housing outcome on public housing expenditure, with heteroskedasticity-robust (HC1) and classical standard errors.
- Robustness checks: Spearman rank correlation, 2019–2021 average spending, excluding Latin American countries, leave-one-out and excluding influential countries, controlling for total social spending, alternative outcome for all low-income households.
- Limitations discussed in the notebook: reverse causality, omitted variables, coverage of the SOCX housing category, comparability of survey years and income definitions.

## Data

| File | Source | Used for |
|---|---|---|
| `Public_Spending.csv` | OECD Social Expenditure Database (SOCX), public social expenditure, % of GDP; programmes housing (TP82) and total. Retrieved 28 October 2026 from the OECD Data Explorer. | Explanatory variable: public spending on housing support, 2021 (robustness: 2019–2021 average); control: total social spending, 2021. |
| `HC1-2-Housing-costs-over-income.xlsx` | OECD Affordable Housing Database, indicator HC1.2, sheet HC12_3, Panel A. https://oe.cd/ahd | Outcome 1: share of low-income (bottom-quintile) private tenants spending more than 40% of disposable income on rent and mortgage, 2024 or latest year. |
| `HC2-1-Living-space.xlsx` | OECD Affordable Housing Database, indicator HC2.1, sheet HC2.1.3. https://oe.cd/ahd | Outcome 2: share of low-income (bottom-quintile) households living in overcrowded dwellings, 2024 or latest year. |

Final samples: 37 countries with spending data (no data for Türkiye), 28 countries for overburden, 33 countries for overcrowding.

The raw data files are reproduced as downloaded from the OECD, with source attribution. Please refer to the OECD terms and conditions for reuse.

## Repository structure

```
├── code/
│   └── Empirical_Analysis.ipynb      data cleaning, descriptive statistics, regressions, robustness checks
├── inputs/                           raw data, as downloaded from the OECD (not modified)
├── outputs/                          final dataset and charts produced by the notebook
├── presentation/
│   └── Presentation_Slides.pdf
└── requirements.txt
```

## How to reproduce

1. Install Python 3 and the packages listed in `requirements.txt` (`pip install -r requirements.txt`). Tested with Python 3.13, pandas 3.0, statsmodels 0.15.
2. Open `code/Empirical_Analysis.ipynb` in Jupyter, with `code/` as the working directory.
3. Run all cells. The notebook reads the files in `inputs/` and writes the dataset and the charts to `outputs/`.

The notebook is saved with its outputs, so all results can be read without running it.

## Contributions

Crystal FIANLA WETE: construction of the dataset, data processing, analysis and interpretation.
