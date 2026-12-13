# 📈 Week 7: Statistical Business Analysis

> *Developers Arena Python Internship — Introduction to Statistics for Data Science*

## Project Overview
An end-to-end statistical analytics project investigating `business_data.csv` (100 retail transactions merged with matched customer retention attributes and campaign marketing spend). The notebook walks through a 7-day statistical curriculum—descriptive metrics, distribution and normality testing, Pearson/Spearman correlation and covariance, multi-method hypothesis testing, 95%/99% confidence intervals, simple and multiple OLS regression, and automated executive reporting.

---

## Setup Instructions
1. **Navigate to the project directory:**
   ```bash
   cd statistical-business-analysis
   ```
2. **Install required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
3. **Execute or open the notebook (`statistical_analysis.ipynb`):**
   ```bash
   python -m nbconvert --to notebook --execute --inplace statistical_analysis.ipynb
   ```
   *(Or open `statistical_analysis.ipynb` directly in JupyterLab / VS Code and click **Run All**.)*

---

## Code Structure
```text
statistical-business-analysis/
├── statistical_analysis.ipynb                    # Executed 7-day statistical analysis notebook
├── business_data.csv                             # Unified dataset (100 orders x 17 features)
├── statistical_report.pdf                        # 5-page executive PDF report with embedded diagnostics
├── hypothesis_tests_results.txt                  # Formatted hypothesis test & CI results summary
├── requirements.txt                              # pandas, numpy, matplotlib, seaborn, scipy, nbconvert
├── screenshots/                                  # Exported statistical diagnostic visuals
│   ├── 01_distribution_normality.png             # Day 2: Histograms + KDE & normal Q-Q plots
│   ├── 02_correlation_heatmap.png                # Day 3: Masked Pearson correlation matrix
│   ├── 03_hypothesis_tests_comparison.png        # Day 4: Group comparisons with annotated p-values
│   └── 04_regression_and_ci.png                  # Days 5–6: OLS fit + 95% CI regional error bars
└── README.md                                     # Project documentation & methodology guide
```

---

## Visual Documentation & Statistical Results Interpretation

### 1. Distribution & Normality Diagnostics (Day 2)
![Distribution and Normality Diagnostics](screenshots/01_distribution_normality.png)
- **Interpretation:** Shapiro-Wilk tests reject strict normality for `Total_Sales` (`W = 0.8989, p = 1.26e-06`), `Marketing_Spend` (`W = 0.9469, p = 5.18e-04`), `Price` (`W = 0.9475, p = 5.71e-04`), and `Tenure` (`W = 0.9594, p = 3.67e-03`) due to positive skew in high-value VIP orders. This motivates pairing **Welch's unequal-variance t-tests** with non-parametric **Mann-Whitney U** cross-checks, while `n = 100` supports Central Limit Theorem confidence intervals.

### 2. Correlation & Covariance Analysis (Day 3)
![Business Metrics Pearson Correlation Heatmap](screenshots/02_correlation_heatmap.png)
- **Interpretation:** `Marketing_Spend` shows a strong positive linear correlation with `Total_Sales` (`r = 0.8156, p = 5.14e-25`), followed by `Quantity` (`r = 0.688`) and `Price` (`r = 0.646`). Customer `Tenure` correlates negatively with `Churn` (`r = -0.51`), confirming longer-tenured accounts churn substantially less.

### 3. Hypothesis Testing Suite (Day 4, α = 0.05)
![Hypothesis Testing Visual Group Comparisons](screenshots/03_hypothesis_tests_comparison.png)

| Hypothesis Test | Method | Statistic | p-value | Decision (α = 0.05) |
|---|---|---|---|---|
| High vs. Low Marketing Spend → Sales | Welch's t-test | `t = 7.073` | `1.01e-09` | ✓ Significant |
| North vs. West Region Sales | Welch's t-test | `t = 2.379` | `0.0211` | ✓ Significant |
| Churned vs. Retained Order Spend | Welch's t-test | `t = -4.578` | `1.28e-04` | ✓ Significant |
| Churned vs. Retained Order Spend | Mann-Whitney U | `U = 234.0` | `0.0133` | ✓ Significant |
| All 4 Regions Sales | One-Way ANOVA | `F = 2.164` | `0.0972` | ✗ Not Significant |
| All 5 Products Sales | One-Way ANOVA | `F = 2.051` | `0.0934` | ✗ Not Significant |
| Contract Type vs. Churn (n = 100 buyers) | Chi-Square | `χ² = 4.074` | `0.1304` | ✗ Not Significant |

### 4. Confidence Intervals & OLS Regression (Days 5–6)
![OLS Regression and 95% Confidence Intervals](screenshots/04_regression_and_ci.png)
- **95% Confidence Intervals:**
  - **Average Order Sales:** `₹123,650.48 ± ₹19,874.13` (`[₹103,776.35, ₹143,524.61]`)
  - **Average Marketing Spend:** `₹14,025.76 ± ₹1,588.44` (`[₹12,437.32, ₹15,614.20]`)
- **Regression Modeling:**
  - **Simple OLS (`Total_Sales ~ Marketing_Spend`):** `R² = 0.6651`, slope = `10.20x` marginal revenue return per ₹1 spent (`p = 5.14e-25`).
  - **Multiple OLS (`Marketing_Spend + Quantity + Price + Tenure`):** `R² = 0.9086` (`Adjusted R² = 0.9047`), confirming joint explanatory power across campaign spend and order fundamentals.

---

## Technical Details
- **Dataset Construction (`business_data.csv`):** Unifies the 100 retail transactions from `sales_data.csv` with matched customer profiles (`CUST001`–`CUST100` → `C00001`–`C00100`) from `customer_data.csv` (`Tenure`, `MonthlyCharges`, `TotalCharges`, `Contract`, `PaymentMethod`, `PaperlessBilling`, `SeniorCitizen`, `Churn`) and deterministic seeded campaign attribution (`Marketing_Spend`, `Marketing_Channel`).
- **Statistical Engine:** Built with `scipy.stats` (`shapiro`, `normaltest`, `probplot`, `pearsonr`, `ttest_ind`, `mannwhitneyu`, `f_oneway`, `chi2_contingency`, `linregress`, `t.ppf`, `sem`) and `numpy.linalg.lstsq` for multiple regression.
- **Automated Reporting:** Exports both a structured text log (`hypothesis_tests_results.txt`) and a 5-page executive PDF report (`statistical_report.pdf`) via `matplotlib.backends.backend_pdf.PdfPages`.

---

## Testing Evidence
The final validation cell in [statistical_analysis.ipynb](statistical_analysis.ipynb) executes automated assertions verifying:
- Exact dataset row count (`len(df) == 100`) and zero missing values.
- At least 5 formal hypothesis tests executed (`len(hyp_df) >= 5`).
- Regression model monotonicity (`0.5 < r2_simple < 1.0` and `r2_multi > r2_simple`).
- Non-empty generation of `hypothesis_tests_results.txt`, `statistical_report.pdf`, and all 4 visual diagnostic PNGs in `screenshots/`.
