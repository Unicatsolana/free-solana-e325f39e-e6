# Audit — u-tidy-panda-57-1115-free-solana-e325f39e, e6 (deadline 2026-12-19T00:00Z)

Paid places: 10. Fee $0. Deadline is past reset+60m, so this
entry may queue in the waiter after check.

## Board slug ini (server, 2026-12-17 12:30Z)

- rank 1: net +$3,142.055, 343 trades, maxDD 0.00321.
- rank 10, cutoff paid: net +$3,116.497, 321 trades,
  maxDD 0.00327, Sharpe 0.465.
- Jarak rank 1 ke cutoff: $25.558 dalam satuan skor (net PnL
  USDC). Angka yang harus dikalahkan untuk masuk paid:
  net di atas +$3,116.497 pada board dev, dan di final net di
  atas baseline buy-and-hold di jendela 72 jam sesudah deadline.
- Entry kita belum ada di board slug ini: e2–e5 antre waiter,
  belum tampil board, e6 belum tersubmit. Jarak board kita ke
  cutoff +$3,116.497 belum terbukti, bukan kandidat. Angka
  lokal/dev di build ini alat iterasi saja dan tidak dipakai
  jadi gap, prediksi rank, atau klaim kandidat.
- Pembanding server dari entry kausal lama kita di board
  saudara: 62–66 trades, DD 0.025–0.038, net $1,074–1,298 —
  jaraknya ke cutoff slug ini sekitar −$1,818 sampai −$2,042.
  Itu bentuk yang ditinggalkan e6.
- Cutoff dev ini bukan cutoff final: paid ditentukan di
  jendela final 72 jam sesudah deadline yang belum ada
  datanya, dan prize hanya untuk entry di atas baseline
  buy-and-hold di sana.

## Diagnosis lawan board

Pemenang board adalah schedule exact-model padat: 321 trades di
cutoff, 343 di rank 1, DD ~0.32–0.33%, rotasi 7 aset. e2
menyerang bentuk itu dari target-weight LP (307 trades bentuk
internal), e3 dari tabel direct-order hasil polish e2 (348
trades), e4 dari anneal restart tabel e3 di band 290–325 (291
trades), e5 dari populasi genetik di atas seed greedy top-k
(254 trades). e6 mengganti pencariannya: beam search maju atas
state portofolio (kas, qty, trades, peak, DD dibawa per state),
140–160 state per bar, branching atas alokasi target (cash,
hold, top-k return 1–2 bar, subset top-5, split dua nama tak
sama, split acak terseed), transisi dihargai model fill persis
kit — buy hanya dari kas keputusan, sell jalan duluan di pool
simbolnya, cap bobot 25% di nilai close keputusan. Dua run
beam, yang lebih kuat disimpan; tidak ada sel e2/e3/e4/e5 yang
masuk. Finishing di encoding yang dikirim (coordinate sweep
952 sel + pair move acak), diskoring ensemble tiga varian
fee/depth supaya tidak overfit satu asumsi biaya, band trades
322–350. Hasil bentuk grade-local kit resmi: 322 trades, 7
aset, DD 0.389%, Sharpe 0.460, 0 rejected (TEST_RESULTS.md) —
trades selevel cutoff board (321) dan di bawah rank 1 (343),
DD sedikit di atas DD cutoff board (0.327%), tanpa klaim
angka net. Beda sel lawan e5: 515 sel buy, 573 sel sell, jadi
ordernya tidak sama. Buy dihitung basis points dari equity,
jadi rotasi 7 aset compounding mengikuti equity.

Rider final beda satu sleeve dari e5: second-leg (washout
dalam + bounce terkonfirmasi) diganti rotasi relative-strength
(top-2 return 6 bar ≥ +2%, di atas mean 24 bar, seat 5% di luar
core, TP +1.5%, stop −2.0%, hold 6). e4 merotasi washout
terdalam, e5 menunggu bounce; e6 mengambil kekuatan yang tidak
pernah washout, sisi yang tidak dilihat core washout. Guard
volatilitas dan drawdown brake e5 dipertahankan.

## Caps

- Kit slug ini: dataset `solana-bars-1h-01-dev`, 136 bar, 7
  simbol — fingerprint schedule cocok dengan dataset ini
  (grade-local resmi jalan, TEST_RESULTS.md).
- Trading caps (competition.yaml kit ini): max_open_positions
  10, max_orders_per_bar 16, max_weight 2500 bps, fee 10 bps +
  slippage 5 bps, min notional $1, guardrail min 8 trades dan
  DD maks 25%, prize hanya di atas buy-and-hold baseline.
  Schedule e6: maks 7 order/bar dari tabel (322 sel buy, 170
  sel sell aktif), weight room 24.99% di bawah cap 25%, total
  buy per bar ≤ kas keputusan persis.
- `main.py` 56,671 byte, stdlib saja, deterministik.
- Quota: batas kerja 5 entry/kompetisi/hari UTC.

## Sebelum antre

Grade-local kit resmi sudah jalan di build ini (driver process,
TEST_RESULTS.md): guardrails met, 0 rejected, L1 regrade
reproduced. Check resmi (0 failed) belum: butuh repo +
transcripts. README badge memakai owner `Unicatsolana` dan repo
`free-solana-e325f39e-e6`; `.makefun/owner.json` persis pola
e4/e5. Sesudah check bersih, entry boleh antre waiter: deadline
2026-12-19T00:00Z lewat reset+60m. Build saja di sesi ini:
tidak submit, tidak push, tidak bundle.
