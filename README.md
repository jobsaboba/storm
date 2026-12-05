# ⛈️ Storm

The **win-only** companion to [Sandstorm 1%](https://jobsaboba.github.io/sandstorm1/).
Same Sandstorm picks, same actual Sporting Life starting prices, but no
each-way and no place returns.

**Live app:** https://jobsaboba.github.io/storm/

## The model

- Bank starts at **£10.00**.
- Each horse carries **1% of the bank at the start of its race**, rounded
  to the penny.
- A **win** pays the SP.
- **Every other finish loses the stake** — second and third get nothing.
- Every Sandstorm qualifier is eligible. The 8+ runner rule was an each-way
  requirement, so it does not apply here.
- Non-runners, withdrawn and abandoned/void races are no bets.
- Dead heats for first split the stake correctly.
- If the bank falls below **50p**, 1% rounds below 1p and the book stops
  betting.

Picks come from Sandstorm's stored `drafts-28` selection sheets. Settlement
uses the actual starting price / final odds shown on Sporting Life's result
pages, never the morning pick price.

## 2026 season (to 5 December, v6)

| | |
|---|---:|
| Bets | 1,097 |
| Wins | 106 |
| Losses | 991 |
| Place finishes (unpaid) | 298 |
| Staked | £69.39 |
| P/L | **−£9.51** |
| ROI | **−13.71%** |
| Peak bank | £12.81 |
| Low bank | **£0.49** |
| Max drawdown | £12.32 |
| Bank exhausted | **12 October 2026** |

The bank busts in October. Once it is below 50p, a 1% stake rounds below
1p, so no further bets are possible. The rest of the season is flat at 49p.

### Why it busts

The each-way book's place returns were doing the heavy lifting. Under the
v6 sheet Sandstorm 1% finishes **+£320.46 / +23.58% ROI** at SP, while the
same picks bet win-only lose the bank by October. Place returns are the
edge; removing them turns a profitable position book into a losing win
book.

The older v5 comparison told the same story: the each-way version was
profitable while the win-only version was not. The v6 rule change widens
the position book (stale at/below-mark picks are now included) and it
remains profitable.

## Commands

```bash
cd ~/projects/storm

python3 pipeline/storm.py --rebuild           # full season from the result cache
python3 pipeline/storm.py --settle --publish  # settle open races + push
python3 pipeline/storm.py --publish           # morning: publish today's card
python3 pipeline/storm.py --summary           # print the season
```

`--publish` commits and pushes only `data/`; the app pulls it on ⟳.
`--no-push` commits locally without pushing.

The compact result-page cache is shared with Sandstorm 1% at
`~/projects/sandstorm1/pipeline/cache` so both books settle from exactly the
same Sporting Life pages. Override it with `STORM_CACHE` if needed.

## Automation

- `~/.local/bin/sandstorm-morning.sh` at 05:00 publishes the new day.
- `~/.local/bin/results-refresh.sh` every 30 minutes from 13:00 settles races.

Both scripts run Sandstorm 1% first, then Storm.

## Data

- Picks: Sandstorm v6, stored `drafts-28` sheets.
- Results/SP: [sportinglife.com](https://www.sportinglife.com) racecards and
  results.
- This is a backtest, not a guarantee.
