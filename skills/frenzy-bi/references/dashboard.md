# Translating a dashboard selection

## Preserve business choices, rebuild the tool arguments

1. Identify the exact card, trend or table. The dashboard translates 86 old names to versioned summaries **when aggregate ranges are provided**. Use the final ID from the reference directly. Do not append a suffix to other names. The app's order tables, experiment details and user-level order attribution requests are outside the public query catalog. A saved report is a different operation.
2. Match the selected sales channel. The UI sends the final slash-delimited component of the selected publication object's `id` as a string, not its display title or the separate `publication_id` property. Use this only from verified context. For a dashboard match verify the actual selection even if the timezone is known. For a general question with no channel specified, state that you used the default. If omitted, BI uses its default publication, which need not match an explicitly selected dashboard channel. The UI can fall back to the first channel. Default sales and legacy filters can include unassigned records. Placement rates match the publication exactly. No tool here lists channels, tests or configuration options.
3. Resolve the reporting timezone from the selection. In the reviewed UI, EST maps to `America/New_York`, PST to `America/Los_Angeles`, AEST to `Australia/Brisbane` and ACST to `Australia/Darwin`. Those are UI mappings, not universal abbreviations. Do not assume Sydney for an Australian store. The UI aggregate fallback is New York, MCP defaults to UTC. Darwin's half-hour offset can make a local-day summary impossible. Honor an explicitly requested IANA zone even when it differs from a dashboard preset.
4. Dashboard presets for the last 2, 7, 30 or 90 days exclude today. Previous period selects the same number of calendar days immediately before the start. Previous year shifts both selected dates by one calendar year. Today can be partial versus a full previous day. If “last week” is ambiguous, clarify calendar week versus rolling days. Match exact visible dates for reconciliation.
5. Summaries and charts turn completed days into UTC bounds ending at the next local midnight. Legacy dashboard requests can retain an end at 23:59:59. Legacy SQL uses a strict less-than upper bound, so the last second may be omitted. For complete calendar days prefer date-only exclusive bounds. Historical summaries and charts normalize an end at minute 59, second 59 to the next hour. Avoid relying on that special case. Explain the potential discrepancy for exact reproductions.
6. For placement cards the UI supplies first-time and returning flags. Translate first only to `customer_segment` = `first_time`, returning only to `returning`, equal flags to `all`. MCP converts the segment back for summaries and preserves it on supported charts. Never send the UI flags directly. Omit the UI's `all-configs` sentinel. Send a selected ID as `config_id` for a summary or in `config_ids` for a chart.
7. Choose the correct placement vocabulary. For similar items on product pages, the sales chart uses `Similar Recs Carousel`, shared CTR uses `similar_recs_pdp_carousel` and the experiment charts use `Similar Recs PDP Carousel`. Check profiles.md each time. Use a placement-specific rate trend for conversion or a configured CTR trend. For several unconfigured CTR or sales series use a shared chart with the requested values. A chart comparison uses independent ranges.
8. Submit through the connector. Do not copy the REST URL, authorization, shop routing, UI cache keys, null placeholders or polling body. The connector returns an execution object for subsequent calls.

## Worked tool arguments

Examples are internal dry runs. The IDs for channels, configurations and tests below are fictitious. Never reuse them for a real store.

### Total revenue, December 24 through 30, 2026 UTC

```json
{"request":{"query":"total_revenue_v2","start_date":"2026-12-24","end_date":"2026-12-31","timezone":"UTC"}}
```

Read the monetary Count once. Do not request a daily chart unless asked.

### Percentage change in revenue on the New York spring clock change

```json
{"request":{"query":"total_revenue_v2","start_date":"2026-03-08","end_date":"2026-03-09","timezone":"America/New_York","start_date_compare":"2026-03-07","end_date_compare":"2026-03-08","publication_app_id":"123"}}
```

The current UTC bounds are March 8 at 05:00 to March 9 at 04:00, a 23-hour day. The previous day lasts 24 hours.

### Search conversion for returning shoppers on one configuration

```json
{"request":{"query":"search_page_conversion_v2","start_date":"2026-06-01","end_date":"2026-07-01","timezone":"Australia/Brisbane","customer_segment":"returning","config_id":"cfg-example"}}
```

### Weekly quick-add revenue from one collection page configuration

```json
{"request":{"query":"placement_revenue_time_series","start_date":"2026-06-01","end_date":"2026-06-29","timezone":"Australia/Brisbane","bucket":"week","metric":"quick_add","touchpoints":["Collection Pages"],"config_ids":["cfg-example"]}}
```

### Daily click-through rates for search and collections

```json
{"request":{"query":"placement_click_through_rate_time_series","start_date":"2026-06-01","end_date":"2026-06-08","timezone":"UTC","bucket":"day","touchpoints":["search_page","collection_pages"]},"limit":50,"wait_seconds":10}
```

### Weekly conversion and revenue per session for one collection test

```json
{"request":{"query":"ab_test_performance_time_series","start_date":"2026-06-01","end_date":"2026-06-29","timezone":"UTC","bucket":"week","ab_test_id":"test-example","touchpoints":["Collection Pages"],"collection_handles":["summer-example"]}}
```
