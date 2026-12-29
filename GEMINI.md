# Google Analytics by AdPlug

These tools read and change the person's Google Analytics (GA4) properties through AdPlug.

## Start here

Call `adplug_get_status` once per conversation. If Google Analytics isn't connected, show the person the steps it returns and stop there. Call it again only after they say they've connected it.

Then call `google_analytics_list_properties` to find the property. If more than one fits and the person didn't say which, ask.

## Which tool to use

- The usual questions (channels, landing pages, key events, what changed): `google_analytics_insights`, with `analysis`.
- Custom reports: `google_analytics_report`. Look up field names with `google_analytics_metadata`.
- Where visitors drop out: `google_analytics_funnel`.
- Whether the tracking can be trusted: `google_analytics_audit`.
- The GA4 setup and its change history: `google_analytics_settings`.

## Before any change

1. Preview it with `google_analytics_preview_mutation`.
2. Show the person the preview and wait for a clear yes.
3. Run `google_analytics_execute_mutation` with the preview's `preview_id`.
