# Analise-de-Vendas-e-Performance-da-Global-Superstore
This project explores the Global Superstore dataset using advanced Excel techniques to clean, transform, and analyze sales and returns data. The goal was to support management with clear insights and create an interactive dashboard answering key business questions.

[Download do ficheiro Excel](https://docs.google.com/spreadsheets/d/1VBcOia73vJRcu4zGXXZPARvUQ9FUAGYU/edit?usp=sharing&ouid=103216580836256875001&rtpof=true&sd=true)

## Data was extracted from three worksheets:
- Orders
- Returns
- People

## Technical Work Performed
- Structured tables (Format as Table) in all worksheets
- Remove duplicates to clean repeated return records
- VLOOKUP / XLOOKUP to:
  - Add the Regional Supervisor to the Orders sheet
  - Match returns orders from the Returns sheet
- CONCAT / operator to combine fields such as OrderID + Market
- Conditional Formatting to detect inconsistencies and duplicates
- IF(), IFS(), IFERROR() for business logic and error handling
- SUMIFS() to compute Net Sales, Net Profit, Net Quantity and Cost of Sales after returns
- Pivot Tables and Pivot Charts for each business question
- Dashboard to bring all insights together

## Business Goal
- Understand profitability across markets, categories, and time
- Detect inefficiencies or markets with high returns rates
- Identify growth opportunities
- Monitor KPIs dynamically through a dashboard

## Business Questions Answered
- Distribution of order quantities by Markets
- Profitability categories based on profit %
- Total orders and profit per year
- Monthly profit distribution
- Item ordered by Category and Market

## Dashboard
![Global Superstore Dashboard](dashboard/GlobalSuperstore_Dashboard.png)

