# Research recipes

> Binance Square serves a fixed snapshot. Automatic updates and 7-day follower-growth rankings are paused. The legacy growth route returns HTTP 410 `feature_paused` without credits being charged. Use the Square influence leaderboard; its source timestamp is unchanged.


These are prompts and workflows, not cached recommendations or invented sample output. The agent should show the live source timestamps and actual credit headers.

## A creator shortlist for a launch

```text
Find 10 Web3 KOLs in the Chinese X pool. From those results, select
three whose public profile seems relevant to our launch and fetch only
those three profiles and three ability models. Keep only published
abilities >=85. Show the source time, profile link, evidence and limits.
Do not infer a sponsorship price or claim these creators endorsed us.
```

Calls: one `get_leaderboard(limit=10)` + three profiles + three models. Maximum6 credits if all records are returned. Read capabilities first for0 credits. Avoid fetching all100 and then discarding90.

## Cross-platform AI watchlist

```text
Compare the top 5 AI creators on X global and YouTube. Return two
separate lists, with platform-specific rank, available metrics and source
time. Explain how each ranking works. Do not merge their scores or
assume similar names identify the same person. Both ranking calls cost0 credits.
```

Calls: `get_leaderboard(sector=ai,region=global,limit=5)` and `get_youtube_leaderboard(sector=ai,limit=5)`. Both ranking calls cost0 credits; the client makes the two platform requests explicitly.

## Rank momentum versus network attention

```text
Retrieve 5 Chinese Web3 X rank gainers and 5 weekly attention leaders.
Explain the difference between positions gained and KOL-network attention.
Include limitations and timestamps. Do not call either follower growth.
```

Calls: `get_leaderboard(kind=weekly_growth,sector=web3,region=cn,limit=5)` and `get_weekly_kols(mode=attention,sector=web3,region=cn,limit=5)`. Zero credits.

## Square snapshot

Use `get_binance_square_leaderboard` to inspect the fixed influence snapshot.
Read its source timestamp. Automatic updates and the follower-growth list are paused.

## Run from a terminal

```bash
uv run influence-client x --sector web3 --region cn --limit 5
uv run influence-client x --kind weekly_growth --sector web3 --region cn --limit 5
uv run influence-client weekly --mode attention --region cn --limit 5
uv run influence-client youtube --sector ai --limit 5
```

## Today’s content and this week’s creators

```text
Show5 AI KOLs getting attention in the Chinese pool this week, then
5 AI rising tweets today. Keep the two time windows and ranking metrics
separate. Include source times and original post links. Ask before
fetching any additional account details; do not infer endorsement.
```

Use `get_hot_kols(sector="ai",region="cn",days=7,limit=5)` (0 credits), then `get_rising_tweets(sector="ai",region="cn",limit=5)` (1 credit if nonempty). AI weekly Smart Follower attention is a different list: `get_weekly_kols(sector="ai",region="cn",limit=5)`.

```bash
uv run influence-client hot-kols --sector ai --region cn --days 7 --limit 5
uv run influence-client rising-tweets --sector ai --region cn --limit 5
```
