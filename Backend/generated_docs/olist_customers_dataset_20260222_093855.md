# Documentation: olist_customers_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
The olist_customers_dataset table stores information about customers, including their unique identifiers, geographic locations, and contact details. This data can be used to analyze customer demographics, behaviors, and preferences, helping businesses to tailor their marketing strategies and improve customer engagement. By leveraging this data, companies can gain valuable insights into their customer base and make informed decisions to drive business growth.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| customer_id | TEXT | True |  |
| customer_unique_id | TEXT | True |  |
| customer_zip_code_prefix | BIGINT | True |  |
| customer_city | TEXT | True |  |
| customer_state | TEXT | True |  |
