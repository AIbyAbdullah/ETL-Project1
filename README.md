# ETL Pipeline - Largest Banks Project

## What is this project?
This project extracts data of the world's largest banks from 【entity-Wikipedia¦canonical_name=Wikipedia】, transforms it with Python and Pandas, and loads it into SQL Server.

## Architecture
![ETL Diagram](architecture.png)

## ETL Steps
1. **Extract** - Get data from 【entity-Wikipedia¦canonical_name=Wikipedia】 with Requests + BeautifulSoup
2. **Transform** - Clean data and convert currency to EUR, GBP, INR
3. **Load** - Load clean data into SQL Server - Database: etl, Table: raw.banks

## Error Handling - Tested
I tested error handling by turning off the internet.
The pipeline tried 3 times, logged every error, and did not crash.
This log is kept as proof that error handling works.

## Tools Used
Python, Pandas, BeautifulSoup, Requests, SQL Server, SQLAlchemy, PyODBC

## How to Run
pip install -r requirements.txt
Run etl.ipynb - Restart + Run All
