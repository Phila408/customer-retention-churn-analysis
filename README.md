# 📊 Customer Retention & Churn Analysis Dashboard

## 🚀 Project Overview

This project analyzes customer churn in a subscription-based telecom business using Python and Power BI. The goal is to identify churn patterns, understand customer behavior, and provide actionable recommendations to improve retention and maximize customer lifetime value (CLV).

This project simulates real-world work done by data analysts in SaaS, fintech, and subscription-based companies.

---

## 🎯 Objectives

* Analyze overall churn rate and retention trends
* Identify high-risk customer segments
* Understand key drivers of churn
* Evaluate customer lifetime value (CLV)
* Provide business recommendations to reduce churn

---

## 📁 Dataset

* **Dataset Used**: Telco Customer Churn Dataset
* Contains customer demographics, subscription details, services, and churn status

---

## 🛠️ Tools & Technologies

* **Python (JupyterLab)**

  * pandas
  * numpy
  * matplotlib
  * seaborn

* **Power BI**

  * Data modeling (DAX measures)
  * Interactive dashboards
  * Data visualization

---

## 🧹 Data Preparation (Python)

### Key Steps:

* Loaded and explored dataset
* Converted `TotalCharges` to numeric
* Handled missing values
* Removed inconsistent records

### Feature Engineering:

* `ChurnFlag` (binary churn indicator)
* `TenureGroup` (customer lifecycle segmentation)
* `ChargeBand` (pricing segmentation)
* `CLV_Proxy` (estimated customer lifetime value)
* `SeniorCitizenLabel` (readable category)

---

## 📊 Exploratory Data Analysis

### Key Metrics:

* **Churn Rate**: 26.58%
* Significant portion of customers are leaving, indicating a retention challenge

### Key Insights:

* Customers on **month-to-month contracts** have the highest churn
* Customers with **short tenure (0–12 months)** are most likely to churn
* Lack of **support and security services** increases churn risk
* Pricing influences churn behavior

---

## 📈 Power BI Dashboard

### 🔹 Page 1: Executive Overview

Provides a high-level summary of churn trends:

* KPI Cards:

  * Total Customers
  * Churned Customers
  * Churn Rate
  * Average Tenure
  * Average Monthly Charges

* Key Visuals:

  * Churn by Contract Type
  * Churn by Tenure Group
  * Churn by Payment Method
  * Churn by Internet Service

---

### 🔹 Page 2: Retention Drivers & Customer Value Analysis

Focuses on deeper insights and business impact:

* Monthly Charges vs Churn

* Customer Lifetime Value (CLV) by Churn

* Service-based retention drivers:

  * Online Security
  * Tech Support

* High-risk customer segment table:

  * Contract
  * Tenure Group
  * Charge Band

---

## 🔍 Key Findings

1. **High Churn Rate (26.58%)**

   * Indicates a major opportunity to improve retention

2. **Contract Type is the Strongest Driver**

   * Month-to-month customers are significantly more likely to churn

3. **Early Lifecycle is Critical**

   * Customers within the first year are at highest risk

4. **Value-Added Services Reduce Churn**

   * Customers with security and support services are more likely to stay

5. **Customer Value Matters**

   * Retained customers generate higher lifetime value

6. **High-Risk Segments Identified**

   * Short tenure + high charges + flexible contracts = highest churn risk

---

## 💡 Business Recommendations

1. **Improve Onboarding Experience**

   * Focus on the first 12 months to reduce early churn

2. **Promote Long-Term Contracts**

   * Offer discounts or incentives for longer commitments

3. **Bundle Value-Added Services**

   * Encourage adoption of security and support features

4. **Optimize Pricing Strategy**

   * Ensure customers perceive value for their cost

5. **Target High-Risk Segments**

   * Use data-driven campaigns for at-risk customers

---

## 📌 Project Structure

```
customer-retention-churn-analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── visuals/
│   └── (exported charts)
│
├── dashboard/
│   └── churn_dashboard.pbix
│
└── README.md
```

---

## 📸 Dashboard Preview

![alt text](image.png)
![alt text](image-1.png)

---

## 🚀 How to Run This Project

1. Clone the repository
2. Open the Jupyter notebook and run all cells
3. Open Power BI file (`.pbix`)
4. Explore the dashboard and interact with slicers

---

## 📢 Showcase

This project demonstrates:

* Real-world data analytics workflow
* Business-focused problem solving
* Data storytelling through dashboards
* Use of Python + Power BI integration

---

## 👨‍💻 Author

**Phila Hanong**

Aspiring Data Analyst | Software Developer

---

## ⭐ Final Note

This project reflects practical analytics work used in real companies to improve retention, increase revenue, and support data-driven decision making.
