# Documentation: olist_order_reviews_dataset

**Schema:** `public`
**Generated:** 20260222_093122

## AI Description
This database table, olist_order_reviews_dataset, stores customer review data for online orders, including review scores, comments, and timestamps. The data can be used to analyze customer satisfaction and sentiment towards their purchases, helping businesses to identify areas for improvement and optimize their customer service. By leveraging this data, companies can gain valuable insights into their customers' experiences and make data-driven decisions to enhance their overall e-commerce platform.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| review_id | TEXT | True |  |
| order_id | TEXT | True |  |
| review_score | BIGINT | True |  |
| review_comment_title | TEXT | True |  |
| review_comment_message | TEXT | True |  |
| review_creation_date | TEXT | True |  |
| review_answer_timestamp | TEXT | True |  |
