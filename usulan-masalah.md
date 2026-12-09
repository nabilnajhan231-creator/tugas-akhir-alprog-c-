## Judul : Program Penghitung Kalori Makanan Harian

## **1.RINGKASAN MASALAH**
Seorang individu ingin mengatur pola makannya dengan tujuan mengurangi atau menambahkan berat badan yang dimiliki, individu tersebut kesulitan untuk menghitung jumlah kalori yang dikonsumsi, sehingga sulit memastikan apakah kurang atau melebihi jumlah kebutuhan harian yang ideal.

## **2.PENGGUNA**
Individu yang sedang ingin diet (baik itu bulking maupun cutting)

## **3.BUKTI KONTEKS**
Saya memiliki teman yang yang sedang giat berolahraga dimana dia sangat memperhatikan asupan kalori pada makanan yang dikonsumsi hariannya, dia cukup kewalahan untuk menghitung kalori dari masing-masing makanan secara manual dan juga kesulitan untuk memperhatikan apakah kalorinya sudah ideal atau belum dengan targetnya

## **4.SOLUSI**
Program terminal berbahasa C ini bertujuan untuk menghitung jumlah asupan kalori harian serta mengevaluasinya terhadap kebutuhan ideal pengguna. Pengguna dapat memasukkan data profil kebugaran (nama, usia, jenis kelamin, berat badan, tinggi badan, tingkat aktivitas fisik, dan tujuan diet cutting, bulking, atau maintenance) untuk menghitung target kalori harian ideal menggunakan rumus BMR/TDEE yang dibulatkan ke bilangan bulat. Selain itu, pengguna dapat mencatat makanan dan minuman beserta kalorinya per hari, memperbarui profil di sela hari pencatatan, melihat rekapitulasi serta rata-rata kalori harian, dan menelusuri riwayat dengan fitur sorting dan searching.

## **5.BATASAN**
- Tidak menyimpan kandungan gizi lain hanya kalori.
- Pengguna mengetik sendiri nama dan kalori makanan.
- Satu profil pengguna per berkas data.
- Hasil perhitungan adalah estimasi umum, bukan saran medis.
- Tidak ada fitur edit atau hapus data per hari.
- Kapasitas pencatatan riwayat harian dibatasi maksimal 365 hari
- Pengisian usia dibatasi 1-100 tahun
- Pengisian tinggi badan dibatasi 1-250 cm
- Pengisian berat badan dibatasi 1-650 kg

## **6.RENCANA DATA**
- Data Profil Kebugaran (struct profilKebugaran): nama (char[50]), usia (int), jenisKelamin (char), berat (double), tinggi (double), kegiatan (int 1–4), dan tujuan (int 1–3).
- Data Riwayat Harian (struct riwayatHari): disimpan dalam array berkapasitas maxHari (365), berisi totalKalori (double), targetHariIni (int), dan status (char[15]: "KURANG", "PAS", atau "LEBIH").
- Data Pencatatan Makanan & Rekapitulasi: input nama makanan/minuman (char[100]) dan kalori per item (double) yang diakumulasikan per hari serta keseluruhan hari untuk menghitung rata-rata kalori harian.

## **7.SORTING**
- Menggunakan algoritma Bubble Sort pada array salinan dari riwayat harian agar urutan asli riwayat per hari tetap terjaga.
- Mengurutkan data riwayat berdasarkan totalKalori dalam dua pilihan arah: menaik (dari kalori terkecil ke terbesar) dan menurun (dari kalori terbesar ke terkecil), lalu menampilkan total kalori, target harian, dan status tiap entri yang terurut.

## **8.SEARCHING**
- Menggunakan algoritma Linear Search untuk menelusuri data pada array riwayat dari indeks awal hingga jumlah hari tercatat.
<<<<<<< HEAD
- Menyediakan dua jenis pencarian: berdasarkan status (KURANG, PAS, atau LEBIH) untuk menampilkan seluruh hari yang cocok dengan status tersebut, dan berdasarkan nomor hari (1 hingga jumlah hari tercatat) untuk menampilkan detail catatan kalori pada hari tertentu.
=======
- Menyediakan dua jenis pencarian: berdasarkan status (KURANG, PAS, atau LEBIH) untuk menampilkan seluruh hari yang cocok dengan status tersebut, dan berdasarkan nomor hari (1 hingga jumlah hari tercatat) untuk menampilkan detail catatan kalori pada hari tertentu.
>>>>>>> 1d15a9ad59abd30c27343668cccda66651a0b853
