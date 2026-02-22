# Documentation: olist_geolocation_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
The olist_geolocation_dataset table stores geographic location data, including zip code prefixes, latitude and longitude coordinates, and city and state names, to provide a comprehensive mapping of locations. This data can be used to analyze and visualize geographic trends and patterns, and to inform business decisions related to location-based marketing, logistics, and customer targeting. By linking geolocation data to customer information and sales data, businesses can gain valuable insights into regional preferences and behaviors.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| geolocation_zip_code_prefix | BIGINT | True |  |
| geolocation_lat | DOUBLE PRECISION | True |  |
| geolocation_lng | DOUBLE PRECISION | True |  |
| geolocation_city | TEXT | True |  |
| geolocation_state | TEXT | True |  |
