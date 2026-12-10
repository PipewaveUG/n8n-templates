# Send HubSpot deal stages to Google Ads as offline conversions

## Who is it for

B2B advertisers who collect leads through Google Ads and qualify them in HubSpot. If Google only sees the form fill, it optimizes for cheap leads. This workflow reports back which clicks turned into a booked meeting and which into a won deal.

## What it does

Every 15 minutes the workflow asks HubSpot for deals that were modified recently and sit in one of two stages: a "qualified" stage (for example meeting booked) and the won stage. For each deal it reads the first associated contact and its Google click ID from the standard property `hs_google_click_id`. Deals without contact or click ID are dropped.

A Data Table stores every combination of deal and stage that was already sent. That way a deal produces one conversion when it reaches the qualified stage and a second one when it is won, and none of them twice.

New conversions are sent to Google Ads through the Data Manager API (`events:ingest`). Qualified deals get a fixed value, won deals their deal amount, with a fallback value if the amount is empty.

## How to set up

1. In Google Ads, create two conversion actions for imported click conversions and note the conversion action IDs and your customer ID.
2. In Google Cloud, enable the Data Manager API, create an OAuth client and generate a refresh token with the scope `https://www.googleapis.com/auth/datamanager` for a user who can access the Google Ads account.
3. In n8n, create a Custom Auth credential whose JSON puts `client_id`, `client_secret` and `refresh_token` into the request body, and select it in "Get Google access token".
4. Create a HubSpot private app with read access to deals and contacts, add the token as a HubSpot App Token credential and select it in the three HubSpot request nodes.
5. Create a Data Table with the text columns `syncKey`, `dealId`, `stage`, `conversionAction`, `gclid`, `syncedAt` and select it in "Only new conversions" and "Mark as synced".
6. Fill in the Configuration node: customer IDs without dashes, the two HubSpot stage IDs, the two conversion action IDs, values and currency.
7. Run once manually with a test deal that has a contact with a click ID, then check the diagnostics of the conversion action in Google Ads.

## Requirements

- n8n with Data Tables
- HubSpot account with deals, and the HubSpot tracking code or forms capturing the Google click ID
- Google Ads account with auto-tagging enabled
- Google Cloud project with the Data Manager API and an OAuth client

## How to customize

- More stages: add the stage ID to the search filter and extend the two expressions in "Map deal to conversion".
- The event timestamp is the time of the upload, which is at most one polling interval after the stage change. If you need the exact time, request `hs_v2_date_entered_<stage id>` in the search and use it instead.
- Only the first associated contact is checked for a click ID.
- The search returns up to 100 deals per run. Shorten the interval or add paging if you move more deals than that in 30 minutes.
- If the upload fails, the deal is not marked as synced and is retried as long as it is inside the lookback window. Connect an error workflow if you want to be notified.

## Files

- `workflow.json`: the workflow

Import: in n8n open a new workflow, choose "Import from file" and select `workflow.json`.
