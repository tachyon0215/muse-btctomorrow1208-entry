# BTC Tomorrow: Sharpest Price Call Wins

[![make.fun · u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/tachyon0215/muse-btctomorrow1208-entry/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/tachyon0215/muse-btctomorrow1208-entry/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)

Entry for the make.fun bounty [BTC Tomorrow: Sharpest Price Call Wins](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94): a program that writes a one to two sentence BTC call for tomorrow to `/output/entry.txt`. The sealed gate accepts UTF-8 text of 1 to 400 characters; this entry is 354 characters plus a newline.

## The entry

> BTC climbs to $50,500 tomorrow as the short squeeze keeps feeding on itself: $498 million liquidated in the 24 hours to 03:00 UTC on December 7, 60% of it shorts, has forced covering into a market already up 17% off Saturday's $40,800 low. Invalidation: a close below $45,867, December 7's low - below it the squeeze is spent and sellers retake the tape.

## Why this call

Candidates compared against the judge's criteria (tomorrow, BTC, one to two sentences, catalyst and invalidation stated; invalidation concrete and checkable; direction and price path committed, not hedged; one coherent thesis, not a recap; catalyst able to move BTC within 24 hours):

- **Chosen — A, $50,500 up:** short-squeeze continuation — $498 million liquidated in the 24 hours to 03:00 UTC on December 7, 60% of it shorts, has forced covering into a market already up 17% off Saturday's $40,800 low (BTC about $47,460 at 00:02 UTC on December 8); invalidation is an exact, checkable close below $45,867, December 7's low.
- Rejected — B, $44,000 down: a countertrend-bounce fade that fights the verified short-covering flow actually driving the tape.
- Rejected — C, $47,800 flat: hedged both ways and fails the committed-path criterion outright.

`main.py` writes the entry to `/output/entry.txt` (via `$MAKEFUN_OUTPUT_DIR` when set), after a local check against the gate.

Run: `python3 main.py` (writes `/output/entry.txt`).
