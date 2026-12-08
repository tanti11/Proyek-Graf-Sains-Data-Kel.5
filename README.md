# Analisis Struktur Jaringan Rantai Pasok Industri Manufaktur

**Proyek Graf Sains Data – Kelas 2023 C**  
S1 Sains Data, Fakultas Matematika, Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis struktur jaringan rantai pasok industri manufaktur dengan mengidentifikasi perusahaan yang berpengaruh dan memprediksi hubungan pasokan antarperusahaan yang belum teramati.

Penelitian ini menggunakan pendekatan Graph Neural Network (GNN) berbasis GraphSAGE untuk melakukan link prediction, serta membandingkannya dengan metode heuristik topologi jaringan. PageRank digunakan untuk mengidentifikasi perusahaan yang memiliki pengaruh dalam jaringan.

## Pertanyaan Penelitian

Bagaimana kemampuan model GNN berbasis GraphSAGE dalam memprediksi hubungan pasokan antarperusahaan yang tidak teramati pada jaringan rantai pasok manufaktur anonim, dibandingkan dengan metode heuristik topologi seperti Common Neighbors, Jaccard, Adamic-Adar, dan Preferential Attachment?

## Dataset

Dataset yang digunakan merupakan dataset sekunder berupa jaringan rantai pasok industri manufaktur yang telah dianonimkan.

- **nodes_anon.csv**: 7.245 simpul perusahaan.
- **edges_anon.csv**: 43.926 hubungan pasokan berarah.

Sumber dataset: [Anon Network Repository](https://github.com/lx249/anon-network/tree/main/mim2025_network_challenge).

## Metode Penelitian

Tahapan penelitian yang direncanakan meliputi:

1. Data loading dan validation.
2. Graph Exploratory Data Analysis (EDA).
3. Feature engineering dan pembagian data.
4. Perhitungan PageRank dan baseline heuristics.
5. Pembangunan model GraphSAGE untuk link prediction.
6. Ablation study menggunakan GCN dan GAT.
7. Community detection.
8. Evaluasi dan perbandingan model menggunakan ROC-AUC dan Average Precision.

## Teknologi yang Digunakan

- Python
- Google Colab
- Pandas dan NumPy
- NetworkX
- PyTorch
- Graph Neural Network (GNN)
- GraphSAGE, GCN, dan GAT
- Matplotlib dan Seaborn

## Anggota Kelompok

| Nama | NIM | Peran |
|---|---|---|
| Geisya Yuni Maura | 23031554058 | Ketua |
| Tanti Ayu Hardiningtyas | 23031554002 | Anggota |
| Shellomitha Sulvana Dewi | 23031554096 | Anggota |
| Saira Nashwa Ramadhani | 23031554237 | Anggota |

## Status Proyek

**Tahap saat ini: Proposal Penelitian**

Repository ini digunakan untuk mendokumentasikan proses pengerjaan proyek secara bertahap, mulai dari proposal, pengolahan data, analisis jaringan, pembangunan model, hingga evaluasi hasil penelitian.

## Dokumentasi

Dokumen proposal penelitian dapat dilihat pada file berikut:

`Proposal_Proyek_Graf_Sains_Data_Kel.5.pdf`

---

Universitas Negeri Surabaya  
Program Studi S1 Sains Data  
Kelas 2023 C
