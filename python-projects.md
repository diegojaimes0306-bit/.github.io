[← Back to Home](/)

# Python Data Analytics & Data Science Projects

## Airline Network Operations & On-Time Performance (OTP) Lifecycle
**Tools:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`) | **Domain:** Aviation Operations & Hub Management

An end-to-end operational analytics case study evaluating **12,171 scheduled flights** (`12,003` operated) across **14 airports** and **51 routes** during a low-cost carrier's first 14 months of commercial expansion (`Jan 2022 – Feb 2023`).

---

### Part 1: Descriptive Statistics, EDA & ML Dataset Preparation (Completed)
* **Operational Benchmarking:** Evaluated network reliability (**98.62% Completion Factor**), commercial capacity (**80.63% average Load Factor**, **85.56% median**), and global IATA punctuality standards (**50.04% D0** strict on-time; **74.86% D15** industry standard).
* **Dispersion & Outlier Diagnostics:** Paired histograms, boxplots, and non-parametric metrics (`Median: 0.00 min`, `IQR: 20.00 min`, `Std Dev: 65.56 min`) to separate normal turnaround performance from extreme irregular operations (IROPS) tails.
* **Feature Engineering & ML Preparation:** Discretized departure and arrival timestamps into 60-minute hub congestion waves, audited station-level divergence across primary hubs, and exported a cleaned, structured dataset (`df_ml`) ready for statistical modeling and machine learning.

👉 **[View Part 1 Jupyter Notebook (`01_airline-otp-analytics.ipynb`)](https://github.com/diegojaimes0306-bit/diegojaimes0306-bit.github.io/blob/main/01_airline-otp-analytics.ipynb)**

---

### Project Roadmap (Next Phases)
* **Part 2 — Probability & Inferential Statistics *(In Progress)*:** Hypothesis testing across primary hubs and peak holiday waves, confidence intervals for turnaround delays, and probability modeling of D15 delay risk.
* **Part 3 — Feature Scaling, Covariance & Machine Learning *(Planned)*:** Standardizing the `df_ml` feature matrix, analyzing variable covariance, and training baseline classification models to predict departure delays.
* **Part 4 — Executive BI Dashboard *(Planned)*:** Interactive Tableau dashboard for station-level OTP monitoring and hourly wave congestion.
