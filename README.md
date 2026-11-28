# Malware Detection using Machine Learning (Naive Bayes vs SVM)

Repositori ini berisi tugas individu untuk mata kuliah **Sistem Keamanan Cerdas**, yang berfokus pada perbandingan performa algoritma *Machine Learning* dalam mendeteksi *malware* berdasarkan karakteristik file *Portable Executable* (PE) Windows.

---

## 📂 Struktur Proyek
- `Tugas_Sistem_Keamanan_Cerdas_Pekan_11_103012580057.ipynb` : Berkas utama Google Colab berisi kode eksperimen, *preprocessing*, pemodelan, hingga evaluasi.
- `dataset_malwares.csv` : Dataset karakteristik file PE (latihan dan pengujian).
- `requirements.txt` : Daftar pustaka Python yang dibutuhkan.
- `README.md` : Dokumentasi penjelasan proyek.

---

## 📊 Ringkasan Eksperimen & Metodologi
1. **Preprocessing Data:** 
   - Membersihkan kolom identitas non-numerik (`Name`).
   - Melakukan pembagian data (*train-test split*) dengan rasio **80:20** dan parameter *stratify*.
   - Menerapkan **`StandardScaler`** (khusus untuk SVM) untuk menormalisasi skala fitur *header* PE.
2. **Algoritma yang Digunakan:**
   - **Naive Bayes (`GaussianNB`)**: Model probabilistik berbasis Teorema Bayes.
   - **Support Vector Machine (`SVC`)**: Model pemisah margin optimal dengan *kernel* **RBF** (*Radial Basis Function*).

---

## 📈 Hasil Evaluasi Performa
Berdasarkan pengujian pada data uji (*testing set*):

| Algoritma | Akurasi | Precision (Malware) | Recall (Malware) | F1-Score (Malware) |
| :--- | :---: | :---: | :---: | :---: |
| **Naive Bayes (`GaussianNB`)** | 32.27% | 0.99 | 0.09 | 0.17 |
| **Support Vector Machine (`SVC`)** | **96.79%** | **0.97** | **0.99** | **0.98** |

* **Kesimpulan Analisis:** 
  * **Naive Bayes** mengalami kegagalan (akurasi rendah) karena asumsi independensi fitur dilanggar oleh korelasi antar-atribut di dalam *header* file PE.
  * **SVM (RBF)** terbukti sangat efektif dan unggul (akurasi 96.79%) dalam menangkap batas keputusan non-linear serta meminimalkan angka *False Negative* pada sistem deteksi keamanan siber.

---

## 🚀 Cara Menjalankan Kode
1. Kloning repositori ini atau unduh file `.ipynb`.
2. Unggah file `Deteksi_Malware_SVM_NB.ipynb` dan `dataset_malwares.csv` ke **Google Colab**.
3. Jalankan sel kode secara berurutan dari atas ke bawah.