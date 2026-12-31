# Online Retail Customer Segmentation Using Machine Learning

## Project Overview

This project focuses on segmenting customers of an online retail business based on their purchasing behaviour using unsupervised machine learning techniques.

RFM analysis (Recency, Frequency and Monetary) is used to understand customer purchasing patterns, followed by clustering algorithms to identify meaningful customer segments.

## Problem Statement

To identify different customer groups based on their purchasing behaviour and help businesses improve customer retention, targeted marketing and personalized customer engagement.

## Dataset

- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **Original records:** 541,909 transactions
- **Features:** InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID and Country.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. RFM feature engineering
5. Log transformation and feature scaling
6. K-Means clustering
7. Agglomerative Clustering and Gaussian Mixture Model comparison
8. Customer segment profiling and visualization
9. Model saving and loading
10. Prediction of customer segments for new customers

## Customer Segments Identified

| Cluster | Customer Segment |
|---|---|
| 0 | Recent Occasional Customers |
| 1 | Regular High-Value Customers |
| 2 | Inactive Low-Value Customers |
| 3 | High-Value Loyal Customers |

## Model Evaluation

The clustering algorithms were compared using the Silhouette Score.

| Algorithm | Clusters | Silhouette Score |
|---|---:|---:|
| K-Means | 4 | 0.3329 |
| Agglomerative Clustering | 4 | 0.2907 |
| Gaussian Mixture Model | 4 | 0.1716 |

K-Means with four clusters was selected to obtain meaningful customer segments for business interpretation.

## Business Applications

- Identify high-value and loyal customers.
- Develop customer retention strategies.
- Re-engage inactive customers.
- Design targeted marketing campaigns.
- Improve personalized customer experiences.

## How to Run

1. Open the notebook using Google Colab.
2. Upload the Online Retail dataset.
3. Execute the notebook cells in sequence.
4. Explore the customer segments and prediction results.

## Conclusion

This project demonstrates how RFM analysis and unsupervised machine learning can be used to understand customer purchasing behaviour and identify meaningful customer segments. The results can support data-driven marketing and customer relationship management decisions.
