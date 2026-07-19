#  Credit Card Default Prediction - FinanKu

Proyek ini bertujuan untuk membangun model *machine learning* untuk memprediksi risiko keterlambatan pembayaran kartu kredit pada **FinanKu**. Pemodelan dilakukan dengan membandingkan tiga algoritma *supervised learning*: **Logistic Regression, Random Forest, dan Gradient Boosting**.

---

##  1. Problem Statement
Adanya kekhawatiran terkait keterlambatan pembayaran kartu kredit pada FinanKu yang dapat merugikan bisnis. Oleh karena itu, nasabah yang memiliki potensi untuk mengalami keterlambatan bayar perlu diprediksi lebih cepat. Hal ini penting agar manajemen dapat menentukan strategi yang sesuai dalam menghadapi kondisi finansial di masa mendatang.

##  2. Objective
Membuat sebuah model prediksi yang dapat mengidentifikasi **setidaknya 60%** dari total pelanggan yang akan mengalami telat bayar kartu kredit.
* **Target Metrik:** *Accuracy* & *Recall* di atas 60%.

---

## 📂 3. Struktur Repositori
Berdasarkan file proyek saat ini, struktur repositori diatur sebagai berikut:
* `data/`: Berisi dataset utama (`FinanKu Data All.csv` dan `FinanKu Data Validasi.csv`).
* `Ucase 1 - Prediction Model.ipynb`: Jupyter Notebook yang berisi proses EDA, *preprocessing*, pembangunan model, hingga evaluasi.
* `requirements.txt`: Daftar *library* Python yang dibutuhkan untuk menjalankan proyek ini.
* `.gitignore`: File untuk mengecualikan file sampah agar tidak terunggah ke GitHub.

---

##  4. Kesimpulan & Hasil Evaluasi Model
Dari hasil eksperimen menggunakan Logistic Regression, Random Forest, dan Gradient Boosting, diperoleh kesimpulan sebagai berikut:
* Rata-rata model yang dibangun memiliki nilai **Accuracy di atas 60%**.
* Namun, nilai **Recall masih berada di bawah 40%**. 

**Analisis:** Nilai *Recall* yang rendah menandakan bahwa masih banyak nasabah yang sebenarnya berpotensi gagal bayar, tetapi diprediksi aman (tidak akan gagal bayar) oleh model (*High False Negative*). Oleh karena itu, pada iterasi pembangunan model kali ini, **objektif utama yang diinginkan masih belum dapat tercapai**.

---

##  5. Solusi Pengembangan ke Depan (Next Steps)
Untuk meningkatkan performa model (khususnya meningkatkan nilai *Recall* agar memenuhi target >60%), beberapa strategi pengembangan yang akan dilakukan selanjutnya antara lain:
1. **Memperbanyak Sample:** Menambah jumlah data nasabah (dengan asumsi dataset yang tersedia saat ini bukan total populasi nasabah).
2. **Oversampling Data:** Melakukan teknik *oversampling* (seperti SMOTE) terhadap kelas minoritas (nasabah gagal bayar) agar pembangunan model tidak bias.
3. **Memperluas Horizon Waktu:** Mengambil rentang waktu data yang lebih panjang untuk menangkap tren perilaku nasabah secara lebih baik.
4. **Variasi Variabel (Feature Engineering):** Mencoba menambah variabel baru, atau membuang variabel yang memiliki nilai *feature importance* rendah pada hasil terakhir.
5. **Hyperparameter Tuning:** Memperluas kombinasi parameter saat pencarian model terbaik (*Grid Search* / *Random Search*).
6. **Eksplorasi Algoritma:** Mencoba algoritma *supervised machine learning* lainnya yang belum digunakan.

---

## 🛠️ 6. Cara Menjalankan Proyek Ini
1. Clone repositori ini ke komputer Anda:
   ```bash
   git clone [https://github.com/asrap99/Credit_Risk_Prediction.git](https://github.com/asrap99/Credit_Risk_Prediction.git)
