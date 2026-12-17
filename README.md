# E-Commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python

## Project Overview

This project analyses e-commerce data using Python to understand sales performance, customer purchasing behaviour, product profitability, payment preferences, and delivery operations.

The work includes data inspection, cleaning, preprocessing, exploratory data analysis (EDA), statistical summaries, and data visualization. The project focuses on descriptive data analysis and business insights; it does not build a prediction model.

## Project Objectives

- Examine overall sales, revenue, cost, and profit.
- Understand customer demographics and purchasing patterns.
- Explore product and sub-category performance.
- Compare payment method preferences.
- Analyse customer feedback and order acceptance records.
- Study delivery status and regional delivery performance.
- Explore monthly and yearly sales patterns.
- Summarize findings that may support business decisions.

## Dataset Information

| Item | Description |
|---|---|
| Domain | E-commerce / Retail Business Analytics |
| Original dataset | 40,000 records and 25 variables |
| Data format | CSV |
| Dataset source | Hugging Face – `mikeomike/ecommerce-dataset` |

The dataset includes customer details, product information, order records, pricing, sales, profit, payment methods, feedback, and delivery-related fields.

**Note:** The notebook performs several cleaning and validation steps. The final row count can differ depending on the stage of preprocessing used for a particular analysis.

## Tools and Technologies

- **Python** – Main programming language
- **Jupyter Notebook** – Development environment
- **Pandas** – Data cleaning, manipulation, and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations

## Data Cleaning and Preprocessing

The notebook covers the following tasks. From the original 40,000 records, 106 records with missing Customer IDs, 693 records with missing essential dates, and 673 records with invalid chronological date sequences were removed. The final working dataset contains **38,528 records and 31 columns**.

- Inspected dataset structure, columns, and data types.
- Identified and handled missing values.
- Checked for duplicate records.
- Removed 106 records with missing Customer IDs.
- Removed 693 records with missing essential date values.
- Removed 673 records containing invalid chronological date sequences.
- Standardized categorical values, including gender and payment methods.
- Converted numerical and date columns into appropriate data types.
- Checked chronological consistency between order, shipping, and delivery dates.
- Created additional analytical columns such as order month, order year, shipping days, delivery days, total delivery days, and profit margin.
- Examined potential outliers using the IQR method.

## Exploratory Data Analysis

The analysis is organized into the following areas:

### 1. Customer Analysis
- Customer age and gender distributions
- Customer purchase frequency
- Repeat-record customer analysis
- Customer feedback distribution
- Age-group purchasing patterns

### 2. Sales and Product Analysis
- Sales, revenue, cost, and profit distributions
- Sales versus profit relationship
- Discount and profitability analysis
- Product and sub-category performance
- Monthly and yearly sales trends
- State-wise sales and profit analysis

### 3. Payment Analysis
- Payment method frequency
- Payment method comparisons
- Average profit by payment method

### 4. Order and Delivery Analysis
- Order acceptance and decline counters
- Delivery status distribution
- Regional delivery performance
- Delivery region versus delivery status
- Delivery duration based on valid date sequences

### 5. Interactive Analysis
The notebook also contains interactive Plotly charts for exploring sales distributions, payment methods, sales and profit relationships, and sales across delivery-status categories.

## Key Areas of Analysis

- Identifying products and sub-categories with higher sales and profit.
- Comparing customer purchasing patterns across age groups.
- Understanding the distribution of payment methods and feedback categories.
- Examining differences in delivery records across regions.
- Exploring changes in sales over time.

The findings are descriptive and reflect the records available in the dataset. They should not automatically be interpreted as causal relationships or future predictions.

## Project Structure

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

*The file and folder names shown above should match the items actually uploaded to the repository.*

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/roshanproshan916-pixel/Ecommerce-Data-Analysis-Project.git
```

### 2. Open the project folder

```bash
cd Ecommerce-Data-Analysis-Project
```

### 3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the notebook

Open the following file in Jupyter Notebook:

`E-commerce Sales, Customer Behaviour and Delivery Performance Analysis using Python.ipynb`

Run the notebook cells in order. Make sure the required CSV dataset is available at the file path used in the notebook.

## Conclusion

This project demonstrates how Python can be used to clean, explore, and analyse e-commerce data. The notebook examines sales performance, customer behaviour, product profitability, payment preferences, and delivery operations through statistical analysis and visualizations.

The resulting insights provide a descriptive overview of the dataset and demonstrate the practical use of Python libraries in a data analytics project.

## Author

**BCA Data Analytics Final Project**
