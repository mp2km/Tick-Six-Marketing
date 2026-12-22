# 005 | Distinguish all eight campaign tags

**Status** · Proposed  
**Owner** · Codex  
**Evidence owner** · Muse  
**Date** · 2026-12-22

## Social evidence

Social planning calls for separate channel links. The [link inventory](../social/links.md) shows five named campaign tags and three grouped tags. This is an observed attribution gap. It provides no evidence that any particular channel performs better.

## Proposed change

Add `x`, `bluesky` and `share` to the existing campaign definitions, validation and reporting labels. Keep initial source, first daily entry, actual start tag and referring site separate. Give Muse only aggregate results.

## Acceptance checks

- [ ] Use isolated test traffic for `facebook`, `youtube`, `tiktok`, `instagram`, `reddit`, `x`, `bluesky` and `share`. A fresh browser per tag produces one named start in each correct breakdown. Eight test starts remain eight overall.
- [ ] Verify extra tracking parameters do not change a recognized tag. A forwarded link keeps its tag with no referrer. A returning browser retains its original source.
- [ ] Preserve challenge, match, text and image attribution. Keep a generic share distinct from the share-success action. Do not relabel historical grouped traffic.
- [ ] Missing tags and unknown values use the existing safe buckets. Never store arbitrary tag strings, full URLs or personal identifiers. Opt-out, GPC and DNT suppress measurement.
- [ ] Confirm retries cannot duplicate counts. Check the dashboard labels, aggregate export and Eastern date rollover. Update the link inventory only after release verification.

## Measurement

Reconcile each dimension independently against isolated starts. In the first full reporting window after release, show starts and finishes by entry and separate game starts by tag, with unsupported history labeled unavailable.
