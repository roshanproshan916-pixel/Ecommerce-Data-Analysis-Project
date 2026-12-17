# 🛒 E-Commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Project-Completed-success)

## 📌 Project Overview

This project focuses on analysing e-commerce sales, customer behaviour, product performance, payment methods, and delivery operations using Python.

The main objective is to identify useful business insights from raw e-commerce data through data cleaning, preprocessing, and Exploratory Data Analysis (EDA).

The project uses Python libraries to analyse the dataset and understand different patterns in e-commerce business operations.

## 🎯 Project Objectives

- Analyse overall e-commerce sales performance.
- Understand customer purchasing behaviour.
- Identify product and category performance.
- Analyse payment methods and order patterns.
- Examine shipping and delivery performance.
- Identify potential outliers in the dataset.
- Generate meaningful business insights from the data.

## 📊 Dataset Information

| Details | Information |
|---|---|
| Dataset Name | E-commerce Dataset |
| Original Records | 40,000 |
| Original Features | 25 |
| Final Records | 38,528 |
| Final Features | 31 |
| File Format | CSV |
| Data Type | Uncleaned E-commerce Data |
| Source | Hugging Face |

**Dataset Source:** [Hugging Face – E-commerce Dataset](https://huggingface.co/datasets/mikeomike/ecommerce-dataset)

## 🛠️ Tools and Technologies

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly

## 🧹 Data Cleaning and Preprocessing

The original dataset contained missing values, duplicate records, inconsistent data, and invalid date sequences.

The following preprocessing activities were performed:

- Checked and handled missing values.
- Removed duplicate records.
- Handled missing Customer IDs.
- Removed records with missing essential dates.
- Validated chronological date sequences.
- Converted columns into appropriate data types.
- Created additional analytical features.
- Examined potential outliers using the IQR method.

### Data Cleaning Summary

| Cleaning Activity | Records Removed |
|---|---:|
| Missing Customer IDs | 106 |
| Missing Essential Dates | 693 |
| Invalid Date Sequences | 673 |
| **Final Dataset Records** | **38,528** |

The final cleaned dataset contains **38,528 records and 31 features**.

## 🔍 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand different aspects of the e-commerce business.

### 1. Customer Analysis
- Customer purchasing behaviour.
- Customer segmentation.
- Customer order patterns.

### 2. Sales and Product Analysis
- Overall sales performance.
- Product category analysis.
- Product profitability.
- Sales distribution.

### 3. Payment Analysis
- Payment method distribution.
- Payment behaviour.
- Payment method comparison.

### 4. Order and Delivery Analysis
- Order status analysis.
- Shipping performance.
- Delivery duration analysis.
- Delivery performance evaluation.

### 5. Outlier Analysis
- Identification of potential outliers.
- IQR-based outlier examination.
- Analysis of unusual data values.

## 📈 Key Areas of Analysis

The project focuses on the following business areas:

- Sales Performance
- Customer Behaviour
- Product Profitability
- Payment Methods
- Order Status
- Shipping Performance
- Delivery Performance
- Potential Outlier Analysis

## 📁 Project Structure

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

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/roshanproshan916-pixel/Ecommerce-Data-Analysis-Project.git
```

### Step 2: Open the Project Folder

```bash
cd Ecommerce-Data-Analysis-Project
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open the following file:

`E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb`

Run the notebook cells to explore the complete data analysis process.

## 📝 Conclusion

This project demonstrates how Python can be used for e-commerce data analysis. Through data cleaning, preprocessing, and Exploratory Data Analysis, meaningful insights were identified from the dataset.

The analysis helps understand sales performance, customer behaviour, product profitability, and delivery operations. These insights can support better business understanding and data-driven decision-making.

---

