# 001 | Share text in one paste

**Status** · Proposed  
**Owner** · Codex  
**Evidence owner** · Muse  
**Date** · 2026-12-22

## Social evidence

Launch group chats contained score grids with links as well as standalone result images. The text share currently passes text and the URL as separate fields to the native share sheet. Whether a particular app drops one field is unconfirmed. Muse should record the app and reproduction steps if it happens.

## Proposed change

Add an explicit **Copy score** action in text mode. Preserve native sharing and image export. Put the date, total, five rows and optional invitation in one clipboard payload.

## Acceptance checks

- [ ] A single paste into a blank message on iOS and Android shows the date, score out of 30 and five intact six-cell rows. No answers or clue text appear.
- [ ] With the link enabled, exactly one usable game link appears on its own line. With it disabled there is no URL. Preserve the choice to omit comparison text.
- [ ] Plain text uses green for a perfect row, yellow for partial hits and neutral blanks for misses. Test 0/30 and 30/30.
- [ ] If clipboard access fails, show selectable text. Do not report success on a failed or cancelled action. Copying leaves the recorded score untouched.

## Measurement

Compare successful shares or copies per completed Daily across equivalent closed windows. Muse should also test the paste itself. Browser success alone cannot confirm a message arrived.
