# Construction-Project-Cost-Analysis
### An Excel Project dashboard analysing construction project Budget and cost

## Introduction
Construction projects require careful budget planning, cost monitoring, and financial management to ensure that resources are used effectively. However, when project costs are not properly monitored, unexpected expenses and budget overruns can affect project progress and completion.
This project examines a simulated $100 million construction project that stalled before completion, using Microsoft Excel to explore its budget and expenditure patterns.

## Problem Statement
A construction project with an initial budget of $100 million stalled after the completion of only three out of eight planned phases. With $70 million already spent and five phases remaining, there is a need to understand how the available budget was utilised and identify the factors contributing to increased project costs.
The analysis aims to highlight budget overruns, major areas of expenditure, and the financial position of the unfinished project.

## Project Overview
This project analyses the planned budget and actual funds spent, identifies the materials with the highest costs and suppliers with the highest purchase values, examines the year with the highest expenditure, and analyses project phases that exceeded their allocated budgets.
The goal is to understand how the project budget was utilised, identify major cost areas, and provide insights that can support better financial planning and project decision-making.

## Data Source
The dataset used for this project is a simulated construction project dataset generated using AI for data analysis and dashboard development purposes.

## Time period: 
February 2024 to March 2026
## Data Size: 
93 rows and 14 columns

## Key Column fields
•	**Date:** Date of the project transaction.

•	**Project Phase:** Stage of construction associated with the transaction.

•	**Activity:** Specific construction task or work carried out within a project phase.

•	**Material Purchased:** Construction material acquired.

•	**Supplier:** Vendor responsible for supplying the materials.

•	**Quantity:** Number of units of materials purchased.

•	**Total Cost:** Total amount spent on the materials.

•	**Planned Budget:** Amount originally allocated for the project phase.

•	**Actual Cost:** Amount spent on the project phase.

•	**Variance:** Difference between the planned budget and actual cost.

•	**Status:** Indicates whether the project phase is within budget, over budget, or not started.

## Data Cleaning and Preparation
The dataset was reviewed and prepared in Microsoft Excel for analysis and dashboard development. This involved reviewing data formats for consistency, checking numerical fields, and ensuring the dataset was properly structured for analysis.

A calculated Status column was also created using an IF statement to classify project phases based on their budget performance, identifying phases that were within budget, over budget, or not started.

## Analytics and Calculations
 key calculations were performed in Excel to generate meaningful insights
 
 Status column calculation: =IF(N22=0, "Not Started", IF(O22<0, "Over Budget", "Within Budget"))
 
  The formula classifies each project phase as:
  
•	**Not Started:** Actual Cost is zero.

•	**Over Budget:** Actual Cost has exceeded the Planned Budget.

•	**Within Budget:** Actual Cost is equal to or below the Planned Budget.

## KPI PivotTables
Seperate pivotTables were used to summarise the key performance indicators displayed on the dashboard. Below are screenshot of the Kpi PivotTables

## 1. Total Planned Budget

  This pivotTable summarises the total budget allocated to the construction project
  ![Total planned budget](planned_budget<img width="286" height="168" alt="Planned_buget" src="https://github.com/user-attachments/assets/bd4ae51e-d5e4-4881-8b17-95337486044e" />





