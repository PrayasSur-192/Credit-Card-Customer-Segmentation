# 💳 Credit Card Customer Segmentation

> **Unsupervised machine learning project** | K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-orange?logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📋 Table of Contents
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Cluster Profiles](#cluster-profiles)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)

---

## Business Problem

A credit card company wants to better understand its customer base and apply **targeted business strategies** to different types of customers — rather than treating all 10,000+ clients the same way.

**Goal:** Segment customers into meaningful groups using unsupervised machine learning, and provide actionable insights for each segment.

| | |
|---|---|
| **Problem type** | Unsupervised learning — Clustering |
| **Algorithm** | K-Means |
| **Output** | A cluster label for every customer + business profile per cluster |

---

## Dataset

`customer_segmentation.csv` — 10,127 credit card customers with demographic and behavioural features.

| Column | Type | Description |
|---|---|---|
| `customer_id` | int | Unique customer identifier |
| `age` | int | Customer age |
| `gender` | string | M / F |
| `dependent_count` | int | Number of dependents |
| `education_level` | string | Uneducated → Doctorate |
| `marital_status` | string | Single / Married / Divorced / Unknown |
| `estimated_income` | int | Estimated annual income |
| `months_on_book` | int | Months as a customer |
| `total_relationship_count` | int | Number of products held |
| `months_inactive_12_mon` | int | Months inactive in last 12 months |
| `credit_limit` | float | Credit card limit |
| `total_trans_amount` | int | Total transaction amount |
| `total_trans_count` | int | Total number of transactions |
| `avg_utilization_ratio` | float | Average credit utilisation ratio |

**No missing values** in this dataset.

---

## Methodology

```
Raw Data → EDA → Feature Engineering → Scaling → Elbow Method → K-Means → Cluster Analysis
```

1. **EDA** — correlation heatmap, distribution analysis, categorical breakdowns
2. **Feature Engineering:**
   - `gender` → binary encoded (M=1, F=0)
   - `education_level` → ordinal encoded (Uneducated=0 → Doctorate=5)
   - `marital_status` → one-hot encoded (no ordinal relationship)
3. **Scaling** — StandardScaler applied before clustering (K-Means is distance-based)
4. **Choosing K** — elbow curve on inertia for K=1 to 10 → selected **K=6**
5. **Cluster Analysis** — mean values per cluster, scatter plots for correlated features, categorical distributions

---

## Cluster Profiles

| Cluster | Size | Key Characteristics | Business Insight |
|---|---|---|---|
| **1** | Medium | Mostly men; high credit limit; high transactions; low utilisation | High spenders — could be incentivised to spend even more |
| **2** | Largest | Mostly women; married; low income; low limit; high utilisation | Budget-constrained — careful with additional credit offers |
| **3** | Smallest | Mixed gender; low limit; high utilisation; unknown marital status | High-risk segment — monitor closely |
| **4** | Medium | Mostly men; single/married; high income; high limit; rarely uses card | Dormant high-earners — target with activation campaigns |
| **5** | Medium | Mostly married; older; long-time customers; low limit; high utilisation | Loyal older customers — reward with limit increases |
| **6** | Medium | Mostly women; 100% single; low income; low limit; high utilisation | Single low-income segment — small limit increase could drive loyalty |

---

## Key Findings

- **Cluster 4** (high income, high limit, low usage) represents a major missed revenue opportunity — activation campaigns could significantly increase card spend
- **Credit limit and income** are strongly positively correlated; **utilisation ratio and credit limit** are strongly negatively correlated
- **Category features** (marital status, gender) meaningfully separate clusters — demographic data adds value beyond spending behaviour alone
- The elbow curve showed diminishing returns beyond **6 clusters**, balancing granularity with interpretability

---

## Repository Structure

```
credit-card-segmentation/
│
├── Mission745Solutions.ipynb    # Full analysis notebook
├── customer_segmentation.csv    # Source dataset
└── README.md
```

---

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Clone and launch
```bash
git clone https://github.com/<your-username>/credit-card-segmentation.git
cd credit-card-segmentation
jupyter notebook Mission745Solutions.ipynb
```

Run cells top to bottom to reproduce all visualisations and cluster results.