# Modul 6 — Turunan Numerik dengan Metode Selisih Hingga

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Numerical%20Differentiation-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Methods-Forward%20%7C%20Backward%20%7C%20Central-16A085?style=flat-square">
</p>

## 1. Konteks Permasalahan

Turunan numerik memperkirakan laju perubahan fungsi menggunakan nilai fungsi pada titik-titik diskrit. Modul ini mengkaji:

[
f(x)=2x\cos(2x)
]

pada (x=2.0), dengan ukuran langkah (h=0.1). Hasil pendekatan dibandingkan dengan nilai turunan analitik yang dicantumkan dalam eksperimen, yaitu sekitar 4.747133.

## 2. Tujuan Pembelajaran

- Memahami turunan sebagai laju perubahan sesaat.
- Menerapkan selisih maju, mundur, dan tengah.
- Membandingkan orde galat truncation.
- Menganalisis pengaruh ukuran langkah terhadap hasil numerik.

## 3. Rumus Selisih Hingga

| Pendekatan | Rumus | Orde galat truncation |
|---|---|---|
| Maju | (f'(x)\approx\frac{f(x+h)-f(x)}{h}) | (O(h)) |
| Mundur | (f'(x)\approx\frac{f(x)-f(x-h)}{h}) | (O(h)) |
| Tengah | (f'(x)\approx\frac{f(x+h)-f(x-h)}{2h}) | (O(h^2)) |

Selisih tengah menggunakan informasi di kedua sisi titik evaluasi sehingga secara umum memiliki galat truncation lebih kecil untuk fungsi yang cukup mulus.

## 4. Ilustrasi Titik Evaluasi

```text
x-h                 x                  x+h
 ●------------------●------------------●
1.9                2.0                2.1
      backward             forward
 ●<------------------------------------>●
             central difference
```

```mermaid
flowchart TD
 A["Tentukan f(x), x, dan h"] --> B["Evaluasi f(x-h), f(x), f(x+h)"]
 B --> C["Hitung selisih maju"]
 B --> D["Hitung selisih mundur"]
 B --> E["Hitung selisih tengah"]
 C --> F["Bandingkan dengan turunan acuan"]
 D --> F
 E --> F
 F --> G["Analisis galat"]
```

## 5. Hasil Perbandingan

| Metode | Hasil numerik | Nilai acuan | Galat absolut |
|---|---:|---:|---:|
| Selisih maju | 5.554790 | 4.747133 | 0.807657 |
| Selisih mundur | 3.911028 | 4.747133 | 0.836105 |
| Selisih tengah | **4.732909** | 4.747133 | **0.014224** |

Berdasarkan eksperimen dengan (h=0.1), selisih tengah memberikan galat paling kecil. Perlu diingat bahwa selain galat truncation, perhitungan numerik juga dapat dipengaruhi galat pembulatan, khususnya ketika (h) dipilih terlalu kecil.

## 6. Menjalankan Praktikum

- **Notebook:** [Turunan Integral.ipynb](./Turunan%20Integral.ipynb)
- **Library:** Python standar, modul `math`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** variasikan (h) dari (10^{-1}) hingga (10^{-6}), lalu buat grafik galat terhadap ukuran langkah. Amati bahwa mengecilkan (h) tidak selalu memperbaiki hasil karena galat pembulatan dapat meningkat.
