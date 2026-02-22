# Documentation: olist_customers_dataset

**Schema:** `public`
**Generated:** 20260222_093911

## AI Description
The olist_customers_dataset table stores information about customers, including their unique identifiers, location details such as zip code prefix, city, and state. This data can be used to analyze customer demographics and geographical distribution, helping businesses to tailor their marketing strategies and improve customer engagement. By leveraging this customer data, companies can gain valuable insights into their target audience and make informed decisions to drive business growth.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| customer_id | TEXT | True |  |
| customer_unique_id | TEXT | True |  |
| customer_zip_code_prefix | BIGINT | True |  |
| customer_city | TEXT | True |  |
| customer_state | TEXT | True |  |
