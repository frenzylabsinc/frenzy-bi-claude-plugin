# Attributed sales by placement

For a single placement and a period total, use the matching summary below. Each reports sales amount and units. The field called Order Count sums units here. Use the store orders summary for order count. Sales after clicks are distinct from a click-through percentage. Never sum overlapping attribution methods into store revenue.

For a trend, choose the shared chart with one metric and the exact sales labels in profiles.md. Page revenue, revenue from clicks and revenue from quick adds are separate series. With the all segment, click and quick-add attribution include known first-time and returning customers, while page revenue has no such restriction. Email supports only click sales. Direct product visits have no quick adds. The shared chart can filter by experiment and group by configuration. Its Count is units. See requests.md for constraints.

## Revenue over time

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How did weekly revenue from clicks compare across placements? | `placement_revenue_time_series` | time-series | no | P22 |

## Sales after clicks

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How much revenue followed clicks from search results? | `search_page_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from the search preview? | `search_preview_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from trending search suggestions? | `trending_search_preview_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from collection pages? | `collection_pages_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from personalized homepage recommendations? | `personalized_homepage_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from trending homepage recommendations? | `most_trending_homepage_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from landing page recommendations? | `landing_page_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from similar items on product pages? | `similar_recs_pdp_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from cross-sells on product pages? | `cross_sell_recs_pdp_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from product page bundles? | `bundle_pdp_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from the product page carousel? | `pdp_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from email recommendations? | `email_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from the cart pop-up? | `cart_pop_up_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from cart page recommendations? | `cart_page_carousel_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from checkout? | `checkout_page_click_through_v2` | stat | yes | P23 |
| How much revenue followed clicks from post-purchase offers? | `post_purchase_click_through_v2` | stat | yes | P23 |
| How much click-attributed revenue did Frenzy assign to direct product page visits? | `direct_to_pdp_click_through_v2` | stat | yes | P23 |

## Quick-add sales

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| How many units sold through quick adds from search results? | `search_page_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from the search preview? | `search_preview_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from trending search suggestions? | `trending_search_preview_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from collection pages? | `collection_pages_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from personalized homepage recommendations? | `personalized_homepage_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from trending homepage recommendations? | `most_trending_homepage_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from landing page recommendations? | `landing_page_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from similar items on product pages? | `similar_recs_pdp_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from cross-sells on product pages? | `cross_sell_recs_pdp_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from product page bundles? | `bundle_pdp_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from the product page carousel? | `pdp_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from the cart pop-up? | `cart_pop_up_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from cart page recommendations? | `cart_page_carousel_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from checkout? | `checkout_page_quick_add_v2` | stat | yes | P23 |
| How many units sold through quick adds from post-purchase offers? | `post_purchase_quick_add_v2` | stat | yes | P23 |
