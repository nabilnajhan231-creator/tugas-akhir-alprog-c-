## Progres Pengerjaan Projek

## Tanggal ( 26-November-2026 )

**Pekerjaan:** Menentukan tema permasalahan untuk program, yaitu mencatat dan mengontrol asupan kalori harian bagi orang yang sedang diet (menurunkan, menaikkan, atau menjaga berat badan).

**Keputusan:** Memilih tema penghitung kalori harian diet karena datanya berupa kumpulan catatan per hari. Data seperti ini wajar diurutkan (sorting) dan dicari (searching), serta bisa diolah menjadi status dan statistik.

**Perubahan:** Belum ada kode. Hasil hari ini adalah keputusan tema.

## Tanggal ( 2-Desember-2026 )

**Pekerjaan:**
- Membuat folder repositori di GitHub sesuai struktur yang diminta (`README.md`, `src/main.c`, `docs/`).
- Menanyakan kepada teman tentang cara mereka menghitung kalori makanan sebagai bukti tahap empathize.

**Hasil percakapan dengan teman (anonim):** [isi ringkasan 2-3 kalimat: cara teman menghitung kalori sekarang dan kesulitan yang disebutkan]

**Keputusan:** Program difokuskan pada pencatatan total kalori per hari dan perbandingannya dengan target kalori harian, bukan pada database nilai gizi makanan.

**Perubahan:** Repositori dan struktur folder dibuat.

## Tanggal ( 8-Desember-2026 )
**Pekerjaan:**
- Mulai mengerjakan kode di `src/main.c` dan menulis usulan masalah.
- Merancang dua struct: `profilKebugaran` (nama, usia, jenis kelamin, berat, tinggi, tingkat kegiatan, tujuan) dan `riwayatHari` (total kalori, target hari itu, status).
- Menulis fungsi utama: `isiProfilKebugaran`, `hitungKaloriIdeal`, `catatSatuHari`, `evaluasiHarian`, `tampilkanRekapitulasi`, `urutkanRiwayatKalori` (bubble sort), `cariRiwayatBerdasarkanStatus` dan `cariRiwayatBerdasarkanHari` (linear search), `simpanData`, dan `panggilData`.

**Keputusan:**
- Target kalori dihitung dari BMR (rumus Mifflin-St Jeor), dikali faktor tingkat kegiatan (1,2 sampai 1,725), lalu disesuaikan tujuan diet (cutting -500, bulking +500, maintenance 0).
- Status harian ditentukan dari selisih total kalori dengan target: KURANG bila kurang dari -50 kkal, LEBIH bila lebih dari +50 kkal, selain itu PAS.
- Target disimpan per hari di `riwayatHari.targetHariIni` supaya riwayat lama tidak berubah bila profil diganti.
- Riwayat disimpan dalam array of struct berkapasitas 365 hari (di atas syarat minimal 20 data) dan ditulis ke file biner `dataKalori.dat`.
- Menyediakan 5 data contoh (dummy) yang dibuat otomatis bila file data belum ada.

**Perubahan:** Kode versi awal yang dapat dijalankan dan dokumen usulan masalah.

## Tanggal ( 9-Desember-2026 )

**Pekerjaan:** Melanjutkan pengerjaan kode hari sebelumnya, membuat flowchart (alur utama dan per fungsi), lalu memperbaiki beberapa hal yang ditemukan saat meninjau alur.

**Kendala dan perbaikan:**

1. **File data tidak pernah terbaca ulang.** `simpanData` menulis ke `"dataKalori.txt"`, sedangkan `panggilData` membaca `"dataKalori.dat"`, sehingga program selalu kembali ke data contoh.

   Sebelum:
   ```c
   FILE *fp = fopen("dataKalori.txt", "wb");
   ```
   Sesudah:
   ```c
   FILE *fp = fopen(namaFile, "wb");
   ```

2. **Blok sorting/searching tertulis dua kali di `main`** (jalur lihat data dan jalur catat hari baru). Blok itu dipindahkan ke satu fungsi `menuSortingSearching(indeksHari, riwayat)` yang dipanggil dari kedua jalur.

3. **Sisa input tertinggal.** Satu `getchar()` di awal `catatSatuHari` hanya membuang satu karakter, sehingga sisa input yang lebih panjang bisa terbaca sebagai nama makanan berikutnya.

   Sebelum:
   ```c
   getchar();
   ```
   Sesudah:
   ```c
   int c;
   while ((c = getchar()) != '\n' && c != EOF) {}
   ```

**Perubahan lain:**
- Menambah fungsi `tampilkanStatistikRingkasan` (rata-rata, terendah, tertinggi, jumlah hari per status, persentase kepatuhan) supaya rekap lebih dari sekadar menampilkan ulang input.
- Menambah pilihan menu 4 (keluar program).

## Masalah yang masih tercatat
- Beberapa `scanf` angka (usia, kegiatan, tujuan, kalori, dan menu) belum mengecek hasilnya, sehingga input huruf dapat membuat validasi berulang tanpa henti. Berat dan tinggi sudah ditangani.
- Menu utama hanya muncul sekali per eksekusi program.