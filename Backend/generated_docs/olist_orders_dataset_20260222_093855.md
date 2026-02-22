# Documentation: olist_orders_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
Our company operates an e-commerce platform that manages and tracks customer orders from purchase to delivery. The olist_orders_dataset table stores key information about each order, including the customer, order status, and various timestamps related to the order's lifecycle. By analyzing this data, we can gain insights into our customers' shopping habits, optimize our order fulfillment process, and improve the overall customer experience.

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
