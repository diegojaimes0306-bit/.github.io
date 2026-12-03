[← Back to Home](./index.md)

### Airline Network Operations & On-Time Performance (OTP) Lifecycle
**Tools:** Python (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`)

<style>
  .kpi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    gap: 16px;
    margin: 24px 0 32px 0;
  }
  .kpi-card {
    background: #f8fafc;
    border-top: 4px solid #F2AE41;
    border-radius: 6px;
    padding: 18px 14px;
    text-align: center;
    box-shadow: 0 2px 6px rgba(0,0,0,0.05);
  }
  .kpi-number {
    font-size: 1.65rem;
    font-weight: 700;
    color: #2F65A6;
    display: block;
    line-height: 1.2;
  }
  .kpi-label {
    font-size: 0.82rem;
    color: #475569;
    margin-top: 6px;
    display: block;
  }
  .pillars-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
    gap: 18px;
    margin: 20px 0 32px 0;
  }
  .pillar-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-left: 4px solid #2F65A6;
    border-radius: 6px;
    padding: 18px;
  }
  .pillar-card h3 {
    margin-top: 0;
    margin-bottom: 8px;
    font-size: 1.05rem;
    color: #2F65A6;
  }
  .pillar-card p {
    font-size: 0.9rem;
    color: #334155;
    margin-bottom: 0;
    line-height: 1.5;
  }
  .project-card {
    background: #ffffff;
    border: 1px solid #e2e8f0;
    border-radius: 8px;
    padding: 22px;
    margin-bottom: 20px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.04);
  }
  .project-card h3 {
    margin-top: 0;
    color: #2F65A6;
  }
  .project-img {
    width: 100%;
    max-height: 280px;
    object-fit: cover;
    border-radius: 6px;
    border: 1px solid #e2e8f0;
    margin: 12px 0;
  }
  .tag {
    display: inline-block;
    background: #eff6ff;
    color: #2F65A6;
    font-size: 0.78rem;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 12px;
    margin-right: 6px;
    margin-top: 6px;
  }
  .btn-portfolio {
    display: inline-block;
    background: #2F65A6;
    color: #ffffff !important;
    padding: 8px 16px;
    border-radius: 5px;
    text-decoration: none;
    font-size: 0.85rem;
    font-weight: 600;
    margin-top: 14px;
    margin-right: 8px;
  }
  .btn-portfolio:hover {
    background: #1e467a;
    text-decoration: none;
  }
  .cta-box {
    background: #f8fafc;
    border-left: 4px solid #F2AE41;
    padding: 20px;
    border-radius: 6px;
    margin-top: 24px;
  }
</style>

<div class="kpi-grid">
  <div class="kpi-card">
    <span class="kpi-number">12,003</span>
    <span class="kpi-label">Operated Flights</span>
  </div>
  <div class="kpi-card">
    <span class="kpi-number">98.62%</span>
    <span class="kpi-label">Completion Factor</span>
  </div>
  <div class="kpi-card">
    <span class="kpi-number">74.86%</span>
    <span class="kpi-label">OTP D15</span>
  </div>
  <div class="kpi-card">
    <span class="kpi-number">80.63%</span>
    <span class="kpi-label">Avg Load Factor</span>
  </div>
</div>

---

The following project is an exploratory and statistical audit of **12,171 scheduled flights** (`12,003` operated) across **14 months of network** ramp-up and peak-season operations. Using Python, we prepared the LCC airline dataset for operational analysis through some transformations to create the final Data Frame for the analysis. 

---

### Key takeaway from Descriptive Statistics

| Statistic | Blockoffdiff (min) | Passengers (Pax) | Load Factor (%) |
| :--- | :---: | :---: | :---: |
| **Mean** | 19.05 | 145.14 | 80.63% |
| **Median** | 0.00 | 154.00 | 85.56% |
| **Std Dev ($S$)** | 65.56 | 30.16 | 16.76% |
| **Q25 (25th)** | -4.00 | 138.00 | 76.67% |
| **Q75 (75th)** | 16.00 | 164.00 | 91.11% |
| **IQR** | 20.00 | 26.00 | 14.44% |
| **CV (%)** | 344.13% | 20.78% | 20.78% |
| **Min** | -245.00 | 0.00 | 0.00% |
| **Max** | 1,568.00 | 180.00 | 100.00% |

---

* **Departure Delays (Blockoffdiff):** While the median delay is 0.00 minutes and the middle 50% of operations fall within a tight 20-minute IQR (-4 to 16 minutes), **the mean is pulled up to 19.05 minutes.** Couple with an extreme CV of 344,13% (and a max delay of 1,568 minutes), this confirms a heavily right-skewed distribution driven by severe operational outliers.

<img src="assets/images/Histogram Blockoffdiff.png" alt="Histogram Blockoffdiff Chart" class="project-img">

* **Passenger Load (PAX):** Load factors are relatively stable (CV of 20.78%), with the middle 50% of flights carrying between 138 and 164 passengers against a fleet capacity of 180. However, low load and zero-passenger positioning flights pull the mean (145.14) below the median (154.14), resulting in a moderately left-skewed distribution.

<img src="assets/images/Histogram PAX.png" alt="Histogram Blockoffdiff Chart" class="project-img">

* **Departure Delay and Passenger Distribution by Station:** In this section, we examine operational performance across each station in the airline’s network. To ensure statistical relevance, the analysis only includes stations with more than 30 operated flights, narrowing the scope to 10 core airports.
As the airline’s primary hub, BOG and MDE record an OTP D15 of 74.8% and 79.7% respectively. Their main delays sit at approximately 20 and 14 minutes, indicating operational bottlenecks at both hubs that must be addressed to improve overall network punctuality. The figure below compares OTP D15 and passenger distribution across these 10 major stations.

<img src="assets/images/DLY_Dist and PAX by departure station.png" alt="DLY_Dist and PAX by departure station" class="project-img">

---

### What the data shows:

* **Growth vs. punctuality trade-off:** Monthly passenger volume scaled from under 4,000 in early ramp-up to over 225,000 at peak. Nevertheless, during the months when flights and passengers were at their highest, the airline struggled to maintain operational efficiency, causing OTP D15 punctuality to drop during high-utilization holiday windows.

<img src="assets/images/Total PAX Carried per Day of Operation.png" alt="Total PAX Carried per Day of Operation" class="project-img">

<img src="assets/images/On Time Performance (D15).png" alt="On Time Performance (D15).png" class="project-img">

* **-	Load Factor per day behavior:** The figure below shows that during the first months of the airline’s operation; the load factor was highly variable. As the airline established its market footprint in the country and completed its fleet; flights frequently took off with empty seats until July 2022 when occupancy stabilized between 80 to 90%. Load factor eventually peaked in the first months of 2023 where it surpassed 90% occupancy.

<img src="assets/images/Load Factor per Day of Operation.png" alt="Load Factor per Day of Operation" class="project-img">

---

This concludes the **descriptive statistical audit**, culminating in a structured DataFrame prepared for the next phase: feature scaling of numerical variables and building a modeling-ready dataset for machine learning.

---
👉 **[View Part 1 Jupyter Notebook (`01_airline-otp-analytics.ipynb`)](https://github.com/diegojaimes0306-bit/python-projects/blob/main/01_airline-otp-analytics.ipynb)**
