# Modul 8 — Penyelesaian Persamaan Diferensial Biasa

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Ordinary%20Differential%20Equations-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Methods-Euler%20%7C%20RK4-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Persamaan diferensial biasa (PDB) menggambarkan hubungan suatu fungsi dengan turunannya. Masalah nilai awal yang digunakan:

[
\frac{dy}{dx}=f(x,y)=x+y-xy,\qquad y(0)=1
]

Notebook mengevaluasi solusi pada (x_1=0.1), dengan ukuran langkah (h=0.1), lalu membandingkan metode Euler dan Runge–Kutta orde 4 (RK4).

## 2. Tujuan Pembelajaran

- Mengenali bentuk masalah nilai awal.
- Mengimplementasikan metode Euler.
- Menghitung empat kemiringan pada metode RK4.
- Membandingkan akurasi berdasarkan galat terhadap nilai acuan.

## 3. Landasan Metode

### Metode Euler

[
y_{n+1}=y_n+h f(x_n,y_n)
]

Euler menggunakan kemiringan pada awal interval untuk memperkirakan nilai berikutnya. Galat globalnya berorde (O(h)).

### Runge–Kutta Orde 4

[
\begin{aligned}
k_1&=f(x_n,y_n)\\
k_2&=f(x_n+h/2,y_n+hk_1/2)\\
k_3&=f(x_n+h/2,y_n+hk_2/2)\\
k_4&=f(x_n+h,y_n+hk_3)
\end{aligned}
]

[
y_{n+1}=y_n+\frac{h}{6}(k_1+2k_2+2k_3+k_4)
]

RK4 menggabungkan empat estimasi kemiringan berbobot dan memiliki galat global (O(h^4)) pada kondisi regularitas yang sesuai.

## 4. Alur Komputasi

```mermaid
flowchart TD
 A["Masukkan f(x,y), x0, y0, h"] --> B{"Pilih metode"}
 B --> C["Euler: satu evaluasi kemiringan"]
 B --> D["RK4: hitung k1, k2, k3, k4"]
 C --> E["Hitung y berikutnya"]
 D --> E
 E --> F["Bandingkan dengan nilai acuan"]
 F --> G["Hitung galat dan interpretasikan"]
```

## 5. Hasil Perbandingan

| Metode | Orde galat global | Estimasi (y(0.1)) | Nilai acuan | Galat absolut |
|---|---:|---:|---:|---:|
| Euler | (O(h)) | 1.100000 | 1.104817 | 0.004817 |
| RK4 | (O(h^4)) | **1.104817** | 1.104817 | **0.000000** |

Nilai acuan pada tabel ditampilkan hingga enam angka desimal. Galat yang tercetak 0.000000 berarti perbedaan tidak terlihat pada presisi tampilan tersebut, bukan bukti bahwa galat matematis tepat nol.

## 6. Interpretasi

Dengan ukuran langkah yang sama, RK4 menghasilkan estimasi yang lebih dekat dengan nilai acuan pada eksperimen ini. Akurasi lebih tinggi dibayar dengan lebih banyak evaluasi fungsi per langkah: satu evaluasi pada Euler dan empat evaluasi pada RK4.

## 7. Menjalankan Praktikum

- **Notebook:** [Penyelesaian Persamaan Diferensial Biasa.ipynb](./Penyelesaian%20Persamaan%20Diferensial%20Biasa.ipynb)
- **Library:** Python standar
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** jalankan kedua metode untuk beberapa nilai (h), kemudian buat grafik solusi numerik dan galat. Bandingkan biaya evaluasi fungsi dengan peningkatan akurasi.
