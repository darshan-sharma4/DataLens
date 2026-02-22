# Documentation: olist_sellers_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
The olist_sellers_dataset table stores information about individual sellers, including their unique identifier, geographic location details such as zip code prefix, city, and state. This data can be used to analyze seller distribution, identify trends, and inform business decisions related to sales and marketing strategies. By tracking seller locations, the company can better understand its market reach and opportunities for growth and expansion.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| seller_id | TEXT | True |  |
| seller_zip_code_prefix | BIGINT | True |  |
| seller_city | TEXT | True |  |
| seller_state | TEXT | True |  |
