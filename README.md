# Credit-Risk-Loan-Repayment-Analysis
credit risk, identify high-risk loans, and discover patterns affecting loan performance. The results are presented through an interactive Power BI dashboard to support data-driven lending decisions.
💳 Credit Risk & Loan Repayment Analysis
Understanding Borrower Behavior, Loan Repayment & Credit Default Risk
An End-to-End Data Analytics & Business Intelligence Project
A data-driven analytical solution designed to explore borrower characteristics, loan repayment behavior, and credit default risk.
Developed as a graduation project under the Digital Egypt Pioneers Initiative (DEPI) – Data Analytics Track.
⸻
📌 1. Project Overview
Credit risk is one of the major challenges facing banks and financial institutions. Before approving a loan, lenders need to evaluate applicants’ financial profiles and understand the likelihood of repayment difficulties.
Understanding credit risk requires analyzing multiple factors, including applicants’ income, financial obligations, previous credit history, and installment payment behavior.
Credit Risk & Loan Repayment Analysis addresses this challenge by exploring historical loan application and repayment data to identify patterns and financial characteristics associated with repayment difficulties.
Using the Home Credit Default Risk dataset from Kaggle, the project transforms raw financial data into meaningful insights through Excel, Power Query, and Power BI.
The project focuses on answering important business questions:
What characteristics distinguish applicants experiencing repayment difficulties?
How do income levels relate to credit repayment behavior?
What insights can previous credit history provide?
How do installment payment patterns differ among applicants?
Which financial indicators may be associated with higher credit risk?
How can financial institutions use historical data to improve lending decisions?
The ultimate goal is to transform complex financial datasets into actionable insights that support better credit risk understanding and more informed lending decisions.
⸻
🎯 2. Project Objectives
The project focuses on the following objectives:
Data Integration: Combine multiple financial datasets to create a broader view of loan applicants and their credit history.
Data Cleaning & Preparation: Identify missing values, duplicates, inconsistencies, and prepare the data for analysis.
Borrower Analysis: Explore applicants based on their demographic and financial characteristics.
Credit Risk Analysis: Identify patterns and characteristics associated with repayment difficulties.
Repayment Behavior Analysis: Examine installment payment records and understand historical payment patterns.
Financial Analysis: Investigate relationships between income, credit amounts, loan annuities, and repayment difficulties.
Interactive Visualization: Develop a Power BI dashboard to communicate analytical findings and support data-driven decision-making.
⸻
🗂️ 3. Dataset Overview
The project uses the Home Credit Default Risk Dataset, available on Kaggle.
The dataset contains financial and credit-related information about loan applicants, including their applications, previous credit records, and installment payment history.
Main Datasets
Dataset Description
application_train Contains applicants’ demographic, financial, and loan application information, including the target variable.
bureau Provides information about applicants’ previous and existing credit records with other financial institutions.
previous_application Contains historical information about applicants’ previous loan applications.
installments_payments Contains installment payment records, including scheduled and actual payment information.
Data Characteristics
Data Source: Kaggle – Home Credit Default Risk.
Domain: Banking and Financial Services.
Data Type: Historical financial and credit-related data.
Analysis Focus: Loan applications, credit history, and installment payments.
Main Identifier: SK_ID_CURR.
Target Variable: TARGET.
Understanding the Target Variable
The TARGET column is the primary indicator used to distinguish applicants according to repayment difficulties:
TARGET = 0: No recorded repayment difficulties.
TARGET = 1: The applicant experienced repayment difficulties.
This classification provides the foundation for comparing applicant groups and exploring patterns associated with credit risk.
⸻
⚙️ 4. Project Workflow
The project follows an end-to-end data analytics workflow, starting with raw financial data and ending with an interactive Power BI dashboard.
Step 1 – Data Profiling & Cleaning | Excel
Inspecting the source datasets.
Identifying missing values and duplicate records.
Reviewing data types and inconsistencies.
Examining the distribution of financial variables.
Checking applicant identifiers and data consistency.
Preparing clean datasets for further analysis.
Step 2 – Data Transformation & Integration | Power Query
Importing and preparing multiple datasets.
Cleaning and transforming source data.
Handling missing and inconsistent values.
Standardizing column names and data types.
Connecting related datasets using applicant identifiers.
Preparing the data model for Power BI analysis.
Step 3 – Data Modeling & Analysis | Power BI
Building relationships between the main datasets.
Organizing the analytical data model.
Creating calculated measures using DAX.
Analyzing applicants based on financial characteristics.
Examining previous credit information.
Exploring installment payment behavior.
Comparing applicants with and without repayment difficulties.
Special attention is given to relationships between datasets with different levels of detail to avoid duplicated records and misleading aggregations.
Step 4 – Dashboard Development | Power BI
Designing interactive dashboard pages.
Developing financial and credit risk indicators.
Creating charts and visual comparisons.
Implementing filters and slicers.
Building DAX measures for analytical calculations.
Presenting insights through clear and meaningful visualizations.
Step 5 – Validation & Quality Assurance
Reviewing data cleaning results.
Checking relationships between datasets.
Validating DAX calculations.
Reviewing KPI accuracy.
Testing dashboard interactions and filters.
Ensuring that analytical findings are consistent with the available data.
⸻
📊 5. Key Performance Indicators (KPIs)
The project uses financial and analytical indicators to evaluate applicants’ characteristics, credit exposure, and repayment behavior.
The main analytical areas include:
Indicator Business Meaning
Total Loan Applicants Measures the overall number of applicants included in the analysis.
Repayment Difficulty Rate Measures the percentage of applicants with TARGET = 1.
Average Applicant Income Provides an overview of applicants’ financial capacity.
Average Credit Amount Measures the average loan amount recorded in the application data.
Average Loan Annuity Shows the average periodic loan payment obligation.
Average Goods Price Provides insight into the value of goods associated with loan applications.
Previous Credit Records Helps explore applicants’ historical borrowing information.
Installment Payment Analysis Examines actual payments in relation to scheduled installments.
Applicant Classification
The project distinguishes between two main applicant groups:
No Recorded Repayment Difficulties: Applicants classified with TARGET = 0.
Repayment Difficulties: Applicants classified with TARGET = 1.
Comparing these groups helps identify financial and behavioral differences that may be associated with credit risk.
⸻
📈 6. Loan Repayment & Credit Risk Analysis
A major focus of the project is understanding the relationship between applicants’ financial profiles and their repayment behavior.
The analysis explores several important areas:
Applicant Financial Profile
Income distribution across applicants.
Credit amount comparisons.
Loan annuity analysis.
Financial differences between applicant groups.
Previous Credit History
Analysis of historical credit records.
Examination of previous borrowing behavior.
Understanding applicants’ existing and previous credit exposure.
Installment Payment Analysis
Analyzing historical installment payment records.
Comparing scheduled payment amounts with recorded payments.
Examining payment timing and payment behavior.
The project focuses on descriptive and diagnostic analytics. It explores credit risk patterns and repayment behavior rather than deploying a production-ready credit scoring model or automated loan approval system.
⸻
🎓 12. Project Context
Program: Digital Egypt Pioneers Initiative (DEPI)
Track: Data Analytics – Junior Data Analyst
Project Type: Graduation / Capstone Project
Project Title: Credit Risk & Loan Repayment Analysis
This project demonstrates the practical application of data analytics, data preparation, financial analysis, data modeling, and business intelligence to a real-world banking and financial challenge.
It combines technical analytical skills with an understanding of credit risk and loan repayment behavior.
⸻
⭐ 13. Final Outcome
The final deliverable is an interactive Power BI analytical solution that transforms raw financial and credit-related datasets into meaningful insights about borrowers, repayment behavior, and credit risk.
By combining Excel, Power Query, and Power BI, the project demonstrates how data analytics can help financial institutions better understand their loan portfolios, identify repayment patterns, and support more informed lending decisions.
From Financial Data to Smarter Credit Decisions.
⸻
Developed as part of the Digital Egypt Pioneers Initiative (DEPI) – Data Analytics Track.
