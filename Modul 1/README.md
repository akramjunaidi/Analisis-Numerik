# Modul 1 — Pencarian Akar Persamaan Nonlinear

<p align="center">
  <img src="https://img.shields.io/badge/Topic-Root%20Finding-176B87?style=flat-square">
  <img src="https://img.shields.io/badge/Methods-3-16A085?style=flat-square">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

## 1. Konteks Permasalahan

Modul ini membahas pencarian akar persamaan nonlinear, yaitu nilai (x) yang memenuhi:

[
f(x)=0
]

Studi kasus menggunakan fungsi:

[
f(x)=2sin(x)-e^{x/4}-1
]

dengan interval awal Bisection ([-5,-3]), toleransi (10^{-6}), dan maksimum 10 iterasi. Nilai akar hampiran yang diperoleh oleh metode Newton–Raphson dan Secant berada di sekitar (x=-3.901074).

## 2. Tujuan Pembelajaran

Setelah menyelesaikan modul ini, pembaca mampu:
- Menjelaskan konsep akar persamaan nonlinear.
- Membedakan metode tertutup (bracketing) dan metode terbuka.
- Mengimplementasikan Bisection, Newton–Raphson, dan Secant.
- Membaca tabel iterasi serta mengevaluasi kriteria berhenti.

## 3. Landasan Metode

| Metode | Rumus iterasi | Kebutuhan utama |
|---|---|---|
| Bisection | (c_k=(a_k+b_k)/2) | Interval dengan (f(a)f(b)<0) |
| Newton–Raphson | (x_{k+1}=x_k-f(x_k)/f'(x_k)) | Turunan (f'(x)) dan tebakan awal |
| Secant | (x_{k+1}=x_k-f(x_k)\frac{x_k-x_{k-1}}{f(x_k)-f(x_{k-1})}) | Dua tebakan awal |

Turunan analitik untuk metode Newton–Raphson:

[
f'(x)=2cos(x)-rac{1}{4}e^{x/4}
]

### Alur pencarian akar

```mermaid
flowchart TD
 A["Definisikan f(x) dan toleransi"] --> B["Tentukan tebakan awal"]
 B --> C{"Pilih metode"}
 C --> D["Bisection: cek perubahan tanda"]
 C --> E["Newton: evaluasi f dan f'"]
 C --> F["Secant: gunakan dua titik"]
 D --> G["Hitung hampiran akar"]
 E --> G
 F --> G
 G --> H["Hitung galat / residual"]
 H --> I{"Kriteria berhenti terpenuhi?"}
 I -->|Tidak| G
 I -->|Ya| J["Laporkan akar dan status"]
```

## 4. Ringkasan Hasil Eksperimen

| Metode | Inisialisasi | Hasil hampiran | Ringkasan |
|---|---|---:|---|
| Bisection | ([-5,-3]) | (-3.900391) | Setelah 10 iterasi, toleransi belum tercapai |
| Newton–Raphson | (x_0=-4) | (-3.901074) | Konvergen pada iterasi ke-4 |
| Secant | (x_0=-5,;x_1=-3) | (-3.901074) | Notebook melaporkan konvergensi pada iterasi ke-7 |

**Interpretasi:** Newton–Raphson mencapai hasil yang stabil dalam iterasi lebih sedikit pada kasus ini. Bisection lebih terjamin selama interval awal memenuhi syarat perubahan tanda, tetapi penyempitan interval berlangsung bertahap. Secant tidak memerlukan turunan eksplisit, namun perilakunya bergantung pada dua tebakan awal.

## 5. Hal yang Perlu Dianalisis

1. Mengapa syarat (f(a)f(b)<0) penting bagi Bisection?
2. Apa yang terjadi jika (f'(x_k)) mendekati nol pada Newton–Raphson?
3. Mengapa metode Secant dapat gagal jika (f(x_k)-f(x_{k-1})=0)?
4. Apakah jumlah iterasi selalu menjadi satu-satunya ukuran metode terbaik?

## 6. Menjalankan Praktikum

- **Notebook:** [Bisection, Newton Raphson, dan Secant.ipynb](./Bisection,%20Newton%20Raphson,%20dan%20Secant.ipynb)
- **Library:** Python standar, modul `math`
- **Platform:** Google Colab atau Jupyter Notebook

> **Eksperimen lanjutan:** ubah toleransi menjadi (10^{-8}), variasikan tebakan awal, lalu bandingkan jumlah iterasi, residual akhir, dan kestabilan setiap metode.
