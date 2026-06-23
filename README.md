# Bank Loan Performance Analysis: Project Report 📊💳

## 📌 Project Overview
The objective of this project is to analyze bank loan data using ETL, MySQL, Excel, and statistical techniques to understand customer behavior, evaluate loan performance, and identify factors that affect loan repayment and defaults[span_0](start_span)[span_0](end_span). The insights generated will help support better lending decisions and reduce financial risk[span_1](start_span)[span_1](end_span).

### 🎯 Problem Statement
Banks handle a large amount of loan data, but it is often difficult to identify which customers are likely to repay their loans and which may default[span_2](start_span)[span_2](end_span). Without proper analysis, this can lead to poor lending decisions and financial losses[span_3](start_span)[span_3](end_span). This project aims to analyze loan data to identify factors affecting loan performance, understand customer risk, and detect patterns in loan repayments and defaults[span_4](start_span)[span_4](end_span).

---

## 📂 Dataset Information
* **Dataset Source:** Kaggle - Loan Prediction Dataset[span_5](start_span)[span_5](end_span)
* **Dataset Size:** 614 rows and 13 columns[span_6](start_span)[span_6](end_span)
* **Target:** Loan Status (Approved or Rejected)[span_7](start_span)[span_7](end_span)
* **Key Features:** Applicant income, co-applicant income, credit history, education, gender, marital status, dependents, and property area[span_8](start_span)[span_8](end_span).

---

## 🛠️ Project Methodology & Steps

### 1. Data Cleaning & ETL Process
* **Missing Values:** Handled categorical variables using Mode (most frequent value) and numerical variables using Median to minimize the impact of outliers[span_9](start_span)[span_9](end_span).
* **Feature Engineering:** Created a new 'Total_Income' column by combining applicant and co-applicant income[span_10](start_span)[span_10](end_span). Also created an 'Income_Category' column split into Low, Medium, and High income groups[span_11](start_span)[span_11](end_span).
* **Outlier Detection:** Used the Interquartile Range (IQR) method to classify records as either Normal or Outliers[span_12](start_span)[span_12](end_span).
* **Data Load:** Successfully loaded the completely clean data into a MySQL database named finance_project[span_13](start_span)[span_13](end_span).

### 2. Database Design & SQL Analysis
* Created a structured database table with appropriate data types for accurate analysis[span_14](start_span)[span_14](end_span).
* Ran multiple analytical queries to find total loan application volume, overall approval percentages, and demographic trends[span_15](start_span)[span_15](end_span).

---

## 📈 Key Findings & Statistical Insights
* **Loan Metrics:** Out of 614 total applications, 422 loans were approved and 192 loans were rejected[span_16](start_span)[span_16](end_span). This gives an overall loan approval rate of 68.73%[span_17](start_span)[span_17](end_span).
* **Income vs. Loan Amount:** A moderate positive correlation of 0.62 was found between Total Income and Loan Amount[span_18](start_span)[span_18](end_span). This indicates that applicants with higher incomes generally tend to apply for larger loan amounts[span_19](start_span)[span_19](end_span).
* **Rejection Patterns:** Rejected applications had a slightly higher average loan amount (149.89) compared to approved applications (143.87)[span_20](start_span)[span_20](end_span). This suggests that larger loan requests face stricter approval criteria[span_21](start_span)[span_21](end_span).
* **Credit History Impact:** Credit history was identified as one of the most important factors influencing loan approval decisions[span_22](start_span)[span_22](end_span). 
* **Location Trends:** Semiurban areas contributed a significant share of loan applications (233 applications), highlighting strong demand in these regions[span_23](start_span)[span_23](end_span).

---

## 🖥️ Interactive Excel Dashboard
An interactive Excel dashboard was developed to provide a visual overview of lending trends and performance[span_24](start_span)[span_24](end_span).

### Dashboard Features:
* **Key Performance Indicators (KPIs):** Instant view of Total Applications, Approved/Rejected count, Rejection Rate, Average Loan Amount, and Average Household Income[span_25](start_span)[span_25](end_span).
* **Visualizations:** Visual charts for Loan Applications by Property Area, Education Distribution, Gender Distribution, Total Loan Amount by Area, and Credit History Analysis[span_26](start_span)[span_26](end_span).
* **Interactive Slicers:** Included dynamic filters for Gender, Education, Property Area, Income Category, and Credit History to allow users to quickly filter and monitor the data[span_27](start_span)[span_27](end_span).

*(Note: Name your dashboard image file as 'dashboard.png', upload it to GitHub, and it will appear automatically below)*
![Dashboard Layout](dashboard.png)

---

## 💡 Recommendations & Conclusion
* **Credit Checks:** Give greater importance to credit history during the loan approval process, as it strongly influences repayment reliability[span_28](start_span)[span_28](end_span).
* **Risk Management:** Apply additional risk assessment measures for applicants requesting higher loan amounts[span_29](start_span)[span_29](end_span).
* **Targeted Growth:** Focus marketing and customized loan products in high-demand sectors like Semiurban regions[span_30](start_span)[span_30](end_span).
* **Conclusion:** This project successfully demonstrates how data analytics, automated data cleaning, statistical relations, and visual dashboards can help banks make better lending decisions, improve risk management, and reduce financial risk[span_31](start_span)[span_31](end_span).

---
**Prepared By:** Suraj Aggarwal[span_32](start_span)[span_32](end_span)  
**Tools Used:** Microsoft Excel, MySQL, ETL, Microsoft Word, Statistics[span_33](start_span)[span_33](end_span)  
