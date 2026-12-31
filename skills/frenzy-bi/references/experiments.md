# A/B tests

Every entry here requires an existing experiment ID. Confirm the placement, test window and channel. These tools cannot look up tests by title. Compare variants in one test before considering a comparison against a different period. Do not infer a winner or statistical significance from point estimates alone.

The summary labels exposed counts as sessions, sums units under Order Count and breaks out first-time and returning revenue. Conversion uses buyers divided by exposures as a percentage. Revenue per session (RPS) uses revenue divided by exposures. Keep the dashboard labels and explain the basis. Do not equate exposures with unique customers across the period.

Use the sales chart for revenue and units with coverage, and the performance chart for buyers, exposed users, conversion and revenue per session. Match configurations by ID when available. Names can be missing. Only the collection summary and the two experiment charts accept collection handles. Their scope can also be limited by the experiment's configured collections. Use the exact experiment labels from profiles.md.

## Trends

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How much revenue and how many units did each version generate daily? | `ab_test_sales_time_series` | time-series | no | P28 |
| How did conversion and revenue per session change weekly for each version? | `ab_test_performance_time_series` | time-series | no | P29 |

## Variant summaries

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How did revenue per session differ between test versions for search results? | `search_page_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for collection pages? | `collection_pages_ab_test_v2` | table | yes | P31 |
| How did revenue per session differ between test versions for personalized homepage recommendations? | `personalized_homepage_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for trending homepage recommendations? | `most_trending_homepage_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for landing page recommendations? | `landing_page_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for similar items on product pages? | `similar_recs_pdp_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for cross-sells on product pages? | `cross_sell_recs_pdp_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for product page bundles? | `bundle_pdp_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for the product page carousel? | `pdp_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for email recommendations? | `email_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for the cart pop-up? | `cart_pop_up_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for cart page recommendations? | `cart_page_carousel_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for checkout? | `checkout_page_ab_test_v2` | table | yes | P30 |
| How did revenue per session differ between test versions for post-purchase offers? | `post_purchase_ab_test_v2` | table | yes | P30 |
