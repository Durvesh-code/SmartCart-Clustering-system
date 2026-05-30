# 🛒 SmartCart Customer Clustering System

> Intelligent Customer Segmentation Using Advanced Unsupervised Machine Learning

---

# 📌 Project Overview

SmartCart Customer Clustering System is an **Unsupervised Machine Learning Project** developed to automate customer segmentation for a growing e-commerce platform. 

Traditional marketing systems rely heavily on broad, generalized campaigns, making the process inefficient, expensive, and less engaging for users. This project solves these issues by using advanced clustering models to automatically group customers based on their demographics, purchase behavior, and website activity.

This project uses historical customer data to categorize the customer base into distinct segments, helping the e-commerce business to:

- 🚀 Deliver highly personalized marketing campaigns
- 📈 Improve customer retention and ROI
- 🎯 Understand product affinity and purchasing habits

---

# 🎯 Problem Statement

SmartCart, a growing e-commerce platform, serves thousands of customers across multiple regions. Currently, the company uses a "one-size-fits-all" marketing approach.

This generic strategy creates several business challenges:

1. Marketing budgets are wasted on unresponsive customers
2. High-value customers are not receiving tailored premium offers
3. Engagement rates are dropping due to irrelevant product recommendations

To solve this problem, an intelligent machine learning-based customer clustering system is developed to identify profitable segments and tailor marketing strategies accordingly.

---

# 🧠 Machine Learning Goal

The goal of this project is to train unsupervised learning models that learn hidden behavioral patterns from over 2,200 customer records and automatically group similar customers together.

## 🎯 Target

Since this is an unsupervised learning project, there is no single target variable. Instead, the goal is to discover:

- **Customer Clusters / Segments** (e.g., High-Spenders, Bargain Hunters, Occasional Shoppers)

---

# 🤖 Models Used for Segmentation

The following state-of-the-art unsupervised learning models were implemented and evaluated to handle complex, multi-dimensional customer behavior:

- **Deep Embedded Clustering (DEC)** (Utilizing Autoencoders for latent feature extraction)
- **HDBSCAN** (Hierarchical Density-Based Spatial Clustering of Applications with Noise)
- **Gaussian Mixture Models (GMM)**

---

# 📂 Dataset Information

The dataset contains customer demographics, purchase history, and engagement metrics. Extensive data preprocessing and feature engineering were performed to consolidate attributes (e.g., calculating `Age`, `Total_spending`, `Total_child`, and `cust_Tenure_days`).

## 📋 Dataset Features

| Feature | Description |
|---|---|
| ID | Unique customer ID |
| Age | Customer age (Engineered from Year_Birth) |
| Education | Undergraduate / Graduate / Postgraduate |
| Living_with | Living situation (Alone / Partner) |
| Income | Yearly household income |
| Total_child | Total kids & teens in household |
| cust_Tenure_days | Number of days enrolled as a customer |
| Recency | Number of days since the last purchase |
| Total_spending | Total amount spent across all product categories |
| NumDealsPurchases | Purchases made with a discount |
| NumWebPurchases | Purchases made through the company website |
| NumCatalogPurchases | Purchases made using a catalogue |
| NumStorePurchases | Purchases made directly in physical stores |
| NumWebVisitsMonth | Number of visits to the company website in the last month |
| Complain | 1 if customer complained in the last 2 years, 0 otherwise |
| Response | 1 if customer accepted the offer in the last campaign, 0 otherwise |

---

# 📁 Project Structure

```text
SmartCart-Clustering-System/
│
├── data/
│   └── smartcart_customers.csv
│
├── notebook/
│   └── SmartCart.ipynb
│
├── SmartCart_Clustering_System.pdf
├── README.md
└── .gitignore
