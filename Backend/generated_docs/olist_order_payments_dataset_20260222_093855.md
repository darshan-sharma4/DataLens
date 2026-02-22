# Documentation: olist_order_payments_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
This database table, olist_order_payments_dataset, stores payment information for customer orders, including the type of payment, number of installments, and payment value. The data can be used to analyze payment trends and preferences, as well as to inform business decisions related to pricing and revenue management. By tracking payment details for each order, the company can better understand its customers' purchasing habits and optimize its payment processing systems.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| order_id | TEXT | True |  |
| payment_sequential | BIGINT | True |  |
| payment_type | TEXT | True |  |
| payment_installments | BIGINT | True |  |
| payment_value | DOUBLE PRECISION | True |  |
