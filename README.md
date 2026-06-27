# Analisis Klasifikasi Status Gizi Balita untuk Program MBG

Proyek ini merupakan implementasi *Machine Learning* untuk mengklasifikasikan status gizi balita guna mendukung efisiensi penargetan **Program Makan Bergizi Gratis (MBG)**.

## 📋 Deskripsi Proyek
Penelitian ini membangun model prediktif berbasis antropometri (usia, jenis kelamin, tinggi badan) untuk mengkategorikan status gizi menjadi: **Normal, Stunted, Severely Stunted,** dan **Tinggi**. Hasil model berfungsi sebagai *Decision Support System* untuk memastikan intervensi nutrisi lebih tepat sasaran.

## 👤 Identitas
* **Penulis:** Akbar Syafaat
* **NIM:** 103232430033
* **Mata Kuliah:** Machine Learning
* **Tanggal:** 27-Juni-2026
## 🛠 Metodologi
1. **Preprocessing:** Pembersihan data dan *Label Encoding* untuk variabel kategorikal.
2. **Pemodelan:** Perbandingan algoritma:
   - **Decision Tree Classifier** (Interpretabilitas tinggi).
   - **Gaussian Naive Bayes** (Baseline model probabilistik).
3. **Optimasi:** *Hyperparameter Tuning* dengan `GridSearchCV` (5-fold cross-validation).

## 📊 Hasil Evaluasi
Model *Decision Tree* menunjukkan performa superior dengan rincian sebagai berikut:

| Algoritma | Akurasi (%) |
| :--- | :--- |
| **Decision Tree** | **99,90%** |
| Naive Bayes | 54,79% |

## 💡 Implikasi Strategis
* **Presisi:** Akurasi tinggi memungkinkan deteksi dini yang akurat.
* **Transparansi:** Aturan *Decision Tree* dapat dijadikan SOP lapangan yang objektif.
* **Efisiensi:** Mengoptimalkan alokasi anggaran dengan meminimalisir kesalahan target (*misclassification*).

## 📐 Kriteria Logika Model
Deduksi dari struktur *Decision Tree*:
* **Severely Stunted:** (Tinggi $\le 87,25$ cm AND Usia $\le 23,5$ bulan) OR (Tinggi $\le 77,25$ cm).
* **Stunted:** (Tinggi $\le 87,25$ cm AND Usia $> 23,5$ bulan) OR (Tinggi $\le 78,55$ cm).

## 🔗 Akses Eksperimen
Kode sumber dan analisis lengkap dapat diakses di Google Colab:
[Klik di sini untuk melihat Notebook](https://colab.research.google.com/drive/1JuTuZqqcszcJc8D4VrEb39i31w2S0oSI?usp=sharing)

---
*Dibuat untuk keperluan akademik mata kuliah Machine Learning.*
