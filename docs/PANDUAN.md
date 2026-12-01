# Panduan Validation Chain Engine (TradingView)

**Status:** kode ini belum dikompilasi atau diuji di TradingView. Jika Pine Editor menampilkan error, kirim pesan error beserta nomor barisnya.

## Pemasangan
1. Pine Editor → tempel `pine/ValidationChain_Strategy.pine` → Save → Add to chart.
2. Pakai timeframe 4H (disarankan) atau 1D, dengan candle biasa (bukan Heikin Ashi/Renko).
3. Robot otomatis memakai simbol yang sedang tampil di chart.
4. Screener: tambahkan `pine/ValidationChain_Screener.pine` sebagai indikator terpisah.
5. Watchlist: menu watchlist → Import list → `watchlist/VCE_Watchlist.txt`.
6. Alert: Create alert → pilih strategi ini → "alert() function calls only".

## Alur
Data historis → Backtest → Walk-Forward → Out-of-Sample → Monte Carlo → Konsensus → Robustness → Gate → BUY / SELL / WAIT

- **Walk-forward:** 5 kandidat parameter. Dipilih dari Train, disaring di Validation, dinilai di Test. Default 12/3/3 bulan, bergeser tiap 3 bulan.
- **Holdout OOS:** mulai 1 Juli 2025, parameter dibekukan. Jika Anda mengubah pengaturan setelah melihat hasil holdout, data itu tidak lagi "belum pernah dipakai".
- **Monte Carlo:** block bootstrap 10.000 simulasi dari trade out-of-sample (minimal 20 trade).
- **Gate:** satu syarat gagal = WAIT.

## Yang TIDAK bisa dilakukan Pine Script
| Permintaan | Yang dilakukan |
|---|---|
| Agen AI independen | 15 agen berbasis aturan (bukan LLM) |
| Berita, narasi, sentimen | Input manual; tanpa isian = tidak tersedia |
| On-chain, aktivitas jaringan, adopsi | Input manual on-chain; sisanya tidak dinilai |
| Order book, likuiditas bursa | Proksi volume dan open interest |
| Funding historis | Isi manual sebagai biaya tetap |
| Valuasi, nilai intrinsik | Tidak dihitung. Hanya INTC dan NVDA: pertumbuhan pendapatan, arus kas bebas, utang |
| 50.000+ simulasi | Default 10.000; batas waktu Pine membatasi |
| Eksekusi order otomatis | Hanya alert JSON; perlu layanan webhook terpisah |

## Penyesuaian terhadap spesifikasi
- Bobot contoh Anda berjumlah **105%**, bukan 100%. Setelah agen tambahan, semua bobot dinormalisasi. Data yang tidak tersedia dikeluarkan dan menurunkan confidence.
- "Keriangan" saya artikan **volatilitas** (kemungkinan salah terjemah).
- "Total market yang tampil menjadi symbol" saya artikan: simbol chart aktif dipakai otomatis, dan CRYPTOCAP:TOTAL masuk watchlist serta konteks pasar.
- Uji "±1 candle" hanya +1 (telat). Maju 1 candle berarti memakai data masa depan.
- Periode 2022–2030: hasil hanya mencakup data yang sudah ada.
- Rumus skor (Validation, Edge, Robustness, Overfitting, keyakinan agen) adalah heuristik buatan saya, bukan standar statistik.

## Catatan simbol
- TON berganti ticker menjadi **GRAM** pada 2026.
- XAU, XAG, XPD, INTC, NVDA, QQQ dan XMR memakai perpetual Binance (`.P`). Cek bahwa tiap ticker terbuka di TradingView Anda.
- Perpetual emas/perak baru ada sejak Januari 2026, dan saham menyusul. Riwayatnya terlalu pendek untuk walk-forward 12/3/3, jadi hasilnya WAIT. Untuk riset, pakai chart acuan berhistori panjang (misalnya OANDA:XAUUSD, NASDAQ:NVDA), turunkan fee sesuai broker, dan ingat harganya bisa berbeda dari perpetual.
- Koin yang relatif baru juga bisa gagal syarat jumlah trade.

## Hal lain
- Angka di panel dan di Strategy Tester akan berbeda: panel memakai mesin simulasi sendiri (stop berlaku sejak bar entry, biaya dalam persen). Gate memakai angka panel.
- Jumlah bar yang bisa dimuat tergantung paket TradingView. Jika data tidak sampai 2022, periode uji otomatis lebih pendek.
- Jika muncul error batas waktu, turunkan "Simulasi per bar" menjadi 25–50.
- BUY berarti evidence historis lolos gate, **bukan** jaminan harga naik. Uji dengan paper trading dulu.
