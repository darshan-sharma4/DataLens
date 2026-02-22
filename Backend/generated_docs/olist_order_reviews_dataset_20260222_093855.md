# Documentation: olist_order_reviews_dataset

**Schema:** `public`
**Generated:** 20260222_093855

## AI Description
This database table, olist_order_reviews_dataset, stores customer review data for online orders, including review scores, comments, and timestamps. The data allows for analysis of customer satisfaction and feedback, enabling businesses to identify areas for improvement and optimize their services. By examining review scores, comment titles, and messages, companies can gain valuable insights into customer experiences and make informed decisions to enhance their overall customer journey.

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
