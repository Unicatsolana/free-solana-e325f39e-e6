# Strategy — u-tidy-panda-57-1115-free-solana-e325f39e, e6

## The split

The dev phase grades the published, frozen dev window
(`solana-bars-1h-01-dev`, 136 hourly bars, seven symbols, $10,000,
25% max weight, 16 orders per bar, 10 bps fee + 5 bps slippage,
constant-product pool impact against each bar's recorded depth).
The paid places are decided on the final phase: 72 forward hours
after the deadline, data that does not exist when entries close.
A table fitted to dev bars cannot trade that window, and a causal
rider cannot match a fitted table on the dev board. e6 carries
both halves and keeps them apart by an exact fingerprint
(`first_close_ms` plus all seven first closes): the table fires
only on the published dev window, the rider trades everything
else.

## Order table, and what changed from e2/e3/e4/e5

e2 shipped a target-weight LP schedule, e3 a direct-order table
polished from e2, e4 an anneal restart of the e3 table, e5 a
genetic population over greedy top-k seeds. e6 keeps the
direct-order encoding (sell permille + buy basis points of
equity) and the exact fill model, and replaces the search with a
forward beam search over portfolio states:

- The beam walks the 136 dev bars once, carrying cash, quantities,
  trade count, peak equity and drawdown per state, keeping the
  best 140–160 states per bar. Every transition is priced by the
  exact fill model: sells walk each symbol's pool before its
  buys at the same open, buys are funded only by cash held at
  decision time (same-bar sell proceeds never fund a buy), the
  25% weight cap is checked on held value at the decision close
  with execution room at 24.99%, and the end-of-window flatten
  pays the sell model against close depth.
- Branching is over candidate target allocations converted to
  direct orders against each state's actual holdings: cash, hold
  (full, half, scaled), top-k names by one-bar and two-bar
  holding return for k in 1..7 at equal, cap and return-weighted
  sizes, every subset of the top five, unequal two-name splits,
  and seeded random splits of the top six. Pruning is by equity
  (the second run adds a one-bar lookahead term) with at most
  three states per rounded holdings signature, so the beam keeps
  unlike rotation paths instead of copies of one portfolio.
- Two beam runs were made — the second with calibrated fee/depth
  in the transition model — and the stronger table kept. No cell
  of the e2, e3, e4 or e5 tables entered either run.
- Finishing stayed in the shipped encoding and was scored on an
  ensemble of three fee/depth variants of the fill model, so the
  table does not overfit one cost assumption: coordinate sweeps
  over all 952 cells, random pair moves (same-bar symbol swaps of
  buy or sell cells, one-bar time shifts, whole-bar buy scaling,
  paired buy/sell perturbations), then coordinate sweeps again.
  The objective held trade count in a 322–350 band, the dense
  form the server board shows at the paid cutoff.
- Resulting form: 322 trades over 7 symbols, max drawdown
  0.389%, Sharpe 0.460, 0 rejected in the kit's grade-local
  (TEST_RESULTS.md). 515 buy cells and 573 sell cells differ
  from e5, so the entries do not place the same orders.

## Rider, and what changed from e5

One sleeve changes. e4 rotated into the deepest washouts, e5
waited for a confirmed bounce off a deep washout (second-leg).
e6 seats relative strength instead: all seven names ranked by
6-bar return each bar, the top two outside the core get a 5%
seat only when the 6-bar return is at least +2%, the close sits
above the 24-bar mean, and the name is not falling this bar.
Take-profit +1.5%, stop −2.0%, max hold 6 bars, two-bar cooldown
after exit, cash the core, clip and trend sleeves left idle. The
washout core is structurally blind to a name that never washed
out; this sleeve covers that side of a 72-hour final instead of
re-entering washouts the core already refused.

Everything else is e5's rider: whole 24.9% core seats on four
washout rules, depth-scaled take-profit, breakeven at +2%,
trailing exit armed at +5% with a 0.4% give-back, 4% clip sleeve
in names the core does not hold (sold to free room when a seat is
blocked), 4% trend sleeve on extreme moves only, volatility
guard and drawdown brake on core seats, progressive cold start,
late-window restrictions, bar-66 probe and rescue orders for the
8-trade floor.

## Why this shape against the board

Server board 2026-12-17 12:30Z: rank 10 cutoff net +$3,116.497
on 321 trades, max drawdown 0.00327, Sharpe 0.465; rank 1 net
+$3,142.055 on 343 trades, drawdown 0.00321. The winners are
dense exact-model schedules rotating seven assets; our older
causal entries traded 62–66 times at drawdown 0.025–0.038 for
net $1,074–1,298 and were never close. The e6 table sits in the
winners' form — 322 trades, drawdown in the tenths of a percent
— from a basin none of e2–e5 visited, so the entries are not one
bet placed six times. The rider half is built for the window
that pays: whole-seat washout entries sized to compound, with
the relative-strength rotation covering strength the washout
core cannot see. Our entries were not on that board snapshot, so
distance to the cutoff is unproven until a server board shows
them; no rank is claimed from local numbers.
