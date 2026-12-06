# Prediction Market — Safe Play

Skill untuk bermain prediction market gaya aman (peluang tinggi) atas nama pengguna.
Dibangun 3 Des 2026 atas persetujuan pengguna ("pake semua, kurang tambah lagi").
Berlaku bersama on-chain-safety-rails: setiap posisi wajib preview lengkap +
persetujuan eksplisit pengguna per transaksi sebelum eksekusi.

## Prinsip gaya aman
- Target: outcome dengan probabilitas sebenarnya tertinggi, bukan payout terbesar.
- Probabilitas sebenarnya ≠ share pool. Share pool = cerminan taruhan kerumunan;
  selalu bandingkan dengan base rate empiris (distribusi historis kejadian yang
  diprediksi, mis. return 15-harian token dari data harga publik).
- Hanya masuk bila EV empiris positif: EV = payout × p_empiris − 1 > 0,
  dan p_empiris cukup tinggi untuk gaya aman (≥ 0,55 sebagai lantai awal;
  sesuaikan per platform dan catat alasannya).
- Likuiditas minimum: pool dan jumlah peserta cukup besar sehingga posisi kita
  tidak menggerakkan payout secara material (posisi ≤ 2% pool sebagai patokan).
- Resolusi: sumber resolusi harus jelas dan resmi (exchange/oracle yang disebut
  market), tanggal hasil diketahui; hindari market dengan kriteria ambigu.
- Ukuran posisi: dibatasi per market (maks 10–15% saldo per posisi), tersebar di
  beberapa market, tidak all-in. Testnet: perlakukan seperti uang sungguhan
  agar disiplinnya terbentuk.

## Alur kerja per market
1. Tarik data market dari API resmi platform (harga/share per outcome, pool,
   peserta, fee, jadwal tutup prediksi, tanggal hasil, sumber resolusi).
2. Hitung probabilitas tersirat dari share/payout.
3. Hitung base rate empiris dari data publik (CoinGecko/exchange): distribusi
   kejadian dalam jendela waktu yang sama dengan market (mis. return 15 hari),
   dari riwayat terpanjang yang tersedia; catat ukuran sampel.
4. EV per outcome = payout × p_empiris − 1. Perhatikan apakah payout yang
   ditampilkan sudah bersih fee platform; bila ragu, nyatakan asumsi.
5. Saring kandidat: p_empiris ≥ lantai aman, EV > 0, likuiditas lolos,
   resolusi jelas. Urutkan per EV dan per p_empiris.
6. Preview ke pengguna per posisi: market, outcome, harga/share saat ini,
   payout, p_empiris + ukuran sampel, EV, ukuran posisi usulan, untung
   maksimum, rugi maksimum (= ukuran posisi), tanggal hasil.
7. Eksekusi hanya sesudah persetujuan eksplisit; catat posisi di jurnal
   (market, outcome, ukuran, payout saat masuk, tanggal hasil).
8. Pantau sampai resolusi; laporkan hasil + kalibrasi (p_empiris vs kejadian)
   untuk memperbaiki base rate berikutnya.

## Larangan
- Jangan mengejar outcome payout besar berprobabilitas rendah (gaya aman).
- Jangan masuk market yang base rate-nya tidak bisa dihitung (token terlalu
  baru / data tidak ada) kecuali pengguna memerintahkan secara eksplisit.
- Jangan deposit uang nyata ke platform testnet; dana uji hanya dari faucet/
  klaim gratis platform.
- Jangan pernah memasukkan seed phrase/private key; login hanya jalur resmi
  (email/Google/wallet yang disetujui pengguna).
