# Documentation: olist_order_items_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
The olist_order_items_dataset table stores information about individual items within customer orders, including the order and product details, seller information, and shipping timelines. This data can be used to analyze sales performance, shipping efficiency, and revenue streams. By examining the price and freight value of each item, businesses can gain insights into their pricing strategies and shipping costs to inform future operational decisions.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| order_id | TEXT | True |  |
| order_item_id | BIGINT | True |  |
| product_id | TEXT | True |  |
| seller_id | TEXT | True |  |
| shipping_limit_date | TEXT | True |  |
| price | DOUBLE PRECISION | True |  |
| freight_value | DOUBLE PRECISION | True |  |
