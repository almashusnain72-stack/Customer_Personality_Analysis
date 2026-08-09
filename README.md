# Customer Personality Analysis & Marketing Recommendations

**Module 8: Business Insights and Marketing Recommendations**  
**Author:** Almas Hasnain  
**Dataset:** Customer Personality Analysis (`marketing_campaign.csv` - 2,240 Customer Records)  
**Environment:** Python 3.13 | Pandas | Seaborn | Matplotlib  

---

##  Project Overview
This repository contains the end-to-end business insights, strategy framework, and automated visualization pipeline for **Module 8: Business Insights and Marketing Recommendations**. Using machine learning segmentation logic on 2,240 customer records, the customer base was categorized into four distinct strategic personas to optimize customer acquisition, retention, lifetime value (LTV), and marketing campaign performance.

---

##  Customer Segmentation Summary

| Cluster ID | Business Segment Name | Customer Count | Base Share (%) | Strategic Priority |
| :---: | :--- | :---: | :---: | :--- |
| **0** | Premium Loyal Customers | 551 | 24.6% | High-value retention & VIP perks |
| **1** | Budget Buyers | 290 | 12.9% | Average order value (AOV) expansion |
| **2** | At-Risk Customers | 332 | 14.8% | Win-back campaigns & churn prevention |
| **3** | New & Emerging Buyers | 1,067 | 47.6% | Onboarding & second-purchase conversion |
| **Total** | **All Segments** | **2,240** | **100.0%** | **Data-Driven Strategy Deployment** |

---

##  Strategic Marketing Recommendations

### 1. Premium Loyal Customers (24.6%)
* **Profile:** High income, high total spend, low recency, high responsiveness to premium products.
* **Strategy:** Eliminate standard discount offers. Provide VIP exclusivity, early product access, and priority support.

### 2. Budget Buyers (12.9%)
* **Profile:** Highly price-sensitive, frequent deal users, moderate order frequency.
* **Strategy:** Deploy spend-threshold vouchers (e.g., *"Spend $60 to save $10"*) and bundle deals to increase average basket size.

### 3. At-Risk Customers (14.8%)
* **Profile:** Historically moderate-to-high spenders who are currently inactive (Recency > 75 days).
* **Strategy:** Trigger an automated 30-day win-back campaign with time-sensitive discount codes to minimize churn.

### 4. New & Emerging Buyers (47.6%)
* **Profile:** Largest cohort, newly onboarded customers with high growth potential.
* **Strategy:** Execute a 4-week automated onboarding sequence encouraging a second purchase within 30 days.

---

## 📁 Repository Structure

```text
Customer_Personality_Analysis/
│
├── 📂 data/
│   └── marketing_campaign.csv                   # Primary dataset (2,240 records)
│
├── 📂 notebooks/
│   └── Module8_Business_Insights.ipynb.py        # Complete Python automation script
│
├── 📂 reports/
│   └── 📂 dashboard_screenshots/
│       └── business_dashboard.png               # High-resolution executive dashboard
│
└── README.md                                     # Project documentation
