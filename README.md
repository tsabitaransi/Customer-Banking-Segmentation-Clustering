# Customer Segmentation Analysis using K-Means Clustering

## Project Overview
This project aims to perform customer segmentation for a banking dataset using **Unsupervised Machine Learning**. By identifying distinct groups of customers based on their transaction behavior and demographics, the bank can tailor its marketing strategies and product offerings to better suit each segment's needs.

## Dataset Features
The dataset includes several key features used for clustering:
* **Transaction Amount:** The value of transactions made by the customer.
* **Customer Age:** Age of the account holder.
* **Transaction Duration:** Time spent during transactions.
* **Account Balance:** Current balance in the customer's account.
* **Categorical Data:** Job type and transaction category (processed via Label Encoding).

## Methodology
1. **Data Preprocessing:** Handling missing values, Label Encoding for categorical data, and feature scaling using `StandardScaler`.
2. **Optimal Cluster Finder:** Utilizing the **Elbow Method** to determine the most suitable number of clusters (k).
3. **Clustering Algorithm:** Applying **K-Means Clustering** to segment the data.
4. **Inverse Transformation:** Converting scaled data back to original units for meaningful interpretation.

## Key Insights & Segments
Based on the analysis, the customers are divided into two primary segments:

### Cluster 0: "The High-Value Traditionalists"
* **Characteristics:** Mature age (Avg. 45 years), higher account balances, and longer transaction durations.
* **Behavior:** Very cautious and meticulous with transactions.
* **Recommendation:** Offer low-risk investment products like Time Deposits or Wealth Management services.

### Cluster 1: "The Agile Spenders"
* **Characteristics:** Slightly younger, more active in spending (higher transaction amounts), and faster transaction times.
* **Behavior:** Tech-savvy and dynamic in using banking services.
* **Recommendation:** Focus on lifestyle rewards, cashback promos, and credit card limit adjustments.

## Repository Structure
* `Clustering_Analysis.ipynb`: Main Jupyter Notebook containing the code and Indonesian interpretations.
* `data_clustering_inverse.csv`: The final dataset with assigned cluster labels (Target).
* `model_clustering.h5`: Contains the K-Means clustering model.
* `PCA_model_clustering`: Contains the PCA model for dimensionality reduction.
* `Customer_Banking_Segmentation_Clustering.pdf`: Contains the project presentation in PDF format.
* `requirements.txt`: List of required Python libraries.

## How to Run
1. Clone this repository.
2. Install dependencies: `pip install pandas scikit-learn matplotlib seaborn`.
3. Open the `.ipynb` file in Google Colab or Jupyter Notebook.

---
**Author:** Tsabita Ransi Aurelia
*Statistics Student | Data Science Enthusiast*
