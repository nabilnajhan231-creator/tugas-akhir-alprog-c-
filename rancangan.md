## **Rancangan Progres**

## 1. Flowchart

![Flowchart](flowchart.png)
---

## 2, Rancangan struktur
```c
struct profilKebugaran {
    char nama[50];
    int usia;
    char jenisKelamin;  
    double berat;        
    double tinggi;    
    int kegiatan;        
    int tujuan;          
};

struct riwayatHari {
    double totalKalori;
    int targetHariIni;
    char status[15];     
};

```

## 3. Daftar fungsi
| Fungsi                        | Tanggung jawab |
| :---                          | :---  |
| namaValid                     | Memeriksa nama tidak kosong dan tidak hanya spasi/tab |
| pembulatan	                | Membulatkan double ke int |
| nilaiMutlak                   | Mengembalikan nilai absolut |
| tampilkanHeader               | Mencetak judul program |
| isiProfilKebugaran            | Meminta dan memvalidasi data profil |
| hitungKaloriIdeal	            | Menghitung BMR, TDEE, dan target kalori sesuai tujuan |
| catatSatuHari                 | Mencatat makanan dalam satu hari dan mengembalikan totalnya |
| evaluasiHarian                | Membandingkan total dengan target dan menentukan status |
| tampilkanStatistikRingkasan   | Menghitung rata-rata, min, maks, jumlah per status, kepatuhan |
| tampilkanRekapitulasi         | Mencetak rekap, statistik, dan rincian tiap hari |
| urutkanRiwayatKalori          | Bubble sort pada salinan riwayat |
| cariRiwayatBerdasarkanStatus  | Linear search berdasarkan status |
| cariRiwayatBerdasarkanHari    | Linear search berdasarkan nomor hari |
| menuSortingSearching          | Menu berulang untuk sorting dan searching |
| simpanData / panggilData      | Menyimpan dan membaca data dari berkas biner |

