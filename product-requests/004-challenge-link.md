# 004 | Send a friend a Daily score to beat

**Status** · Proposed  
**Owner** · Codex  
**Evidence owner** · Muse  
**Date** · 2026-12-22

## Social evidence

Players asked to compete with friends and shared grids in group chats. Another player valued keeping play simple. Today the game already has a Daily score target and a separate single-round challenge. The opportunity is to clarify which experience a recipient will open.

## Proposed change

Expose a clearly labeled **Challenge a friend to today’s Daily** link in results. Reuse the current date and score target. Keep single-round invitations separate. No new account, leaderboard or scoring rules.

## Acceptance checks

- [ ] Opening a valid link shows the target out of 30, a single Play action and no spoilers. The timer waits for the player to start. A perfect score invites a match.
- [ ] A player partway through resumes without losing progress. A player who finished sees the comparison without another scored attempt.
- [ ] After midnight Eastern an expired target offers today’s Daily. Invalid dates, malformed scores or scores outside 0 to 30 never create a target.
- [ ] Test a copied and a natively shared link on mobile. Keep the target fragment and existing source tag. No names or guess history appear in the link.
- [ ] A single-round challenge remains clearly labeled out of six and cannot overwrite the Daily result.

## Measurement

Compare target starts per target view and finishes per target start on completed Eastern days. Record whether recipients understood which mode they entered.
