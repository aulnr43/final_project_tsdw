# Advanced Data Wrangling: Hotel Bookings Demand
### From Raw Data to Reproducible, Validated Analysis-Ready Data

Project Akhir Mata Kuliah **Teknik Sampling dan Data Wrangling (TSDW)**  
Program Studi Sains Data, Institut Teknologi Sepuluh Nopember

**Anggota Kelompok:**
1. Aulia Nailatur Rahmah — 5052251018
2. Hilmiya Nailatul Izzah — 5052251007

**GitHub Repository:** [final_project_tsdw_github](https://github.com/aulnr43/final_project_tsdw)

**Kaggle Notebook:** [final_project_tsdw_kaggle](https://www.kaggle.com/code/auliasada/hotel-bookings-data-wrangling)

---

## 1. Deskripsi Project

Project ini membahas proses *data wrangling* pada dataset **Hotel Bookings Demand**. Dataset tersebut berisi data reservasi dari dua jenis hotel di Portugal, yaitu Resort Hotel dan City Hotel, selama periode Juli 2015 hingga Agustus 2017.

Data mentah memiliki beberapa permasalahan kualitas, seperti *missing values*, duplikasi, kategori yang tidak konsisten, nilai di luar ketentuan, serta ketidaksesuaian tipe data. Permasalahan tersebut perlu ditangani agar data dapat digunakan untuk analisis dengan lebih tepat.

Tujuan project ini adalah membangun pipeline *data wrangling* yang terstruktur dan dapat dijalankan ulang (*reproducible*), mulai dari pemahaman dataset, pemeriksaan kualitas data, pembersihan dan transformasi, validasi otomatis, hingga analisis eksploratif.

## 2. Tujuan Analisis

Analisis dilakukan untuk menjawab tiga pertanyaan berikut.

1. Bagaimana tingkat pembatalan (`is_canceled`) di `Resort Hotel` dan `City Hotel` berbeda menurut kelompok jarak pemesanan (`lead_time`: `0-7`, `8-30`, `31-90`, `91-180`, dan `> 180` hari) serta segmen pasar (`market_segment`), dengan menampilkan jumlah pesanan (`n`) pada tiap kelompok?

2. Bagaimana pola bulanan rata-rata jumlah pesanan yang tidak dibatalkan (`is_canceled == 0`) per tahun di `Resort Hotel` dan `City Hotel` selama periode Juli 2015 – Agustus 2017, dan apakah median tarif per malam (`adr`) pada pesanan tidak dibatalkan yang menginap mengikuti pola yang sama?

3. Seberapa besar perbedaan tingkat pembatalan (`is_canceled`) menurut jenis deposit (`deposit_type`), dan apakah pola perbedaan tersebut tetap terlihat setelah dibandingkan dengan status tamu berulang (`is_repeated_guest`) beserta jumlah pesanan tiap kelompok?

## 3. Deskripsi Dataset

Dataset yang digunakan adalah **Hotel Bookings Demand** dari Antonio, de Almeida, dan Nunes (2019), yang dipublikasikan dalam *Data in Brief*.

Dataset terdiri dari tiga file utama:

| File | Keterangan | Ukuran |
|---|---|---:|
| `H1.csv` | Data Resort Hotel | 40.060 baris × 31 kolom |
| `H2.csv` | Data City Hotel | 79.330 baris × 31 kolom |
| `hotels.csv` | Gabungan kedua data hotel | 119.390 baris × 32 kolom |

Periode data mencakup Juli 2015 sampai Agustus 2017 atau 26 bulan.

**Unit observasi:** Satu baris merepresentasikan satu reservasi hotel. Dataset tidak memiliki kolom ID pemesanan yang unik.

File `hotels.csv` digunakan sebagai data acuan. Pemeriksaan terhadap gabungan `H1.csv` dan `H2.csv` menunjukkan bahwa keduanya identik dengan `hotels.csv`, dengan 0 sel berbeda setelah penyesuaian format spasi dan nilai `NULL`.

**Sumber data:**

[Dataset Hotel Bookings Demand – GitHub]([https://github.com/neni1705/FinalProject_DataWrangling-DS-ITS/tree/488de37a5a559275194d62baa48812ce69d2307c/Dataset](https://github.com/neni1705/FinalProject_DataWrangling-DS-ITS/tree/488de37a5a559275194d62baa48812ce69d2307c/Dataset/Hotel%20dataset))

## 4. Metodologi

Proses pengerjaan dibagi menjadi enam tahapan utama.

### A. Data Understanding

Tahap awal dilakukan dengan memeriksa struktur dataset, ukuran data, tipe variabel, serta karakteristik masing-masing kolom. Selain itu, dilakukan verifikasi antara file Resort Hotel, City Hotel, dan file gabungannya.

Hasil tahap ini digunakan untuk menentukan unit observasi, memahami variabel yang tersedia, dan menyusun tiga pertanyaan analisis.

### B. Data Quality Assessment

Pemeriksaan kualitas data dilakukan terhadap tujuh kategori masalah dan dirangkum menjadi 15 temuan dengan kode `DQ-01` sampai `DQ-15`.

Beberapa temuan utama meliputi:

- Missing values pada variabel `company` sebanyak 112.593 baris (94,31%) dan `agent` sebanyak 16.340 baris (13,69%).
- Terdapat 488 nilai kosong pada `country` dan 4 nilai kosong pada `children`.
- Ditemukan 31.994 baris duplikat persis (26,80%).
- Terdapat 180 reservasi tanpa tamu, 1 nilai `adr` negatif, dan 715 reservasi dengan total malam menginap nol.
- Ditemukan ketidakkonsistenan kode negara `CN` dan `CHN`, serta kategori `Undefined`.
- Terdapat pencilan ekstrem pada `adr` sebesar 5.400 dan `lead_time` hingga 737 hari.

Empat indikator kualitas data sebelum preprocessing adalah:

| Indikator | Nilai Awal |
|---|---:|
| Completeness | 96,61% |
| Uniqueness | 73,20% |
| Validity | 98,78% |
| Consistency | 99,98% |

### C. Data Cleaning and Transformation

Pembersihan dan transformasi dilakukan secara modular menggunakan tiga bagian proses utama.

**C1. Missing-Data Treatment**

Lima strategi penanganan missing values pada variabel `agent` dibandingkan, yaitu:

1. Complete-case.
2. Pengisian dengan konstanta `No/Unknown Agent`.
3. Modus global.
4. Modus berdasarkan kelompok.
5. Pengisian melalui undian berdasarkan kelompok.

Selain itu, dilakukan eksperimen *artificial masking* sebanyak lima kali pengulangan. Strategi konstanta `No/Unknown Agent` dipilih karena mampu mempertahankan seluruh baris tanpa membuat ID agen buatan.

Penanganan variabel lainnya dilakukan dengan mengisi `country` kosong menjadi `Unknown`, mengisi `children` kosong dengan 0 disertai penanda, serta menambahkan indikator `has_company` untuk variabel `company`.

**C2. Cleaning and Standardization**

Proses pembersihan meliputi:
- Menandai baris duplikat tanpa langsung menghapusnya.
- Menstandarkan kode negara `CN` menjadi `CHN`.
- Mengubah kategori `Undefined` pada `meal` menjadi `SC`, serta kategori lainnya menjadi `Unknown` sesuai aturan yang digunakan.
- Mengubah nilai `adr` negatif menjadi missing value.
- Mengeluarkan 180 reservasi tanpa tamu dari dataset hasil preprocessing.
- Mengubah tipe data tanggal dan kategori.
- Menambahkan penanda untuk kondisi seperti `adr_zero`, `adr_gt_1000`, `zero_nights`, dan `status_date_flag`.

**C3. Transformation**

Transformasi dilakukan melalui pembuatan variabel turunan, pemfilteran data, pengelompokan `lead_time`, pemeringkatan segmen pasar, dan pembuatan tabel pivot hotel berdasarkan kuartal.

Beberapa variabel baru yang dibuat antara lain `total_malam`, `total_tamu`, `ada_anak_bayi`, `bulan_datang`, dan `kuartal_datang`.

**C4. Integration**

Dua tabel turunan bulanan, yaitu tabel volume dan tingkat pembatalan serta tabel median ADR untuk pesanan yang menginap, digabungkan menggunakan validasi relasi `one_to_one`.

Hasil integrasi terdiri dari 52 baris, yaitu 2 jenis hotel × 26 bulan.

**C5. Sensitivity Analysis**

Analisis sensitivitas dilakukan untuk melihat pengaruh keputusan penanganan duplikat dan pencilan ADR terhadap hasil analisis.

Dua keputusan penanganan duplikat dibandingkan:
- Keputusan A: duplikat tetap dipertahankan sebagai bagian dari dataset utama.
- Keputusan B: baris duplikat dibuang.

### D. Data Validation

Validasi otomatis dilakukan menggunakan modul `src/validation.py` melalui 10 pemeriksaan, meliputi kelengkapan kolom, tipe data tanggal, penanganan missing values, batas nilai numerik, kategori dan nilai biner, reservasi tanpa tamu, konsistensi variabel turunan, konsistensi penanda kualitas, penanda duplikat, serta struktur jumlah baris.

Hasil validasi menunjukkan seluruh pemeriksaan berhasil dilalui, yaitu **10 dari 10 pemeriksaan berstatus PASS**.

### E. Exploratory Data Analysis

Analisis eksploratif dilakukan menggunakan dataset hasil preprocessing untuk menjawab tiga pertanyaan analisis. Hasilnya disajikan melalui visualisasi dan tabel ringkasan.

### F. Publication and Reproducibility

Kode disusun dalam bentuk notebook dan modul Python yang dapat digunakan kembali. Struktur direktori dipisahkan antara data mentah, data sementara, data hasil preprocessing, kode, laporan, dan visualisasi.

Notebook publikasi disiapkan agar pipeline dapat dijalankan ulang melalui Kaggle.

## 5. Hasil dan Temuan Utama

### A. Hasil Preprocessing

Dataset mengalami perubahan ukuran sebagai berikut:

| Tahapan | Jumlah Baris | Jumlah Kolom |
|---|---:|---:|
| Data mentah | 119.390 | 32 |
| Setelah cleaning (C2) | 119.210 | 40 |
| Setelah transformation (C3) | 119.210 | 46 |

Sebanyak 180 reservasi tanpa tamu dikeluarkan dari dataset hasil preprocessing. Sementara itu, baris duplikat tetap ditandai dan dipertahankan pada dataset utama karena tidak tersedia ID pemesanan unik untuk memastikan apakah baris tersebut merupakan duplikasi pencatatan atau reservasi yang berbeda.

### B. Hasil Validasi

Perbandingan indikator kualitas data sebelum dan sesudah preprocessing:

| Indikator | Sebelum | Sesudah |
|---|---:|---:|
| Completeness | 96,61% | 97,05% |
| Uniqueness | 73,20% | 73,17% |
| Validity | 98,78% | 100,00% |
| Consistency | 99,98% | 99,98% |

Validity meningkat sebesar 1,22 poin persentase, sedangkan Completeness meningkat sebesar 0,44 poin persentase. Seluruh 10 pemeriksaan validasi otomatis berhasil dengan hasil PASS.

### C. Hasil Exploratory Data Analysis

**Q1. Tingkat Pembatalan Berdasarkan Lead Time dan Segmen Pasar**

Tingkat pembatalan meningkat seiring bertambahnya jarak waktu antara pemesanan dan tanggal kedatangan pada kedua jenis hotel. City Hotel memiliki tingkat pembatalan lebih tinggi dibandingkan Resort Hotel pada setiap kelompok `lead_time`, mulai dari 12,2% dibandingkan 6,5% pada kelompok 0–7 hari hingga 64,1% dibandingkan 41,6% pada kelompok lebih dari 180 hari.

Pada segmen pasar dengan jumlah pesanan yang memadai (`n ≥ 30`), tingkat pembatalan tertinggi terlihat pada segmen Groups, yaitu 68,92% di City Hotel dan 42,42% di Resort Hotel. Segmen Online TA juga menunjukkan tingkat pembatalan yang cukup tinggi.

**Q2. Pola Bulanan Pesanan Tidak Batal dan Median ADR**

Jumlah pesanan tidak batal dinormalisasi per tahun karena periode Juli 2015–Agustus 2017 mencakup tiga tahun untuk bulan Juli dan Agustus, sedangkan bulan lainnya mencakup dua tahun.

Hasilnya menunjukkan bahwa City Hotel memiliki rata-rata jumlah pesanan tidak batal tertinggi pada bulan May, yaitu 2.266 pesanan per tahun. Pada Resort Hotel, nilai tertinggi terlihat pada bulan March sebesar 1.271 pesanan per tahun dan October sebesar 1.266,5 pesanan per tahun.

Pola median ADR tidak sepenuhnya mengikuti pola jumlah pesanan. Resort Hotel mengalami kenaikan median ADR pada musim panas, terutama August sebesar 180,00 dan July sebesar 146,95, dibandingkan January sebesar 46,00. Sementara itu, median ADR City Hotel cenderung lebih stabil, yaitu berkisar antara 79,20–118,50.

**Q3. Tingkat Pembatalan Berdasarkan Deposit dan Status Tamu Berulang**

Kategori Non Refund memiliki tingkat pembatalan paling tinggi, yaitu 99,39% pada tamu baru dengan 14.523 pesanan dan 93,75% pada tamu berulang dengan 64 pesanan.

Sebagai perbandingan, kategori No Deposit memiliki tingkat pembatalan sebesar 28,95% pada tamu baru dan 13,29% pada tamu berulang. Pada kategori Refundable, tingkat pembatalan masing-masing sebesar 22,78% dan 0,00%. Namun, kategori Refundable pada tamu berulang hanya memiliki 4 pesanan sehingga hasilnya perlu ditafsirkan secara hati-hati.

Secara umum, tamu berulang menunjukkan tingkat pembatalan yang lebih rendah dibandingkan tamu baru pada setiap kategori deposit.

### D. Pengaruh Keputusan Preprocessing

Perbandingan Keputusan A dan Keputusan B menunjukkan bahwa penanganan duplikat dapat memengaruhi hasil analisis.

| Indikator | A: Duplikat Dipertahankan | B: Duplikat Dibuang |
|---|---:|---:|
| Jumlah baris | 119.210 | 87.230 |
| Tingkat pembatalan | 37,08% | 27,52% |
| Median ADR | 94,95 | 98,20 |
| Rata-rata ADR | 101,97 | 106,52 |

Perbedaan tersebut menunjukkan bahwa keputusan preprocessing perlu dijelaskan karena dapat mengubah hasil analisis. Dataset utama menggunakan Keputusan A, yaitu mempertahankan duplikat dengan penanda kualitas data.

## 6. Struktur Repository

Struktur repository project disusun sebagai berikut:

```text
final_project_tsdw/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_quality_assessment.ipynb
│   ├── 03_cleaning_transformation.ipynb
│   ├── 04_validation_eda.ipynb
│   └── 05_kaggle_publication.ipynb
│
├── src/
│   ├── cleaning.py
│   ├── transformation.py
│   └── validation.py
│
├── reports/
│   ├── data_dictionary.csv
│   ├── quality_issue_log.csv
│   ├── data_quality_indicators.csv
│   ├── validation_results.csv
│   ├── cleaning_log.csv
│   └── reproducibility_log.csv
│
├── figures/
│   ├── workflow_diagram.png
│   ├── quality_assessment_overview.png
│   ├── eda_q1_batal_lead_time_hotel.png
│   ├── eda_q2_pola_bulanan_adr.png
│   └── eda_q3_batal_deposit_repeated.png
│
├── requirements.txt
└── README.md
```


## 7. Cara Menjalankan Project

Project dapat dijalankan melalui Kaggle Notebook atau secara lokal menggunakan Python.

### A. Menjalankan melalui Kaggle

1. Buka tautan Kaggle Notebook yang dicantumkan pada bagian atas README.
2. Pastikan notebook memiliki akses ke repository dan dataset yang diperlukan.
3. Aktifkan koneksi internet apabila diperlukan untuk proses clone repository.
4. Jalankan seluruh cell notebook secara berurutan dari awal hingga akhir.
5. Periksa hasil preprocessing, validasi, dan visualisasi yang dihasilkan.

### B. Menjalankan secara Lokal

1. Clone repository:

```bash
git clone https://github.com/aulnr43/final_project_tsdw.git
```

2. Masuk ke direktori project:

```bash
cd final_project_tsdw
```

3. Instal library yang diperlukan:

```bash
pip install -r requirements.txt
```

4. Pastikan file dataset tersedia di direktori `data/raw/`.

5. Jalankan notebook secara berurutan mulai dari `01_data_understanding.ipynb` sampai notebook yang diperlukan.

## 8. Keterbatasan Project

Beberapa keterbatasan yang perlu diperhatikan dalam project ini adalah:

1. Analisis bersifat observasional dan deskriptif sehingga hasilnya tidak dapat digunakan untuk menyimpulkan hubungan sebab-akibat.
2. Dataset tidak memiliki ID pemesanan unik. Oleh karena itu, keputusan untuk mempertahankan atau menghapus duplikat dapat memengaruhi hasil analisis.
3. Tidak tersedia informasi waktu pencatatan status deposit sehingga tingginya pembatalan pada kategori Non Refund belum dapat dijelaskan secara pasti.
4. Beberapa kelompok memiliki jumlah observasi yang kecil, sehingga hasil pada kelompok tersebut perlu ditafsirkan dengan hati-hati.
5. Penanganan missing values pada variabel `agent` dan `company` menggunakan asumsi kerja berdasarkan pola data yang tersedia. Penyebab sebenarnya dari nilai kosong tidak dapat dipastikan seluruhnya.

## 9. Kontribusi Anggota

| Tahapan | Aulia Nailatur Rahmah | Hilmiya Nailatul Izzah |
|---|---|---|
| Data Understanding | Verifikasi konsistensi H1, H2, dan `hotels.csv`; penyusunan deskripsi awal dan kamus data; perumusan tiga pertanyaan analisis. | Eksplorasi awal H1, H2, dan `hotels.csv`; pembuatan `workflow_diagram.png`. |
| Data Quality Assessment | Audit missing values dan duplikat; penyusunan empat indikator baseline dan 15 temuan kualitas data. | Audit konsistensi kategori, nilai Undefined, validasi biner dan kalender; visualisasi serta interpretasi outlier. |
| Cleaning & Transformation | Perbandingan strategi missing values dan artificial masking; pengembangan `cleaning.py`; penyelesaian proses cleaning dan analisis sensitivitas. | Perancangan awal `transformation.py`; integrasi data bulanan; pengembangan awal kerangka analisis sensitivitas. |
| Validation & Reproducibility | Penyempurnaan aturan validasi dan perbandingan indikator kualitas data sebelum dan sesudah preprocessing. | Pengembangan utama 10 fungsi validasi otomatis; pemeriksaan berkas, versi environment, dan `reproducibility_log.csv`. |
| Exploratory Data Analysis | Analisis utama dan pembuatan empat visualisasi EDA untuk Q1, Q2, Q3, serta dampak preprocessing. | Review dan kolaborasi pada notebook `04_validation_eda.ipynb`. |
| Publication & Presentation | Penyusunan struktur repository, notebook publikasi Kaggle, demo kode, dan presentasi. | Penyusunan aset workflow dan validasi, demo kode, serta presentasi. |

## 10. Penggunaan AI

Dalam pengerjaan project ini, AI digunakan sebagai alat bantu untuk memahami konsep pemrograman, membantu proses debugging, serta menyusun dan memperbaiki dokumentasi. Seluruh kode, keputusan preprocessing, aturan validasi, hasil analisis, dan interpretasi tetap diperiksa serta ditinjau kembali oleh anggota kelompok.

## 11. Kesimpulan

Project ini menghasilkan pipeline data wrangling yang modular dan dapat dijalankan ulang untuk mengolah dataset Hotel Bookings Demand. Melalui proses audit, cleaning, transformation, integration, dan validation, dataset berhasil diolah dari 119.390 baris dan 32 kolom menjadi 119.210 baris dan 46 kolom.

Hasil validasi menunjukkan 10 dari 10 pemeriksaan otomatis berstatus PASS. Indikator Validity meningkat dari 98,78% menjadi 100,00%, sedangkan Completeness meningkat dari 96,61% menjadi 97,05%.

Analisis eksploratif juga menunjukkan pola pembatalan berdasarkan jarak pemesanan, perbedaan pola jumlah pesanan dan tarif bulanan, serta tingginya tingkat pembatalan pada kategori deposit Non Refund. Seluruh hasil tersebut disertai dokumentasi keputusan preprocessing dan analisis sensitivitas agar proses pengolahan data dapat ditelusuri kembali.

---

**Repository:** [https://github.com/aulnr43/final_project_tsdw](https://github.com/aulnr43/final_project_tsdw)  
**Kaggle Notebook:** [https://www.kaggle.com/code/auliasada/hotel-bookings-data-wrangling](https://www.kaggle.com/code/auliasada/hotel-bookings-data-wrangling)
