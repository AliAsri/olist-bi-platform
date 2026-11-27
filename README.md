# Olist e-commerce BI platform — Python ETL, PostgreSQL star schema, Power BI

Master's project (MSc Big Data & AI, Ibn Tofail University). Detailed French documentation: [docs/README_FR.md](docs/README_FR.md).

## Problem

The public Olist dataset (Brazilian e-commerce) is spread across 9 CSV files. Business users need one consistent model
to follow sales, delivery delays and customer satisfaction, and to spot customers who stop ordering.

## What I built

- **ETL in Python** (`etl/`): extract 9 sources, clean and conform them, build dimensions, load in order
  (dimensions then facts) with SQLAlchemy/psycopg2 — 250,399 records loaded across all tables.
- **Star schema in PostgreSQL** (`warehouse/create_tables.sql`): 5 dimensions (customer, product, seller, date,
  location) and a fact table of 99,441 orders.
- **Power BI reporting**: sales, delivery times and customer satisfaction.
- **Streaming extension** (`kafka/`): producers for orders, payments and user events, and a consumer writing to PostgreSQL.
- **Inactivity score** (`ml/churn_prediction.ipynb`): Random Forest (200 trees) predicting customers inactive for
  more than 180 days.

## Results

| Item | Value |
|---|---|
| Orders in the fact table | 99,441 |
| Records loaded (all tables) | 250,399 |
| Inactivity model, test set (19,888 customers) | ROC-AUC 0.773, F1 0.774, accuracy 0.700 |

**Limits.** The target is a recency proxy (no order for more than 180 days at the reference date), not observed churn.
71.5 % of customers are labelled inactive, so the accuracy (70.0 %) is below the majority baseline; ROC-AUC and F1
are the meaningful metrics. A time-based split would be needed for an operational churn model.

## Run

```powershell
pip install -r requirements.txt
$env:PGPASSWORD = "<your-postgres-password>"   # read by config.py
psql -U postgres -f warehouse/create_tables.sql
python etl/run_etl.py
```

Download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and set the data folder in `config.py`.

## Stack

Python · pandas · SQLAlchemy · PostgreSQL · SQL · Power BI · DAX · Apache Kafka · scikit-learn

## Author

Mohamed-Ali ASRI — [LinkedIn](https://linkedin.com/in/mohamed-ali-asri)
