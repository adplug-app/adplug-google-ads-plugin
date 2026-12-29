# Google Ads MCP by AdPlug, for Grok Bot, Cursor and Gemini CLI

AdPlug is a hosted MCP server that safely connects Google Ads to Grok Bot and Cursor.

Your agent can check campaigns, flag what needs attention and, on a paid plan, make the changes you approve.

The plugin adds one remote MCP server, `https://api.adplug.app/mcp/google-ads`, and nothing else. There's no code, no script and no hook in it.

## Install in Grok Bot

Send your Bot this message:

> Add a custom MCP server called AdPlug Google Ads at https://api.adplug.app/mcp/google-ads

Click **Authorize** on the card it posts, then **Continue**, then sign in to AdPlug in the browser tab that opens and click **Approve**. The approval screen says "Cursor wants to access your AdPlug account". That's expected: Grok Bot connects apps through Cursor.

## Install in Cursor

Add `https://api.adplug.app/mcp/google-ads` as a server in Cursor's MCP settings, or put this in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "adplug-google-ads": {
      "url": "https://api.adplug.app/mcp/google-ads"
    }
  }
}
```

The first time you connect, a browser tab opens on AdPlug's sign-in. Sign in, or create a free account, and click **Approve**.

## Install in Gemini CLI

Run this in your terminal, not inside a Gemini CLI session:

```bash
gemini extensions install https://github.com/adplug-app/adplug-google-ads-plugin
```

Then start Gemini CLI (restart it if it was already open) and run:

```
/mcp auth adplug-google-ads
```

Gemini CLI asks before it opens the sign-in page. The address it shows ends in `supabase.co`, which is AdPlug's sign-in provider. Choose **Yes** and a browser tab opens on AdPlug's sign-in. Sign in, or create a free account, and click **Approve**.

You need an AdPlug account (a free one is enough to start) and Google Ads connected at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections?utm_source=gemini-cli&utm_medium=referral&utm_campaign=gemini-extension&utm_content=google-ads).

Gemini CLI uses two files from this repo: `gemini-extension.json`, which has the server address, and `GEMINI.md`, which tells Gemini to find the right account first, then show you a change and wait for your yes before making it.

## What you need

- An AdPlug account. The free plan connects one ad platform, comes with a monthly request limit and is view only: your agent can read your accounts and preview changes, but not apply them. A paid plan lets the agent make changes: see [adplug.app/pricing](https://adplug.app/pricing).
- Google Ads connected once in AdPlug, at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections), with your own Google sign-in.

There's no API key or client ID to set up. Sign-in is OAuth 2.1 with dynamic client registration and PKCE.

## What your agent can do

- **Reads:** every account under a manager (MCC) account. Account, campaign, ad, keyword, bidding-strategy and Shopping product performance. Day-by-day trends and conversions by action. Search terms, Dynamic Search Ads included. Shared negative keyword lists, keyword ideas and search volumes from Keyword Planner, Google's own Recommendations, and any custom GAQL report.
- **Changes:** pause, enable and remove. Budgets and bids. Negative keywords at campaign or shared-list level. New campaigns, ad groups, ads and assets. Apply or dismiss Google's Recommendations.

`adplug_get_status` tells the agent whether Google Ads is connected and what your plan allows.

## Example prompts

- "Check my Google Ads performance for the last 30 days, put together a performance snapshot, and come back with insights and recommendations on what needs my attention."
- "Audit my Google Ads account: conversion tracking, wasted spend, disapproved ads, broken landing pages, and what to fix first."
- "Compare each campaign's last 30 days with the 30 before: what changed in clicks, conversions and cost, why, and what needs my attention."
- "Use Keyword Planner to find keywords my campaigns are missing, and tell me which are worth adding given what already converts."

## How changes are kept safe

- Change tools come in pairs: a preview, which shows the exact change without making it, and an execute, which makes it. AdPlug's server refuses a change that wasn't previewed first: the execute tool needs the preview's ID, within 15 minutes.
- New campaigns start paused, and so do most new ads. A new Dynamic Search Ad or Shopping product ad starts enabled unless the agent sets it to paused.
- On the free plan, the change tools refuse to apply anything.
- On Max and Agency plans, a team owner can set a teammate to View only for Google Ads. AdPlug then hides and blocks the change tools for that teammate.
- Grok Bot and Cursor can also ask you before a tool runs, depending on your settings.
- Every call is logged on the [usage page](https://adplug.app/dashboard/usage) of your AdPlug dashboard.

## Your data and where it goes

Every tool call goes to one endpoint, `https://api.adplug.app/mcp/google-ads`. Sign-in goes through AdPlug's pages on adplug.app and its sign-in provider, Supabase (named in api.adplug.app's OAuth metadata). The plugin adds no software and runs no scripts on your computer.

Account data travels between Google Ads and your agent through AdPlug's servers at api.adplug.app. Reports are fetched live and not kept. AdPlug logs each call's tool, ad account and time for your usage page, never its arguments or results. AdPlug also keeps a change preview so it can be applied within 15 minutes, then deletes it within two days. Google sign-in tokens are stored encrypted.

- Privacy policy: [adplug.app/privacy](https://adplug.app/privacy)
- Terms: [adplug.app/terms](https://adplug.app/terms)
- Data processing agreement: [adplug.app/dpa](https://adplug.app/dpa)

## Support and links

- Email [support@adplug.app](mailto:support@adplug.app) and Daniel Popa, AdPlug's founder, will reply, usually the same business day.
- Website: [adplug.app/integrations/google-ads](https://adplug.app/integrations/google-ads)
- Setup guide: [adplug.app/guides/google-ads](https://adplug.app/guides/google-ads)
- Every ad platform in one connector: [adplug-app/adplug-cursor-plugin](https://github.com/adplug-app/adplug-cursor-plugin)

## Licence

MIT, see [LICENSE](LICENSE). Published by AdPlug, the trading name of MEANDATA IT SRL.
