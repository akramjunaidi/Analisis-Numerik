# Praktikum Analisis Numerik

Kumpulan implementasi algoritma **Analisis Numerik** menggunakan bahasa pemrograman Python untuk menyelesaikan berbagai persoalan komputasi matematis—mulai dari pencarian akar persamaan non-linear, penyelesaian sistem persamaan linear, interpolasi, aproksimasi kurva, turunan dan integral numerik, hingga persamaan diferensial biasa.

---

## Identitas Mahasiswa

* **Nama:** Akram Junaidi
* **NIM:** 250306033
* **Program Studi:** Teknologi Informasi — Fakultas Dakwah dan Ilmu Komunikasi
* **Institusi:** Universitas Islam Negeri (UIN) Mataram
* **GitHub:** [@akramjunaidi](https://github.com/akramjunaidi)

---

## Daftar Modul & Struktur Repositori

Setiap folder modul memuat file kode praktikum (`.ipynb`) beserta dokumentasi penjelasan alur, ilustrasi konsep, dan perbandingan hasil (`README.md`).

| Modul | Topik Pembahasan | Metode yang Diimplementasikan | Direktori |
| :---: | :--- | :--- | :---: |
| **Modul 1** | Pencarian Akar Persamaan Non-Linear | Bisection, Newton-Raphson, Secant | [Lihat Modul 1](./Modul%201/) |
| **Modul 2** | Penyelesaian SPL (Metode Langsung) | Eliminasi Gauss, Dekomposisi LU | [Lihat Modul 2](./Modul%202/) |
| **Modul 3** | Penyelesaian SPL (Metode Iteratif) | Metode Jacobi, Metode Gauss-Seidel | [Lihat Modul 3](./Modul%203/) |
| **Modul 4** | Interpolasi Polinomial | Interpolasi Polinomial Lagrange | [Lihat Modul 4](./Modul%204/) |
| **Modul 5** | Aproksimasi & Pencocokan Kurva | Regresi Linear Kuadrat Terkecil (*Least Squares*) | [Lihat Modul 5](./Modul%205/) |
| **Modul 6** | Turunan Numerik | Selisih Maju, Selisih Mundur, Selisih Tengah | [Lihat Modul 6](./Modul%206/) |
| **Modul 7** | Integral Numerik | Aturan Trapesium Komposit (*Composite Trapezoidal*) | [Lihat Modul 7](./Modul%207/) |
| **Modul 8** | Persamaan Diferensial Biasa (PDB) | Metode Euler, Metode Runge-Kutta Orde 4 (RK4) | [Lihat Modul 8](./Modul%208/) |

---

## Lingkungan & Pustaka yang Digunakan

* **Bahasa:** Python 3.14+
* **Platform:** Google Colab / Jupyter Notebook / VS Code
* **Pustaka Utama:**
  * `numpy` — Komputasi matriks, array vektorisasi, dan regresi polinomial
  * `scipy` — Interpolasi polinomial Lagrange (`scipy.interpolate`)
  * `math` — Fungsi trigonometri dan eksponensial standar

---

## Cara Menjalankan di Lokal

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/akramjunaidi/Analisis-Numerik.git](https://github.com/akramjunaidi/Analisis-Numerik.git)
   cd Analisis-Numerik
   ```
2. **Instal pustaka yang dibutuhkan:**
   ```bash
   pip install numpy scipy notebook
   ```
3. **Buka notebook pada folder modul yang diinginkan** melalui Jupyter Notebook, VS Code, atau unggah langsung ke Google Colab.
