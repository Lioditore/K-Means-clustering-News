# K-Means-clustering-News
Proyek “Pengelompokan Artikel Berita Berdasarkan Isi Teks Menggunakan K-Means Clustering” bertujuan untuk mengelompokkan berita berita secara otomatis berdasarkan kemiripan isi teks menggunakan metode unsupervised learning

# 📰 News Clustering Project (200k+ Dataset)

Proyek ini mengimplementasikan *Unsupervised Learning* menggunakan algoritma **K-Means Clustering** untuk mengelompokkan sekitar 200.000 artikel berita berdasarkan kemiripan isi teks (*headline* & *short description*) tanpa menggunakan label target.

---

## 🚀 Alur Proses Proyek (Pipeline)

1. **Data Ingestion & Cleaning:** Membaca dataset format JSON Lines dan memperbaiki *encoding* teks yang rusak menggunakan `ftfy`.
2. **Exploratory Data Analysis (EDA):** Analisis awal terhadap distribusi panjang teks dan frekuensi kata.
3. **Text Preprocessing:** Proses formalisasi teks meliputi *lowercasing*, penghapusan URL/angka/tanda baca, *tokenization*, *stopword removal*, dan *lemmatization* berbasis POS Tagging.
4. **Feature Extraction:** Transformasi teks menjadi representasi angka menggunakan **TF-IDF Vectorizer**.
5. **Dimensionality Reduction:** Mereduksi dimensi matriks dan *noise* fitur menggunakan **TruncatedSVD** sebelum masuk ke model.
6. **Clustering & Evaluation:** Pengelompokan menggunakan **K-Means**, penentuan jumlah *cluster* terbaik via *Elbow Method*, dan evaluasi menggunakan *Silhouette Score*.
---

## 🛠️ Tech Stack
* Python
* Pandas, NumPy
* Scikit-Learn (KMeans, TF-IDF, TruncatedSVD)
* NLTK & FTFY

---
Sumber Dataset :
1. Misra, Rishabh. "News Category Dataset." *arXiv preprint arXiv:2209.11429* (2022).
2. Misra, Rishabh and Jigyasa Grover. "Sculpting Data for ML: The first act of Machine Learning." *ISBN 9798585463570* (2021).

> 🌐 **Dataset Source:** [Kaggle](https://www.kaggle.com/datasets/rmisra/news-category-dataset)

> 🌐 **Dataset Source:** [Rishabh Misra Publications](https://rishabhmisra.github.io/publications)

>🌐 **Dataset dowload via Gdrive:** [Google Drive](https://drive.google.com/file/d/1bu6d8lmHvVe0eB_smGOTuuCEwF2dLzc8/view?usp=drive_link)

### BibTeX Format (Untuk LaTeX)
```bibtex
@article{misra2022news,
  title={News Category Dataset},
  author={Misra, Rishabh},
  journal={arXiv preprint arXiv:2209.11429},
  year={2022}
}

@book{misra2021sculpting,
  author = {Misra, Rishabh and Grover, Jigyasa},
  year = {2021},
  month = {01},
  pages = {},
  title = {Sculpting Data for ML: The first act of Machine Learning},
  isbn = {9798585463570}
}
