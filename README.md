# Healthcare Admissions & Revenue Analytics Dashboard

An interactive Power BI dashboard analyzing healthcare revenue, patient admissions, department performance and insurance distribution, built on a MySQL database.

## Tools Used
MySQL | Power BI | Power Query | DAX | Data Modeling

## Project Overview
- Built the healthcare database in MySQL and loaded 500 records.
- Cleaned and transformed the data using Power Query.
- Designed the data model (1 fact table and 10 dimension tables).
- Created DAX measures and interactive dashboards for revenue, admissions, department performance and insurance analysis.

## Data Model
![Data Model](screenshots/data-model.png)

## KPIs (DAX Measures)
- Total Revenue
- Total Admissions
- Total Patients
- Average Cost per Admission

## Dashboard Preview
![Dashboard](screenshots/dashboard.png)

## Key Insights
- Top-performing departments by revenue: (write yours)
- Admission trend over time: (write yours)
- Insurance type with the highest share: (write yours)

## Repository Files
- `Healthcare_Snowflake_500.sql`: MySQL script to create the database and tables
- `healthcare_db.pbix`: Power BI report file
- `screenshots/`: dashboard and data model images

## How to Run
1. Run the SQL script in MySQL Workbench.
2. Open the `.pbix` file in Power BI Desktop.
3. Update the data source to your local MySQL server and refresh.
