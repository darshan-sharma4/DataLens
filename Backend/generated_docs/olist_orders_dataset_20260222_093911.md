# Documentation: olist_orders_dataset

**Schema:** `public`
**Generated:** 20260222_093911

## AI Description
This database table, olist_orders_dataset, stores information about customer orders, including the order status, purchase timestamp, and delivery details. The data provides insights into the order fulfillment process, from purchase to delivery, and can be used to analyze customer behavior and optimize business operations. By tracking order status, delivery dates, and customer interactions, businesses can improve their customer service and overall e-commerce experience.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| order_id | TEXT | True |  |
| customer_id | TEXT | True |  |
| order_status | TEXT | True |  |
| order_purchase_timestamp | TEXT | True |  |
| order_approved_at | TEXT | True |  |
| order_delivered_carrier_date | TEXT | True |  |
| order_delivered_customer_date | TEXT | True |  |
| order_estimated_delivery_date | TEXT | True |  |
