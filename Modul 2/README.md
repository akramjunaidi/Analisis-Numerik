# Modul 2 — Penyelesaian SPL: Eliminasi Gauss dan Dekomposisi LU

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Linear%20Systems-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Methods-Gaussian%20Elimination%20%7C%20LU-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Sistem Persamaan Linear (SPL) dapat ditulis dalam bentuk matriks:

[
A\mathbf{x}=\mathbf{b}
]

Modul ini menyelesaikan SPL berukuran (3\times3) dengan:

[
A=\begin{bmatrix}3&1&-4\\-2&3&1\\2&0&5\end{bmatrix},
\qquad
\mathbf b=\begin{bmatrix}7\\-5\\10\end{bmatrix}
]

Dua pendekatan yang dikaji adalah eliminasi Gauss dan faktorisasi LU.

## 2. Tujuan Pembelajaran

- Mengubah SPL ke representasi matriks augmented.
- Memahami operasi baris elementer dan pivot.
- Melakukan eliminasi maju serta substitusi mundur.
- Memahami faktorisasi (A=LU) dan manfaatnya untuk beberapa vektor ruas kanan.

## 3. Konsep dan Alur Algoritma

### Eliminasi Gauss

Eliminasi Gauss mengubah matriks augmented menjadi bentuk eselon baris, kemudian memperoleh variabel melalui substitusi mundur.

### Dekomposisi LU

Matriks koefisien difaktorkan menjadi matriks segitiga bawah (L) dan segitiga atas (U):

[
A=LU
]

Selanjutnya diselesaikan dua SPL:

[
L\mathbf y=\mathbf b,\qquad U\mathbf x=\mathbf y
]

```mermaid
flowchart TD
 A["Matriks A dan vektor b"] --> B{"Pilih pendekatan"}
 B --> C["Eliminasi Gauss"]
 B --> D["Faktorisasi A = LU"]
 C --> E["Eliminasi maju"]
 E --> F["Substitusi mundur"]
 D --> G["Selesaikan Ly = b"]
 G --> H["Selesaikan Ux = y"]
 F --> I["Solusi x"]
 H --> I
 I --> J["Verifikasi residual ||Ax-b||"]
```

## 4. Hasil Komputasi

| Variabel | Nilai desimal | Bentuk pecahan |
|:--:|--:|--:|
| (x_1) | 3.2099 | (260/81) |
| (x_2) | 0.2346 | (19/81) |
| (x_3) | 0.7160 | (58/81) |

Kedua metode pada notebook menghasilkan solusi yang sama. Kesamaan solusi merupakan pemeriksaan awal; validasi yang lebih kuat dilakukan dengan menghitung residual:

[
\mathbf r=A\mathbf x-\mathbf b
]

Solusi yang baik memiliki residual mendekati nol, dengan mempertimbangkan presisi komputasi.

## 5. Perbandingan Metode

| Aspek | Eliminasi Gauss | Dekomposisi LU |
|---|---|---|
| Strategi | Eliminasi langsung pada matriks augmented | Faktorisasi matriks koefisien |
| Tahap akhir | Substitusi mundur | Substitusi maju dan mundur |
| Penggunaan ulang | Eliminasi diulang untuk sistem baru | Faktorisasi dapat digunakan ulang jika (A) tetap |
| Perhatian numerik | Pivot kecil dapat memperbesar galat | Perlu memperhatikan pivot dan kestabilan faktorisasi |

## 6. Menjalankan Praktikum

- **Notebook:** [Penyelesaian SPL — Eliminasi Gauss dan LU](./Penyelesaian%20SPL%20dengan%20Metode%20Eliminasi%20Gauss%20dan%20Dekomposisi%20LU.ipynb)
- **Library:** `numpy`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** ubah elemen matriks (A), amati pengaruh pivot, lalu hitung residual solusi. Uji juga sistem dengan beberapa vektor (mathbf b) untuk melihat efisiensi penggunaan ulang faktorisasi LU.
