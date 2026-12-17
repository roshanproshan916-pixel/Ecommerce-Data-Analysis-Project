<!-- PROJECT HEADER -->

<div align="center">

# 🛒 E-Commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python

### 📊 A Python-Based Data Analytics Project

<p>
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/Project-E--Commerce-6C63FF?style=for-the-badge" />
</p>

<p>
  <b>Exploring Sales • Understanding Customers • Analysing Delivery Performance</b>
</p>

</div>

---

## 🔷 1. Project Overview

This project focuses on analysing e-commerce data using Python to gain insights into sales performance, customer purchasing behaviour, product profitability, payment preferences, and delivery operations.

The project involves data inspection, data cleaning, preprocessing, Exploratory Data Analysis (EDA), statistical analysis, and data visualization. It aims to identify meaningful patterns and trends that can support better business understanding and decision-making.

> **Project Type:** Python-based Data Analytics  
> **Approach:** Descriptive Data Analysis  
> **Focus:** Business Insights and Data Visualization

This project focuses on descriptive analysis rather than prediction or machine learning.

---

## 🎯 2. Project Objectives

The main objectives of this project are:

- 📈 Analyse overall sales, revenue, cost, and profit performance.
- 👥 Understand customer demographics and purchasing behaviour.
- 🛍️ Identify top-performing products and sub-categories.
- 💳 Examine customer payment preferences.
- ⭐ Analyse customer feedback and order acceptance patterns.
- 🚚 Evaluate delivery status and regional delivery performance.
- 📅 Identify monthly and yearly sales trends.
- 💡 Generate meaningful business insights from the available data.

---

## 📂 3. Dataset Information

| **Description** | **Details** |
|:---|:---|
| Project Domain | E-Commerce / Retail Business Analytics |
| Original Dataset | 40,000 Records |
| Original Features | 25 Columns |
| Final Dataset | 38,528 Records |
| Final Features | 31 Columns |
| File Format | CSV |
| Dataset Source | Hugging Face – `mikeomike/ecommerce-dataset` |

The dataset contains information related to customer demographics, product details, order records, pricing, sales, revenue, profit, payment methods, customer feedback, and delivery operations.

---

## 🛠️ 4. Tools and Technologies

The following tools and Python libraries were used:

| **Technology** | **Purpose** |
|:---|:---|
| 🐍 Python | Main programming language |
| 📓 Jupyter Notebook | Development environment |
| 🐼 Pandas | Data manipulation and analysis |
| 🔢 NumPy | Numerical computations |
| 📊 Matplotlib | Data visualization |
| 🎨 Seaborn | Statistical data visualization |
| 📉 Plotly | Interactive visualizations |

---

## 🧹 5. Data Cleaning and Preprocessing

Data cleaning and preprocessing were performed to improve data quality and prepare the dataset for analysis.

### 📋 Data Cleaning Summary

| **Cleaning Activity** | **Records** |
|:---|---:|
| Original Records | 40,000 |
| Missing Customer IDs Removed | 106 |
| Missing Essential Dates Removed | 693 |
| Invalid Chronological Date Sequences Removed | 673 |
| **Final Working Dataset** | **38,528** |

### ⚙️ Preprocessing Activities

- Inspected the dataset structure, columns, and data types.
- Identified and handled missing values.
- Checked for duplicate records.
- Removed records with missing essential information.
- Standardized categorical values, including gender and payment methods.
- Converted numerical and date columns into appropriate data types.
- Validated the chronological order of order, shipping, and delivery dates.
- Created additional analytical features, including:
  - Order Month
  - Order Year
  - Shipping Days
  - Delivery Days
  - Total Delivery Days
  - Profit Margin
- Examined potential outliers using the Interquartile Range (IQR) method.

---

## 📊 6. Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand different aspects of the e-commerce business.

### 👥 6.1 Customer Analysis

- Customer age distribution
- Gender distribution
- Customer purchasing patterns
- Purchase frequency analysis
- Customer feedback distribution
- Sales analysis by customer age group

### 💰 6.2 Sales and Product Analysis

- Sales, revenue, cost, and profit distribution
- Sales versus profit analysis
- Discount and profitability analysis
- Product and sub-category performance
- Monthly and yearly sales trends
- State-wise sales and profit analysis

### 💳 6.3 Payment Analysis

- Payment method frequency
- Comparison of payment preferences
- Average profit by payment method

### 🚚 6.4 Order and Delivery Analysis

- Order acceptance and decline analysis
- Delivery status distribution
- Regional delivery performance
- Delivery region versus delivery status
- Delivery duration analysis using valid chronological date records

### 📈 6.5 Interactive Data Visualization

Interactive visualizations were created using Plotly to explore:

- Sales distribution
- Payment method distribution
- Sales versus profit relationships
- Sales across delivery-status categories

---

## 💡 7. Key Areas of Analysis

The project focuses on identifying:

- Products and sub-categories contributing to higher sales and profit.
- Customer purchasing patterns across different age groups.
- Differences in payment method preferences.
- Customer feedback and order acceptance patterns.
- Regional differences in delivery performance.
- Monthly and yearly changes in sales performance.

The analysis presents descriptive insights based on the available dataset and does not establish causal relationships or predict future outcomes.

---

## 📁 8. Project Structure

```text
Ecommerce-Data-Analysis-Project/
│
├── E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb
├── E-commerce_dataset_ uncleaned.csv
├── Ecommerce_Cleaned_Dataset.csv
├── SRS Document.pdf
├── README.md
└── requirements.txt
```

---

## 🚀 9. How to Run the Project

Follow these steps to run the project on your local system.

### Step 1: Clone the Repository

```bash
git clone https://github.com/roshanproshan916-pixel/Ecommerce-Data-Analysis-Project.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Ecommerce-Data-Analysis-Project
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

Alternatively, install dependencies using:

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Project Notebook

Open the following file in Jupyter Notebook:

`E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb`

Run the notebook cells sequentially to perform data cleaning, preprocessing, analysis, and visualization.

> **Note:** Ensure that the required CSV dataset files are available in the locations specified by the notebook.

---

## 🏁 10. Conclusion

This project demonstrates the practical application of Python in e-commerce data analytics. Through data cleaning, preprocessing, exploratory data analysis, and visualization, the project examines sales performance, customer behaviour, product profitability, payment preferences, and delivery operations.

The analysis provides meaningful insights into the available business data and demonstrates how Python-based analytical techniques can support a better understanding of e-commerce operations.

---


⭐ *Thank you for visiting this project!*

</div>
