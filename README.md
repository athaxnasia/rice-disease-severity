# Rice Disease Severity Classification Using GLCM and SVM

## Deskripsi Proyek

Proyek ini merupakan tugas akhir mata kuliah Pemrosesan Citra Digital yang bertujuan untuk mengklasifikasikan tingkat keparahan penyakit daun padi menggunakan fitur tekstur Gray Level Co-occurrence Matrix (GLCM) dan algoritma Support Vector Machine (SVM).

Penelitian berfokus pada analisis hubungan antara karakteristik tekstur citra daun yang terinfeksi dengan tingkat keparahan penyakit berdasarkan area lesi yang terdeteksi pada daun.

---

## Tujuan Penelitian

1. Melakukan segmentasi area penyakit pada citra daun padi.
2. Menghitung fitur tekstur menggunakan metode GLCM.
3. Mengukur persentase area lesi pada daun.
4. Membangun model klasifikasi menggunakan Support Vector Machine (SVM).
5. Membandingkan performa beberapa kernel SVM.
6. Menyajikan hasil analisis dalam bentuk tabel dan visualisasi grafik.

---

## Dataset

Dataset yang digunakan berasal dari Kaggle:

Dataset: Rice Leaf Diseases Dataset

Source:
https://www.kaggle.com/datasets/vbookshelf/rice-leaf-diseases

Dataset akan diproses untuk menghasilkan kategori tingkat keparahan penyakit berdasarkan karakteristik area lesi dan fitur tekstur citra.

---

## Metodologi

Pipeline penelitian yang digunakan:

1. Data Acquisition
2. Image Preprocessing

   * Resize
   * Color Space Conversion
3. Disease Region Segmentation

   * HSV Thresholding
   * Morphological Operations
4. Feature Extraction

   * Contrast
   * Correlation
   * Energy
   * Homogeneity
   * Entropy
   * Lesion Area Percentage
5. Feature Normalization
6. SVM Classification
7. Performance Evaluation
8. Visualization and Analysis

---

## Struktur Folder

```text
rice-disease-severity/
│
├── pcd-tugas-akhir.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── figures/
│
├── output/
│
├── models/
│
└── paper/
```

---

## Output Penelitian

Penelitian akan menghasilkan:

* Dataset fitur hasil ekstraksi GLCM
* Grafik distribusi fitur
* Grafik perbandingan kernel SVM
* Confusion Matrix
* Classification Report
* Model SVM terlatih
* Makalah ilmiah format IEEE

---

## Teknologi yang Digunakan

* Python
* OpenCV
* NumPy
* Pandas
* Scikit-Image
* Scikit-Learn
* Matplotlib
* Seaborn
* KaggleHub

---

## Cara Menjalankan

Install dependency:

```bash
pip install -r requirements.txt
```

Jalankan notebook:

```bash
jupyter notebook
```

Buka file:

```text
pcd-tugas-akhir.ipynb
```

---

## Nama Kelompok

Anggota Kelompok: 
[1. Sofi Tulangow]
[2. Cristalia Ambarita]
[3. Gretchen Makarewa]

Program Studi Informatika

Mata Kuliah Pemrosesan Citra Digital

Universitas Sam Ratulangi
