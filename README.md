# 📊 Advanced Econometrics Project: Time Series and Panel Data Modeling in R

## 🚀 Project Overview

This project serves as a comprehensive demonstration of advanced econometric skills, focusing on the application, interpretation, and diagnostics of both **Time Series** and **Panel Data** models using **R**. The analysis addresses key academic and policy questions in macroeconomics and development.

This repository contains the full source code (`.Rmd`) and the final rendered report (`.pdf`).

## 🛠️ Key Methodologies & Skills

| Category | Models Demonstrated | Skills Highlighted |
| :--- | :--- | :--- |
| **Time Series Analysis (Part 1)** | Unit Root Tests (ADF, PP), Cointegration (Johansen), ARDL, VAR, and VECM. | Stationarity testing, model selection (AIC/BIC), short-run and long-run causality, and structural stability. |
| **Panel Data Analysis (Part 2 - Optional)**| Pooled OLS, Fixed Effects (FE), Random Effects (RE), Hausman Test. | Modeling unobserved heterogeneity, testing for model efficiency (poolability), endogeneity, and choosing the appropriate estimator. |
| **Cross-Sectional Models** | OLS Regression, Logit, and Probit models. | Binary outcome modeling, marginal effects, and publication-quality table generation (`stargazer`). |

---

## Technical & Data Details

### R Dependencies
The project relies heavily on the `urca`, `vars`, `tsDyn`, `dynlm`, `plm`, and `stargazer` R packages, demonstrating proficiency in handling complex data structures within the R ecosystem.

### Data
The data used includes various macroeconomic indicators (e.g., GDP, Investment, Population Growth) sourced primarily from the World Bank Development Indicators (WDI) and other standard economic datasets.

### Reproducibility

1.  **Clone the Repository:**
    ```bash
    git clone [Your GitHub URL]
    cd Advanced_Econometrics_Project
    ```
2.  **Open in RStudio:**
    Open the `Mahir_Advanced_Econometrics_Project.Rmd` file.
3.  **Run or Knit:**
    Execute the code chunks sequentially, or use the "Knit to PDF" function to regenerate the final project report.

---

## 🔑 Value for an Analyst Role

This project directly demonstrates the ability to:
* **Handle Complex Data:** Work with time-series and panel data, which are staples in financial and economic analysis.
* **Model Selection:** Critically choose and justify the correct model (e.g., VECM vs. ARDL, FE vs. RE) based on statistical theory (e.g., unit root/cointegration tests and the Hausman test).
* **Interpret Results:** Translate statistical output (coefficients, error correction terms, Granger causality) into clear economic conclusions.