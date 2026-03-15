# Fraud Analytics Dashboard

An end-to-end Power BI analytics layer designed as the risk-monitoring frontend for a high-scale ledger system. 


## 🚨 The Challenge: Highly Imbalanced Data
One of the core engineering challenges in financial risk systems is severe data imbalance. This dashboard processes a dataset of **284,807 transactions**, of which only **492 (0.17%)** are fraudulent. 

Building an effective monitoring tool requires advanced filtering and DAX logic to prevent the 99.83% of legitimate data from obscuring the critical micro-anomalies of fraud attacks.

---

## 📊 Dashboard Previews & Architecture

### Page 1: Live Monitoring & Anomaly Detection
Designed for a Network Operations Center (NOC) environment, this page surfaces real-time threats and tracks the automated intervention of the backend ledger.

![Overview](DashBoard2.png)

#### Core KPIs & Engineering Justifications:
* **Capital Interception Logic ($53.11K Saved vs $7.02K Lost):** Instead of just counting rows, DAX measures simulate the backend's automated blocking mechanisms (intercepting transactions $\ge$ $100). This proves the system's actual business value by showing prevented capital loss.
* **Average System Throughput (1.65 TPS):** Monitors database load. Spikes in TPS often correlate with automated bot attacks testing stolen cards. Tracking this allows infrastructure to scale dynamically.
* **High-Value Fraud Alerts (9 Alerts):** Isolates extreme financial anomalies (>$1,000) that bypass standard rules, acting as a visual webhook for immediate database-level account locks.
* **Transaction Distribution (Scatter Plot):** Un-summarized, plot-level rendering of hundreds of thousands of transactions to visually isolate high-value crimson anomalies from the baseline cyan activity.

### Page 2: Deep Dive Analytics & Root Cause Drivers
Designed for Risk Analysts to reverse-engineer attacker behavior and adjust the backend rate-limiters and fraud models.

![Deep Dive](DashBoard1.png)

#### Key Visualizations & Analytics:
* **AI Root Cause Analysis (Decomposition Tree):** Utilizes built-in AI to drill down into the `$60.13K` of total attempted fraud. It automatically isolates peak attack windows (e.g., Hour 11 and Hour 18), allowing backend engineers to tighten automated rule sets during specific high-risk hours.
* **Fraud Behavior by Transaction Size (Histogram Bins):** Groups fraud into $50 dollar increments. The massive spike in the $0-$50 bin visualizes classic "Card Testing" behavior (attackers making $1.00 micro-transactions to verify a stolen card before draining it). 
* **Volume Distribution (Donut Chart):** Visually anchors the reality of the 99.83% vs 0.17% data imbalance.

---

## 🛠️ Technical Stack & Implementation
* **Frontend Analytics:** Power BI, DAX (Data Analysis Expressions)
* **Data Transformations:** Power Query (Custom conditional columns for risk tagging, binning for histograms)