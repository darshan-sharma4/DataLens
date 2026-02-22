# Documentation: dq_results

**Schema:** `datalens`
**Generated:** 20260222_093122

## AI Description
The dq_results table stores data quality assessment results for various database tables, including the connection details, schema and table names, row counts, and JSON-formatted data quality metrics. This table provides a centralized repository for tracking data quality over time, allowing for versioning and timestamping of results. By analyzing the data in this table, users can gain insights into the health and reliability of their data assets.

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
