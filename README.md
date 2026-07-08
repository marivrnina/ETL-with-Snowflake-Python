# ETL with Snowflake and Python

An ETL pipeline that cleans a raw dataset in Python and loads it into a Snowflake data warehouse.

## Overview
This project takes the Global YouTube Statistics dataset, cleans and standardizes it in pandas, then loads the final table into Snowflake using SQLAlchemy. It covers the core ETL pattern: extract from a flat file, transform with systematic null-handling and type correction, and load into a cloud data warehouse — then verify the load with a query back against Snowflake.

## Data
- Source: Global YouTube Statistics.csv
- Notes: dataset included missing values across multiple columns (category, country, channel type, subscriber/view metrics, demographic and economic indicators), each handled with a column-appropriate strategy rather than a blanket fill

## Tools and technologies
- Python (pandas)
- SQLAlchemy
- Snowflake (snowflake-connector-python, snowflake-sqlalchemy)

## Methodology
1. **Extract** — load the raw CSV into a pandas DataFrame
2. **Transform**
   - Fill categorical fields (category, country, channel type) with "Unknown" where missing
   - Fill numeric fields (subscriber/view counts, ranks, economic indicators) with the column median
   - Fill created_month with the column mode, since it's categorical by nature
   - Correct data types (e.g., casting year and date fields to integers after filling)
3. **Load** — write the cleaned DataFrame into Snowflake as a new table (`youtube_global_stats`) using `to_sql`, replacing any existing table with the same name
4. **Verify** — query the row count back from Snowflake to confirm the load completed successfully

## Results
- Final cleaned table loaded into Snowflake: `youtube_global_stats`
- 995 rows successfully loaded and verified via a row-count query against the live warehouse
- Zero remaining nulls across all columns after the transform step

## How to run this project
1. Clone the repository: `git clone [url]`
2. Install dependencies: `pip install pandas sqlalchemy snowflake-sqlalchemy snowflake-connector-python`
3. Set your Snowflake credentials as environment variables (do not hardcode them):
