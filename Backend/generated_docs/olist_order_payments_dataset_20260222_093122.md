# Documentation: olist_order_payments_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
This database table, olist_order_payments_dataset, stores information about customer payments for orders, including the type of payment, number of installments, and payment value. The data is linked to specific orders through the order_id column, allowing for analysis of payment trends and behaviors. By tracking these payment details, businesses can gain insights into customer purchasing habits and optimize their payment processing systems.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| order_id | TEXT | True |  |
| payment_sequential | BIGINT | True |  |
| payment_type | TEXT | True |  |
| payment_installments | BIGINT | True |  |
| payment_value | DOUBLE PRECISION | True |  |
