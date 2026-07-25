# funnel-dropoff-analysis
Deduped events, then discovered each user only has 2–3 steps logged (not full history), so I used furthest-stage-reached per user with implied ordering instead of a naive groupby count. Biggest drop-off: details_filled → email_verified, 96 of 192 users (50%) lost there — bigger than the checkout drop itself.
