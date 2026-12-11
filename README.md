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
- [Project Screenshots](#-project-screenshots)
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

## 📸 Project Screenshots

All 40 visualizations are embedded below. The image links use the relative `Screenshots/` folder path. Make sure the PNG files are uploaded into a folder named exactly `Screenshots` in the repository root.

### Outlier Detection

**1. Outlier Detection – Age**

![Outlier Detection – Age](Screenshots/Visualization_01_Outlier_Detection_Age.png)

**2. Outlier Detection – App Usage Hours**

![Outlier Detection – App Usage Hours](Screenshots/Visualization_02_Outlier_Detection_App_Usage_Hours.png)

**3. Outlier Detection – Number of Times Ordered**

![Outlier Detection – Number of Times Ordered](Screenshots/Visualization_03_Outlier_Detection_Number_of_Times_Ordered.png)

**4. Outlier Detection – Product Real Price**

![Outlier Detection – Product Real Price](Screenshots/Visualization_04_Outlier_Detection_Product_Real_Price.png)

**5. Outlier Detection – Product Marketing Price**

![Outlier Detection – Product Marketing Price](Screenshots/Visualization_05_Outlier_Detection_Product_Marketing_Price.png)

**6. Outlier Detection – Quantity**

![Outlier Detection – Quantity](Screenshots/Visualization_06_Outlier_Detection_Quantity.png)

**7. Outlier Detection – Discount**

![Outlier Detection – Discount](Screenshots/Visualization_07_Outlier_Detection_Discount.png)

**8. Outlier Detection – Delivery Charge**

![Outlier Detection – Delivery Charge](Screenshots/Visualization_08_Outlier_Detection_Delivery_Charge.png)

**9. Outlier Detection – Sales**

![Outlier Detection – Sales](Screenshots/Visualization_09_Outlier_Detection_Sales.png)

**10. Outlier Detection – Cost**

![Outlier Detection – Cost](Screenshots/Visualization_10_Outlier_Detection_Cost.png)

**11. Outlier Detection – Revenue**

![Outlier Detection – Revenue](Screenshots/Visualization_11_Outlier_Detection_Revenue.png)

**12. Outlier Detection – Profit**

![Outlier Detection – Profit](Screenshots/Visualization_12_Outlier_Detection_Profit.png)

### Distribution and Frequency Analysis

**13. Age Distribution**

![Age Distribution](Screenshots/Visualization_13_Age_Distribution.png)

**14. Sales Distribution – Zoomed View**

![Sales Distribution – Zoomed View](Screenshots/Visualization_14_Sales_Distribution_Zoomed_View.png)

**15. Profit Distribution – Zoomed View**

![Profit Distribution – Zoomed View](Screenshots/Visualization_15_Profit_Distribution_Zoomed_View.png)

**16. Discount Distribution**

![Discount Distribution](Screenshots/Visualization_16_Discount_Distribution.png)

**17. Customer Gender Frequency**

![Customer Gender Frequency](Screenshots/Visualization_17_Customer_Gender_Frequency.png)

**18. Payment Mode Frequency**

![Payment Mode Frequency](Screenshots/Visualization_18_Payment_Mode_Frequency.png)

**19. Delivery Status Frequency**

![Delivery Status Frequency](Screenshots/Visualization_19_Delivery_Status_Frequency.png)

**20. Gender Distribution**

![Gender Distribution](Screenshots/Visualization_20_Gender_Distribution.png)

**21. Delivery Status Distribution**

![Delivery Status Distribution](Screenshots/Visualization_21_Delivery_Status_Distribution.png)

### Bivariate and Multivariate Analysis

**22. Sales vs Profit**

![Sales vs Profit](Screenshots/Visualization_22_Sales_vs_Profit.png)

**23. Discount vs Profit**

![Discount vs Profit](Screenshots/Visualization_23_Discount_vs_Profit.png)

**24. Product Real Price vs Sales**

![Product Real Price vs Sales](Screenshots/Visualization_24_Product_Real_Price_vs_Sales.png)

**25. Average Profit by Payment Mode**

![Average Profit by Payment Mode](Screenshots/Visualization_25_Average_Profit_by_Payment_Mode.png)

**26. Top Product Sub-categories by Average Sales**

![Top Product Sub-categories by Average Sales](Screenshots/Visualization_26_Top_Product_Sub_categories_by_Average_Sales.png)

**27. Sales Distribution by Delivery Status**

![Sales Distribution by Delivery Status](Screenshots/Visualization_27_Sales_Distribution_by_Delivery_Status.png)

**28. Correlation Heatmap of E-commerce Variables**

![Correlation Heatmap of E-commerce Variables](Screenshots/Visualization_28_Correlation_Heatmap_of_E_commerce_Variables.png)

### Interactive Plotly Visualizations

**29. Interactive Sales Distribution**

![Interactive Sales Distribution](Screenshots/Visualization_29_Interactive_Sales_Distribution.png)

**30. Interactive Payment Mode Distribution**

![Interactive Payment Mode Distribution](Screenshots/Visualization_30_Interactive_Payment_Mode_Distribution.png)

**31. Interactive Sales vs Profit**

![Interactive Sales vs Profit](Screenshots/Visualization_31_Interactive_Sales_vs_Profit.png)

**32. Interactive Sales by Delivery Status**

![Interactive Sales by Delivery Status](Screenshots/Visualization_32_Interactive_Sales_by_Delivery_Status.png)

### Customer, Sales and Delivery Business Analysis

**33. Customer Feedback Distribution**

![Customer Feedback Distribution](Screenshots/Visualization_33_Customer_Feedback_Distribution.png)

**34. Order Acceptance vs Decline Counts**

![Order Acceptance vs Decline Counts](Screenshots/Visualization_34_Order_Acceptance_vs_Decline_Counts.png)

**35. Total Sales by Customer Age Group**

![Total Sales by Customer Age Group](Screenshots/Visualization_35_Total_Sales_by_Customer_Age_Group.png)

**36. Average Delivery Time by Region**

![Average Delivery Time by Region](Screenshots/Visualization_36_Average_Delivery_Time_by_Region.png)

**37. Order Records by Delivery Status**

![Order Records by Delivery Status](Screenshots/Visualization_37_Order_Records_by_Delivery_Status.png)

**38. Delivery Region vs Delivery Status – Record Count**

![Delivery Region vs Delivery Status – Record Count](Screenshots/Visualization_38_Delivery_Region_vs_Delivery_Status_Record_Count.png)

### Monthly Sales and Product Profitability

**39. Monthly Sales Trend**

![Monthly Sales Trend](Screenshots/Visualization_39_Monthly_Sales_Trend.png)

**40. Top 10 Product Sub-categories by Total Profit**

![Top 10 Product Sub-categories by Total Profit](Screenshots/Visualization_40_Top_10_Product_Sub_categories_by_Total_Profit.png)

### Featured Charts

**Sales Analysis**

![Sales Analysis](Screenshots/Sales_Analysis.png)

**Customer Behaviour Analysis**

![Customer Analysis](Screenshots/Customer_Analysis.png)

**Delivery Performance Analysis**

![Delivery Analysis](Screenshots/Delivery_Analysis.png)

**Product Profitability Analysis**

![Product Profitability](Screenshots/Product_Profitability.png)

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
│
└── Screenshots/
    ├── Sales_Analysis.png
    ├── Customer_Analysis.png
    ├── Delivery_Analysis.png
    ├── Product_Profitability.png
    ├── Visualization_01_....png
    ├── Visualization_02_....png
    ├── ...
    └── Visualization_40_....png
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

<p align="center">
  <b>Developed as a BCA Final Year Data Analytics Project</b>
</p>
