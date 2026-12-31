# Input profiles and output fields

Look up the profile beside the example question. These are internal spellings from the public catalog. Use only required and applicable optional filters **in addition to** the query ID, bounds, timezone and permitted comparison dates in requests.md. A dash means none. Columns are the base fields before comparisons. Metrics describe output values. Only the placement sales chart accepts a metric filter.

| Profile | Required filters | Optional filters | Columns |
| --- | --- | --- | --- |
| P01 | — | publication_app_id | Count |
| P02 | — | bucket, customer_segment, publication_app_id | Bucket, Source, Metric, Touchpoint, Config ID, Revenue, Count, Processed Through UTC, Coverage |
| P03 | — | publication_app_id | Product Title, Product URL, Click Count |
| P04 | — | publication_app_id | Product Title, Product URL, Quantity |
| P05 | — | publication_app_id | Product Title, Product URL, Conversion Rate |
| P06 | — | publication_app_id | Search Terms, Total Searches |
| P07 | — | publication_app_id | Query, Count |
| P08 | — | publication_app_id | Search Terms, Total Searches with Clicks |
| P09 | — | publication_app_id | Search Terms, # of Product Results, Total Searches with Less Results |
| P10 | — | publication_app_id | Search Suggestion Terms, Total Search Suggestions with Clicks |
| P11 | — | publication_app_id | Collection Suggestion, Collection Handle, Total Collection Suggestions with Clicks |
| P12 | — | publication_app_id | Product Suggestions, Product URL, Total Product Suggestions with Clicks |
| P13 | — | publication_app_id | Collection, Collection Handle, Total Clicks |
| P14 | — | publication_app_id | Collection, Collection Handle, Search Terms, Total Searches |
| P15 | — | publication_app_id | Collection, Collection Handle, Filter Name, Filter Value, Total Clicks |
| P16 | — | publication_app_id | Filter Name, Filter Value, Total Clicks |
| P17 | — | publication_app_id | Event Count, Event Name |
| P18 | — | bucket, publication_app_id | Bucket, Event Name, Event Count |
| P19 | — | publication_app_id | Revenue, Touchpoint |
| P20 | — | publication_app_id | Revenue, Touchpoint, UTM Source, UTM Medium |
| P21 | — | publication_app_id | Customer Type, UTM Source, UTM Medium, UTM Campaign, Touchpoint, Configuration Name, Revenue |
| P22 | — | ab_test_id, bucket, config_ids, customer_segment, group_by_config, metric, publication_app_id, touchpoints | Bucket, Source, Metric, Touchpoint, Config ID, Revenue, Count, Processed Through UTC, Coverage |
| P23 | — | config_id, customer_segment, publication_app_id | Sold Amount, Order Count |
| P24 | — | bucket, config_ids, customer_segment, publication_app_id, touchpoints | Bucket, Touchpoint, Numerator, Denominator, Rate |
| P25 | — | config_id, customer_segment, publication_app_id | Conversion Rate |
| P26 | — | bucket, config_ids, customer_segment, publication_app_id | Bucket, Numerator, Denominator, Rate |
| P27 | — | config_id, customer_segment, publication_app_id | Click Through Rate |
| P28 | ab_test_id | bucket, collection_handles, config_ids, customer_segment, exclude_collection_handles, publication_app_id, touchpoints | Bucket, Source, Metric, Touchpoint, Config ID, Revenue, Count, Processed Through UTC, Coverage, Config Name |
| P29 | ab_test_id | bucket, collection_handles, config_ids, customer_segment, exclude_collection_handles, publication_app_id, touchpoints | Bucket, Touchpoint, Config ID, Revenue, Count, Buyers, Exposed Users, Conversion Rate, Revenue per Session, Config Name |
| P30 | ab_test_id | publication_app_id | Config Name, # of Sessions, Order Count, Conversion Rate, First Time, Returning, Revenue, RPS |
| P31 | ab_test_id | collection_handles, exclude_collection_handles, publication_app_id | Config Name, # of Sessions, Order Count, Conversion Rate, First Time, Returning, Revenue, RPS |

## Chart vocabularies

Use each comma-separated placement as one exact string, including spaces and case. Never convert labels between these lists by hand. A dash means that input does not apply or no metric list was published.

| Profile | Metrics | Accepted touchpoint values |
| --- | --- | --- |
| P02 | total_session_count, total_revenue, frenzy_revenue, orders | — |
| P22 | page_revenue, click_through, quick_add | Cart Page, Cart Pop Up, Checkout Page, Collection Pages, Cross Sell Carousel, Direct to PDP, Email Carousel, Landing Page, PDP Bundle, Personalized Homepage Carousel, Post Purchase, Product Detail Page, Search Page, Search Preview, Similar Recs Carousel, Trending Homepage Carousel, Trending Search Preview |
| P24 | — | search_page, similar_recs_pdp_carousel, search_preview, collection_pages, personalized_homepage_carousel, most_trending_homepage_carousel, landing_page_carousel, cross_sell_recs_pdp_carousel, bundle_pdp_carousel, pdp_carousel, email_carousel, cart_pop_up_carousel, cart_page_carousel, checkout_page |
| P28 | ab_test_sales | Cart Page, Cart Pop Up, Checkout Page, Collection Pages, Cross Sell Recs PDP Carousel, Email Carousel, Landing Page, Most Trending Homepage Carousel, PDP Bundle, Personalized Homepage Carousel, Post Purchase, Product Detail Page, Search Page, Similar Recs PDP Carousel |
| P29 | ab_test_sales | Cart Page, Cart Pop Up, Checkout Page, Collection Pages, Cross Sell Recs PDP Carousel, Email Carousel, Landing Page, Most Trending Homepage Carousel, PDP Bundle, Personalized Homepage Carousel, Post Purchase, Product Detail Page, Search Page, Similar Recs PDP Carousel |
