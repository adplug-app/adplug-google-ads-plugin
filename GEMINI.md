# Google Ads by AdPlug

These tools read and change the person's Google Ads accounts through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If Google Ads isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `google_ads_list_accounts` to find the account. If more than one fits and the person didn't say which, ask.

## Which tool to use

- Results by campaign, ad group, ad or keyword: `google_ads_campaign_performance`. With `level="serving"` it says why a campaign isn't serving.
- Search terms: `google_ads_search_terms`.
- Keyword research: `google_ads_keyword_ideas`.
- Conversions by action: `google_ads_conversion_performance`.
- Custom reports: read `google_ads_gaql_doc` first, then run `google_ads_query`.

## Before any change

1. Preview it with `google_ads_preview_mutation`.
2. Show the person the preview and wait for a clear yes.
3. Run `google_ads_execute_mutation` with the same `customer_id` and the preview's `preview_id`.

Negative keywords have their own pair, used the same way: `google_ads_preview_add_negatives`, then `google_ads_execute_add_negatives`.
