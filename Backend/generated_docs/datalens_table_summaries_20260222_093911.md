# Documentation: table_summaries

**Schema:** `datalens`
**Generated:** 20260222_093911

## AI Description
The datalens.table_summaries database table stores metadata about tables from various connections, including schema and table names, allowing for efficient tracking and analysis of data sources. This table enables data administrators to manage and describe their data assets, including AI-generated descriptions and versioning information. By centralizing this metadata, the table_summaries table facilitates data discovery, governance, and optimization across the organization.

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
