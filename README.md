# E-commerce Sales Data Warehouse & BI Solution

This is a university Data Warehousing and Business Intelligence project developed using an E-commerce Sales Dataset.

## Project Overview

The project focuses on transforming transactional e-commerce sales data into a structured data warehouse and building analytical reporting solutions for business intelligence.

The dataset contains approximately 100,000 sales transaction records across a one-year sales period. It includes customer purchases, products, referrals, devices, and time-based sales information.

## Dataset

- Dataset Name: E-commerce Sales Dataset
- Source: Kaggle E-commerce Sales Dataset
- Data Period: 1 year of sales transactions
- Data Format: SQL database files, CSV files, Excel files

## Data Warehouse Design

The data warehouse was designed using a star schema approach.

### Fact Table

- FactSales

### Dimension Tables

- DimProduct
- DimCustomer
- DimDate
- DimDevice
- DimReferral

## SSAS Cube Implementation

The project includes SSAS cube implementation using SQL Server Data Tools.

Key steps included:

- Creating an Analysis Services Multidimensional Project
- Configuring the data source
- Building the data source view
- Adding fact and dimension tables
- Configuring dimensions and measures
- Creating a Date hierarchy
- Deploying and processing the cube
- Validating the cube using SSDT and SQL Server Management Studio

## OLAP Operations

The project demonstrates the following OLAP operations:

- Roll-up
- Drill-down
- Slice
- Dice
- Pivot

## Power BI Reports

The reporting layer includes interactive Power BI reports such as:

- Matrix visual report
- Slicer-based interactive dashboard
- Drill-down report
- Drill-through report

## Tools and Technologies

- SQL Server
- SQL Server Data Tools
- SSAS
- Excel
- Power BI
- Data Warehousing
- Business Intelligence
- OLAP
- Star Schema

## Project Outcome

This project helped strengthen practical understanding of data warehouse modelling, multidimensional cube implementation, OLAP analysis, and interactive BI reporting for business decision-making.

## Author

Rathnayaka R S T H  
IT23843684
