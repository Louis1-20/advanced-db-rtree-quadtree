# R-tree vs. Quadtree vs. Sequential Scan

**INFO9016-1 – Advanced Databases (Fall 2026)**
Margaux Brühl & Louis Pequet

This repository contains the code, data and results of our project on the performance of spatial indexes in PostgreSQL/PostGIS. We study **in which scenarios R-tree (GiST) and Quadtree (SP-GiST) indexes improve range-query performance compared to sequential scans on static point datasets, and how this trades off against their storage overhead**.

The analyses vary three factors: the **dataset size**, the **query selectivity** (search radius) and the **data density** (low- and high-density regions). The full methodology and the discussion of the results are given in the report.

## Repository structure (of the group4a_codes_and_results.zip folder)

```
.
├── common.py           # shared parameters and functions (dataset geometry, queries, warm-up)
├── gen_data.py         # generates the synthetic datasets and loads them into PostgreSQL
├── bench_main.py       # general range-query benchmark (objectives O1, O2, O3)
├── bench_tipping.py    # fine-grained tipping-point benchmark (objective O2)
├── storage_o4.py       # index storage measurement (objective O4)
├── visualization.py    # produces all the figures from the result files
├── data/               # generated datasets (CSV)
├── res_tinker/         # raw and aggregated results obtained on the ASUS Tinker Board 2S
└── plot/               # all generated figures (PDF)
```

## Requirements

Versions used for the results reported in the report:

- PostgreSQL 13.23 with PostGIS 3.1.1
- Python 3.9.2 with `numpy` 2.0.2, `pandas` 2.3.3, `psycopg` (with `psycopg-binary`) 3.2.13 and `matplotlib`

```bash
pip install numpy pandas "psycopg[binary]" matplotlib
```

## Setup

Create the database and enable PostGIS:

```bash
createdb evbench
psql -d evbench -c "CREATE EXTENSION postgis;"
```

The scripts connect to `postgresql://postgres:postgres@localhost:5432/evbench` by default. Another connection string can be given with the `EV_DSN` environment variable or the `--dsn` option of each script.

## Running the experiments

Run the scripts in this order:

```bash
python gen_data.py --kmin 0 --kmax 8   # datasets from 11,000 to 2,816,000 points
python bench_main.py                   # -> main_results.csv, main_results_summary.csv
python bench_tipping.py                # -> tipping_results.csv, tipping_results_summary.csv, tipping_results_bis.csv
python storage_o4.py --kmax 8          # -> results_o4.csv
python visualization.py                # -> figures in plot/
```

Notes:

- The query benchmarks only use the six smallest datasets (11,000 to 352,000 points); the larger ones are only used for the storage measurements.
- All datasets, query centers and task orders are generated with **fixed random seeds**, so the datasets can be regenerated identically.
- On a single-board computer such as the Tinker Board, the benchmarks take a long time to run. A subset of dataset sizes can be selected with the `--n` option, e.g. `python bench_main.py --n 11000,22000`.
- `visualization.py` reads the result files from `res_tinker/`.

## Results

The `res_tinker/` folder contains, for each benchmark, the raw measurements of every executed query (including the execution plan chosen by PostgreSQL) and the aggregated results used in the report. The `plot/` folder contains all the generated figures, including some that are not shown in the report to avoid redundancy.

## Use of AI

AI assistants were used during this project, in particular to generate most of the code. Details are given in the AI-use declaration of the report.
AI assistants also fully wrote this README.
