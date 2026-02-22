# Documentation: olist_geolocation_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
The olist_geolocation_dataset table stores geographic location data, including zip code prefixes, latitude and longitude coordinates, and city and state names. This information can be used to map and analyze the locations of customers, businesses, or other entities, providing valuable insights for marketing, logistics, and other business purposes. By leveraging this data, organizations can better understand their target markets and make informed decisions about resource allocation and strategic planning.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| geolocation_zip_code_prefix | BIGINT | True |  |
| geolocation_lat | DOUBLE PRECISION | True |  |
| geolocation_lng | DOUBLE PRECISION | True |  |
| geolocation_city | TEXT | True |  |
| geolocation_state | TEXT | True |  |
