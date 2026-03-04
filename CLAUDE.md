# CLAUDE.md — Análisis de Peajes Colombia

This file provides context and conventions for AI assistants working in this repository.

---

## Project Overview

This is a **Big Data batch-processing project** that analyzes 98,306 toll-road transaction records from Colombia (2014–2022). The pipeline runs on **Apache Spark (PySpark)** over **Hadoop HDFS** and produces cleaned, aggregated, and enriched datasets as its primary output.

The repository stores the **output artifacts** of the pipeline. The main processing script (`analisis_peajes.py`) must be executed externally via `spark-submit`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Processing engine | Apache Spark 3.x (PySpark) |
| Distributed storage | Hadoop 3.x HDFS + YARN |
| Language | Python 3.12 |
| Runtime | Java 17 |
| Output formats | CSV (Spark partitioned), Parquet (Snappy-compressed) |

---

## Repository Structure

```
analisis-peajes-colombia/
├── CLAUDE.md                              # This file
├── README.md                              # Project documentation (Spanish)
├── _SUCCESS                               # Spark job success marker (root job)
├── part-00000-e71235d0-...c000.csv        # Raw/intermediate data file
│
├── datos_limpios.csv/                     # Cleaned dataset — CSV (2 partitions)
│   ├── _SUCCESS
│   ├── part-00000-*.csv
│   └── part-00001-*.csv
│
├── datos_limpios.parquet/                 # Cleaned dataset — Parquet/Snappy (2 partitions)
│   ├── _SUCCESS
│   ├── part-00000-*.snappy.parquet
│   └── part-00001-*.snappy.parquet
│
├── analisis_por_peaje.csv/                # Aggregated metrics per toll station (1 partition)
│   ├── _SUCCESS
│   └── part-00000-*.csv
│
├── analisis_por_categoria.csv/            # Aggregated metrics per vehicle category (1 partition)
│   ├── _SUCCESS
│   └── part-00000-*.csv
│
├── analisis_temporal.csv/                 # Monthly time-series analysis (1 partition)
│   ├── _SUCCESS
│   └── part-00000-*.csv
│
└── resumen_estadistico.csv/               # Descriptive statistics summary (1 partition)
    ├── _SUCCESS
    └── part-00000-*.csv
```

> **Note:** Each directory ending in `.csv/` or `.parquet/` is a **Spark output directory**, not a single file. Spark writes one `_SUCCESS` marker plus one or more `part-NNNNN-*.csv` data files per partition.

---

## Data Schema

### Source Dataset (`peajes_colombia.csv` on HDFS `/Tarea3/`)

| Column | Type | Description |
|---|---|---|
| `IdPeaje` | int | Unique toll station identifier (1–185) |
| `Peaje` | string | Toll station name |
| `IdCategoriaTarifa` | string | Vehicle/tariff category code (e.g. `I`, `II`, `III`, `E1-III`, `IE`, `POLCA`) |
| `FechaDesde` | date | Tariff validity start date |
| `FechaHasta` | date | Tariff validity end date |
| `ValorTarifa` | int | Toll fare in Colombian pesos (COP) |
| `Trafico` | int | Number of paying vehicles |
| `TraficoEvasores` | int | Number of vehicles that evaded payment (nullable) |
| `TraficoExentos787` | int | Vehicles exempt under Law 787 (nullable) |
| `Lat` | float | Toll station latitude |
| `Lon` | float | Toll station longitude |

### Derived Columns (added during processing)

| Column | Description |
|---|---|
| `TraficoTotal` | `Trafico + TraficoEvasores + TraficoExentos787` |
| `PorcentajeEvasores` | `(TraficoEvasores / TraficoTotal) * 100` |
| `PorcentajeExentos` | `(TraficoExentos787 / TraficoTotal) * 100` |
| `RecaudacionEstimada` | `Trafico * ValorTarifa` (estimated revenue in COP) |
| `Año` | Year extracted from `FechaDesde` |
| `Mes` | Month (1–12) extracted from `FechaDesde` |
| `CategoriaTarifa` | Tariff level: `Económica`, `Moderada`, `Alta` |
| `TipoVehiculo` | Vehicle class: `Livianos`, `Pesados`, `Especiales` |

### Vehicle Classification

| `TipoVehiculo` | Categories |
|---|---|
| Livianos | I, II |
| Pesados | III, IV, V |
| Especiales | All others (E1-III through VIIIE, EA, EC, EG, ER, IE, IEE, POLCA, etc.) |

---

## Output File Schemas

### `analisis_por_peaje.csv/`
```
Peaje, TraficoTotal, RecaudacionTotal, TarifaPromedio, TotalEvasores
```
One row per toll station. ~145 stations total.

