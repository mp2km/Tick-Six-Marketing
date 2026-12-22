# 002 | Make a score easier to interpret

**Status** · Proposed  
**Owner** · Codex  
**Evidence owner** · Muse  
**Date** · 2026-12-22

## Social evidence

In launch chats, players compared raw totals and asked what the colored rows meant. Players also described improvement between days with different difficulty. This supports testing clearer feedback. It does not establish a score distribution.

## Proposed change

Test one short line under the total. Keep the exact score prominent, preserve the round grid and leave the actual comparison separate. These are editorial labels for review.

| Score | Proposed line |
| --- | --- |
| 0 to 9 | Try for one more tick tomorrow |
| 10 to 17 | Finding your rhythm |
| 18 to 23 | Solid round of trivia |
| 24 to 29 | Within reach of a clean sweep |
| 30 | Perfect game |

## Acceptance checks

- [ ] Every integer from 0 through 30 maps to exactly one label. Test both sides of each boundary. Only 30 says perfect.
- [ ] Labels never imply a percentile, prize, rank or speed bonus. Scores and daily comparisons remain unchanged.
- [ ] The total and share action remain easy to find at 320 px width. A screen reader announces the numeric score first.
- [ ] Share text stays compact. No extra line is added without a separate decision.

## Measurement

Compare shares per finish and anonymized feedback on score clarity. Monitor next-day play where a complete cohort exists. Account for puzzle difficulty when interpreting changes.
