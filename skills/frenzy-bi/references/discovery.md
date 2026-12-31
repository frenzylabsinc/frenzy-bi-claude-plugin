# Store and discovery reports

Use the questions as examples. Apply the requested reporting window and channel throughout. See profiles.md for filters and fields. A question about one term, product, event, campaign or filter may require narrowing returned rows locally. No direct filter for those values exists. Check all relevant pages before claiming a ranking or absence.

- The two session summaries use identical SQL. Prefer the primary one, including for a percentage comparison. Session counts sum hourly counts. They do not establish distinct people across the whole period.
- Total and Frenzy-attributed revenue are different measures. Both use a money-valued Count field. Do not add them. Tax, returns, discounts, shipping, attribution lookback and ISO currency are not established by these labels.
- Overview returns several metrics together. Select total_revenue or frenzy_revenue from Revenue, orders or total_session_count from Count. Check the source and bucket too. Do not send a metric selector here.
- Product conversion uses the sum of hourly distinct buyers per product divided by covered sessions, times 100. This is not a product-page visitor rate. Best sellers rank by quantity and exclude Route shipping protection. Click grouping can depend on the store's variant settings.
- The two overall search popularity reports both sum frequencies. Prefer the dashboard's top terms report. The top terms and searches-with-clicks templates contain repeated trailing statement separators. Engine acceptance is unverified. If a request fails, do not turn the error into a zero. Low-result rows give the minimum product count and low-result search frequency by term. The low-result threshold is unclear. A minimum of zero does not make the whole frequency a count of unsuccessful searches.
- Journey event counts sum hourly user counts for events such as product clicks, adding to cart and purchases. Do not label them as unique people or raw click totals. The trend excludes unlabeled events. The campaign breakdown groups attributed sales by customer type, source, medium, campaign, placement and configuration. Neither establishes an individual path or a causal funnel. When all campaign tags are missing the source may come from a referrer. The journey formatter can group email carousel activity under direct product visits with unknown campaign data. Source and medium are also available separately by placement.

## Store performance

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| What was our total revenue? | `total_revenue_v2` | stat | yes | P01 |
| How much revenue was attributed to Frenzy? | `frenzy_revenue_v2` | stat | yes | P01 |
| How many orders did we receive? | `order_count_v2` | stat | yes | P01 |
| How many items did we sell in all? | `products_sold_v2` | stat | yes | P01 |
| How many shopping sessions did we have? | `total_session_count_v2` | stat | yes | P01 |
| How many sessions were there in the earlier period alone? | `total_session_count_compare_v2` | stat | yes | P01 |
| How did revenue, orders and sessions change each day? | `overview_time_series` | time-series | no | P02 |

## Products

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| Which products attracted the most clicks? | `most_clicked_products` | table | yes | P03 |
| Which products sold the most units? | `best_selling_products` | table | yes | P04 |
| Which products had the highest conversion rates? | `best_converting_products_v2` | table | yes | P05 |

## Search terms

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| What were our top search terms? | `top_search_queries` | table | yes | P06 |
| How frequently was each term searched? | `most_popular_search_queries` | table | yes | P07 |
| Which searches led to product clicks? | `top_search_queries_product_clicks` | table | yes | P08 |
| Which terms tended to return few products? | `search_queries_with_less_results` | table | yes | P09 |

## Search suggestions

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| Which suggested search terms got clicks in the regular search preview? | `search_preview_search_suggestion_clicks` | table | yes | P10 |
| Which suggested collections got clicks in the regular search preview? | `search_preview_collection_suggestion_clicks` | table | yes | P11 |
| Which suggested products got clicks in the regular search preview? | `search_preview_product_suggestion_clicks` | table | yes | P12 |
| Which suggested search terms got clicks in the trending search preview? | `trending_search_preview_search_suggestion_clicks` | table | yes | P10 |
| Which suggested collections got clicks in the trending search preview? | `trending_search_preview_collection_suggestion_clicks` | table | yes | P11 |
| Which suggested products got clicks in the trending search preview? | `trending_search_preview_product_suggestion_clicks` | table | yes | P12 |

## Collections and filters

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| Which collections got the most clicks? | `most_popular_collections` | table | yes | P13 |
| What did shoppers search for within each collection? | `most_popular_collection_queries` | table | yes | P14 |
| Which filter values were clicked in each collection? | `most_popular_collection_filters` | table | yes | P15 |
| Which filters and values got the most clicks overall? | `most_popular_filters` | table | yes | P16 |

## Shopping activity and attribution

| Example question | Internal query ID | Result | Compare | Profile |
| --- | --- | --- | --- | --- |
| What counts did we see for each shopping event? | `customer_journey_v2` | pie | yes | P17 |
| How did shopping event counts change by week? | `customer_journey_time_series` | time-series | no | P18 |
| How much revenue came from each placement? | `revenue_per_page_v2` | pie | yes | P19 |
| How was revenue split by placement, traffic source and medium? | `revenue_per_page_per_utm` | pie | yes | P20 |
| How did campaign revenue vary by customer type and placement? | `customer_journey_complete` | journey | no | P21 |
