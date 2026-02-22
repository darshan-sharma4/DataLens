# Documentation: olist_geolocation_dataset

**Schema:** `public`
**Generated:** 20260222_093911

## AI Description
The olist_geolocation_dataset table is a collection of geographic location data, providing details such as zip code prefixes, latitude and longitude coordinates, and city and state names. This dataset appears to be related to mapping and location-based services, potentially used for logistics, transportation, or other location-dependent business applications. By storing and analyzing this geolocation data, businesses can gain insights into regional trends, customer behavior, and operational efficiency.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| geolocation_zip_code_prefix | BIGINT | True |  |
| geolocation_lat | DOUBLE PRECISION | True |  |
| geolocation_lng | DOUBLE PRECISION | True |  |
| geolocation_city | TEXT | True |  |
| geolocation_state | TEXT | True |  |