## 4. Kode non final
```c
#include <stdio.h>
#include <string.h>

const int maxHari = 365;

struct profilKebugaran {
    char nama[50];
    int usia;
    char jenisKelamin;
    double berat;
    double tinggi;
    int kegiatan;
    int tujuan;
};

struct riwayatHari {
    double totalKalori;
    int targetHariIni;
    char status[15];
};

int namaValid(const char nama[]) {
    int panjang = (int)strlen(nama);
    if (panjang == 0) {
        return 0;
    }
    for (int i = 0; i < panjang; i++) {
        if (nama[i] != ' ' && nama[i] != '\t') {
            return 1;
        }
    }
    return 0;
}

int pembulatan(double nilai) {
    if (nilai >= 0.0) {
        return (int)(nilai + 0.5);
    } else {
        return (int)(nilai - 0.5);
    }
}

double nilaiMutlak(double nilai) {
    if (nilai < 0.0) {
        return -nilai;
    } else {
        return nilai;
    }
}

void tampilkanHeader(void) {
    printf("==================================================\n");
    printf("   SISTEM PENGHITUNG KALORI HARIAN DIET (DRAFT)   \n");
    printf("==================================================\n");
}

struct profilKebugaran isiProfilKebugaran(void) {
    struct profilKebugaran p;
    char sisaInput;

    printf("\n--- Input Profil Kebugaran ---\n");

    do {
        printf("Nama Lengkap       : ");
        fgets(p.nama, sizeof(p.nama), stdin);
        p.nama[strcspn(p.nama, "\n")] = '\0';
        if (!namaValid(p.nama)) {
            printf("Nama tidak valid! Masukkan nama yang sesuai.\n");
        }
    } while (!namaValid(p.nama));

    do {
        printf("Usia (1-100 tahun) : ");
        scanf("%d", &p.usia);
        if (p.usia < 1 || p.usia > 100) {
            printf("Usia tidak valid! Masukkan angka antara 1 sampai 100.\n");
        }
    } while (p.usia < 1 || p.usia > 100);

    do {
        printf("Jenis Kelamin (L/P): ");
        scanf(" %c", &p.jenisKelamin);
        if (p.jenisKelamin != 'L' && p.jenisKelamin != 'l' &&
            p.jenisKelamin != 'P' && p.jenisKelamin != 'p') {
            printf("Jenis kelamin tidak valid! Masukkan 'L' atau 'P'.\n");
        }
    } while (p.jenisKelamin != 'L' && p.jenisKelamin != 'l' &&
             p.jenisKelamin != 'P' && p.jenisKelamin != 'p');

    do {
        printf("Berat Badan (kg)   : ");
        if (scanf("%lf", &p.berat) != 1) {
            printf("Berat Badan tidak valid!\n");
            sisaInput = ' ';
            while (sisaInput != '\n') {
                sisaInput = getchar();
            }
            p.berat = 0;
        } else if (p.berat <= 0 || p.berat > 600) {
            printf("Berat badan harus antara 1 sampai 600 kg!\n");
        }
    } while (p.berat <= 0 || p.berat > 600);

    do {
        printf("Tinggi Badan (cm)  : ");
        if (scanf("%lf", &p.tinggi) != 1) {
            printf("Tinggi Badan tidak valid!\n");
            sisaInput = ' ';
            while (sisaInput != '\n') {
                sisaInput = getchar();
            }
            p.tinggi = 0;
        } else if (p.tinggi <= 0 || p.tinggi > 250) {
            printf("Tinggi badan harus antara 1 sampai 250 cm!\n");
        }
    } while (p.tinggi <= 0 || p.tinggi > 250);

    do {
        printf("\nTingkat Kegiatan Fisik:\n");
        printf("1. Sangat Jarang Olahraga\n");
        printf("2. Olahraga Ringan (1-3x seminggu)\n");
        printf("3. Olahraga Sedang (3-5x seminggu)\n");
        printf("4. Olahraga Berat (6-7x seminggu)\n");
        printf("Pilih (1-4)        : ");
        scanf("%d", &p.kegiatan);
        if (p.kegiatan < 1 || p.kegiatan > 4) {
            printf("Pilihan kegiatan tidak sesuai! Pilih angka 1 sampai 4.\n");
        }
    } while (p.kegiatan < 1 || p.kegiatan > 4);

    do {
        printf("\nTujuan Diet:\n");
        printf("1. Cutting (Menurunkan Berat Badan)\n");
        printf("2. Bulking (Menaikkan Berat Badan)\n");
        printf("3. Maintenance (Menjaga Berat Badan)\n");
        printf("Pilih (1-3)        : ");
        scanf("%d", &p.tujuan);
        if (p.tujuan < 1 || p.tujuan > 3) {
            printf("Pilihan tujuan tidak sesuai! Pilih angka 1 sampai 3.\n");
        }
    } while (p.tujuan < 1 || p.tujuan > 3);

    return p;
}

int hitungKaloriIdeal(struct profilKebugaran p) {
    double bmr, tdee, kaloriIdeal;

    if (p.jenisKelamin == 'L' || p.jenisKelamin == 'l') {
        bmr = (10.0 * p.berat) + (6.25 * p.tinggi) - (5.0 * p.usia) + 5.0;
    } else {
        bmr = (10.0 * p.berat) + (6.25 * p.tinggi) - (5.0 * p.usia) - 161.0;
    }

    if (p.kegiatan == 1) {
        tdee = bmr * 1.2;
    } else if (p.kegiatan == 2) {
        tdee = bmr * 1.375;
    } else if (p.kegiatan == 3) {
        tdee = bmr * 1.55;
    } else {
        tdee = bmr * 1.725;
    }

    if (p.tujuan == 1) {
        kaloriIdeal = tdee - 500.0;
    } else if (p.tujuan == 2) {
        kaloriIdeal = tdee + 500.0;
    } else {
        kaloriIdeal = tdee;
    }

    return pembulatan(kaloriIdeal);
}

double catatSatuHari(int nomorHari) {
    double totalKaloriHarian = 0.0;
    char tambahMakanan = 'y';
    char namaMakanan[100];
    double kaloriMakanan;

    printf("\n=== PENCATATAN HARI KE-%d ===\n", nomorHari);

    while (tambahMakanan == 'y' || tambahMakanan == 'Y') {
        int c;
        while ((c = getchar()) != '\n' && c != EOF) {}

        do {
            printf("Nama Makanan/Minuman : ");
            fgets(namaMakanan, sizeof(namaMakanan), stdin);
            namaMakanan[strcspn(namaMakanan, "\n")] = '\0';
            if (!namaValid(namaMakanan)) {
                printf("Nama makanan tidak boleh kosong!\n");
            }
        } while (!namaValid(namaMakanan));

        do {
            printf("Jumlah Kalori (kkal) : ");
            scanf("%lf", &kaloriMakanan);
            if (kaloriMakanan < 0) {
                printf("Kalori tidak sesuai! Masukkan angka 0 atau lebih.\n");
            }
        } while (kaloriMakanan < 0);

        totalKaloriHarian += kaloriMakanan;

        do {
            printf("Tambah makanan lain di hari ini? (y/n): ");
            scanf(" %c", &tambahMakanan);
            if (tambahMakanan != 'y' && tambahMakanan != 'Y' &&
                tambahMakanan != 'n' && tambahMakanan != 'N') {
                printf("Masukkan 'y' atau 'n' saja.\n");
            }
        } while (tambahMakanan != 'y' && tambahMakanan != 'Y' &&
                 tambahMakanan != 'n' && tambahMakanan != 'N');
    }

    return totalKaloriHarian;
}

struct riwayatHari evaluasiHarian(int nomorHari, double totalKalori, int targetIdeal) {
    struct riwayatHari rh;
    double selisih = totalKalori - targetIdeal;

    rh.totalKalori = totalKalori;
    rh.targetHariIni = targetIdeal;

    printf("\n--- Laporan Hari Ke-%d ---\n", nomorHari);
    printf("Total Asupan Kalori : %.0f kkal\n", totalKalori);
    printf("Target Ideal        : %d kkal\n", targetIdeal);

    if (selisih < -50.0) {
        strcpy(rh.status, "KURANG");
        printf("Status              : KURANG (%.0f kkal di bawah target)\n", nilaiMutlak(selisih));
    } else if (selisih > 50.0) {
        strcpy(rh.status, "LEBIH");
        printf("Status              : LEBIH (+%.0f kkal di atas target)\n", selisih);
    } else {
        strcpy(rh.status, "PAS");
        printf("Status              : PAS (Asupan kalori sesuai target!)\n");
    }
    printf("--------------------------------------------------\n");

    return rh;
}

int main(void) {
    struct profilKebugaran profil;
    struct riwayatHari riwayat[maxHari];
    int targetIdeal;
    int indeksHari = 0;
    char lanjutHari = 'y';

    tampilkanHeader();
    profil = isiProfilKebugaran();
    targetIdeal = hitungKaloriIdeal(profil);

    printf("\nHalo, %s! Target Kalori Harian Ideal Anda: %d kkal\n", profil.nama, targetIdeal);

    while ((lanjutHari == 'y' || lanjutHari == 'Y') && indeksHari < maxHari) {
        double totalKaloriHarian = catatSatuHari(indeksHari + 1);
        riwayat[indeksHari] = evaluasiHarian(indeksHari + 1, totalKaloriHarian, targetIdeal);
        indeksHari++;

        if (indeksHari < maxHari) {
            do {
                printf("\nLanjut mencatat ke hari selanjutnya? (y/n): ");
                scanf(" %c", &lanjutHari);
                if (lanjutHari != 'y' && lanjutHari != 'Y' &&
                    lanjutHari != 'n' && lanjutHari != 'N') {
                    printf("Masukkan 'y' atau 'n' saja.\n");
                }
            } while (lanjutHari != 'y' && lanjutHari != 'Y' &&
                     lanjutHari != 'n' && lanjutHari != 'N');
        }
    }

    printf("\nSelesai mencatat %d hari. Terima kasih!\n", indeksHari);
    return 0;
}
```

## 5. Kendala dan solusi
**Kendala**: Data yang disimpan tidak pernah terbaca lagi saat program dijalankan ulang. Program selalu kembali memakai data contoh.
**Penyebab**: simpanData membuka berkas dengan nama yang ditulis langsung ("dataKalori.txt"), sedangkan panggilData membaca namaFile ("dataKalori.dat"). Kedua nama berbeda sehingga berkas yang dibaca tidak pernah ada.

**Solusi**: fopen("dataKalori.dat", "wb") diganti menjadi fopen(namaFile, "wb") sehingga penyimpanan dan pembacaan memakai nama berkas yang sama. Setelah itu program dijalankan dua kali berturut-turut untuk memastikan data hari baru masih ada pada eksekusi kedua.