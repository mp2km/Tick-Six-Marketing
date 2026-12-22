# Aggregate reports

Muse adds one Markdown report per reporting window. Copy [template.md](template.md) to `YYYY-MM-DD-channel-topic.md`. Use the ending Eastern date and a short topic such as `near-miss`. Link requests to the report and section that motivated them.

Use public post links, platform summaries and aggregate totals supplied by Codex. Never include raw exports, private dashboard access, player-level data, screenshots of messages or identifying quotes. Summarize recurring reactions in your own words. Keep unavailable metrics as N/A. A measured zero is 0.

## Counting rules

- Use America/New_York. Separate partial days from completed days. Compare equally long windows, with a cutoff time if needed.
- Platform impressions, clicks and in-game opens come from different systems. Automated link previews can create opens. These signals do not count unique people.
- Use the **entry** breakdown for opens, Daily starts, finishes and successful shares or copies. Start rate = starts / opens. Finish rate = finishes / starts. Share rate = successful shares or copies / finishes. Include counts and skip rates with a zero denominator. Successful sharing does not prove delivery.
- Use **source** for first Daily starts and the preceding first-start cohort when reporting next-day play. Wait until the return day closes. Avoid calling it retention when cohort data is incomplete.
- Use **src** for game starts by tag. A game start and a Daily start describe the same action. Never add those events together or combine totals across dimensions.
- If only platform data is available, report it and leave game metrics unavailable. For channel limitations see [links](../social/links.md).
