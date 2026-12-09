## Laporan Tugas Akhir

- Proyek: Sistem Penghitung Kalori Harian Diet
- Nama : Muh Nabil Najhan Masykur
- Kelas : MKB_1A
- Mata kuliah: Algoritma dan Pemrograman

## 1. Analisis masalah

Orang yang menjalankan diet perlu tahu target kalori hariannya dan perlu memantau apakah asupannya sesuai. Cara yang umum dipakai adalah mencatat manual di catatan ponsel. Cara ini tidak menghasilkan target, status, maupun rekap, sehingga pengguna sulit menilai kemajuan dietnya. Program ini menyelesaikan sebagian masalah tersebut: menghitung target, mencatat asupan harian, memberi status, dan merangkum riwayat.

## 2. Bukti empathize

[ISI dengan ringkasan pengamatan/percakapan Anda sendiri, sama seperti yang ditulis di usulan-masalah.md.]

## 3. Solusi dan batasan

Solusi. Pengguna mengisi profil (usia, jenis kelamin, berat, tinggi, tingkat kegiatan, tujuan diet). Program menghitung target kalori harian, lalu pengguna mencatat makanan per hari. Setiap hari dinilai KURANG, PAS, atau LEBIH terhadap target. Riwayat dapat direkap, diurutkan, dan dicari. Data tersimpan ke berkas sehingga bisa dilanjutkan pada penggunaan berikutnya.

Batasan. Hanya kalori yang dicatat; tidak ada database makanan; satu profil per berkas data; hasil adalah estimasi umum dan bukan saran medis; tidak ada edit/hapus per hari; kapasitas 365 hari.

## 4. Algoritma utama

Target kalori. BMR dihitung dengan rumus Mifflin-St Jeor: laki-laki 10B + 6,25T - 5U + 5, perempuan 10B + 6,25T - 5U - 161 (B berat kg, T tinggi cm, U usia). BMR dikali faktor kegiatan (1,2; 1,375; 1,55; 1,725) menjadi TDEE. Tujuan diet menyesuaikan: cutting TDEE - 500, bulking TDEE + 500, maintenance TDEE. Hasil dibulatkan dengan fungsi pembulatan.

Status harian. selisih = total - target. Jika selisih < -50 status KURANG, jika selisih > 50 status LEBIH, selain itu PAS. Toleransi ±50 kkal dipakai agar selisih kecil tetap dianggap sesuai target.

Statistik. Satu kali penelusuran array mencari kalori minimum dan maksimum serta menghitung jumlah hari tiap status. Rata-rata dihitung dari akumulasiKalori / jumlahHari, dan kepatuhan adalah jumlah hari PAS / jumlah hari × 100%.

## 5. Rancangan data

Data berbentuk array of struct riwayatHari riwayat[365] yang berpasangan dengan satu profilKebugaran. Setiap elemen menyimpan total kalori, target pada hari itu, dan status. Target disimpan per hari agar riwayat tetap benar jika target berubah di kemudian hari. Berkas biner dataKalori.dat menyimpan profil, jumlah hari, akumulasi kalori, lalu seluruh riwayat.

## 6. Pembagian fungsi

# Pembagian Fungsi

