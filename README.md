# ⚡ Validation Chain Engine

Robot trading TradingView (Pine Script v6) yang memvalidasi sinyal secara statistik sebelum menampilkannya.

`Backtest → Walk-Forward → Out-of-Sample → Monte Carlo → Konsensus → Robustness → Gate → BUY / SELL / WAIT`

> **Status:** eksperimental. Belum dikompilasi atau diuji di TradingView.

## Struktur
| File | Fungsi |
|---|---|
| `pine/ValidationChain_Strategy.pine` | Strategi, rantai validasi, panel, alert JSON |
| `pine/ValidationChain_Screener.pine` | Pra-saring 31 simbol + total market cap |
| `watchlist/VCE_Watchlist.txt` | Daftar impor watchlist |
| `docs/PANDUAN.md` | Pemasangan, cara kerja, batasan |

## Mulai cepat
1. Buka Pine Editor di TradingView.
2. Tempel isi `pine/ValidationChain_Strategy.pine`, lalu **Add to chart**.
3. Gunakan timeframe 4H atau 1D dengan candle biasa.

## Batasan utama
- "Agen" adalah aturan tetap, bukan AI.
- Berita dan on-chain diisi manual.
- Tidak mengeksekusi order; hanya mengirim alert.
- Aset berhistori pendek akan menghasilkan WAIT.

Detail ada di [docs/PANDUAN.md](docs/PANDUAN.md).

## Peringatan
Bukan nasihat keuangan. Hasil historis tidak menjamin hasil di masa depan. BUY berarti syarat validasi terpenuhi, bukan harga pasti naik.
