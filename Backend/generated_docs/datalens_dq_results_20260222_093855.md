# Documentation: dq_results

**Schema:** `datalens`
**Generated:** 20260222_093855

## AI Description
The dq_results table stores data quality results for various database tables, including row counts and additional quality metrics in JSON format. This data is tracked over time, with each result associated with a specific database connection, schema, and table. The table provides a centralized repository for monitoring and analyzing data quality across different datasets and systems.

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
