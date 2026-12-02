# Modul 7 — Integral Numerik: Aturan Trapesium Komposit

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Numerical%20Integration-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Method-Composite%20Trapezoidal-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Integral tentu dapat ditafsirkan sebagai luas daerah di bawah kurva. Ketika antiturunan sulit diperoleh secara analitik, luas dapat dihampiri dengan menjumlahkan luas bangun sederhana.

Notebook menghitung:

[
I=\int_{0.2}^{2.6}e^{-x^2}\,dx
]

dengan beberapa jumlah subinterval, kemudian membandingkan hasilnya dengan nilai acuan sekitar 0.688653.

## 2. Tujuan Pembelajaran

- Memahami integral tentu sebagai akumulasi/luas.
- Membagi interval menjadi subinterval berukuran seragam.
- Mengimplementasikan aturan trapesium komposit.
- Menganalisis pengaruh ukuran langkah terhadap galat.

## 3. Landasan Teori

Untuk interval ([a,b]) yang dibagi menjadi (n) subinterval:

[
h=\frac{b-a}{n}
]

Aturan trapesium komposit:

[
T_n=\frac{h}{2}\left[f(x_0)+2\sum_{i=1}^{n-1}f(x_i)+f(x_n)\right]
]

Untuk fungsi dengan turunan kedua yang memadai, galat global metode ini berorde (O(h^2)).

## 4. Ilustrasi Proses

```mermaid
flowchart TD
 A["Tentukan fungsi dan interval [a,b]"] --> B["Pilih jumlah subinterval n"]
 B --> C["Hitung h = (b-a)/n"]
 C --> D["Evaluasi fungsi di titik partisi"]
 D --> E["Jumlahkan luas trapesium"]
 E --> F["Hitung galat terhadap nilai acuan"]
 F --> G["Ulangi dengan n lebih besar"]
```

```text
f(x)
 ▲       ╭───╮
 │     ╱ │   ╲
 │   ╱╱  │    ╲
 │  ┌─┐ ┌─┐ ┌─┐
 └──┴─┴─┴─┴─┴─┴────────> x
    Trapesium komposit
```

## 5. Hasil Eksperimen

| Jumlah partisi (n) | Langkah (h) | Hasil integral | Galat absolut |
|---:|---:|---:|---:|
| 6 | 0.400000 | 0.69378379 | 0.00513079 |
| 12 | 0.200000 | 0.68991899 | 0.00126599 |
| 18 | 0.133333 | 0.68921419 | 0.00056119 |
| 24 | 0.100000 | **0.68896828** | **0.00031528** |

Semakin banyak partisi pada eksperimen ini, hasil mendekati nilai acuan. Penurunan galat tersebut konsisten dengan sifat orde dua metode trapesium untuk fungsi yang cukup mulus.

## 6. Interpretasi

Memperbanyak partisi mempersempit lebar setiap trapesium sehingga pendekatan garis lurus pada tiap segmen lebih mengikuti bentuk kurva. Namun, jumlah partisi yang lebih besar juga menambah evaluasi fungsi dan biaya komputasi.

## 7. Menjalankan Praktikum

- **Notebook:** [Integral Turunan.ipynb](./Integral%20Turunan.ipynb)
- **Library:** `numpy`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** bandingkan aturan trapesium dengan aturan Simpson pada fungsi dan interval yang sama. Plot galat terhadap (n) untuk melihat laju konvergensinya.
