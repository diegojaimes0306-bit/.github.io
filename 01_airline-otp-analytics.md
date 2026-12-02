[← Back to Home](./index.md)

## Airline Network Operations & On-Time Performance (OTP) Lifecycle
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

The following project is an exploratory and statistical audit of **12,171 scheduled flights** (`12,003` operated) across **14 months of network** ramp-up and peak-season operations. Using IATA punctuality standards (D0 and D15), this study separates routine turnaround variance from severe irregular operations (IROPS >60 min) and benchmarks departure performance across major stations, as shown in the visualization below.

<img src="assets/images/otp_lifecycle_and_stations.png" alt="Monthly flight volume & OTP (D15) Chart" class="project-img">

---

### What the data shows
* **High completion, concentrated tail risk:** While completion factor reached **98.62%** and median departure delay sat at **0.0 minutes**, severe IROPS outliers pulled mean delay to **19.05 minutes** (CV: 344.13%).

<img src="assets/images/Histogram Blockoffdiff.png" alt="Histogram Blockoffdiff Chart" class="project-img">

* **Dispersion & Outlier Diagnostics:** Paired histograms, boxplots, and non-parametric metrics (`Median: 0.00 min`, `IQR: 20.00 min`, `Std Dev: 65.56 min`) to separate normal turnaround performance from extreme irregular operations (IROPS) tails.

* **Feature Engineering & ML Preparation:** Discretized departure and arrival timestamps into 60-minute hub congestion waves, audited station-level divergence across primary hubs, and exported a cleaned, structured dataset (`df_ml`) ready for statistical modeling and machine learning.

👉 **[View Part 1 Jupyter Notebook (`01_airline-otp-analytics.ipynb`)](https://github.com/diegojaimes0306-bit/python-projects/blob/main/01_airline-otp-analytics.ipynb)**
