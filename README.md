# 📦 Supply Chain Delivery Performance & Predictive Risk Analysis

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.3-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green.svg">
  <img alt="Status" src="https://img.shields.io/badge/Status-Complete-brightgreen">
</p>

> End-to-end analysis of **172,765 e-commerce orders** (Jan 2015 – Jan 2018) to diagnose why **54.71% of deliveries run late**, quantify the **$2.1M in profit that puts at risk**, and deploy a **Random Forest model (74% accuracy)** that flags at-risk orders before they ship.

📄 **[Read the full report](reports/Supply_Chain_Delivery_Performance_Report.pdf)** · 📓 **[Open the analysis notebook](notebooks/Supply_Chain_Delivery_Performance_Analytics.ipynb)**

---

## Table of Contents
- [Introduction](#-introduction)
- [Business Problem](#-business-problem)
- [Objectives](#-objectives)
- [Dataset](#-dataset)
- [Tools & Technologies](#️-tools--technologies)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis](#-exploratory-data-analysis)
- [Key Performance Indicators](#-key-performance-indicators)
- [Feature Engineering](#-feature-engineering)
- [Machine Learning](#-machine-learning)
- [Business Insights](#-business-insights)
- [Recommendations](#-recommendations)
- [Project Structure](#-project-structure)
- [Installation](#️-installation)
- [Usage](#-usage)
- [Screenshots](#️-screenshots)
- [Results](#-results)
- [Future Work](#-future-work)
- [Author](#-author)
- [License](#-license)
- [Contact](#-contact)

---

## 👋 Introduction

This repository walks through a full delivery-performance analysis for a global e-commerce retailer — from raw order data to a deployable predictive model — and ends with a prioritized set of operational recommendations. It was built as a hands-on portfolio project to apply Python, SQL-style data manipulation, and machine learning to a realistic business problem end to end.

## 🧩 Business Problem

The retailer sells sporting goods, fitness equipment, outdoor gear, footwear, and apparel across multiple international regions, managing order fulfillment end-to-end — from checkout through final delivery.

Actual shipping times routinely miss their scheduled delivery windows. Every missed window erodes customer trust, compresses order-level profitability, and prevents the business from making a reliable delivery promise at the point of purchase — a problem that compounds at scale across more than 170,000 annual orders.

## 🎯 Objectives

- Establish a delivery-performance baseline across region, shipping mode, time, and customer segment
- Quantify how much profit is exposed to delay-related risk
- Isolate the operational levers driving late deliveries — and distinguish systemic issues from localized ones
- Build and validate a predictive model that flags high-risk orders **before** they ship
- Translate findings into a prioritized, actionable roadmap for the operations team

## 📊 Dataset

[**DataCo Smart Supply Chain for Big Data Analysis**](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) (Kaggle) — 180,519 order-line records across ~53 columns covering customers, products, shipping, and order financials.

After cleaning (dropping redundant/PII/near-empty columns and removing canceled orders), the working dataset is **172,765 rows × 20 columns**. Full column-by-column reference: [`data/data_dictionary.md`](data/data_dictionary.md). *(The raw CSV isn't committed here — download it from Kaggle and place it in `data/`; see [`data/README.md`](data/README.md).)*

## 🛠️ Tools & Technologies

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `scikit-learn` · `imbalanced-learn (SMOTE)` · `Jupyter`

## 🔄 Project Workflow

```
Raw CSV → Cleaning & type conversion → Feature engineering (Delay, Is_Delayed, time features)
        → EDA & KPI baseline → Bottleneck detection → Regional root-cause deep dive
        → Time-based pattern analysis → Predictive model (Random Forest + SMOTE)
        → Confusion matrix & feature importance → Business recommendations
```

## 🔍 Exploratory Data Analysis

- **Cleaning:** dropped 33 columns that were PII, redundant, or near-fully missing; removed canceled orders as out-of-scope for delivery-timing analysis; converted order/shipping dates to proper datetimes.
- **Profitability:** 80.7% of orders are profitable, 18.7% are loss-making, 0.6% break even. Mean profit per order holds essentially flat (~$20–$23) regardless of how late an order is — so the profitability problem is a **volume** problem, not a per-order economics problem.

<img src="images/profitability_distribution.png" width="380"> <img src="images/delay_distribution_and_profit.png" width="460">

**Bottleneck detection** across six operational dimensions found that **shipping mode is the dominant lever** — First Class has a 100% delay rate and Second Class 79.8%, both in direct contradiction of what those tiers promise, while Standard Class runs at 39.8%. Region, segment, payment type, and department all cluster tightly (53–59%), which rules out a localized failure and confirms this is a company-wide, systemic issue.

<img src="images/bottleneck_detection_by_category.png" width="820">

A regional deep-dive on Central Africa (the highest-delay region at 58.7%) confirms the same two mechanisms — shipping mode and payment-processing friction — drive delay there too, just at slightly elevated intensity.

<img src="images/root_cause_central_africa.png" width="560">

## 📌 Key Performance Indicators

| KPI | Value |
|---|---|
| Total Orders | 172,765 |
| Late Deliveries | 94,523 |
| Late Delivery % | **54.71%** |
| On-Time Delivery % | 45.29% |
| Total Profit (profitable orders) | $7.5M |
| Profit at Risk (delayed orders) | **$2.1M** |
| 90th Percentile Delay | 3 days |
| Average Order Profit | $22.03 |

## 🧪 Feature Engineering

| Feature | Definition |
|---|---|
| `Order Processing Time` | shipping date − order date (days) |
| `Delay` | processing time − scheduled shipment days (positive = later than promised) |
| `Is_Delayed` | `Delay > 0` |
| `order_month`, `order_day`, `order_hour` | extracted from order timestamp — feed both the time-pattern EDA and the ML model |
| `Profitability Flag` | Profit / Loss / Break-even, from the sign of order profit |

<img src="images/time_based_delay_patterns.png" width="820">

Delay rate stays fairly stable across month, day, and hour (52–57%), with the sharpest peak around hour 20 — likely reflecting an end-of-day processing cutoff — and August/September/December running hottest seasonally.

## 🤖 Machine Learning

A Random Forest classifier predicts `Late_delivery_risk` using only information available at order time (actual shipping duration is deliberately excluded to avoid leaking the target). Categorical features are frequency-encoded; the train/test split is stratified; **SMOTE oversampling is applied to the training set only**, keeping the test set an untouched, realistic sample.

| Metric | Class 0 (On-time) | Class 1 (Late) | Weighted Avg |
|---|---|---|---|
| Precision | 0.68 | 0.79 | 0.74 |
| Recall | 0.73 | 0.75 | 0.74 |
| F1-score | 0.70 | 0.77 | 0.74 |
| **Accuracy** | | | **0.74** |

**74% accuracy, 79% precision on the late class** — strong enough to trigger targeted interventions (proactive customer communication, priority handling) without excessive false alarms.

### Confusion Matrix & Feature Importance

<img src="images/confusion_matrix.png" width="330"> <img src="images/feature_importance.png" width="440">

False negatives (missed late orders, 5,023) outnumber false positives (false alarms, 4,036) — since a missed late order gets no proactive customer communication while a false alarm only costs one unnecessary intervention, that's a reasonable place to trade a little precision for recall once this moves toward production.

The importance ranking is worth reading carefully rather than at face value: `order_hour`, scheduled shipment days, and `order_region` outrank `shipping_mode` here, but Gini-based importance is known to favor higher-cardinality features (order_hour has 24 distinct values) over low-cardinality ones (frequency-encoded shipping mode has four) — even when the latter has the larger real-world effect. Section 5's direct delay-rate breakdown, where shipping mode spans a 60-point range against a handful of points for everything else, remains the more interpretable evidence for where the real lever is. A permutation-importance or SHAP pass (Future Work) would make the two views directly comparable.

## 💡 Business Insights

1. **Shipping-mode assignment, not geography, is the #1 driver of delay** — a single fixable process issue rather than a diffuse operational problem.
2. **The delay problem is a volume problem, not a pricing problem** — per-order profit doesn't erode with longer delays, so throughput fixes outrank discount/pricing levers.
3. **Payment-processing friction (PAYMENT_REVIEW, PENDING_PAYMENT) is a clear secondary bottleneck**, especially pronounced in Central Africa.
4. **Seasonality is real but modest and plannable** — August, September, and December run ~1.5 points hotter than baseline.
5. **The model is deployable today** — 74% accuracy on features available at order time is enough for a first-generation, production alert system.

## ✅ Recommendations

| Priority | Recommendation |
|---|---|
| 🔴 CRITICAL | Audit First- & Second-Class carrier SLAs immediately; consider suspending or repricing First Class until resolved |
| 🟠 HIGH | Deploy the Random Forest model into the order-management system as a live at-risk alert |
| 🟠 HIGH | Add automated escalation for payment reviews stalled beyond 2 hours |
| 🟡 MEDIUM | Build seasonal surge capacity plans for Aug/Sep/Dec |
| 🟡 MEDIUM | Default eligible orders to Standard Class given its far lower delay rate |
| 🟡 MEDIUM | Audit warehouse/carrier assignment for Outdoors & Golf in Central Africa |
| 🟢 LOW | Review pricing/discount policy against the 18.7% loss-making order share |
| 🟢 LOW | Retrain the model quarterly with carrier, weather, and warehouse-utilization features |

Full detail and supporting figures for each recommendation are in the [report](reports/Supply_Chain_Delivery_Performance_Report.pdf).

## 📁 Project Structure

```
Supply-Chain-Delivery-Performance-Analysis/
│
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── README.md              # dataset source & download note (CSV not committed)
│   └── data_dictionary.md     # full column-by-column reference
│
├── notebooks/
│   └── Supply_Chain_Delivery_Performance_Analytics.ipynb
│
├── reports/
│   └── Supply_Chain_Delivery_Performance_Report.pdf
│
└── images/
    ├── profitability_distribution.png
    ├── delay_distribution_and_profit.png
    ├── bottleneck_detection_by_category.png
    ├── root_cause_central_africa.png
    ├── time_based_delay_patterns.png
    ├── confusion_matrix.png
    └── feature_importance.png
```

## ⚙️ Installation

```bash
git clone https://github.com/prasannaprasad02-cmd/Supply-Chain-Delivery-Performance-Analysis.git
cd Supply-Chain-Delivery-Performance-Analysis
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## ▶️ Usage

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis) and place `DataCoSupplyChainDataset.csv` in `data/`.
2. Launch Jupyter and run the notebook top to bottom (it already ships with every output — including the confusion matrix and feature importance charts — pre-executed against the real dataset, so opening it on GitHub shows real results immediately; re-running just reproduces them):
   ```bash
   jupyter notebook notebooks/Supply_Chain_Delivery_Performance_Analytics.ipynb
   ```

## 🖼️ Screenshots

| Profitability | Bottleneck Detection |
|---|---|
| ![Profitability](images/profitability_distribution.png) | ![Bottlenecks](images/bottleneck_detection_by_category.png) |

## 📈 Results

| Priority Area | Current State | Target State |
|---|---|---|
| Late Delivery Rate | 54.71% | < 30% within 12 months |
| First Class On-Time Rate | 0% | > 80% |
| Second Class On-Time Rate | 20.2% | > 60% |
| Predictive Model Accuracy | 74% | > 82% (enhanced model) |
| Loss-Making Orders | 18.7% | < 12% |
| Profit at Risk | $2.1M | Reduce by 40% |

## 🔮 Future Work

- Cross-validation and hyperparameter tuning to put a real confidence interval around 74% accuracy
- Baseline comparison (logistic regression / dummy classifier) to quantify the Random Forest's actual lift
- Fit categorical encoders on the training fold only, inside a `Pipeline`, to close a minor train/test leakage gap
- Add carrier-level, weather, and warehouse-utilization features on quarterly retrains

## 👤 Author

**Prasanna S**
Data Analyst | Bangalore, India
[LinkedIn](https://www.linkedin.com/in/prasanna-s-39b916408/) · [GitHub](https://github.com/prasannaprasad02-cmd) · prasannaprasad02@gmail.com

## 📄 License

This project is licensed under the [MIT License](LICENSE).

## 📬 Contact

Questions or feedback? Reach out at **prasannaprasad02@gmail.com**, connect on [LinkedIn](https://www.linkedin.com/in/prasanna-s-39b916408/), or open an issue on this repository.

---

**Suggested GitHub topics:** `data-analysis` `machine-learning` `random-forest` `supply-chain` `pandas` `scikit-learn` `data-visualization` `business-intelligence` `predictive-analytics` `python` `portfolio-project`