| No | Nama Fungsi | Tanggung Jawab Utama | Masukan / Parameter | Keluaran / Hasil |
|---|---|---|---|---|
| 1 | `buatProfilDiet` | Meminta serta memvalidasi data pengguna (nama, usia, jenis kelamin, berat badan, tinggi badan, tingkat aktivitas, dan tujuan diet) lalu menghitung BMR, TDEE, dan target kalori harian. | Data input dari terminal / `struct Profil` | Profil diet baru tersimpan dengan target kalori harian siap pakai |
| 2 | `tambahRiwayatHari` | Memvalidasi serta menambahkan catatan konsumsi kalori harian ke array riwayat (maksimal 20 hari) dan menentukan status (`KURANG`, `PAS`, atau `LEBIH`) terhadap target kalori. | Array `struct Riwayat`, jumlah data, kapasitas maksimal, target kalori | Jumlah data riwayat bertambah dan data baru tersimpan |
| 3 | `tampilkanRekapitulasi` | Mengecek kondisi data kosong, lalu menampilkan daftar rincian kalori per hari beserta target dan statusnya di terminal. | Array `struct Riwayat`, jumlah data, target kalori | Tampilan tabel/daftar riwayat harian di terminal |
| 4 | `tampilkanStatistikRingkasan` | Menghitung dan menampilkan rata-rata kalori/hari, kalori terendah, kalori tertinggi, jumlah hari per status (`KURANG`, `PAS`, `LEBIH`), serta persentase kepatuhan target (`PAS`). | Array `struct Riwayat`, jumlah data | Tampilan ringkasan statistik di terminal |
| 5 | `urutkanRiwayatKalori` | Mengurutkan salinan array riwayat berdasarkan jumlah kalori dari terkecil ke terbesar atau terbesar ke terkecil menggunakan algoritma sorting buatan sendiri (tanpa mengubah urutan nomor hari pada array asli). | Array `struct Riwayat`, jumlah data, mode urutan (menaik/menurun) | Tampilan hasil pengurutan kalori beserta target dan statusnya |
| 6 | `cariRiwayat` | Mencari data riwayat berdasarkan status (`KURANG`, `PAS`, `LEBIH`) atau nomor hari menggunakan algoritma searching buatan sendiri, lalu menampilkan hasil yang cocok atau pesan tidak ditemukan. | Array `struct Riwayat`, jumlah data, kriteria pencarian | Tampilan data yang cocok atau pesan keterangan tidak ditemukan |
| 7 | `bacaAngkaValid` | Memvalidasi input angka dari pengguna agar berada dalam rentang nilai minimum dan maksimum yang diizinkan sebelum diproses lebih lanjut. | Batas bawah, batas atas, pesan prompt/error | Nilai numerik bulat yang sudah tervalidasi |


## 7. Pemilihan algoritma sorting dan searching

**Sorting**: bubble sort pada totalKalori. Jumlah data paling banyak 365, sehingga bubble sort dengan kompleksitas O(n²) (sekitar 66 ribu perbandingan pada kasus terburuk) masih cepat. Algoritma ini sederhana, mudah dijelaskan, dan mudah diubah arah urutnya cukup dengan membalik tanda perbandingan. Sorting dikerjakan pada salinan array sehingga riwayat asli tetap berurutan menurut hari dan nomor hari tidak berubah. Kegunaannya bagi pengguna: melihat hari dengan asupan terendah dan tertinggi.

**Searching**: linear search. Data tidak terurut menurut status, sehingga binary search tidak bisa dipakai tanpa mengurutkan data lebih dulu. Pencarian status perlu mengumpulkan semua hari yang cocok, bukan hanya satu, sehingga penelusuran lengkap O(n) memang diperlukan. Kegunaannya bagi pengguna: meninjau semua hari berstatus tertentu, misalnya semua hari LEBIH. Untuk pencarian berdasarkan nomor hari, linear search dipilih demi konsistensi dengan fitur lain. Karena nomor hari identik dengan indeks + 1, akses langsung riwayat[hari - 1] sebenarnya bisa lebih efisien, dan ini dicatat sebagai peluang perbaikan.

## 8. Batasan dan keterbatasan program
Menu utama dijalankan satu kali per eksekusi program; setelah menu 1 atau pencatatan selesai, program berakhir.
Beberapa input angka memakai scanf tanpa memeriksa hasilnya (usia, kegiatan, tujuan, kalori, dan menu). Input huruf pada bagian ini dapat membuat perulangan validasi tidak berhenti. Hanya input berat dan tinggi yang sudah menangani kasus ini.
Berkas biner menyimpan struct apa adanya sehingga tidak dijamin dapat dibaca di komputer dengan arsitektur atau compiler berbeda.
Jika kapasitas 365 hari sudah penuh saat memilih menu 2, tidak ada pesan penjelasan; pencatatan langsung dilewati.
Data contoh bersifat simulasi dan anonim.