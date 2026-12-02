<!-- PROJECT HEADER -->
<p align="center">
  <img src="./assets/numerical-analysis-banner.svg" alt="Numerical Analysis — Computational Methods" width="100%">
</p>

<h1 align="center">Numerical Analysis</h1>
<p align="center"><strong>Computational Methods • Scientific Computing • Numerical Experiments</strong></p>
<p align="center">
  <a href="#tentang-repositori">Tentang</a> ·
  <a href="#peta-pembelajaran">Peta Pembelajaran</a> ·
  <a href="#daftar-modul">Modul</a> ·
  <a href="#menjalankan-notebook">Menjalankan Notebook</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Subject-Numerical%20Analysis-123e68?style=for-the-badge" alt="Subject: Numerical Analysis">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Environment-Jupyter%20%7C%20Colab-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter and Colab">
  <img src="https://img.shields.io/badge/Modules-08-16A085?style=for-the-badge" alt="Eight modules">
</p>

---

## Tentang Repositori

Repositori ini merupakan **arsip pembelajaran dan praktikum mata kuliah Analisis Numerik**. Materi disusun untuk menjembatani konsep matematika dengan implementasi komputasi menggunakan Python dan Jupyter Notebook.

Analisis numerik mempelajari cara memperoleh solusi hampiran dari persoalan matematika yang sulit atau tidak selalu dapat diselesaikan secara analitik. Fokus pembelajaran bukan hanya mendapatkan angka, tetapi juga memahami **algoritma, konvergensi, galat, stabilitas, dan interpretasi hasil**.

> **Prinsip utama:** hasil numerik yang baik bukan sekadar hasil yang mendekati jawaban, tetapi hasil yang dapat dijelaskan, diuji, dan dipertanggungjawabkan.

## Peta Pembelajaran

Delapan modul disusun sebagai perjalanan dari pencarian akar dan penyelesaian sistem linear hingga pendekatan numerik untuk kalkulus dan persamaan diferensial.

```mermaid
flowchart TD
    A["Analisis Numerik"] --> B["Akar Persamaan Nonlinear"]
    B --> C["SPL: Metode Langsung"]
    C --> D["SPL: Metode Iteratif"]
    D --> E["Interpolasi"]
    E --> F["Aproksimasi / Least Squares"]
    F --> G["Turunan Numerik"]
    G --> H["Integral Numerik"]
    H --> I["Persamaan Diferensial Biasa"]
```

## Daftar Modul

| Modul | Pokok Bahasan | Metode / Teknik | Notebook |
|:--:|---|---|---|
| [01](./Modul%201/) | Akar Persamaan Nonlinear | Bisection, Newton–Raphson, Secant | [Buka](./Modul%201/Bisection,%20Newton%20Raphson,%20dan%20Secant.ipynb) |
| [02](./Modul%202/) | Sistem Persamaan Linear — langsung | Eliminasi Gauss, Dekomposisi LU | [Buka](./Modul%202/Penyelesaian%20SPL%20dengan%20Metode%20Eliminasi%20Gauss%20dan%20Dekomposisi%20LU.ipynb) |
| [03](./Modul%203/) | Sistem Persamaan Linear — iteratif | Jacobi, Gauss–Seidel | [Buka](./Modul%203/Penyelesaian%20SPL%20dengan%20Metode%20Jacobi%20dan%20Gauss-Seidel.ipynb) |
| [04](./Modul%204/) | Interpolasi | Polinomial Lagrange | [Buka](./Modul%204/Interpolasi.ipynb) |
| [05](./Modul%205/) | Aproksimasi Data | Least Squares / Regresi Linear | [Buka](./Modul%205/Aproksimasi.ipynb) |
| [06](./Modul%206/) | Turunan Numerik | Selisih Maju, Mundur, Tengah | [Buka](./Modul%206/Turunan%20Integral.ipynb) |
| [07](./Modul%207/) | Integral Numerik | Aturan Trapesium Komposit | [Buka](./Modul%207/Integral%20Turunan.ipynb) |
| [08](./Modul%208/) | Persamaan Diferensial Biasa | Euler, Runge–Kutta Orde 4 | [Buka](./Modul%208/Penyelesaian%20Persamaan%20Diferensial%20Biasa.ipynb) |

