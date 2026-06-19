# ecommerce-eda-project
# Exploratory Data Analysis (EDA) - E-commerce Purchases Dataset

This repository contains a comprehensive Exploratory Data Analysis (EDA) on an E-commerce purchases dataset. The project demonstrates the application of Python's **Pandas** and **NumPy** libraries to clean, manipulate, filter, and extract meaningful business insights from user transaction data.

## 📌 Project Overview
The primary objective of this project is to analyze consumer behavior, transaction methods, and purchasing trends. It answers 14 specific business and analytical questions ranging from basic structural data integrity checks to advanced string manipulations and logical filtering.

## 📊 Dataset Structure
The dataset consists of **10,000 rows** and **14 columns**, tracking the following user data:

| Column Name | Description |
| :--- | :--- |
| **Address** | Physical shipping address of the purchaser |
| **Lot** | Batch identifier / Lot code |
| **AM or PM** | Time segment of the transaction |
| **Browser Info** | User agent and browser metadata |
| **Company** | Purchaser's affiliated organization |
| **Credit Card** | Masked/Full Credit Card Number |
| **CC Exp Date** | Credit card expiration date (`MM/YY` format) |
| **CC Security Code**| Card security code (CVV) |
| **CC Provider** | Financial institution/network issuer (e.g., Mastercard, Visa, Amex) |
| **Email** | User registration email |
| **Job** | Profession of the user |
| **IP Address** | Transaction location IP marker |
| **Language** | Preferred platform language code |
| **Purchase Price** | Monetary value of the transaction |

---

## 🔍 Core Questions Addressed
The Jupyter Notebook solves the following analytical milestones:

1. **Data Inspection:** Displaying top and bottom records (10 rows each) to inspect initial formatting.
2. **Data Integrity:** Checking operational data types and isolating null/missing values across columns.
3. **Shape Audit:** Determining total dimensional metrics (total row and column count).
4. **Price Extrema:** Finding the absolute highest and lowest purchase prices recorded.
5. **Statistical Centroids:** Calculating the average ticket size (`Purchase Price`) across all clients.
6. **Localization Insights:** Quantifying platform usage demographics specifically for French (`fr`) language speakers.
7. **B2B / Segment Tracking:** Regular expression/string matching to uncover transactions made by individuals working as **Engineers**.
8. **Targeted Auditing:** Extracting contact emails tied to specific tracking properties like unique IP addresses or specific Credit Card numbers.
9. **Multi-Condition Filtering:** Counting high-value users utilizing specific providers (e.g., *Mastercard users spending above $50*).
10. **Temporal Dynamics:** Finding transaction frequency variations between AM vs PM time slots.
11. **Risk Management:** Filtering credit card instruments expiring soon (specifically within the year 2020).

---

## 🛠️ Tech Stack & Requirements
To run this project locally, ensure you have the following Python environment configured:
* **Python** 3.8+
* **Pandas**
* **NumPy**
* **Jupyter Notebook** / **JupyterLab**

You can install dependencies via pip:
```bash
pip install pandas numpy jupyter