### `analisis_por_categoria.csv/`
```
IdCategoriaTarifa, TipoVehiculo, NumRegistros, TraficoTotal, TarifaPromedio, RecaudacionTotal
```
One row per vehicle category code. ~47 categories.

### `analisis_temporal.csv/`
```
Año, Mes, TraficoTotal, RecaudacionTotal, PorcentajeEvasionPromedio
```
One row per year-month combination. Covers 2014–2022. Notable: COVID-19 lockdown visible in March–May 2020 (sharp traffic drops).

### `resumen_estadistico.csv/`
```
summary, IdPeaje, Peaje, IdCategoriaTarifa, ValorTarifa, Trafico, TraficoEvasores,
TraficoExentos787, Lat, Lon, TraficoTotal, PorcentajeEvasores, PorcentajeExentos,
RecaudacionEstimada, Año, Mes, CategoriaTarifa, TipoVehiculo
```
Rows: `count`, `mean`, `stddev`, `min`, `max` — standard Spark `.describe()` output.

---

## Running the Analysis

### Prerequisites

- Hadoop 3.x installed and configured
- Spark 3.x installed
- Python 3.12 with PySpark
- Java 17
- Input dataset at HDFS path `/Tarea3/peajes_colombia.csv`

### Start Services

```bash
start-dfs.sh && start-yarn.sh
jps   # verify: NameNode, DataNode, ResourceManager, NodeManager present
```

### Submit the Job

```bash
spark-submit analisis_peajes.py
```

### Interactive / Development Mode

```bash
pyspark
>>> exec(open('analisis_peajes.py').read())
```

### Check Results

```bash
hdfs dfs -ls /Tarea3/Resultados_Peajes_Colombia/
```

---

## Key Data Facts

- **Total records:** 98,306 after deduplication/cleaning
- **Toll stations:** ~145 named stations across Colombia
- **Time range:** January 2014 – December 2022
- **Fare range:** 0 COP (exempt categories like POLCA) to 142,700 COP
- **Average fare:** ~17,332 COP
- **Average traffic per record:** ~19,697 vehicles
- **Top stations by revenue:** ANDES, GUARNE, CHUSACA, CHINAUTA, PIPIRAL
- **COVID impact:** March–May 2020 traffic collapsed; April 2020 RecaudacionTotal ≈ 225,257 (vs. ~264M in Jan 2020)

---

## Processing Pipeline Summary

```
Raw CSV (HDFS)
    │
    ▼
1. Load & infer schema
    │
    ▼
2. Clean:
   - Drop exact duplicates
   - Cast types (dates, numerics)
   - Handle nulls in TraficoEvasores, TraficoExentos787
    │
    ▼
3. Transform (add derived columns):
   - TraficoTotal, PorcentajeEvasores, PorcentajeExentos
   - RecaudacionEstimada
   - Año, Mes (from FechaDesde)
   - CategoriaTarifa, TipoVehiculo
    │
    ▼
4. Write datos_limpios (CSV + Parquet)
    │
    ▼
5. Aggregate analyses:
   - groupBy(Peaje)           → analisis_por_peaje.csv
   - groupBy(IdCategoriaTarifa) → analisis_por_categoria.csv
   - groupBy(Año, Mes)        → analisis_temporal.csv
   - describe()               → resumen_estadistico.csv
```

---

## Conventions & Notes for AI Assistants

1. **Output directories are Spark artifacts.** Do not attempt to edit or delete `_SUCCESS` files. Do not try to merge `part-*.csv` files unless explicitly requested.

2. **The main script is not in this repo.** `analisis_peajes.py` is referenced in the README but is not committed. It must be created or obtained separately before the pipeline can be re-run.

3. **Encoding note.** Some CSVs contain ISO-8859-1 encoded characters (e.g., accented letters like `BOGOTÁ`, `EL KORÁN`). When reading with pandas or other tools, use `encoding='latin-1'` or `encoding='iso-8859-1'`.

4. **No test suite exists.** This is an academic/exploratory data project. There is no pytest, unittest, or any CI/CD configuration.

5. **No Python dependency file exists.** There is no `requirements.txt`, `pyproject.toml`, or `Pipfile`. PySpark is the only runtime dependency and is expected to be installed as part of the Spark distribution.

6. **Language.** All documentation, variable names, column names, and comments are in Spanish. Maintain this convention when adding code or documentation.

7. **Spark write semantics.** Results are written with `coalesce(1)` or `repartition(1)` for the aggregated outputs (single partition files), and with default parallelism (2 partitions) for the full cleaned dataset.

8. **Git branch convention.** Active development branches use the pattern `claude/<session-id>` as specified in task assignments.

---

## Author & Context

**Jhon Pinzón Rodriguez**
Universidad Nacional Abierta y a Distancia (UNAD)
Course: Big Data y Análisis de Datos Distribuidos
Date: October 2025 | Version: 1.0
