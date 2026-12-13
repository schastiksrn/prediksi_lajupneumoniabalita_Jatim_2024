<div align="center">
  <h1>Pemodelan Regresi Prediksi Angka Kasus Pneumonia Balita Tahun 2024 di Kabupaten/Kota Provinsi Jawa Timur</h1>
  <p><strong>Dari tabel publikasi PDF/XLSX menjadi model prediktif 38 kabupaten/kota</strong></p>

  <p align="center">
    <img src="https://img.shields.io/badge/Domain-Data_Wrangling-blue?style=flat-square" alt="Domain">
    <img src="https://img.shields.io/badge/Cakupan-38_Kabupaten%2FKota-informational?style=flat-square" alt="Cakupan">
    <img src="https://img.shields.io/badge/Validasi-LOOCV_38_Lipatan-9cf?style=flat-square" alt="Validasi">
    <img src="https://img.shields.io/badge/Status-Laporan_Progres-yellow?style=flat-square" alt="Status">
  </p>

  <p align="center">
    Repositori tugas UAS Data Wrangling Program Studi S1 Sains Data, FMIPA Universitas Negeri Surabaya.
    Pipeline mengekstraksi tabel dari publikasi resmi, merakit dataset kabupaten/kota, lalu memodelkan laju
    penemuan kasus pneumonia balita dengan regresi linear dan validasi leave-one-out.
  </p>
</div>

## Ringkasan

Angka kasus pneumonia balita yang dilaporkan daerah tidak hanya mencerminkan banyaknya anak yang sakit, tetapi juga seberapa mampu layanan kesehatan menemukan dan mencatat kasus. Karena itu respons yang dimodelkan adalah **laju penemuan kasus per 1.000 balita**, bukan insidensi.

Pipeline ini mengerjakan empat hal dalam satu notebook:

1. mengekstraksi tabel dari PDF dan XLSX publikasi Provinsi Jawa Timur,
2. menggabungkan tabel lintas sumber menjadi satu dataset 38 kabupaten/kota,
3. memeriksa kualitas data dan sebaran sebelum pemodelan,
4. membandingkan dua bentuk model dengan validasi out-of-fold, lalu menguji asumsi regresinya.

