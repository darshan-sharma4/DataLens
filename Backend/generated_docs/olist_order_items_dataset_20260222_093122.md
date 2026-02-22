# Documentation: olist_order_items_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
This database table, olist_order_items_dataset, stores information about individual items within customer orders, including details such as order and product identifiers, seller information, and financial data like price and freight value. The data in this table can be used to analyze sales trends, monitor shipping performance, and optimize pricing strategies. By examining the relationships between these variables, businesses can gain valuable insights into their operations and make data-driven decisions to improve customer satisfaction and revenue growth.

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
