# TidarMart Data Platform – Proyek Akhir Praktikum Big Data

Proyek individu Praktikum Big Data (Program Studi Teknologi Informasi, Universitas Tidar): membangun pipeline analitik Big Data *end-to-end* pada *resource* terbatas menggunakan **Hadoop HDFS**, **PySpark (Batch, SQL, Structured Streaming, MLlib)**, dan **MongoDB**.

## Identitas & Parameter Dataset
- **NPM**: `2505060073`
- **SEED**: `60073`
- **VARIAN Pertanyaan Bisnis**: `0` (Fokus Pembatalan & Logistik)

## Struktur Berkas
- `generator_data_proyek.py` — Generator dataset individual TidarMart (transaksi batch, pelanggan, produk, dan micro-batch stream).
- `info_generator.txt` — Ringkasan output generator (`NPM`, `SEED`, `VARIAN`, jumlah baris).
- `Proyek_Akhir.ipynb` — Notebook utama pipeline Tahap 1–8.
- `.gitignore` — Mengecualikan folder `data_proyek/` (±200 MB) dan berkas sementara dari Git.

> **Catatan:** Folder `data_proyek/` tidak disertakan di repositori. Untuk membuat ulang dataset secara lokal, jalankan:
> ```bash
> conda activate bigdata
> python generator_data_proyek.py
> ```

## Cakupan Pipeline (Tahap 1–8)
1. **Tahap 1**: Penyimpanan Terdistribusi & Ingesti ke HDFS (`/tidarmart/raw`).
2. **Tahap 2**: Profiling Kualitas Data (*Veracity*) & Profil Produk (*Variety*).
3. **Tahap 3**: ETL Pembersihan Data & Penyimpanan Kolumnar Parquet (`/tidarmart/curated`).
4. **Tahap 4**: Analitik Batch (DataFrame API, Broadcast Join, Window Function, Spark SQL, & Analisis Varian 0).
5. **Tahap 5**: Penyimpanan NoSQL MongoDB (`pelanggan`, `produk`, `profil_pelanggan` 360).
6. **Tahap 6**: Pemrosesan Real-Time dengan Spark Structured Streaming & Deteksi Anomali.
7. **Tahap 7**: Machine Learning dengan MLlib (Klasifikasi Pembatalan & Segmentasi Pelanggan K-Means).
8. **Tahap 8**: Integrasi Batch–Streaming, Studi Sumber Daya, Troubleshooting Log, & Rencana Skala 1.000×.