Hasil akhir: model **logOLS-7** mencapai $R^2$ LOOCV **0,592** dengan RMSE 11,27 kasus per 1.000 balita, mengungguli baseline rata-rata data latih yang bernilai negatif.

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Jupyter](https://img.shields.io/badge/Jupyter-%23F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-%230C55A5.svg?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![PyMuPDF](https://img.shields.io/badge/PyMuPDF-005C9C?style=for-the-badge)
![openpyxl](https://img.shields.io/badge/openpyxl-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

## Struktur Repositori

| Path | Isi |
|---|---|
| `PIPELINE_DATLING.ipynb` | Satu-satunya entrypoint: ekstraksi, integrasi, EDA, pemodelan, uji asumsi |
| `LAPORAN_PROGRESS_HASIL.docx` | Laporan progres: hasil pelaksanaan, kendala, rencana tahapan lanjutan |
| `data/mentah/` | Berkas sumber apa adanya dari BPS dan Dinas Kesehatan (PDF, XLSX, CSV) |
| `data/processed/` | Dataset per sumber dan `dataset_final_2024.csv` |
| `data/reference/` | `dim_kabupaten_jatim.csv`, tabel dimensi 38 wilayah dengan kunci `kode_bps` |
| `output/figures/` | Gambar EDA, dekomposisi $R^2$, dan QQ plot sisaan |
| `output/model/` | `loocv_prediksi_2024.csv`, prediksi out-of-fold seluruh model |

## Alur Pipeline

**Tahap 1, ekstraksi tabel PDF.** `profil_kesehatan_jatim_2024.pdf` dan `jatim_dalam_angka_2025.pdf` dibaca dengan PyMuPDF. Tabel dicari lewat judul kolom, bukan nomor halaman, supaya ekstraksi tidak rusak saat tata letak berubah. Variabel respons utama dihitung dari rumus:

$$
\text{rate pneu} = \frac{\text{total penemuan}}{\text{jumlah balita}} \times 1000
$$

**Tahap 2, ekstraksi tabel XLSX.** Satu berkas Excel berisi banyak sheet; delapan tabel di dalamnya sudah tersusun per kabupaten/kota sehingga tidak perlu agregasi dari level puskesmas.

**Tahap 3, integrasi.** Semua tabel di-join ke tabel dimensi dengan `kode_bps` sebagai kunci tunggal dan `validate="one_to_one"`, sehingga penggabungan yang salah langsung gagal, bukan diam-diam menghasilkan baris ganda.

**Tahap 4, pemeriksaan kualitas.** Kelengkapan baris, duplikat, tipe data, dan konsistensi nilai diperiksa pada hasil gabungan, bukan per sumber.

**Tahap 5, eksplorasi awal.** Histogram untuk bentuk sebaran, boxplot untuk calon pencilan, dan korelasi Spearman untuk mendeteksi prediktor yang membawa informasi hampir sama (ambang $|r| > 0{,}9$).

**Tahap 6, persiapan validasi.** `kepadatan` menceng ke kanan (skewness +1,75) sehingga ditransformasi $\log(1+x)$ lebih dahulu, lalu seluruh prediktor distandarkan. Keduanya dilakukan **di dalam lipatan** agar tidak ada informasi data uji yang bocor ke pelatihan.

**Tahap 7, pemodelan dan uji asumsi.** Dua model dilatih 38 kali dengan LOOCV, lalu sisaannya diuji linearitas (RESET), normalitas (Shapiro-Wilk), heteroskedastisitas (Breusch-Pagan), multikolinearitas (VIF), dan pengaruh pencilan (jarak Cook).

## Dataset

`data/processed/dataset_final_2024.csv` berisi 38 baris dan 13 kolom: 1 kunci wilayah (`kode_bps`), 2 variabel respons, dan 10 prediktor, 7 di antaranya dipakai pada model final.

| Variabel | Keterangan |
|---|---|
| `rate_pneu` | Laju penemuan kasus pneumonia balita per 1.000 balita |
| `sanitasi` | Persentase rumah tangga dengan akses sanitasi layak |
| `kepadatan` | Kepadatan penduduk, jiwa per km persegi, tahun 2024 |
| `imunisasi_idl` | Persentase imunisasi dasar lengkap |
| `asi_eksklusif` | Persentase bayi di bawah 6 bulan yang mendapat ASI eksklusif |
| `pos_1000` | Posyandu aktif per 1.000 sasaran balita |
| `pusk_1000` | Puskesmas per 1.000 sasaran balita |
| `nakes_1000` | Dokter, perawat, dan bidan per 1.000 sasaran balita |
| `iku` | Indeks kualitas udara |

Tiga variabel terakhir adalah sisi penawaran layanan. Alasannya, laju yang tinggi bisa berarti kasus lebih banyak ditemukan, bukan hanya lebih banyak terjadi. Tanpa variabel kapasitas ini, model hanya melihat faktor risiko di sisi populasi.

Dua prediktor lain, `bblr_pct` dan `gizi_kurang`, tetap tersimpan di dataset tetapi tidak dipakai pada model final; sapuan hingga 10 prediktor justru menurunkan $R^2$ LOOCV.

## Model dan Validasi

Dengan n = 38, pembagian 80/20 hanya menyisakan 30 wilayah untuk melatih model dan hasilnya sangat bergantung pada wilayah mana yang masuk data uji. Karena itu dipakai **leave-one-out cross validation**: setiap wilayah menjadi data uji tepat satu kali, dan metrik dihitung dari 38 prediksi out-of-fold.

| Kode | Model | Prediktor | Catatan |
|---|---|---|---|
| OLS-7 | `LinearRegression` | 7 | respons skala asli, koefisien langsung dapat ditafsirkan |
| logOLS-7 | OLS pada $\log(1+y)$ | 7 | respons dimodelkan pada skala log |

Keduanya regresi linear biasa dengan pipeline prapemrosesan identik. Perbedaannya hanya skala respons, sehingga perbandingan mengisolasi pengaruh kemencengan target.

## Hasil

Metrik LOOCV, satuan kasus per 1.000 balita:

| Model | $R^2$ | RMSE | MAE |
|---|---|---|---|
| OLS-7 | 0,455 | 13,03 | 9,88 |
| **logOLS-7** | **0,592** | **11,27** | **9,33** |
| Baseline rata-rata latih | -0,055 | 18,12 | 12,94 |

Uji asumsi:

| Model | RESET | Shapiro-Wilk | Breusch-Pagan | VIF maks | Kesimpulan |
|---|---|---|---|---|---|
| OLS-7 | p = 0,0002 | p = 0,949 | p = 0,4675 | 3,06 | linearitas dilanggar |
| logOLS-7 | p = 0,582 | p = 0,151 | p = 0,673 | 3,06 | seluruh asumsi lolos |

Model OLS-7 gagal pada uji linearitas, sehingga galat bakunya tidak bisa dipercaya meski Breusch-Pagan terpenuhi. Koreksi heteroskedastisitas seperti HC3 tidak menolong di sini karena masalahnya bentuk fungsi, bukan varians. Model logOLS-7 lolos seluruh uji dan dipilih sebagai model final.

Notebook juga memuat dekomposisi 2 x 2 yang memisahkan pengaruh jumlah prediktor dari pengaruh transformasi target. Hasilnya, penambahan prediktor menaikkan $R^2$ LOOCV dari 0,138 ke 0,455, sedangkan transformasi log baru memberi manfaat setelah prediktor benar (0,455 ke 0,592). Pada lima prediktor lama, transformasi log justru menurunkan $R^2$ dari 0,138 ke 0,110.

## Cara Menjalankan

Notebook menurunkan seluruh path dari `Path.cwd()`, jadi **jalankan dari root proyek**.

```bash
python -m venv .venv
source .venv/Scripts/activate    # Windows Git Bash
pip install numpy pandas scikit-learn scipy matplotlib pymupdf openpyxl
jupyter lab PIPELINE_DATLING.ipynb
```

Di Windows PowerShell, aktivasi memakai `.venv\Scripts\Activate.ps1`. Setelah notebook terbuka, jalankan **Run All**. Sel setup akan menandai berkas sumber yang hilang sebelum pipeline mulai.

Pipeline ini membaca berkas lokal dan tidak memanggil API, sehingga tidak memerlukan kunci apa pun. Berkas `.env.example` disediakan hanya sebagai template kunci BPS API bila suatu saat diperlukan; `.env` yang berisi kunci asli tidak ikut di-commit.

## Keluaran

| Berkas | Isi |
|---|---|
| `data/processed/dataset_final_2024.csv` | Dataset akhir 38 x 13 |
| `output/model/loocv_prediksi_2024.csv` | Aktual, prediksi OLS-7, logOLS-7, dan baseline per wilayah |
| `output/figures/eda_histogram.png` | Sebaran variabel |
| `output/figures/eda_boxplot.png` | Calon pencilan |
| `output/figures/eda_korelasi.png` | Matriks korelasi Spearman |
| `output/figures/dekomposisi_r2.png` | Dekomposisi 2 x 2 penyebab $R^2$ rendah |
| `output/figures/uji_qq_sisaan.png` | QQ plot sisaan model final |

## Catatan dan Keterbatasan

- **n kecil.** Dengan 38 observasi, satu wilayah berdaya pengaruh tinggi dapat menggeser hasil. Tanpa Kota Surabaya, $R^2$ LOOCV turun ke 0,357. Uji permutasi memberi p = 0,022, jadi sinyalnya nyata tetapi tidak kokoh.
- **Respons bukan insidensi.** `rate_pneu` mengukur penemuan kasus, sehingga variabel kapasitas layanan sah masuk model, tetapi koefisiennya tidak boleh ditafsirkan sebagai efek kausal terhadap kejadian penyakit.
- **Tiga wilayah berpengaruh.** Kota Blitar, Kota Probolinggo, dan Kabupaten Madiun melewati ambang jarak Cook $4/n = 0{,}105$. Setelah ketiganya dibuang, $R^2$ in-sample justru naik dari 0,684 ke 0,717, tanda model tidak bergantung pada ketiganya.
- **Laporan belum final.** `LAPORAN_PROGRESS_HASIL.docx` adalah laporan progres, bukan laporan akhir; rencana lanjutan ada di Bagian E dokumen tersebut.

## Sumber Data

- Badan Pusat Statistik Provinsi Jawa Timur. *Jawa Timur dalam Angka 2025*. Surabaya: BPS, 2025.
- Dinas Kesehatan Provinsi Jawa Timur. *Profil Kesehatan Jawa Timur 2024*. Surabaya: Dinkes Jatim, 2025.
- Satu Data Jawa Timur. *Indeks Kualitas Udara Tahun 2024*. 2025.

## Referensi Metode

- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning* (2nd ed.). Springer.
- Ramsey, J. B. (1969). Tests for Specification Errors in Classical Linear Least-Squares Regression Analysis. *Journal of the Royal Statistical Society: Series B*, 31(2), 350-371.
- Shapiro, S. S., & Wilk, M. B. (1965). An Analysis of Variance Test for Normality. *Biometrika*, 52(3/4), 591-611.
- Breusch, T. S., & Pagan, A. R. (1979). A Simple Test for Heteroscedasticity and Random Coefficient Variation. *Econometrica*, 47(5), 1287-1294.
- Cook, R. D. (1977). Detection of Influential Observation in Linear Regression. *Technometrics*, 19(1), 15-18.
