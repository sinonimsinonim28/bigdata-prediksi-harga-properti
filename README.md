<img width="940" height="735" alt="image" src="https://github.com/user-attachments/assets/8e1f2d9e-6221-4c9f-b892-01092fa2ccbf" />
# Prediksi Harga Properti dengan PySpark (Big Data 2032TI036)

Mini project UTS dan UAS mata kuliah Big Data, Program Studi Teknologi Informasi,
UIN Ar-Raniry Banda Aceh. Dosen pengampu: Dr. Muhammad Chaidir, S.Kom., M.Kom.

## Anggota
- M. Ikmal Maulana Saragih (240705053)
- Fairuzzafarisi (240705083)
- Avin Maulana (250705032)
- Rizqy Fadlu Ramadhanu (240705045)

## Dataset
USA Real Estate Dataset (Sakib, n.d.), Kaggle:
https://www.kaggle.com/datasets/ahmedshahriarsakib/usa-real-estate-dataset

Dataset tidak disertakan di repositori ini karena ukurannya besar (170,6 MB).
Unduh file realtor-data.csv dari tautan di atas.

## Cara menjalankan (Google Colab)
1. Buat folder BIGDATA/UTS-UAS properti di Google Drive, lalu unggah realtor-data.csv ke folder itu.
2. Jalankan BD2026_UTS_Prediksi_Harga_Properti_Spark.ipynb dari atas ke bawah
   (tahap UTS: bronze, profiling, silver, gold, quarantine, dan model baseline).
3. Jalankan BD2026_UAS_Prediksi_Harga_Properti_Spark.ipynb dari atas ke bawah
   (tahap UAS: feature engineering, training 4 model, evaluasi, dan eksperimen kinerja).

## Lingkungan
Python 3.13.18, PySpark 4.0.5, Java OpenJDK 21, scikit-learn 1.6.1, pandas 2.2.3.
Spark local mode, 2 core, RAM 12,7 GB (Google Colab).

## Isi repositori
- BD2026_UTS_Prediksi_Harga_Properti_Spark.ipynb : notebook tahap UTS
- BD2026_UAS_Prediksi_Harga_Properti_Spark.ipynb : notebook tahap UAS
- hasil_baseline.csv : hasil model baseline (UTS)
- hasil_model.csv : perbandingan 4 model (UAS)
- skalabilitas_spark.csv, skalabilitas_spark_mentah.csv : eksperimen skalabilitas
- csv_vs_parquet.csv : perbandingan CSV dan Parquet
- pandas_vs_spark.csv, pandas_mentah.csv : perbandingan Pandas + scikit-learn dan PySpark + MLlib
