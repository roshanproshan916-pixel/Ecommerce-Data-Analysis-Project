# 🛒 E-Commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python

<p align="center">
  <b>A Python-Based Data Analytics Project</b><br>
  Exploring sales performance, customer behaviour, product profitability, payment preferences, and delivery operations through data analysis and visualization.
</p>

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Dataset Information](#-dataset-information)
- [Tools and Technologies](#-tools-and-technologies)
- [Data Cleaning and Preprocessing](#-data-cleaning-and-preprocessing)
- [Exploratory Data Analysis](#-exploratory-data-analysis-eda)
- [Data Visualization](#-data-visualization)
- [Key Business Insights](#-key-business-insights)
- [Project Structure](#-project-structure)
- [How to Run the Project](#-how-to-run-the-project)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

This project focuses on analyzing an e-commerce dataset to understand business performance, customer purchasing behaviour, product profitability, and delivery operations using Python.

The project involves data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and data visualization.

It explores different aspects of e-commerce operations, including sales trends, customer demographics, product performance, payment preferences, customer feedback, order acceptance, and regional delivery performance.

A total of **40 visualizations** were developed using Matplotlib, Seaborn, and Plotly to identify meaningful business patterns and generate actionable insights.

---

## 🎯 Project Objectives

- Analyze overall sales, revenue, and profit performance.
- Understand customer purchasing behaviour and demographics.
- Identify top-performing products and sub-categories.
- Analyze customer payment preferences.
- Evaluate order acceptance and delivery performance.
- Explore monthly sales trends.
- Examine relationships between important business variables.
- Identify regional differences in delivery performance.
- Generate meaningful insights through data visualization.

---

## 📂 Dataset Information

| Description | Details |
| --- | --- |
| Domain | E-commerce / Retail Business Analytics |
| Original Records | 40,000 |
| Original Variables | 25 |
| Final Records | 39,201 |
| Final Variables | 31 |
| Data Format | CSV |

**Dataset Source:** Hugging Face – `mikeomike/ecommerce-dataset`

The dataset contains information related to customers, products, orders, sales, payments, pricing, and delivery operations.

---

## 🛠️ Tools and Technologies

| Tool / Library | Purpose |
| --- | --- |
| Python | Data analysis and programming |
| Jupyter Notebook | Development environment |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |

---

## 🧹 Data Cleaning and Preprocessing

The following preprocessing activities were performed:

- Inspected dataset structure and data types.
- Identified and handled missing values.
- Checked duplicate records.
- Removed records with missing essential customer and date information.
- Converted date columns into appropriate datetime formats.
- Validated date sequences.
- Created additional analytical features.
- Prepared the dataset for exploratory analysis.

**New Features Created:**

- `Order_Month`
- `Order_Year`
- `Shipping_Days`
- `Delivery_Days`
- `Total_Delivery_Days`
- `Profit_Margin`

After preprocessing, the final dataset contained **39,201 records and 31 columns**.

---

## 📊 Exploratory Data Analysis (EDA)

The project includes three major types of statistical analysis.

### 1. Univariate Analysis

Analyzed individual variables to understand their distributions and patterns.

- Age Distribution
- Sales Distribution
- Profit Distribution
- Discount Distribution
- Customer Gender Frequency
- Payment Mode Frequency
- Delivery Status Frequency
- Customer Feedback Distribution
- Order Acceptance vs Decline Counts
- Outlier Detection

### 2. Bivariate Analysis

Examined relationships between two variables.

- Sales vs Profit
- Discount vs Profit
- Product Real Price vs Sales
- Average Profit by Payment Mode
- Top Product Sub-categories by Average Sales
- Sales Distribution by Delivery Status

### 3. Multivariate Analysis

Explored relationships between multiple variables.

- Correlation Heatmap of E-commerce Variables
- Delivery Region vs Delivery Status

---

## 📈 Data Visualization

A total of **40 visualizations** were created to explore different aspects of the dataset.

### Visualization Categories

| Category | Analysis |
| --- | --- |
| Univariate Analysis | Distribution, frequency, and outlier analysis |
| Bivariate Analysis | Relationships between business variables |
| Multivariate Analysis | Correlation and regional delivery analysis |
| Interactive Analysis | Interactive charts using Plotly |
| Business Analysis | Customer age groups, monthly sales, and product profitability |

### Interactive Plotly Visualizations

The project also includes interactive visualizations:

1. Interactive Sales Distribution
2. Interactive Payment Mode Distribution
3. Interactive Sales vs Profit
4. Interactive Sales by Delivery Status

These visualizations provide a more interactive way to explore the dataset.

---

## 🔍 Key Business Insights

Based on the exploratory data analysis and visualizations, the following insights were identified:

- **Product Profitability:** Mobile Phone is the leading product sub-category in terms of total profit.
- **Payment Performance:** Google Pay records the highest average profit among the analyzed payment modes.
- **Payment Preferences:** Cash on Delivery and Credit Card are the most frequently recorded payment methods.
- **Customer Behaviour:** Customers in the 30–39 age group contribute the highest total sales among the analyzed age groups.
- **Delivery Performance:** Delivered and Undelivered orders represent the largest delivery status groups.
- **Regional Analysis:** The Central region records the lowest average delivery time among the analyzed regions.
- **Sales and Profit Relationship:** Sales and profit show a positive relationship.
- **Monthly Sales:** Monthly sales fluctuate across the analyzed period rather than following a consistent upward trend.
- **Product Sales:** Car is the leading sub-category in the average sales comparison.

---

## 📁 Project Structure

```text
Ecommerce-Data-Analysis-Project/
│
├── E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb
├── E-commerce_dataset_ uncleaned.csv
├── Ecommerce_Cleaned_Dataset.csv
├── SRS Document.pdf
├── README.md
├── requirements.txt
```

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/roshanproshan916-pixel/Ecommerce-Data-Analysis-Project.git
```

### 2. Navigate to the Project Folder

```bash
cd Ecommerce-Data-Analysis-Project
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Open `E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb` and execute the cells sequentially.

---

## 📝 Conclusion

This project demonstrates the practical application of Python in analyzing e-commerce business data.

Through data cleaning, preprocessing, exploratory data analysis, and 40 different visualizations, the project provides insights into sales performance, customer purchasing behaviour, product profitability, payment preferences, and delivery operations.

The analysis helps identify important business patterns and demonstrates how data analytics can support informed business decision-making.

---


