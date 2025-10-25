# market-data-pipeline

**Goal:** Show data-engineering ability with financial data flow.

**Core features**

* Daily cron that fetches OHLCV and fundamental data via API.
* Cleans and stores into Postgres or DuckDB.
* Includes schema evolution and partitioning for large datasets.
* Exposes REST API (`/price?ticker=AAPL`) using FastAPI.
* Logs ETL performance and errors.

**Stack:** Python, FastAPI, SQLAlchemy, Postgres, Docker, Airflow/n8n
**Showcases:** scalable pipelines, reliability, database engineering.
