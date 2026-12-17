<div align="center">

# 🛒 E-Commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python

### 📊 Python-Based Data Analytics Project

<p>
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Data Analysis">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Domain-E--Commerce-6C63FF?style=for-the-badge" alt="E-Commerce">
</p>

**Exploring sales performance • Understanding customer behaviour • Analysing delivery operations**

</div>

---

## 📌 1. Project Overview

This project analyses e-commerce data using Python to gain insights into sales performance, customer purchasing behaviour, product profitability, payment preferences, and delivery operations.

The work includes data inspection, data cleaning, preprocessing, Exploratory Data Analysis (EDA), statistical analysis, and data visualization. It aims to identify meaningful patterns and trends that support a better understanding of e-commerce business operations.

**Project Type:** Data Analytics  
**Approach:** Descriptive Analysis  
**Implementation:** Python and Jupyter Notebook

> This project focuses on data analysis and business insights; it does not build a prediction or machine learning model.

## 🎯 2. Project Objectives

- Analyse overall sales, revenue, cost, and profit performance.
- Understand customer demographics and purchasing behaviour.
- Identify top-performing products and sub-categories.
- Examine customer payment preferences.
- Analyse customer feedback and order acceptance patterns.
- Evaluate delivery status and regional delivery performance.
- Identify monthly and yearly sales trends.
- Generate meaningful business insights from the dataset.

## 📂 3. Dataset Information

| **Description** | **Details** |
|:---|:---|
| Project Domain | E-Commerce / Retail Business Analytics |
| Original Records | 40,000 |
| Original Features | 25 columns |
| Final Records | **38,528** |
| Final Features | **31 columns** |
| File Format | CSV |
| Dataset Source | Hugging Face – `mikeomike/ecommerce-dataset` |

The dataset contains information related to customer demographics, product details, order records, pricing, sales, revenue, profit, payment methods, customer feedback, and delivery operations.

## 🛠️ 4. Tools and Technologies

| **Tool / Library** | **Purpose** |
|:---|:---|
| Python | Main programming language |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Plotly | Interactive visualizations |

## 🧹 5. Data Cleaning and Preprocessing

Data cleaning and preprocessing were performed to improve data quality and prepare the dataset for analysis.

### Data Cleaning Summary

| **Cleaning Activity** | **Records** |
|:---|---:|
| Original dataset | 40,000 |
| Records removed due to missing Customer IDs | 106 |
| Records removed due to missing essential dates | 693 |
| Records removed due to invalid chronological date sequences | 673 |
| **Final working dataset** | **38,528** |

### Preprocessing Activities

- Inspected the dataset structure, columns, and data types.
- Identified and handled missing values.
- Checked for duplicate records.
- Removed records with missing essential customer and date information.
- Standardized categorical values, including gender and payment methods.
- Converted numerical and date columns into appropriate data types.
- Validated the chronological order of order, shipping, and delivery dates.
- Created additional analytical features:
  - `Order_Month`
  - `Order_Year`
  - `Shipping_Days`
  - `Delivery_Days`
  - `Total_Delivery_Days`
  - `Profit_Margin`
- Examined potential outliers using the Interquartile Range (IQR) method.

## 📊 6. Exploratory Data Analysis (EDA)

The analysis explores different aspects of e-commerce operations.

### 👥 6.1 Customer Analysis

- Customer age and gender distributions
- Customer purchasing patterns and purchase frequency
- Customer feedback distribution
- Sales analysis by customer age group

### 💰 6.2 Sales and Product Analysis

- Sales, revenue, cost, and profit distributions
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

Interactive visualizations were created using Plotly to explore sales distributions, payment methods, sales and profit relationships, and sales across delivery-status categories.

## 💡 7. Key Areas of Analysis

The project focuses on identifying:

- Products and sub-categories contributing to higher sales and profit.
- Customer purchasing patterns across different age groups.
- Differences in payment method preferences.
- Customer feedback and order acceptance patterns.
- Regional differences in delivery performance.
- Monthly and yearly changes in sales performance.

The findings are descriptive and reflect the records available in the dataset. They do not establish causal relationships or predict future outcomes.

## 📁 8. Project Structure

```text
Ecommerce-Data-Analysis-Project/
│
├── E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb
├── E-commerce_dataset_ uncleaned.csv
├── Ecommerce_Cleaned_Dataset.csv
├── SRS.pdf
├── README.md
└── requirements.txt
```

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

### Step 3: Install the Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Project Notebook

Open the following notebook in Jupyter:

`E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb`

Run the notebook cells sequentially to perform the data cleaning, preprocessing, analysis, and visualization.

> **Note:** Ensure that the CSV dataset files are available in the locations specified in the notebook. If necessary, update the file paths to match your local project folder.

## 🏁 10. Conclusion

This project demonstrates the practical application of Python in e-commerce data analytics. Through data cleaning, preprocessing, exploratory data analysis, and visualization, it examines sales performance, customer behaviour, product profitability, payment preferences, and delivery operations.

The analysis provides a descriptive overview of the available business data and demonstrates how Python-based analytical techniques can support a better understanding of e-commerce operations.

---



</div>
