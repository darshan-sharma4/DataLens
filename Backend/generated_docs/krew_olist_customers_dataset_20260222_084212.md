# Documentation: krew.olist_customers_dataset

**Schema:** `public`
**Generated:** 20260222_084212

## AI Description
The olist_customers_dataset table stores information about customers, including their unique identifiers, location details such as zip code prefix, city, and state. This data can be used to analyze customer demographics and behavior, helping businesses to better understand their target market and tailor their services accordingly. By leveraging this data, companies can make informed decisions to improve customer engagement and drive business growth.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| customer_id | TEXT | True |  |
| customer_unique_id | TEXT | True |  |
| customer_zip_code_prefix | TEXT | True |  |
| customer_city | TEXT | True |  |
| customer_state | TEXT | True |  |
