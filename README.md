# Customer Segmentation & Sales Trends Analysis 📊

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Pandas%20|%20Seaborn-green)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 📌 Project Overview
This project analyzes a transactional dataset from a UK-based online retailer (2010-2011) to identify sales trends, top-performing products, and customer purchasing behaviors.

The core focus is on **Customer Segmentation** using the **RFM (Recency, Frequency, Monetary) Model**, enabling the business to identify high-value customers and target them with specific marketing strategies.

## 📂 Dataset
The dataset contains **541,909 rows** of transactional data.
* **Source:** [Kaggle - E-Commerce Data](https://www.kaggle.com/datasets/carrie1/ecommerce-data) / UCI Machine Learning Repository.
* **Key Features:** Invoice No, Stock Code, Description, Quantity, Invoice Date, Unit Price, Customer ID, Country.

## 🛠️ Tech Stack
* **Python** (Data Analysis & Logic)
* **Pandas** (Data Cleaning & Manipulation)
* **NumPy** (Mathematical Operations)
* **Matplotlib & Seaborn** (Data Visualization)

## ⚙️ Key Steps & Workflow

### 1. Data Cleaning (The "Messy" Part)
Real-world data is rarely clean. Significant effort was put into:
* **Encoding Handling:** Loaded data using `ISO-8859-1` to handle special characters.
* **Missing Values:** Dropped ~25% of rows where `CustomerID` was null (crucial for segmentation).
* **Negative Values:** Removed transaction records with negative quantities (returns/cancellations) to avoid skewing revenue calculations.
* **Date Conversion:** Transformed string dates into `datetime` objects for time-series analysis.

### 2. Exploratory Data Analysis (EDA)
* **Best Sellers:** Identified top 10 products by volume (mostly decorative items).
* **Revenue Trends:** Visualized monthly sales, revealing a significant spike in Q4 (November/December), indicating strong seasonality.
* **Customer Value:** Analyzed the distribution of spend per customer.

### 3. RFM Analysis (Customer Segmentation)
Implemented an RFM model to score customers:
* **Recency (R):** Days since the last purchase.
* **Frequency (F):** Total number of transactions.
* **Monetary (M):** Total revenue contributed.

## 📊 Key Insights
1. **Seasonality:** Sales peak significantly in **November**, likely driven by pre-holiday shopping.
2. **Product Portfolio:** The business relies heavily on low-cost, high-volume "giftware" items.
3. **Customer Base:** The top 10% of customers contribute to a disproportionately large share of the total revenue, validating the need for a "VIP" loyalty program.

## 🚀 How to Run This Project
1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/sales-analysis-eda.git](https://github.com/yourusername/sales-analysis-eda.git)