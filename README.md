# AdPlug: Google Analytics for Grok Bot, Cursor and Gemini CLI

AdPlug is a hosted MCP server that safely connects Google Analytics (GA4) to Grok Bot and Cursor.

Your agent can report on traffic, channels and key events, audit whether your tracking can be trusted, find where a funnel leaks and, on a paid plan, make the GA4 setup changes you approve.

The plugin adds one remote MCP server, `https://api.adplug.app/mcp/google-analytics`, and nothing else. There's no code, no script and no hook in it.

## Install in Grok Bot

1. Open **Connect apps** in the sidebar. On your phone, tap your avatar at the top left, then **Connect apps**.
2. Find **AdPlug: Google Analytics** and click **Add**.
3. Click **Authenticate** (it says **Authorize** on the phone).
4. Sign in to AdPlug, or create a free account, and click **Approve**. The approval screen says "Cursor wants to access your AdPlug account". That's expected: Grok Bot connects apps through Cursor.

You can also add it from a chat. Send your Bot this message:

```
Add a custom MCP server called AdPlug Google Analytics at https://api.adplug.app/mcp/google-analytics
```

Click **Authorize** on the card it posts, then **Continue**, then sign in to AdPlug in the browser tab that opens and click **Approve**.

## Install in Cursor

Run `/add-plugin adplug-google-analytics` in a chat, or install it from the Cursor Marketplace.

To set it up by hand, add `https://api.adplug.app/mcp/google-analytics` as a server in Cursor's MCP settings, or put this in `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "adplug-google-analytics": {
      "url": "https://api.adplug.app/mcp/google-analytics"
    }
  }
}
```

The first time you connect, a browser tab opens on AdPlug's sign-in. Sign in, or create a free account, and click **Approve**.

## Install in Gemini CLI

Run this in your terminal, not inside a Gemini CLI session:

```bash
gemini extensions install https://github.com/adplug-app/adplug-google-analytics-plugin
```

Then start Gemini CLI (restart it if it was already open) and run:

```
/mcp auth adplug-google-analytics
```

Gemini CLI asks before it opens the sign-in page. The address it shows ends in `supabase.co`, which is AdPlug's sign-in provider. Choose **Yes** and a browser tab opens on AdPlug's sign-in. Sign in, or create a free account, and click **Approve**.

You need an AdPlug account (a free one is enough to start) and Google Analytics connected at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections?utm_source=gemini-cli&utm_medium=referral&utm_campaign=gemini-extension&utm_content=google-analytics).

Gemini CLI uses two files from this repo: `gemini-extension.json`, which has the server address, and `GEMINI.md`, which tells Gemini to find the right account first, then show you a change and wait for your yes before making it.

## What you need

- An AdPlug account. The free plan connects one platform, comes with a monthly request limit and is view only: your agent can read your GA4 data and preview changes, but not apply them. A paid plan lets the agent make changes and connect more Google accounts (3 on Pro, 5 on Max and Agency): see [adplug.app/pricing](https://adplug.app/pricing).
- Google Analytics connected once in AdPlug, at [adplug.app/dashboard/connections](https://adplug.app/dashboard/connections), with your Google sign-in.

There's no API key, Google Cloud project or client ID to set up. Sign-in is OAuth 2.1 with dynamic client registration and PKCE.

## What your agent can do

- **Properties:** every GA4 property your connected Google accounts can open, one property's setup and last 28 days in one call, or every property's last 28 days against the 28 before (handy for agencies).
- **Ready-made analyses**, calculated on AdPlug's server with GA4's own totals and a previous-period comparison: overview, channels, sources, landing pages, pages, campaigns, Google Ads (cost, lost clicks, cost per key event), key events and the ones that stopped firing, anomalies, ecommerce, AI assistant traffic (ChatGPT, Perplexity, Claude, Gemini, Copilot), site search, retention, devices, geography, and new versus returning users.
- **Reports:** any GA4 dimensions and metrics, with filters, comparisons, pivots and realtime. Unknown field names are refused with suggestions.
- **Funnels:** drop-off between steps (events or pages), open or closed, by device or channel.
- **Tracking audit:** double tagging, self-referrals, payment referrals, Unassigned traffic, UTM problems, emails in URLs, duplicate transactions, key events not firing, data retention and the Google Ads link, with what to fix first.
- **Settings:** any part of the configuration, change history (who changed what) and quotas.
- **Changes:** 46 kinds, including key events, custom dimensions and metrics, audiences, channel groups, annotations, data streams, enhanced measurement, links, retention and attribution. AdPlug never deletes a property or a data stream and can't change who has access.

`adplug_get_status` tells the agent whether Google Analytics is connected and what your plan allows.

## Example prompts

- "Compare the last 28 days with the 28 before on [property]: which channels and landing pages gained or lost the most sessions and key events, and why?"
- "Audit the tracking on [property]. What can't I trust, and what should I fix first?"
- "Which key events on [property] stopped firing, and when did each one last fire?"
- "How much traffic did ChatGPT, Perplexity and Claude send to [property] this month, and which pages did it land on?"

## How changes are kept safe

- Every change starts as a preview that shows exactly what will happen. AdPlug's server only makes a change when the execute tool is called with that preview's ID.
- On the free plan, the change tools refuse to apply anything.
- On Max and Agency plans, a team owner can set a teammate to View only for Google Analytics. AdPlug then hides and blocks the change tools for that teammate.
- Grok Bot and Cursor can also ask you before a tool runs, depending on your settings.
- Every call is logged on the usage page of your AdPlug dashboard.

## Your data and where it goes

Every tool call goes to one endpoint, `https://api.adplug.app/mcp/google-analytics`. Sign-in goes through AdPlug's pages on adplug.app and its sign-in provider, Supabase (named in api.adplug.app's OAuth metadata). The plugin adds no software and runs no scripts on your computer.

GA4 data travels between Google and your agent through AdPlug's servers at api.adplug.app. Reports are fetched live and not kept. AdPlug keeps a change preview so it can be applied, then deletes it. It logs each call's tool and time for your usage page, never its arguments or results. Google sign-in tokens are stored encrypted.

This repo holds the plugin manifest (`.cursor-plugin/plugin.json`), the server address (`mcp.json`), the logo, this README, a testing guide, a changelog and the licence.

- Privacy policy: [adplug.app/privacy](https://adplug.app/privacy)
- Terms: [adplug.app/terms](https://adplug.app/terms)
- Data processing agreement: [adplug.app/dpa](https://adplug.app/dpa)

## Support and links

- Email [support@adplug.app](mailto:support@adplug.app) and Daniel Popa, AdPlug's founder, will reply, usually the same business day.
- Website: [adplug.app/integrations/google-analytics](https://adplug.app/integrations/google-analytics)
- Setup guide: [adplug.app/guides/google-analytics](https://adplug.app/guides/google-analytics)
- Plans: [adplug.app/pricing](https://adplug.app/pricing)
- AdPlug's ad platforms (Google Ads, Meta Ads, LinkedIn Ads and Microsoft Ads) have their own plugin: [adplug-app/adplug-cursor-plugin](https://github.com/adplug-app/adplug-cursor-plugin)

## Licence

MIT, see [LICENSE](LICENSE). Published by AdPlug, the trading name of MEANDATA IT SRL.
