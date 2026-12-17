# Test results — u-tidy-panda-57-1115-free-solana-e325f39e, e6

Build only. Nothing submitted, no GitHub repo created, no state
touched, no prepare run.

## Official kit grade-local (dev window)

`node cli/makefun.mjs grade-local --kit . --bot <e6> --driver
process --worktree` against this slug's kit (dataset
`solana-bars-1h-01-dev`, re-derived from pool-state samples by
the kit itself): finished, 322 trades over 7 symbols, max
drawdown 0.003888548, Sharpe 0.459565105, exposure 0.5397,
win rate 0.9208, 0 rejected, guardrails met (trades, symbols,
drawdown), L1 regrade reproduced byte for byte. The process
driver ran the bot on this machine's Python 3.12 under a
`python3.13` shim (no Python 3.13 or Docker in this session);
the bot is standard-library only and uses no 3.13-specific
behavior, but the parent should re-run grade-local/check in the
pinned environment before submit. Numbers from grade-local are
dev-window iteration only — not a board score, a gap to cutoff,
a rank prediction, or a candidate claim. Server board
2026-12-17 12:30Z: rank 10 cutoff net +$3,116.497, 321 trades,
maxDD 0.00327, Sharpe 0.465; rank 1 net +$3,142.055, 343
trades, maxDD 0.00321. Our entries are not on that board yet
(e2–e5 queued in the waiter), so distance to that cutoff is
unproven. Paid places are decided on the unseen 72-hour final
window. In form only, the shipped table's trade count sits at
the cutoff's level and its drawdown slightly above it.

## Internal search

- Beam search: two forward runs over the 136 dev bars, 140–160
  portfolio states per bar, candidate target allocations (cash,
  hold variants, top-k by one-bar and two-bar holding return,
  top-five subsets, unequal two-name splits, seeded random
  splits), exact fill-model transitions (sell-then-buy pool
  walk per symbol, buys funded only by decision cash, 25%
  weight cap on decision-close values, flatten at last close).
  The second run used calibrated fee/depth and a one-bar
  lookahead term in the pruning score; its table was kept.
- Finishing in the shipped encoding, scored on an ensemble of
  three fee/depth variants: coordinate sweeps over all 952
  cells, random pair moves (same-bar symbol swaps, one-bar time
  shifts, whole-bar buy scaling, paired perturbations), final
  coordinate sweeps, trade band 322–350.
- Schedule table in `main.py` decodes cell for cell to the
  optimizer output: 322 buy cells, 170 sell cells. 515 buy
  cells and 573 sell cells differ from e5's table; 354 buy and
  129 sell cells differ from e3's.
- `python3 -m py_compile main.py` clean. Standard library only
  (`json`, `statistics`, `sys`). `main.py` 56,671 bytes.

## Not run in this build

The official kit check (0 failed) was not run: it needs the
GitHub repo and the transcripts bundle, which are the parent's
to create. README badges already carry owner `Unicatsolana`
and repo `free-solana-e325f39e-e6`, and `.makefun/owner.json`
carries the same wallet pattern as e4/e5. Nothing submitted, no
repo created, no state touched, no prepare run in this build.
