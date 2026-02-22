# Documentation: dq_results

**Schema:** `datalens`
**Generated:** 20260222_093911

## AI Description
The dq_results table is a data repository that stores data quality results for various database connections, capturing essential information such as schema and table names, row counts, and data quality metrics in JSON format. This table serves as a central hub for monitoring and tracking data quality issues across different database connections. By storing data quality results in a single location, the dq_results table enables data analysts to easily access and analyze data quality trends and patterns over time.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| id | INTEGER | False | nextval('datalens.dq_results_id_seq'::regclass) |
| connection_hash | VARCHAR(64) | False |  |
| schema_name | VARCHAR(128) | False |  |
| table_name | VARCHAR(128) | False |  |
| row_count | INTEGER | False |  |
| dq_json | TEXT | True |  |
| version | INTEGER | True |  |
| created_at | TIMESTAMP | True | CURRENT_TIMESTAMP |

## Primary Keys
- `id`
