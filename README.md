# Real-Time-Retail-ETL-Data-Warehouse-Pipeline-
This is a prototype near-real-time data warehouse for Walmart's retail sales datat.

Large retailers want to react to shopping behaviour as it happens, for example to run dynamic promotions or personalised offers, rather than wait for an overnight batch load. The catch is that raw transaction records are thin. A purchase record only holds an order ID, a customer ID, a product ID, a quantity and a date. To be useful for analysis, each record has to be enriched with details from master data, such as the customer's gender, age, occupation and city, and the product's category, as it streams in.

The project solves this with HYBRIDJOIN, a stream–relation join algorithm designed for near-real-time warehousing, implemented from scratch in Python:

A producer thread streams over 550,000 transactions from a CSV into a stream buffer, the way live sales would arrive.
A separate join thread pulls batches from that buffer into a hash table with 10,000 slots. It keeps a doubly-linked-list queue so the oldest records are processed first, loads the matching master data into a disk buffer, and joins the two.
Each enriched record is loaded straight into the warehouse, freeing its hash-table slot for new incoming data, so the system keeps up with a continuous, bursty stream instead of waiting for the full dataset.

The warehouse is a MySQL star schema. A central Sales fact table (quantity, price, total sales) is linked to five dimensions: Customer, Product, Store, Supplier and Date. The Date dimension covers 2014–2021, with weekday/weekend, month and quarter attributes for time-based analysis.

On top of the warehouse sit 20 OLAP queries that use slicing, dicing, drill-down, ROLLUP and window functions. They answer questions like these:

Which products earn the most on weekdays versus weekends, month by month?
How do purchases vary by gender, age group and city category?
What is month-over-month sales growth for each product category?
Which products are most often bought together?
On which days did a product's sales spike to more than twice its average?

There's also a STORE_QUARTERLY_SALES view for fast access to store performance.

Finally, an interactive Streamlit + Plotly dashboard presents the results across four pages: a business overview with KPIs and revenue trends, customer analytics, product analytics, and a custom SQL runner for exploring the warehouse directly.

Tech stack: Python, pandas, multithreading, MySQL, Streamlit, Plotly
Steps to run this project:

pip install -r requirements.txt
Put customer_master_data.csv, product_master_data.csv and transactional_data.csv in the project folder.
Set your password: set DB_PASSWORD=yourpassword in Command Prompt, or $env:DB_PASSWORD="yourpassword" in PowerShell.
In MySQL: CREATE DATABASE walmart; USE walmart; SOURCE Create_Schema.sql;
python loading.py loads the customers.
python load1.py loads the products, stores and suppliers.
python date.py fills the date dimension.
python hybrid_join.py runs the join. It asks for your username and password.
SOURCE Queries.sql;
python -m streamlit run dashboard.py
