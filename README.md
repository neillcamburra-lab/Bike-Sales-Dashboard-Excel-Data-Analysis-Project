# Bike-Sales-Dashboard-Excel-Data-Analysis-Project
End-to-end Excel project that takes a raw bike-buyer dataset, cleans it, summarizes it with pivot tables and charts, and presents the results in an interactive dashboard. Built while following the full project in Alex The Analyst's "Learn Excel in Under 3 Hours" course.
📌 Project Overview

Simulates a real analyst workflow in Excel:

✅ Clean and standardize a messy dataset
✅ Summarize customer behavior with pivot tables
✅ Visualize trends with pivot charts
✅ Build an interactive dashboard with slicers for non-technical stakeholders

Business question: What characteristics (income, age, commute distance, region, etc.) are associated with customers who buy a bike?

📁 Dataset
Source: Alex The Analyst's Excel-Tutorial repository on GitHub
Structure: one row per customer, with demographic and lifestyle columns (for example marital status, gender, income, children, education, occupation, home ownership, cars, commute distance, region, age) and a Purchased Bike flag
🔧 Workflow

1. Workbook setup

Separate sheets for the raw data, the cleaned working data, the pivot tables and charts, and the final dashboard

2. 🧹 Data cleaning

Removed duplicate records (Data → Remove Duplicates)
Standardized abbreviated labels with Find and Replace (for example M/S → Married/Single, M/F → Male/Female)
Created age brackets (Adolescent, Middle Age, Old) with an IF formula
Checked text formatting and consistency across columns

3. 📊 Analysis with pivot tables

Average income by gender and bike purchase status
Bike purchases by commute distance
Bike purchases by age bracket
Pivot charts (bar and line) built from each pivot table

4. 🖥️ Interactive dashboard

Combined the pivot charts on a single dashboard sheet
Added slicers (such as Marital Status, Region, and Education) connected to every pivot table so all charts filter together
🛠️ Skills Demonstrated
Area	Excel features
Data cleaning	Remove Duplicates, Find & Replace, text formatting
Data preparation	IF formulas, grouping data into categories
<img width="410" height="254" alt="image" src="https://github.com/user-attachments/assets/304f1802-2d5d-4532-8d1a-3fc4f909b38c" />

5.💡 Key Insights

Income: customers who bought a bike had a noticeably higher average income than those who did not, across both genders.
Age: middle-aged customers (roughly 31 to 54) accounted for the most bike purchases, ahead of the younger and older groups.
Commute distance: the shortest commutes (0 to 1 miles) had the most purchases, and purchases generally fell as the distance grew, with the 10+ miles group buying the least.
Interactivity: the slicers (Marital Status, Region, Education) let you check whether these patterns hold within each customer segment.

6. 📂 Repository Contents
bike_sales_dashboard.xlsx: the final workbook (raw data, cleaned data, pivot tables, dashboard)
README.md: project documentation

7.🙏 Credits

Dataset and tutorial by Alex The Analyst.

Analysis	Pivot tables
Visualization	Pivot charts, conditional formatting
Reporting	Interactive dashboard with slicers
