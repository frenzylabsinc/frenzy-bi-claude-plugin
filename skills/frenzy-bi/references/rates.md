# Conversion and click-through percentages

Choose a period summary for one percentage, a placement trend for a series, or the shared chart for several click-through series. A click-through rate (CTR) measures engagement. For money after clicks, use sales.md. No catalog entry gives a universal store conversion rate. Ask which placement or which explicitly defined calculation the customer wants. Never silently substitute orders divided by sessions.

The rate templates divide summed numerator counts by summed denominator counts, multiply by 100 and round to three decimal places. On covered data, zero over zero becomes zero and a positive count over zero yields null. Use the returned rate. To combine disjoint complete buckets for the same measure and scope, divide summed counts rather than averaging percentages. Per-placement upstream event definitions are not fully specified. Direct product visits use an all-session denominator even when the numerator is filtered.

A missing configuration targets the precomputed overall rate. For several placements, compare percentages only for the same measure and period. Multiple configuration IDs filter the counts together, without a per-configuration output column. Use separate scoped results for a requested comparison of configurations. The shared chart uses placement keys, not sales labels. No CTR entry exists for trending suggestions, post-purchase or direct product visits.

## Several placements

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How did daily click-through rates compare across search results and collection pages? | `placement_click_through_rate_time_series` | time-series | no | P24 |

## Conversion for the period

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| What was the conversion rate for search results? | `search_page_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for the search preview? | `search_preview_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for trending search suggestions? | `trending_search_preview_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for collection pages? | `collection_pages_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for personalized homepage recommendations? | `personalized_homepage_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for trending homepage recommendations? | `most_trending_homepage_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for landing page recommendations? | `landing_page_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for similar items on product pages? | `similar_recs_pdp_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for cross-sells on product pages? | `cross_sell_recs_pdp_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for product page bundles? | `bundle_pdp_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for the product page carousel? | `pdp_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for email recommendations? | `email_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for the cart pop-up? | `cart_pop_up_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for cart page recommendations? | `cart_page_carousel_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for checkout? | `checkout_page_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for post-purchase offers? | `post_purchase_conversion_v2` | stat | yes | P25 |
| What was the conversion rate for direct visits to product pages? | `direct_to_pdp_conversion_v2` | stat | yes | P25 |

## Conversion trends

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How did weekly conversion change for search results? | `search_page_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for the search preview? | `search_preview_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for trending search suggestions? | `trending_search_preview_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for collection pages? | `collection_pages_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for personalized homepage recommendations? | `personalized_homepage_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for trending homepage recommendations? | `most_trending_homepage_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for landing page recommendations? | `landing_page_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for similar items on product pages? | `similar_recs_pdp_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for cross-sells on product pages? | `cross_sell_recs_pdp_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for product page bundles? | `bundle_pdp_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for the product page carousel? | `pdp_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for email recommendations? | `email_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for the cart pop-up? | `cart_pop_up_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for cart page recommendations? | `cart_page_carousel_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for checkout? | `checkout_page_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for post-purchase offers? | `post_purchase_conversion_time_series` | time-series | no | P26 |
| How did weekly conversion change for direct visits to product pages? | `direct_to_pdp_conversion_time_series` | time-series | no | P26 |

## Click-through for the period

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| What was the click-through rate for search results? | `search_page_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for the search preview? | `search_preview_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for collection pages? | `collection_pages_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for personalized homepage recommendations? | `personalized_homepage_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for trending homepage recommendations? | `most_trending_homepage_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for landing page recommendations? | `landing_page_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for similar items on product pages? | `similar_recs_pdp_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for cross-sells on product pages? | `cross_sell_recs_pdp_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for product page bundles? | `bundle_pdp_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for the product page carousel? | `pdp_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for email recommendations? | `email_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for the cart pop-up? | `cart_pop_up_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for cart page recommendations? | `cart_page_carousel_click_through_rate_v2` | stat | yes | P27 |
| What was the click-through rate for checkout? | `checkout_page_click_through_rate_v2` | stat | yes | P27 |

## Click-through trends

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How did daily click-through rates change for search results? | `search_page_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for the search preview? | `search_preview_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for collection pages? | `collection_pages_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for personalized homepage recommendations? | `personalized_homepage_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for trending homepage recommendations? | `most_trending_homepage_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for landing page recommendations? | `landing_page_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for similar items on product pages? | `similar_recs_pdp_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for cross-sells on product pages? | `cross_sell_recs_pdp_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for product page bundles? | `bundle_pdp_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for the product page carousel? | `pdp_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for email recommendations? | `email_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for the cart pop-up? | `cart_pop_up_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for cart page recommendations? | `cart_page_carousel_click_through_rate_time_series` | time-series | no | P26 |
| How did daily click-through rates change for checkout? | `checkout_page_click_through_rate_time_series` | time-series | no | P26 |
