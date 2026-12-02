# Modul 4 — Interpolasi Polinomial Lagrange

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Polynomial%20Interpolation-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Method-Lagrange-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Interpolasi digunakan untuk memperkirakan nilai fungsi di antara titik-titik data yang telah diketahui. Studi kasus pada notebook mengestimasi throughput jaringan berdasarkan utilisasi bandwidth.

Data pengamatan:

| Utilisasi bandwidth, (x) (%) | Throughput, (y) (Mbps) |
|---:|---:|
| 20 | 45 |
| 50 | 80 |
| 80 | 95 |

Target estimasi adalah throughput pada utilisasi bandwidth 60%.

## 2. Tujuan Pembelajaran

- Memahami perbedaan interpolasi dan ekstrapolasi.
- Menyusun polinomial melalui sejumlah titik data.
- Menggunakan basis polinomial Lagrange.
- Menafsirkan hasil estimasi dan keterbatasan model.

## 3. Landasan Teori

Untuk (n+1) titik data berbeda ((x_i,y_i)), polinomial Lagrange dituliskan:

[
P_n(x)=\sum_{i=0}^{n}y_iL_i(x)
]

dengan basis:

[
L_i(x)=\prod_{\substack{j=0\\j\ne i}}^{n}
\frac{x-x_j}{x_i-x_j}
]

Setiap basis memenuhi (L_i(x_j)=1) ketika (i=j), dan 0 untuk titik lainnya. Akibatnya, polinomial melewati seluruh titik sampel.

## 4. Visualisasi Konseptual

```mermaid
flowchart LR
 A["Titik data terukur"] --> B["Bangun basis Lagrange"]
 B --> C["Gabungkan menjadi P(x)"]
 C --> D["Evaluasi pada x = 60%"]
 D --> E["Estimasi throughput"]
```

Gambaran posisi data dan titik target:

```text
Throughput (Mbps)
 95 |                              ● (80, 95)
 90 |                       ★ (60, 87.22)
 80 |              ● (50, 80)
 60 |
 45 | ● (20, 45)
    +--------------------------------------> Utilisasi (%)
      20          50   60              80
```

## 5. Hasil Estimasi

| Parameter | Nilai |
|---|---:|
| Data sampel | (20,45), (50,80), (80,95) |
| Derajat polinomial | 2 |
| Target utilisasi | 60% |
| Estimasi throughput | **87.22 Mbps** |

Nilai ini merupakan interpolasi karena target 60% berada di dalam rentang data 20%–80%. Estimasi tidak otomatis menjamin perilaku jaringan nyata; validitasnya bergantung pada kualitas data dan kesesuaian model.

## 6. Menjalankan Praktikum

- **Notebook:** [Interpolasi.ipynb](./Interpolasi.ipynb)
- **Library:** `numpy`, `scipy`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** tambahkan titik pengamatan, bandingkan polinomial berderajat berbeda, dan diskusikan risiko osilasi pada interpolasi polinomial berderajat tinggi.
