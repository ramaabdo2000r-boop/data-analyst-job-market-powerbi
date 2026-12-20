# Data Analyst Job Market Insights | 2023

## Project Overview

An interactive Power BI report analyzing historical job postings from 2023 to understand skill demand, job posting trends, and remote work opportunities for Data Analyst and Senior Data Analyst roles.

## Dashboard

![Power BI Dashboard](dashboard.png)

## Key Insights

- Approximately 225,000 job postings analyzed.
- Approximately 58,000 distinct company names.
- 236 different skills identified.
- SQL was the most in-demand skill, followed by Excel and Python.
- SQL appeared in 59.77% of postings with available skill data.
- 6.96% of postings indicated remote work.

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization

## Project Workflow

1. Data cleaning and transformation using Power Query.
2. Creating separate Jobs, Skills, and Date tables.
3. Establishing one-to-many relationships.
4. Creating DAX measures and KPIs.
5. Designing interactive visualizations and slicers.
6. Identifying and interpreting key insights.

## Data Model

![Data Model](data_model.png)

The model uses active one-to-many relationships with a single cross-filter direction.

- Dates_PQ connects to Jobs through the posting date.
- Jobs connects to Skills through Job_ID.

## Saudi Arabia Analysis

![Saudi Arabia Dashboard](saudi_arabia.png)

- Total Job Postings: 953
- Distinct Company Names: 410
- Total Skills: 95
- Remote Job Postings: 1.68%

## Data Source

[Luke Barousse - Data Jobs Dataset (2023)](https://huggingface.co/datasets/lukebarousse/data_jobs)

## Limitations

- The findings reflect historical data from 2023, not the current job market.
- Skill demand percentages are calculated using postings with available skill data.
- Job counts represent posting records, not necessarily unique vacancies.
- Salary analysis was excluded due to limited salary data.

## Conclusion

This project demonstrates the end-to-end data analytics workflow, from data preparation and modeling to interactive reporting and communicating meaningful insights.
