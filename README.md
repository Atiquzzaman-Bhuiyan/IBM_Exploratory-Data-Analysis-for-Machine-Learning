# IBM Exploratory Data Analysis for Machine Learning

Coursework notebook(s) from IBM's *Exploratory Data Analysis for Machine Learning* course, covering how to connect to and read data from a SQL database as a first step in an ML workflow.

## Contents

- **`01a_DEMO_Reading_Data.ipynb`** — Reading Data
  - Creates a `sqlite3` connection to a sample SQLite database (`data/classic_rock.db`)
  - Reads records into `pandas` DataFrames with `pandas.read_sql`
  - Runs SQL queries (including `GROUP BY` / aggregate queries) against the `rock_songs` table
  - Demonstrates common `read_sql` parameters: `coerce_float`, `parse_dates`, and `chunksize` for streaming results in batches
- **`data/classic_rock.db`** — sample SQLite database used by the notebook

## Setup

```bash
pip install pandas
```

Then open `01a_DEMO_Reading_Data.ipynb` in Jupyter and run the cells top to bottom. The database is already included in `data/`, so no download step is required.
