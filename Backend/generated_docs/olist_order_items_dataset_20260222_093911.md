# Documentation: olist_order_items_dataset

**Schema:** `public`
**Generated:** 20260222_093911

## AI Description
This database table, olist_order_items_dataset, stores information about individual items within customer orders, including the order and product details, seller information, and shipping timelines. The data also includes financial details such as the price of the item and the freight value, allowing for analysis of order profitability and shipping costs. By analyzing this data, businesses can gain insights into customer purchasing behavior, optimize their shipping and pricing strategies, and improve their overall e-commerce operations.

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
