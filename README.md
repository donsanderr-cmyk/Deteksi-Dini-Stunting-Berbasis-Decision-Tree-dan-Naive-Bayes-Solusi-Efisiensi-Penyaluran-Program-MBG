# Analisis Klasifikasi Status Gizi Balita untuk Penargetan Program Makan Bergizi Gratis (MBG)

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Model-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Deskripsi Proyek
Proyek ini dikembangkan sebagai bagian dari tugas mata kuliah **Machine Learning**. Fokus utama penelitian ini adalah membangun model klasifikasi prediktif untuk menentukan status gizi balita (`normal`, `stunted`, `severely stunted`, `tinggi`) berdasarkan parameter antropometri. 

Tujuan strategis dari model ini adalah menyediakan instrumen pendukung keputusan (*Decision Support System*) untuk meningkatkan efektivitas penargetan **Program Makan Bergizi Gratis (MBG)** agar lebih tepat sasaran dan berbasis data (*data-driven*).

## Informasi Mahasiswa
*   **Nama:** Akbar Syafaat
*   **NIM:** 103232430033
*   **Institusi:** Telkom University Purwokerto

## Metodologi
1.  **Data Preprocessing**: Transformasi data kategorikal ke numerik menggunakan *Label Encoding*.
2.  **Pemodelan**: Perbandingan performa antara algoritma **Decision Tree Classifier** dan **Gaussian Naive Bayes**.
3.  **Hyperparameter Tuning**: Optimasi model menggunakan `GridSearchCV` (5-fold cross-validation) untuk menemukan `max_depth` optimal.
4.  **Evaluasi**: Analisis performa berdasarkan akurasi, *precision*, *recall*, dan *f1-score*.

## Hasil Evaluasi
Model **Decision Tree** menunjukkan superioritas performa dibandingkan model *baseline* dengan akurasi yang sangat tinggi.

| Algoritma | Akurasi (%) |
| :--- | :--- |
| **Decision Tree** | **99.90%** |
| Naive Bayes | 54.79% |

## Implikasi Kebijakan (Insight MBG)
*   **Presisi Identifikasi**: Deteksi dini balita berisiko *stunting* dengan akurasi 99.90%.
*   **Transparansi Aturan**: Memberikan kriteria objektif (berdasarkan usia & tinggi badan) yang mudah diimplementasikan oleh petugas lapangan.
*   **Efisiensi Anggaran**: Meminimalisir kesalahan penargetan (*misclassification*), sehingga bantuan nutrisi diprioritaskan bagi yang benar-benar membutuhkan.

## Struktur Repositori
```text
├── data/                  # Dataset balita (CSV)
├── notebooks/             # Jupyter Notebook analisis utama
├── src/                   # Modul skrip pendukung (opsional)
├── .gitignore             # File yang diabaikan oleh Git
├── README.md              # Dokumentasi proyek
└── requirements.txt       # Daftar pustaka yang diperlukan
