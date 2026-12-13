# What Drives Weekly Deposit Inflows into a Digital Savings Product?

An econometric study of bonus rates and Auto-Save enrollment, built in Python.

> **Note on the data.** The dataset is **realistic simulated data**. It was generated to mimic the operating patterns of a digital savings product for a teaching exercise and is not drawn from any actual company or customers. The results illustrate the methodology and should not be used for real business or investment decisions.

![Key findings](images/linkedin_infographic.png)

## Overview

A fintech pays a bonus rate on digital savings and offers Auto-Save (automatic transfers into savings). This project uses 208 weeks of data (January 2022 to December 2025) to answer two questions a treasury team would ask:

1. Do higher bonus rates bring in *progressively smaller* additional deposits (diminishing returns)?
2. Is Auto-Save enrollment more strongly related to inflows in **payroll weeks**?

## Key findings

All results are **associations, not proven causal effects**.

| Finding | Estimate |
| --- | --- |
| Diminishing returns to bonus | Extra weekly inflows from the 1st, 2nd, 3rd and 4th percentage point of bonus: about +10.1, +5.9, +4.2, +3.3 PKR m |
| Auto-Save in payroll weeks | About +7.3 PKR m per 10 points of enrollment, versus +2.9 in other weeks |
| Customer base | About +3.2 PKR m per additional 10,000 eligible customers |
| Model fit | Adjusted R-squared 0.834 (baseline 0.790); AIC 1203 (baseline 1250) |

## Approach

1. **Data checks and EDA:** missing values, duplicates, date consistency, distributions, outliers, relationships, correlations.
2. **Baseline regression** with centred and rescaled variables, followed by diagnostic tests.
3. **Remedial measures** for the problems found.
4. **Final model** with a log bonus term and an Auto-Save x payroll interaction.
5. **Business implications and limitations.**

### Diagnostics on the baseline model

| Problem | Test | Result | Remedy |
| --- | --- | --- | --- |
| Multicollinearity | VIF | Eligible customers and offer-page viewers about 91 | Dropped viewers |
| Heteroskedasticity | Breusch-Pagan, White | Rejected | Weighted least squares did not fix it; used robust standard errors |
| Autocorrelation | Durbin-Watson, Breusch-Godfrey | DW 0.88, rejected | Newey-West (HAC) standard errors; AR(1) model as cross-check |
| Normality | Jarque-Bera | Not rejected (baseline) | None needed |
| Functional form | RESET | Not rejected | None needed |

### Final model

`inflows = b0 + b1*eligible_c + b2*log(1 + bonus) + b3*autosave_c + b4*payroll + b5*(autosave_c x payroll) + u`

- `eligible_c` = (eligible customers - 80,000) / 10,000
- `autosave_c` = (Auto-Save enrollment % - 20) / 10
- `log(1 + bonus)` gives diminishing returns (1 is added because the bonus rate contains zeros)
- Inference uses Newey-West standard errors, because heteroskedasticity and autocorrelation remain in the errors

## Repository structure

```
.
├── Digital_Savings_Deposit_Inflows_Study.ipynb   # full analysis
├── fintech_digital_savings_diagnostics.csv       # simulated dataset
├── images/
│   └── linkedin_infographic.png
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
jupyter notebook Digital_Savings_Deposit_Inflows_Study.ipynb
```

## Limitations

- The data is simulated, so estimates describe the method and not any actual product.
- The bonus rate is observed only between 0 and 4 percentage points; nothing can be said about higher rates.
- Heteroskedasticity and autocorrelation remain in the errors; inference relies on robust standard errors.
- No cost or profit data is available, so conclusions concern inflows, not profitability.

## Tools

Python, pandas, NumPy, statsmodels, matplotlib, seaborn.

## Acknowledgements

Thanks to Sir Qamar Abbas for guidance on this assignment. An AI assistant (Claude) was used for help with code and write-up; the analysis was reviewed by the author.

## Author

Muhammad Umar | [LinkedIn profile link](https://www.linkedin.com/in/umarrr30/)
