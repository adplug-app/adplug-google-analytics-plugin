# Testing AdPlug: Google Analytics in Grok, Grok Bot and Cursor

For marketplace reviewers. The login's password is in AdPlug's submission form (or ask support@adplug.app).

These steps take about 10 minutes. Please preview changes, but don't apply any.

1. Install AdPlug: Google Analytics.
   - In Grok Bot: open Connect apps in the sidebar (on the phone: tap your avatar, then Connect apps), find AdPlug: Google Analytics, click Add, then Authenticate.
   - In Cursor: run /add-plugin adplug-google-analytics in a chat, or install it from the Marketplace.
   - In Grok (grok.com): open Plugins in the sidebar, click New Connector, choose Custom, enter the name AdPlug Google Analytics and the server URL https://api.adplug.app/mcp/google-analytics , then Add Connector.
   - If it isn't listed yet: in Grok Bot, send your Bot this message: Add a custom MCP server called AdPlug Google Analytics at https://api.adplug.app/mcp/google-analytics , then click Authorize on the card it posts and Continue. In Cursor, add https://api.adplug.app/mcp/google-analytics as a server in Cursor's MCP settings.

2. A browser tab opens on AdPlug's sign-in page. Sign in with email and password (not "Continue with Google"):
   - Email: mcp-review-grok@adplug.app
   - Password: the one given in AdPlug's marketplace submission

3. Next is AdPlug's "Authorize access" screen. From Grok Bot and Cursor it reads "Cursor wants to access your AdPlug account". That's expected, because Grok Bot connects apps through Cursor. Click Approve.

4. Check the connection. Ask:
   - Which GA4 properties can you see, and how did each one do over the last 28 days?

5. Try an analysis:
   - Audit the tracking on the first property and tell me what to fix first.

6. Try one change without applying it. Send:
   - Preview adding an annotation called Test on today's date. Don't apply it.
   - Expected: a preview of the exact change. AdPlug only applies it when the execute tool is called with that preview's ID, and nothing changes until then.

7. Optional, removing it: in Grok Bot, open Connect apps, select AdPlug: Google Analytics and click Disconnect. In Cursor, uninstall the plugin or remove the server.

8. Questions or problems: support@adplug.app. Daniel Popa, AdPlug's founder, will reply, usually the same business day.
