# Documentation: table_summaries

**Schema:** `datalens`
**Generated:** 20260222_093122

## AI Description
The table_summaries database table is a central repository for storing and managing metadata about various database tables, including their schema, name, and connection details. This table enables efficient tracking and versioning of database tables, facilitating data analysis and management. By storing additional information such as AI-generated descriptions and metadata in JSON format, the table_summaries table provides a comprehensive overview of the database structure and content.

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
