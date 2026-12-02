# Modul 5 — Aproksimasi Kuadrat Terkecil (Least Squares)

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Data%20Approximation-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Method-Least%20Squares-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Aproksimasi digunakan untuk membangun model yang mewakili kecenderungan data, khususnya ketika titik-titik pengamatan tidak harus dilewati secara tepat. Notebook menggunakan studi kasus hubungan ukuran file model AI (IndoBERT) dengan akurasi validasi.

| Ukuran model (MB) | Akurasi (%) |
|---:|---:|
| 10 | 82 |
| 20 | 85 |
| 30 | 88 |
| 40 | 92 |

Model digunakan untuk mengestimasi akurasi pada ukuran file 25 MB.

## 2. Tujuan Pembelajaran

- Memahami perbedaan interpolasi dan aproksimasi.
- Menentukan model garis terbaik berdasarkan kuadrat residual.
- Menginterpretasikan koefisien regresi linear.
- Menggunakan model untuk estimasi di dalam rentang data.

## 3. Landasan Teori

Model linear:

[
\hat y=ax+b
]

Metode kuadrat terkecil memilih parameter (a) dan (b) agar jumlah kuadrat residual minimum:

[
S(a,b)=\sum_{i=1}^{n}(y_i-(ax_i+b))^2
]

Residual adalah selisih antara nilai aktual dan nilai prediksi model. Kuadrat digunakan agar residual positif dan negatif tidak saling menghapus serta memberi penalti lebih besar pada selisih yang besar.

## 4. Alur Analisis

```mermaid
flowchart TD
 A["Masukkan data x dan y"] --> B["Tentukan model linear"]
 B --> C["Estimasi koefisien a dan b"]
 C --> D["Hitung prediksi dan residual"]
 D --> E["Evaluasi kecocokan model"]
 E --> F["Prediksi pada x = 25 MB"]
```

## 5. Hasil Aproksimasi

| Komponen | Hasil |
|---|---:|
| Data ukuran file | 10, 20, 30, 40 MB |
| Data akurasi | 82%, 85%, 88%, 92% |
| Persamaan best-fit | (y=0.33x+78.50) |
| Target ukuran file | 25 MB |
| Estimasi akurasi | **86.75%** |

Persamaan dan estimasi di atas mengikuti ringkasan eksperimen pada README awal. Untuk evaluasi ilmiah yang lebih lengkap, notebook dapat dilengkapi dengan nilai residual tiap titik, (R^2), serta grafik sebar dan garis regresi.

## 6. Interpretasi

Interpolasi berupaya melewati setiap titik data, sedangkan least squares mencari model yang secara keseluruhan paling sesuai. Prediksi 25 MB berada di dalam rentang ukuran sampel 10–40 MB sehingga termasuk interpolasi model. Hubungan linear yang diperoleh tidak boleh langsung dianggap sebagai hubungan sebab-akibat.

## 7. Menjalankan Praktikum

- **Notebook:** [Aproksimasi.ipynb](./Aproksimasi.ipynb)
- **Library:** `numpy`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** hitung residual, bandingkan model linear dengan polinomial derajat dua, lalu diskusikan risiko overfitting pada jumlah data yang sedikit.
