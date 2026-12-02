# Modul 3 — Penyelesaian SPL Iteratif: Jacobi dan Gauss–Seidel

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Iterative%20Linear%20Solvers-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Methods-Jacobi%20%7C%20Gauss--Seidel-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Modul ini mengkaji penyelesaian sistem (A\mathbf{x}=\mathbf b) melalui pembaruan nilai secara berulang. Sistem yang digunakan:

[
A=\begin{bmatrix}6&-2&3\\-2&-3&0\\1&1&-4\end{bmatrix},
\qquad
\mathbf b=\begin{bmatrix}12\\12\\8\end{bmatrix}
]

Tebakan awal (\mathbf{x}^{(0)}=[0,0,0]^T), toleransi (10^{-6}), dan batas iterasi 15.

## 2. Tujuan Pembelajaran

- Menjelaskan perbedaan metode langsung dan iteratif.
- Mengimplementasikan iterasi Jacobi dan Gauss–Seidel.
- Mengukur perubahan solusi menggunakan norma tak hingga.
- Mengevaluasi konvergensi dan pengaruh karakteristik matriks.

## 3. Formulasi Metode

Untuk persamaan ke-(i), bentuk umum pembaruan Jacobi adalah:

[
x_i^{(k+1)}=\frac{1}{a_{ii}}
\left(b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}\right)
]

Gauss–Seidel menggunakan nilai terbaru yang sudah dihitung pada iterasi yang sama:

[
x_i^{(k+1)}=\frac{1}{a_{ii}}
\left(b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}
-\sum_{j>i}a_{ij}x_j^{(k)}\right)
]

```mermaid
flowchart LR
 A["Vektor tebakan x(k)"] --> B["Hitung komponen baru"]
 B --> C{"Metode"}
 C --> D["Jacobi: semua komponen memakai x(k)"]
 C --> E["Gauss–Seidel: pakai nilai terbaru secara langsung"]
 D --> F["Bentuk x(k+1)"]
 E --> F
 F --> G["Hitung galat antar iterasi"]
 G --> H{"Galat < toleransi?"}
 H -->|Tidak| A
 H -->|Ya| I["Konvergen"]
```

## 4. Hasil Eksperimen

Galat iterasi dievaluasi menggunakan norma tak hingga:

[
e_k=\|\mathbf{x}^{(k+1)}-\mathbf{x}^{(k)}\|_\infty
]

| Metode | Iterasi | Galat akhir | Status pada batas 15 iterasi |
|---|---:|---:|---|
| Jacobi | 15 | 0.001699 | Belum mencapai toleransi (10^{-6}) |
| Gauss–Seidel | 12 | sekitar 0.000001 | Notebook melaporkan konvergensi |

Solusi Gauss–Seidel yang dilaporkan mendekati:

[
(x,y,z)=(1.714286,-5.142857,-2.857143)
]

## 5. Interpretasi dan Catatan Kritis

Pada eksperimen ini, Gauss–Seidel mencapai kriteria berhenti lebih cepat daripada Jacobi. Namun, **Gauss–Seidel tidak selalu lebih cepat atau selalu konvergen**. Konvergensi bergantung pada sifat matriks iterasi; dominasi diagonal merupakan salah satu kondisi cukup yang sering digunakan untuk menjamin konvergensi.

Perlu dibedakan antara:
- **Galat antariterasi:** perubahan nilai solusi dari satu iterasi ke iterasi berikutnya.
- **Residual:** (\|A\mathbf{x}-\mathbf b\|), ukuran seberapa baik solusi memenuhi SPL.

Keduanya memberikan informasi berbeda dan idealnya diperiksa bersama.

## 6. Menjalankan Praktikum

- **Notebook:** [Penyelesaian SPL — Jacobi dan Gauss-Seidel](./Penyelesaian%20SPL%20dengan%20Metode%20Jacobi%20dan%20Gauss-Seidel.ipynb)
- **Library:** `numpy`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** ubah tebakan awal, toleransi, dan susunan persamaan. Catat iterasi, galat antariterasi, serta residual untuk membandingkan perilaku kedua metode.
