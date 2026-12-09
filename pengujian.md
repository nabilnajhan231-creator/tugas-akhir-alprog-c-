## Pengujian dan Dokumentasi

## **Tabel Pengujian**

Profil contoh: laki-laki, 18 tahun, 57 kg, 172 cm, kegiatan 1 (sangat jarang olahraga), tujuan 2 (bulking).

Perhitungan target: BMR = 10 x 57 + 6,25 x 172 - 5 x 18 + 5 = 1560. TDEE = 1560 x 1,2 = 1872. Bulking: 1872 + 500 = **2372 kkal**.

| Hari | Kalori | Selisih terhadap 2372 | Status |
|---|---|---|---|
| 1 | 1800 | -572 | KURANG |
| 2 | 2300 | -72 | KURANG |
| 3 | 1950 | -422 | KURANG |
| 4 | 2940 | +568 | LEBIH |
| 5 | 2350 | -22 | PAS |

## Tabel kasus uji

| No | Skenario / input | Hasil diharapkan | Hasil aktual | Status | Catatan |
|---|---|---|---|---|---|
| 1 | **Alur normal, tampilkan data.** Menu utama `1`, lalu `n` pada pertanyaan sorting/searching. | Rekap 5 hari. Rata-rata 2268 kkal, terendah 1800, tertinggi 2940, KURANG 3 hari, PAS 1 hari, LEBIH 1 hari, kepatuhan 20,0%. | Sesuai harapan. Rincian hari 1 sampai 5 tampil dengan target 2372 kkal dan status sesuai tabel data contoh. | Berhasil | Menguji `tampilkanRekapitulasi` dan `tampilkanStatistikRingkasan` |
| 2 | **Pengurutan dari urutan awal belum teratur.** Data awal 1800, 2300, 1950, 2940, 2350. Menu `1`, lanjut `y`, fitur `1` (terkecil ke terbesar), lalu pada eksekusi lain fitur `2`. | Fitur 1: 1800, 1950, 2300, 2350, 2940. Fitur 2: 2940, 2350, 2300, 1950, 1800. | Sesuai harapan pada kedua mode. Status tiap baris ikut berpindah bersama datanya. | Berhasil | Pengurutan memakai salinan, jadi nomor hari pada riwayat asli tidak berubah |
| 3 | **Pencarian status, data ditemukan.** Menu `1`, lanjut `y`, fitur `3`, status `1` (KURANG). | Hari ke-1 (1800), hari ke-2 (2300), dan hari ke-3 (1950), semuanya target 2372 kkal. | Sesuai harapan: tiga baris hasil tampil, berurutan dari hari ke-1 sampai ke-3. | Berhasil | |
| 4 | **Pencarian nomor hari, validasi rentang.** Menu `1`, lanjut `y`, fitur `4`, ketik `10`, lalu `3`. | `10` ditolak dengan pesan rentang 1 sampai 5 dan diminta ulang. `3` menampilkan hari ke-3: 1950 kkal, target 2372, KURANG. | Sesuai harapan. Pesan: "Nomor hari tidak sesuai! Masukkan angka antara 1 sampai 5." lalu hasil hari ke-3 tampil. | Berhasil | Nomor hari di luar rentang ditolak sebelum pencarian, sehingga pesan "tidak ditemukan" tidak muncul pada data ini |
| 5 | **Validasi menu utama.** Ketik `9`, lalu `1`. | Pesan "Pilihan tidak sesuai! Masukkan angka 1 sampai 4.", menu ditampilkan ulang, lalu `1` diterima. | Sesuai harapan. | Berhasil | |

## Cuplikan hasil aktual

Kasus 1:
```
Rata-rata Kalori/Hari : 2268 kkal
Kalori Terendah       : 1800 kkal
Kalori Tertinggi      : 2940 kkal
Jumlah Hari KURANG    : 3 hari
Jumlah Hari PAS       : 1 hari
Jumlah Hari LEBIH     : 1 hari
Kepatuhan Target (PAS): 20.0%
```

Kasus 2 (fitur 1):
```
--- Hasil Sorting Kalori (Terkecil ke Terbesar) ---
- 1800 kkal | Target: 2372 kkal [KURANG]
- 1950 kkal | Target: 2372 kkal [KURANG]
- 2300 kkal | Target: 2372 kkal [KURANG]
- 2350 kkal | Target: 2372 kkal [PAS]
- 2940 kkal | Target: 2372 kkal [LEBIH]
```

Kasus 3:
```
--- Hasil Pencarian Status [KURANG] ---
- Hari ke-1 : 1800 kkal | Target: 2372 kkal [KURANG]
- Hari ke-2 : 2300 kkal | Target: 2372 kkal [KURANG]
- Hari ke-3 : 1950 kkal | Target: 2372 kkal [KURANG]
```

Kasus 4:
```
Masukkan nomor hari yang ingin dicari (1 - 5): Nomor hari tidak sesuai! Masukkan angka antara 1 sampai 5.

Masukkan nomor hari yang ingin dicari (1 - 5):
--- Hasil Pencarian Hari Ke-3 ---
Hari ke-3 : 1950 kkal | Target: 2372 kkal [KURANG]
```