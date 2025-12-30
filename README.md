ANALISIS KLASTERISASI KOMENTAR YOUTUBE: DBSCAN VS K-MEDOIDS

Repositori ini berisi implementasi kode program untuk penelitian skripsi yang berjudul:

"Perbandingan Metode DBSCAN dan K-Medoids untuk Klasterisasi Komentar
Sumber Belajar Online Multibahasa"

Penelitian ini bertujuan untuk menerapkan konsep Learning Analytics pada
video tutorial pemrograman di YouTube dengan mengelompokkan komentar
pengguna guna mengidentifikasi topik dominan (misalnya apresiasi dan
permasalahan teknis) serta menganalisis sentimen yang terkandung di
dalamnya.

======================================================================

FITUR DAN METODOLOGI

Proyek ini menerapkan pendekatan Text Mining dan Machine Learning dengan
tahapan sebagai berikut:

1. Akuisisi Data (Web Scraping)
   Pengambilan data komentar dilakukan secara otomatis menggunakan
   YouTube Data API v3.

2. Pra-pemrosesan Teks
   - Case folding dan pembersihan teks menggunakan Regular Expression
   - Stopword removal menggunakan NLTK
   - Stemming menggunakan Porter Stemmer

3. Ekstraksi Fitur
   Representasi teks dilakukan menggunakan metode TF-IDF.

4. Klasterisasi
   Perbandingan performa dua algoritma klasterisasi:
   - DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
   - K-Medoids (Partitioning Around Medoids)

5. Pemodelan Topik
   Pemodelan topik dilakukan menggunakan Latent Dirichlet Allocation (LDA)
   untuk mengidentifikasi kata kunci pada setiap klaster.

6. Klasifikasi Sentimen
   - Pelabelan sentimen otomatis menggunakan VADER
   - Klasifikasi sentimen menggunakan Random Forest dan Naïve Bayes

======================================================================

TEKNOLOGI YANG DIGUNAKAN

Proyek ini dikembangkan menggunakan bahasa pemrograman Python dengan
pustaka utama sebagai berikut:

- Manipulasi Data:
  pandas, numpy

- Natural Language Processing:
  nltk, scikit-learn (TF-IDF), re

- Machine Learning:
  scikit-learn (DBSCAN, Random Forest, Naïve Bayes, LDA)
  scikit-learn-extra (K-Medoids)

- Visualisasi:
  matplotlib, seaborn, wordcloud

- API:
  google-api-python-client

======================================================================

RINGKASAN HASIL PENELITIAN

Berdasarkan hasil eksperimen yang telah dilakukan, diperoleh kesimpulan
sebagai berikut:

- Klasterisasi Terbaik:
  Algoritma K-Medoids dengan jumlah klaster k = 2 menunjukkan performa
  terbaik dengan nilai Silhouette Score sebesar 0.62, sedangkan DBSCAN
  tidak berhasil membentuk klaster yang valid dengan Silhouette Score
  sebesar -0.1.

- Klasifikasi Terbaik:
  Algoritma Random Forest menghasilkan akurasi sebesar 91.67%, lebih
  tinggi dibandingkan dengan Naïve Bayes dalam melakukan prediksi
  sentimen pada klaster dominan.

======================================================================

PENULIS

Nama    : Vallery Pulungan
Program : S1 Teknologi Informasi
Fakultas: Fakultas Ilmu Komputer
Institusi: Universitas Brawijaya
Email   : vallerypulungan@student.ub.ac.id

Repositori ini disusun untuk memenuhi persyaratan Tugas Akhir Sarjana
Komputer.
