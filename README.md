# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 - Final Implementation

Successfully implemented incremental data loading
and Change Data Capture (CDC) using Python,
PostgreSQL and dbt.

## Final Results

- All four TODOs completed.
- Python unit tests: 9 passed.
- dbt build: 17 passed, 0 errors.
- Incremental loading verified.
- Idempotency verified.
- Atomic replacement implemented.
- Failure recovery and retry tested.
- January, February and March 2024 loaded.
- Final taxi trips: 6.
- Total fare amount: 103.00.
- CDC insert, update and delete implemented.
- CDC rollback and retry verified.
- Final CDC checkpoint: 6.

## Technologies Used

- Python
- PostgreSQL
- pgAdmin
- dbt
- uv
- Git and GitHub


## Final Verification - Submission 02

- Python unit tests: 9 passed.
- dbt build: 17 passed, 0 errors.
- Final taxi trips: 6.
- Final fare amount: 103.00.
- All three months return SKIP on rerun.
- Raw, fact and report totals reconcile.
- CDC rollback and replay verified.
- Final CDC checkpoint: 6.
- Source and target customer records match.