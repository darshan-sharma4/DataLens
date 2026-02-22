# Documentation: table_summaries

**Schema:** `datalens`
**Generated:** 20260222_093855

## AI Description
The table_summaries database table is a centralized repository that stores metadata about various database tables, including their schema, name, and connection details. This table provides a single source of truth for table summaries, enabling efficient querying and analysis of database structures. By storing metadata in a structured format, the table_summaries table facilitates data discovery, cataloging, and visualization, making it easier to understand and work with complex datasets.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| id | INTEGER | False | nextval('datalens.table_summaries_id_seq'::regclass) |
| connection_hash | VARCHAR(64) | False |  |
| schema_name | VARCHAR(128) | False |  |
| table_name | VARCHAR(128) | False |  |
| full_name | VARCHAR(256) | False |  |
| metadata_json | TEXT | True |  |
| ai_description | TEXT | True |  |
| version | INTEGER | True |  |
| created_at | TIMESTAMP | True | CURRENT_TIMESTAMP |

## Primary Keys
- `id`
