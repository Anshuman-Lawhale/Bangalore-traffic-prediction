# Bangalore Traffic Prediction

Statistical and predictive modeling of urban traffic conditions in Bangalore, India. The project explores traffic patterns, tests hypotheses about when and where congestion happens, and builds models to predict travel delay and classify traffic levels (Low / Medium / High).

## Data

- **Source:** [Bangalore's Traffic Pulse](https://www.kaggle.com/datasets/preethamgouda/banglore-city-traffic-dataset) by Preetham Gouda (Kaggle, CC0 public domain)
- **Size:** 10,000+ daily observations across Bangalore areas and roads
- **Variables:** traffic volume, average speed, travel time index, congestion level, road capacity utilization, incident reports, public transport usage, signal compliance, parking usage, pedestrian/cyclist count, roadwork and weather
- Data was split into training and test sets; all models were fitted on training data and evaluated on held-out test data.

## Approach

**1. Exploratory data analysis**
- Distributions, skewness and IQR outlier detection
- Correlation analysis: traffic volume is strongly correlated with congestion level (r = 0.84) and travel time index (r = 0.70)
- Koramangala and Indiranagar stand out as traffic hotspots

**2. Inferential statistics**

| Test | Question | Result |
|---|---|---|
| 95% confidence interval | Average speed on Bangalore roads | 39.4 km/h (39.15–39.65) |
| Two-sample t-test | Do weekday and weekend speeds differ? | No (p = 0.98) |
| One-way ANOVA | Does traffic volume differ across areas? | Yes (F = 330.8, p < 0.001) |
| Chi-square test | Is roadwork related to weather? | No (p = 0.51) |
| F-test of variances | Is speed more variable on weekdays? | No (F = 1.05) |

**3. Regression: predicting travel delay**
- Started from full models and used backward elimination to remove insignificant predictors
- Checked assumptions with Q-Q plots, residual-vs-fitted plots, VIF and condition numbers
- Compared untransformed, log, Box-Cox and square-root transformations

| Model | R² | Notes |
|---|---|---|
| Traffic Volume | 0.718 | Good fit, but non-normal residuals, heteroscedasticity and high multicollinearity (condition number 3180) |
| Box-Cox Traffic Volume | 0.811 | Highest R², but the same assumption violations |
| **√ Travel Time Index (final)** | **0.640** | Lowest AIC, VIF ≈ 1.13, much better residual behavior |

The final model was chosen for **validity over raw R²**: it shows that traffic volume and incident reports are the main drivers of travel delay.

**4. Classification: traffic level (Low / Medium / High)**

| Model | Test accuracy | Behavior |
|---|---|---|
| **Logistic regression (final)** | **82.2%** | Near-perfect recall for High traffic; interpretable |
| Random Forest | 82.0% | Best recall for the Medium class |
| LDA | 80.5% | Medium class almost entirely absorbed into Low/High |
| QDA | 80.7% | Slight improvement over LDA |

Traffic volume accounted for over 70% of feature importance in the Random Forest model.

## Key findings

- Bangalore's congestion is **consistent across the week** (no weekday/weekend difference) but **varies strongly by area**.
- **A higher R² doesn't mean a better model.** The highest-scoring regression models violated core assumptions, so a simpler, statistically valid model was preferred.
- **Medium traffic is the hardest class to predict** for every model, because it overlaps with both Low and High and is under-represented in the data.

## Limitations and next steps

- No hour-of-day or seasonal features, so daily and weekly cycles couldn't be modeled
- Class imbalance limits recall for Medium traffic; resampling or class weights could help
- Traffic is nonlinear, so gradient boosting or spatiotemporal models are natural next steps

## Team

Course project for STA 301 Foundations of Statistics for Data Science, American University of Sharjah (Fall 2025).
Team: Abdulrahman Ebeid, Aaditya Narayan Agarwal, Anshuman Lawhale.

My contributions: model building (regression and classification), model validation, and the discussion and conclusions (Sections 3–5 of the report).
