# Real-Time Retail ETL & Data Warehouse Pipeline

A near-real-time data warehouse prototype for enriching and analyzing Walmart retail sales data using a Python implementation of the **HYBRIDJOIN** stream-relation join algorithm.

Large retailers need faster insight into customer behavior. This project enriches streaming transaction records with customer and product master data before loading them into a MySQL star schema, enabling timely OLAP analysis and interactive dashboards.

## Table of Contents

- [Overview](#overview)
- [How It Works](#how-it-works)
- [Data Warehouse Design](#data-warehouse-design)
- [OLAP Analysis](#olap-analysis)
- [Dashboard](#dashboard)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Running the Pipeline](#running-the-pipeline)
- [Example Questions](#example-questions)
- [Repository Status](#repository-status)

## Overview

A raw retail transaction contains only an order ID, customer ID, product ID, quantity, and date. It does not provide enough information for meaningful business analysis by itself.

This project turns incoming sales records into enriched facts by joining them with:

- Customer attributes such as gender, age, occupation, city category, and state
- Product attributes such as category and subcategory
- Store, supplier, and date dimensions

The resulting star schema supports operational-style reporting and analytical queries without waiting for a complete overnight batch process.

## How It Works

```text
Transactional CSV
       |
       v
Producer Thread --------> Stream Buffer
                            |
                            v
                     HYBRIDJOIN Engine
                     /               \
         10,000-slot Hash Table   Disk Master-Data Buffer
                     \               /
                      Enriched Facts
                            |
                            v
                    MySQL Data Warehouse
                            |
                            v
               OLAP Queries + Dashboard
```

1. **Stream ingestion** — A producer thread reads over 550,000 transaction records from a CSV and places batches into a stream buffer.
2. **Parallel join processing** — A join thread processes buffered batches and matches transaction IDs against customer and product master data.
3. **HYBRIDJOIN mechanics** — A hash table with 10,000 slots and a FIFO queue track pending records while the matching master data is loaded from disk.
4. **Fact loading** — Each enriched record is loaded into the warehouse immediately, freeing its hash-table slot for new data.
5. **Continuous processing** — The pipeline is designed to handle continuous, bursty streams rather than processing the full source dataset at once.

## Data Warehouse Design

The warehouse uses a MySQL star schema with one central fact table and five dimensions.

### Fact Table

**Sales**

- Quantity
- Price
- Total sales

### Dimension Tables

| Dimension | Purpose |
|---|---|
| Customer | Customer demographics and location attributes |
| Product | Product category and subcategory information |
| Store | Store details |
| Supplier | Supplier details |
| Date | Calendar attributes for time-based analysis |

The Date dimension covers 2014–2021 and includes weekday/weekend, month, quarter, and other calendar attributes.

## OLAP Analysis

The project includes 20 OLAP queries demonstrating common analytical operations:

- Slicing and dicing
- Drill-down analysis
- `ROLLUP` aggregations
- Window functions
- Month-over-month comparisons
- Time-based sales spikes
- Market-basket analysis

A `STORE_QUARTERLY_SALES` view provides convenient access to store-level quarterly performance.

## Dashboard

The interactive Streamlit and Plotly dashboard is divided into four areas:

1. **Business Overview** — KPIs, revenue trends, and high-level performance
2. **Customer Analytics** — Purchasing patterns across demographic groups
3. **Product Analytics** — Category, subcategory, and product performance
4. **SQL Console** — Custom SQL execution against the warehouse

## Technology Stack

- **Python** — Pipeline and join implementation
- **pandas** — Data preparation and transformation
- **Multithreading** — Concurrent stream production and join processing
- **MySQL** — Star-schema data warehouse
- **Streamlit** — Interactive web dashboard
- **Plotly** — Data visualizations

## Getting Started

### Prerequisites

- Python 3.8 or later
- MySQL Server
- MySQL client tools

### 1. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 2. Prepare the input datasets

Place the following CSV files in the project directory:

- `customer_master_data.csv`
- `product_master_data.csv`
- `transactional_data.csv`

### 3. Configure the database password

Set the database password through an environment variable.

**Windows Command Prompt:**

```cmd
set DB_PASSWORD=yourpassword
```

**Windows PowerShell:**

```powershell
$env:DB_PASSWORD="yourpassword"
```

**macOS/Linux:**

```bash
export DB_PASSWORD="yourpassword"
```

## Running the Pipeline

### 1. Create the warehouse schema

```sql
CREATE DATABASE walmart;
USE walmart;
SOURCE Create_Schema.sql;
```

### 2. Load dimension data

```bash
python loading.py
python load1.py
python date.py
```

### 3. Run the near-real-time join

```bash
python hybrid_join.py
```

The join script prompts for the MySQL username and password.

### 4. Execute the OLAP queries

```sql
SOURCE Queries.sql;
```

### 5. Launch the dashboard

```bash
python -m streamlit run dashboard.py
```

## Example Questions

The warehouse and dashboard can answer questions such as:

- Which products earn the most on weekdays versus weekends by month?
- How do purchases vary by gender, age group, and city category?
- What is month-over-month sales growth for each product category?
- Which products are most often purchased together?
- On which days did a product's sales exceed twice its average?
- How does quarterly sales performance compare across stores?

## Repository Status

The repository currently contains the project documentation only. The CSV datasets, Python scripts, SQL schema, OLAP query files, and dashboard source referenced in this README need to be added to the repository before the pipeline can be run directly.
