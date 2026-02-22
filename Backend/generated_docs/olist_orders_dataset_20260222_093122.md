# Documentation: olist_orders_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
The olist_orders_dataset table stores information about customer orders, including the order status, purchase timestamp, and delivery details. This data can be used to track the lifecycle of an order, from purchase to delivery, and to analyze customer behavior and order fulfillment metrics. By leveraging this data, businesses can gain insights into their operational efficiency and identify areas for improvement to enhance the overall customer experience.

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
