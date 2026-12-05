
# Segmentasi Citra Eceng Gondok Menggunakan HSV dan Genetic Algorithm

## Deskripsi Proyek

Proyek ini merupakan implementasi pengolahan citra digital (PCD) untuk melakukan segmentasi objek eceng gondok (*water hyacinth*) pada citra perairan menggunakan pendekatan berbasis warna HSV dan optimasi Genetic Algorithm (GA).

Penelitian ini bertujuan untuk membandingkan performa beberapa pendekatan segmentasi berbasis HSV serta mengevaluasi pengaruh optimasi parameter terhadap kualitas hasil segmentasi.

## Metode Penelitian

Penelitian ini mengimplementasikan tiga metode:

1. **B1 – Fixed HSV Thresholding**  
   Segmentasi menggunakan nilai ambang HSV tetap.

2. **V1 – Adaptive/Local HSV Thresholding**  
   Segmentasi menggunakan penyesuaian rentang HSV berdasarkan parameter lokal.

3. **V2 – HSV Thresholding with Genetic Algorithm**  
   Segmentasi menggunakan optimasi parameter HSV dengan Genetic Algorithm untuk memperoleh kombinasi parameter yang optimal.

Tahapan pemrosesan citra meliputi:
- Konversi citra RGB/BGR ke ruang warna HSV.
- Gaussian Blur untuk mengurangi noise.
- Segmentasi berdasarkan rentang HSV.
- Operasi morfologi opening dan closing.
- Penyaringan komponen berdasarkan luas minimum.
- Evaluasi hasil segmentasi.

## Struktur Direktori

```text
Kelompok_6_PCD/
├── README.md
├── requirements.txt
├── code/
│   ├── pcd.py
│   ├── ga.py
│   ├── prepare_data.py
│   ├── run_experiments.py
│   ├── extra_analysis.py
│   └── proyek_hsv_ga_eceng_gondok.ipynb
├── data/
│   ├── images/
│   ├── gt_masks/
│   ├── xml/
│   ├── metadata.csv
│   └── pembagian_subset.csv
├── results/
│   ├── figures/
│   ├── mask_prediksi/
│   ├── parameter_terkunci.json
│   └── file hasil evaluasi
└── submission/
```

## Teknologi dan Library

Proyek ini menggunakan:
- Python
- OpenCV
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Instalasi

Pastikan Python sudah terinstal pada komputer.

Clone repository:

```bash
git clone https://github.com/USERNAME/Kelompok_6_PCD.git
```

Masuk ke direktori proyek:

```bash
cd Kelompok_6_PCD
```

Instal seluruh dependensi:

```bash
pip install -r requirements.txt
```

## Cara Menjalankan Program

**1. Menjalankan eksperimen utama**

```bash
python code/run_experiments.py
```

Perintah tersebut menjalankan proses tuning parameter, optimasi Genetic Algorithm, evaluasi metode B1, V1, dan V2, serta menghasilkan ringkasan evaluasi dan visualisasi.

**2. Menjalankan analisis tambahan**

```bash
python code/extra_analysis.py
```

Analisis tambahan dijalankan setelah eksperimen utama selesai.

**3. Membuka Jupyter Notebook**

```bash
jupyter notebook code/proyek_hsv_ga_eceng_gondok.ipynb
```

## Evaluasi

Evaluasi performa segmentasi menggunakan beberapa metrik:

- Intersection over Union (IoU)
- Dice Coefficient
- Precision
- Recall
- F1-Score
- Waktu komputasi

Hasil evaluasi disimpan dalam direktori `results/`, termasuk tabel CSV, parameter eksperimen, mask prediksi, dan visualisasi.

## Dataset dan Anotasi

Dataset yang digunakan berisi citra eceng gondok beserta anotasi yang digunakan dalam proses segmentasi.

**Catatan:** Dataset sumber menyediakan anotasi bounding box Pascal VOC. Mask acuan pada proyek ini dibuat secara semi-otomatis menggunakan GrabCut berdasarkan bounding box, kemudian diperiksa secara visual. Mask tersebut bukan anotasi poligon manual.

## Reproducibility

Eksperimen menggunakan pengaturan random seed untuk membantu menjaga konsistensi proses komputasi. Parameter hasil tuning disimpan dalam berkas `results/parameter_terkunci.json`.

## Author

**Kelompok 6 – Pengolahan Citra Digital (PCD)**

Anggota :
- Adam Badiilah Anwar
- Elsa Khairunisa
- Afifa Azza Ayuningtias

Repository ini berisi kode program, dataset yang digunakan, serta hasil eksperimen penelitian segmentasi citra eceng gondok.
