# Automated Google Analytics ETL Pipeline

**Tech Stack:** Python | PostgreSQL | Google Analytics API | Pandas

### 🚀 The Problem
Enterprise marketing teams needed a unified view of performance across **15+ different e-commerce store views**. The native Google Analytics interface didn't allow for cross-view aggregation or complex SQL querying.

### 💡 The Solution
I engineered a custom Python ETL pipeline that automates the extraction, transformation, and loading of granular data into an on-premise PostgreSQL warehouse.

### Key Architectural Highlights
* **High-Performance Loading:** Implemented PostgreSQL `COPY` command via `psycopg2` to bulk-load 100k+ rows in seconds, bypassing the latency of standard SQL inserts.
* **Idempotent Design:** Built storage procedures (`remove_dminus2`) to ensure data consistency and prevent duplication during re-runs.
* **Automated Auth:** Developed a "headless" OAuth2 flow to manage token refreshes automatically, enabling the script to run as a cron job.

### 🛠️ Code Snippet: Bulk Loading Strategy
```python
# Instead of slow row-by-row inserts, we use the COPY protocol
with open(csv_file_path, 'r') as f:
    cursor.copy_expert("COPY public.ga_data FROM STDIN WITH (FORMAT 'csv')", f)
