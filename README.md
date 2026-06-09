# Sales Dashboard Project

## Overview

This project demonstrates a simple sales data pipeline built around Excel data preparation, cleaning, and loading into a PostgreSQL database for analysis and dashboarding.

Key highlights:
- Loads raw sales data from `sales_raw_500.xlsx`
- Cleans and processes the dataset in `project2.ipynb`
- Generates derived fields like `Profit`, `Year`, and `Month`
- Saves the cleaned output to `cleaning_data_project.csv`
- Loads the cleaned data into a PostgreSQL table named `sales_table`
- Includes a Power BI dashboard package in `SALES_DASHBOARD.pbix`

## Files in this Project

- `project2.ipynb` - Primary Jupyter notebook containing the data cleaning and database load workflow
- `sales_db.sql` - SQL file with example database query(s)
- `sales_raw_500.xlsx` - Raw sales dataset used as input
- `cleaning_data_project.xls` - Cleaned data export from the pipeline
- `SALES_DASHBOARD.pbix/` - Power BI dashboard package contents

## Data Preparation Workflow

The notebook performs the following steps:

1. Read raw sales data from `sales_raw_500.xlsx`
2. Drop duplicate rows
3. Convert `Order_Date` into a proper datetime format and remove invalid dates
4. Calculate `Profit` as `Sales - Cost`
5. Extract `Year` and `Month` from the order date for time-based reporting
6. Save the cleaned dataset as `cleaning_data_project.csv`
7. Connect to PostgreSQL and upload the cleaned dataset to a table named `sales_table`

## Database Configuration

The notebook uses SQLAlchemy to connect to PostgreSQL. The sample connection details in `project2.ipynb` are:

- Host: `localhost`
- Port: `5432`
- Database: `salse_db`
- Username: `postgres`
- Password: `yourPass`

> Note: Update these connection settings before running the notebook in your environment.

## How to Run

1. Install required Python packages:
   - `pandas`
   - `sqlalchemy`
   - `psycopg2`

2. Open `project2.ipynb` in Jupyter or VS Code Notebook.
3. Run each cell sequentially to clean the data and load it into PostgreSQL.
4. Verify the loaded data in the `sales_table` table.

## Suggested Improvements

- Add explicit dependency management such as `requirements.txt`
- Parameterize database credentials for better security
- Add data validation and summary statistics after cleaning
- Build a full Power BI report using the data in PostgreSQL or the cleaned CSV

## Project Summary

This project is a good starting point for building a sales analytics workflow. It combines data cleaning, transformation, and database integration, and it is ready to support a dashboarding layer with Power BI or another BI tool.
