# World football transfer market: LaLiga in context

**Course:** MADSC102 — Unlocking the Power of Big Data
**Student:** Marcos Padierna
**Platform:** Databricks Free Edition (PySpark, SQL, Delta tables, dashboard)

## Data
Kaggle: Football Data from Transfermarkt (clubs.csv and competitions.csv)
https://www.kaggle.com/datasets/davidcariboo/player-scores

## Questions
1. Which leagues are net buyers and which are net sellers?
2. Which leagues depend most on foreign players, and where does LaLiga rank?
3. Do clubs with more international players spend more?

## Steps
1. Ingestion: CSV files uploaded to a volume and saved as Delta tables (clubs_raw, competitions_raw).
2. Cleaning: data types, unused columns removed, dissolved clubs and national-team competitions removed, transfer balance converted to a number (clubs_clean, competitions_clean).
3. Final table: current season only, each club joined with its league (clubs_final, 528 clubs, 31 leagues).
4. Exploration with PySpark.
5. SQL analysis: 3 questions.
6. Dashboard with charts and filters.

