# Documentation: olist_customers_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
The olist_customers_dataset table stores information about customers, including their unique identifiers, geographic locations such as zip code prefix, city, and state. This data can be used to analyze customer demographics and behavior, helping businesses to better understand their target audience and tailor their marketing strategies. By leveraging this customer data, companies can make informed decisions to drive growth and improve customer engagement.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| customer_id | TEXT | True |  |
| customer_unique_id | TEXT | True |  |
| customer_zip_code_prefix | BIGINT | True |  |
| customer_city | TEXT | True |  |
| customer_state | TEXT | True |  |
