# Documentation: olist_order_payments_dataset

**Schema:** `public`
**Generated:** 20260222_093911

## AI Description
This database table, olist_order_payments_dataset, stores information about payments made for orders, including the type of payment, number of installments, and payment value. The data is linked to specific orders through the order_id column, allowing for analysis of payment trends and patterns. By examining this data, businesses can gain insights into customer payment behavior and optimize their payment processing systems accordingly.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| order_id | TEXT | True |  |
| payment_sequential | BIGINT | True |  |
| payment_type | TEXT | True |  |
| payment_installments | BIGINT | True |  |
| payment_value | DOUBLE PRECISION | True |  |
