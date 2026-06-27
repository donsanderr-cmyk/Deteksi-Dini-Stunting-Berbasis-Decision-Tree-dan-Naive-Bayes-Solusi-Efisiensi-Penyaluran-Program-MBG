```markdown
# Proyek Prediksi Status Gizi Balita dan Penargetan Program Makan Bergizi Gratis (MBG)

## Table of Contents
1.  [Pendahuluan](#pendahuluan)
2.  [Dataset](#dataset)
3.  [Metodologi](#metodologi)
    *   [Preprocessing Data](#preprocessing-data)
    *   [Pembagian Data](#pembagian-data)
    *   [Pelatihan Model](#pelatihan-model)
    *   [Hyperparameter Tuning (Decision Tree)](#hyperparameter-tuning-decision-tree)
4.  [Evaluasi Model](#evaluasi-model)
    *   [Perbandingan Akurasi](#perbandingan-akurasi)
    *   [Laporan Klasifikasi](#laporan-klasifikasi)
    *   [Visualisasi Pohon Keputusan](#visualisasi-pohon-keputusan)
5.  [Insight Penelitian untuk Penargetan Program MBG](#insight-penelitian-untuk-penargetan-program-mbg)
    *   [Identifikasi Dini dan Presisi Risiko Stunting](#identifikasi-dini-dan-presisi-risiko-stunting)
    *   [Pemanfaatan Aturan Keputusan yang Jelas](#pemanfaatan-aturan-keputusan-yang-jelas)
    *   [Pengambilan Keputusan Berbasis Data Secara Real-time](#pengambilan-keputusan-berbasis-data-secara-real-time)
    *   [Optimalisasi Alokasi Anggaran](#optimalisasi-alokasi-anggaran)
6.  [Kriteria Penargetan MBG Berdasarkan Model Decision Tree](#kriteria-penargetan-mbg-berdasarkan-model-decision-tree-1)
    *   [Klasifikasi 'Severely Stunted'](#klasifikasi-severely-stunted)
    *   [Klasifikasi 'Stunted'](#klasifikasi-stunted)
7.  [Cara Menjalankan Notebook](#cara-menjalankan-notebook)

## Pendahuluan
Proyek ini bertujuan untuk mengembangkan model klasifikasi yang mampu memprediksi status gizi balita (`normal`, `stunted`, `severely stunted`, `tinggi`) berdasarkan data antropometri (umur, jenis kelamin, tinggi badan). Model yang sangat akurat ini kemudian digunakan untuk menghasilkan *insight* dan kriteria objektif dalam menargetkan Program Makan Bergizi Gratis (MBG) agar lebih efektif dan tepat sasaran, khususnya untuk mengatasi masalah stunting.

## Dataset
Dataset yang digunakan adalah `data_balita.csv`, yang berisi informasi mengenai balita dengan kolom-kolom sebagai berikut:
*   **Umur (bulan)**: Usia balita dalam bulan.
*   **Jenis Kelamin**: Jenis kelamin balita (laki-laki/perempuan).
*   **Tinggi Badan (cm)**: Tinggi badan balita dalam centimeter.
*   **Status Gizi**: Status gizi balita yang merupakan target klasifikasi.

## Metodologi
### Preprocessing Data
1.  **Pengecekan Data Kosong**: Memastikan tidak ada *missing values* dalam dataset. Dalam kasus ini, dataset tidak memiliki data kosong.
2.  **Encoding Data Kategorikal**: Mengubah kolom `Jenis Kelamin` dan `Status Gizi` dari kategorikal menjadi numerik menggunakan `LabelEncoder`:
    *   `Jenis Kelamin`: `laki-laki` menjadi `0`, `perempuan` menjadi `1`.
    *   `Status Gizi`: `normal`=`0`, `severely stunted`=`1`, `stunted`=`2`, `tinggi`=`3`.

### Pembagian Data
Data dibagi menjadi fitur (X) dan target (y):
*   **X**: `Umur (bulan)`, `Jenis Kelamin`, `Tinggi Badan (cm)`.
*   **y**: `Status Gizi`.

Selanjutnya, data dibagi menjadi set pelatihan (80%) dan set pengujian (20%) menggunakan `train_test_split` dengan `random_state=42` untuk reproduktibilitas.

### Pelatihan Model
Dua algoritma klasifikasi dilatih untuk perbandingan:
1.  **Decision Tree Classifier**: Model awal diinisialisasi dengan `class_weight='balanced'` dan `random_state=42`.
2.  **Gaussian Naive Bayes**: Model probabilistik sederhana.

### Hyperparameter Tuning (Decision Tree)
Untuk meningkatkan akurasi dan mencegah *overfitting/underfitting*, *hyperparameter tuning* dilakukan pada model Decision Tree menggunakan `GridSearchCV`. Parameter `max_depth` (kedalaman pohon) dieksplorasi dari `1` hingga `14` dengan 5-fold cross-validation. Hasil tuning menunjukkan `max_depth` terbaik adalah `14` dengan akurasi *cross-validation* `0.9862`.
Model Decision Tree kemudian dilatih ulang dengan `max_depth` optimal ini.

## Evaluasi Model
### Perbandingan Akurasi
Setelah pelatihan, kedua model dievaluasi menggunakan set pengujian. Akurasi dihitung dan disajikan dalam tabel perbandingan:

| Algoritma     | Akurasi (%) |
| :------------ | :---------- |
| Decision Tree | 99.90       |
| Naive Bayes   | 54.79       |

Model **Decision Tree** menunjukkan performa yang jauh lebih unggul dengan akurasi `99.90%`, sementara Naive Bayes memiliki akurasi `54.79%`.

### Laporan Klasifikasi
Laporan klasifikasi (precision, recall, f1-score, support) untuk model Decision Tree (model terbaik) menunjukkan performa yang sangat tinggi untuk semua kelas status gizi, mencapai 1.00 untuk `normal`, `severely stunted`, `stunted`, dan `tinggi`.

### Visualisasi Pohon Keputusan
Sebuah visualisasi ringkas dari Decision Tree (dengan `max_depth=3`) disediakan untuk menggambarkan logika pengambilan keputusan model. Visualisasi ini membantu memahami bagaimana model membagi data berdasarkan fitur `Umur`, `Jenis Kelamin`, dan `Tinggi Badan` untuk mengklasifikasikan status gizi.

## Insight Penelitian untuk Penargetan Program MBG
Model klasifikasi Decision Tree yang sangat akurat ini (99.90%) dapat dimanfaatkan secara signifikan untuk Program Makan Bergizi Gratis (MBG) dengan beberapa *insight* kunci:

### 1. Identifikasi Dini dan Presisi Risiko Stunting
*   **Akurasi Tinggi Model**: Model Decision Tree dapat menjadi alat *screening* yang sangat efektif. Dengan memasukkan data balita, sistem dapat mengklasifikasikan status gizi secara instan.
*   **Fokus pada Kelompok Berisiko**: Prioritaskan program MBG untuk balita yang terklasifikasi sebagai `stunted` atau `severely stunted`, memastikan bantuan nutrisi diberikan kepada yang paling membutuhkan.

### 2. Pemanfaatan Aturan Keputusan yang Jelas
*   **Transparansi Kriteria**: Aturan keputusan yang diekstrak dari Decision Tree (misalnya, "Jika Tinggi Badan <= X cm dan Umur <= Y bulan, maka kemungkinan Stunted") dapat digunakan sebagai kriteria objektif dalam panduan penargetan di lapangan.
*   **Edukasi dan Pelatihan**: Petugas lapangan dapat dilatih dengan kriteria sederhana ini untuk melakukan penilaian awal yang cepat dan konsisten.

### 3. Pengambilan Keputusan Berbasis Data Secara Real-time
*   **Sistem Pendukung Keputusan (DSS)**: Model dapat diintegrasikan ke dalam DSS di Puskesmas atau Posyandu. Data antropometri yang dimasukkan akan langsung memberikan rekomendasi status gizi dan kebutuhan intervensi.
*   **Monitoring dan Evaluasi**: Data klasifikasi dapat digunakan untuk memonitor efektivitas program dan menyesuaikan strategi.

### 4. Optimalisasi Alokasi Anggaran
*   **Efisiensi Pengeluaran**: Penargetan yang akurat akan mengalokasikan dana MBG lebih efisien, mengurangi pengeluaran untuk balita tanpa masalah gizi dan membebaskan sumber daya untuk yang benar-benar berisiko.
*   **Mengurangi Pembengkakan Dana**: Penargetan yang presisi adalah solusi fundamental untuk mengatasi isu "pembengkakan dana nasional" dengan dampak yang terukur dan terarah.

## Kriteria Penargetan MBG Berdasarkan Model Decision Tree
Untuk mengidentifikasi anak yang berhak menerima Program Makan Bergizi Gratis (MBG) secara objektif, kita dapat fokus pada jalur keputusan yang mengarah ke status gizi **'severely stunted'** atau **'stunted'**. Berdasarkan visualisasi pohon keputusan yang disederhanakan (kedalaman 3), berikut adalah beberapa kriteria utama:

### 1. Klasifikasi 'Severely Stunted'
Jalur keputusan yang mengarah pada **'severely stunted'** (label `class = severely stunted`):
*   **Kriteria 1:**
    *   `Tinggi Badan (cm) <= 87.25` **DAN**
    *   `Umur (bulan) <= 23.5` **DAN**
    *   `Tinggi Badan (cm) <= 77.25`
    *   **Interpretasi**: Balita yang masih sangat muda (di bawah 23.5 bulan) dan memiliki tinggi badan di bawah ambang batas tertentu (misalnya 77.25 cm atau lebih rendah) sangat mungkin termasuk dalam kategori *severely stunted*.

### 2. Klasifikasi 'Stunted'
Jalur keputusan yang mengarah pada **'stunted'** (label `class = stunted`):
*   **Kriteria 1:**
    *   `Tinggi Badan (cm) <= 87.25` **DAN**
    *   `Umur (bulan) > 23.5` **DAN**
    *   `Tinggi Badan (cm) <= 78.55`
    *   **Interpretasi**: Balita yang lebih tua (di atas 23.5 bulan) namun masih memiliki tinggi badan relatif rendah (misalnya di bawah 78.55 cm, asalkan tinggi badan awalnya juga di bawah 87.25 cm) kemungkinan besar tergolong *stunted*.

**Penting untuk Dicatat:**
*   **Objektivitas**: Kriteria ini objektif karena didasarkan pada pengukuran fisik (umur, tinggi badan) dan jenis kelamin.
*   **Generalisasi**: Aturan ini dapat digunakan sebagai pedoman di lapangan bagi petugas kesehatan.
*   **Limitasi Visualisasi**: Visualisasi pohon keputusan di notebook dibatasi hingga kedalaman 3 untuk keterbacaan. Model Decision Tree lengkap yang memiliki akurasi 99.90% menggunakan `max_depth=14`, yang memiliki cabang dan kriteria yang lebih rinci.

## Cara Menjalankan Notebook
1.  **Clone Repository**: Clone repositori GitHub ini ke mesin lokal Anda.
2.  **Persyaratan**: Pastikan Anda memiliki lingkungan Python dengan pustaka berikut terinstal:
    *   `pandas`
    *   `numpy`
    *   `matplotlib`
    *   `seaborn`
    *   `scikit-learn`
    Anda dapat menginstalnya dengan `pip install pandas numpy matplotlib seaborn scikit-learn`.
3.  **Upload Data**: Saat menjalankan sel pertama di Google Colab, Anda akan diminta untuk mengunggah file `data_balita.csv`.
4.  **Jalankan Sel**: Jalankan setiap sel di notebook secara berurutan untuk mereplikasi analisis dan hasil.
```