Setiap folder modul memiliki README tersendiri yang menjelaskan konteks masalah, landasan metode, alur algoritma, hasil eksperimen, dan cara menjalankan notebook.

## Kompetensi yang Dikembangkan

Setelah menyelesaikan rangkaian modul, pembaca diharapkan mampu:

- Mengidentifikasi persoalan matematika yang dapat didekati dengan metode numerik.
- Memilih metode berdasarkan karakteristik persoalan dan data awal.
- Mengimplementasikan algoritma numerik menggunakan Python.
- Mengukur galat absolut/relatif serta membaca perilaku konvergensi.
- Membandingkan hasil beberapa metode secara kuantitatif.
- Menafsirkan hasil komputasi sesuai konteks persoalan.

## Lingkungan dan Perangkat

| Komponen | Teknologi |
|---|---|
| Bahasa pemrograman | Python 3 |
| Notebook | Jupyter Notebook / Google Colab |
| Komputasi numerik | NumPy (pada modul yang memerlukannya) |
| Interpolasi | SciPy (Modul 4) |
| Visualisasi | Matplotlib (jika diperlukan pada eksperimen) |

## Menjalankan Notebook

**Opsi 1 — Google Colab**

1. Buka folder modul yang ingin dipelajari.
2. Klik berkas dengan ekstensi `.ipynb`.
3. Pilih **Open in Colab** atau unduh notebook lalu unggah ke Google Colab.
4. Jalankan sel dari atas ke bawah dan amati keluaran setiap tahap.

**Opsi 2 — Jupyter Notebook lokal**

```bash
git clone https://github.com/akramjunaidi/Analisis-Numerik.git
cd Analisis-Numerik
python -m pip install numpy scipy matplotlib jupyter
jupyter notebook
```

Instal library sesuai kebutuhan notebook. Tidak semua modul membutuhkan seluruh library di atas.

## Cara Membaca Hasil Eksperimen

Dalam setiap praktikum, jangan berhenti pada angka akhir. Periksa beberapa hal berikut:

| Aspek evaluasi | Pertanyaan analitis |
|---|---|
| Galat | Seberapa jauh hasil hampiran dari nilai acuan? |
| Konvergensi | Apakah iterasi mendekati solusi atau justru menjauh? |
| Efisiensi | Berapa iterasi atau evaluasi fungsi yang dibutuhkan? |
| Parameter | Bagaimana toleransi, tebakan awal, atau ukuran langkah memengaruhi hasil? |
| Kelayakan | Apakah asumsi metode terpenuhi untuk persoalan tersebut? |

## Struktur Repositori

```text
Analisis-Numerik/
├── assets/
│   └── numerical-analysis-banner.svg
├── Modul 1/
│   ├── README.md
│   └── *.ipynb
├── Modul 2/ ... Modul 8/
│   ├── README.md
│   └── *.ipynb
└── README.md
```

## Catatan Akademik

Nilai numerik yang ditampilkan pada README merupakan ringkasan hasil eksperimen pada notebook terkait. Perbedaan perangkat, presisi floating-point, versi library, atau parameter eksperimen dapat memengaruhi digit terakhir hasil.

Repositori ini ditujukan sebagai dokumentasi pembelajaran. Pembaca disarankan menjalankan ulang notebook, memeriksa setiap langkah perhitungan, dan mengembangkan eksperimen dengan parameter yang berbeda.

---

<p align="center">
  <strong>Learn the method. Test the computation. Interpret the result.</strong><br>
  <sub>Dokumentasi Praktikum Analisis Numerik • Python & Scientific Computing</sub>
</p>
