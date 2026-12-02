# Modul 8: Penyelesaian Persamaan Diferensial Biasa (Metode Euler & Runge-Kutta Orde 4)

Implementasi dua metode numerik satu-langkah (*one-step methods*) untuk menyelesaikan masalah nilai awal Persamaan Diferensial Biasa (PDB):
$$\frac{dy}{dx} = x + y - xy, \quad y(0,0) = 1,0$$
pada titik $x_1 = 0,1$ dengan ukuran langkah $h = 0,1$ dibandingkan terhadap nilai acuan $y(0,1) \approx 1,104817$.

---

## Gambaran & Ilustrasi Konsep

Menyelesaikan persamaan diferensial $\frac{dy}{dx} = f(x, y)$ ibarat menebak posisi tujuan sebuah mobil di jalan berkelok jika kita hanya tahu **titik berangkat** dan **arah setir (kemiringan)** di setiap titik.

```text
  y(x)
   ▲
1.1048│                   ★ ◄── Solusi Eksak & RK4 (1.104817) - Mengikuti kelokan!
1.1000│                 ● ◄──── Hasil Euler (1.100000) - Lurus mengikuti arah awal
      │              . '
1.0000│    ● ───────' ◄──────── Titik Awal (x0 = 0.0, y0 = 1.0)
      └────┴──────────────┴──► x
          0.0            0.1   (h = 0.1)
```

1. **Metode Euler**
   * **Analogi Sederhana:** Seperti menyetir mobil sambil menutup mata selama satu langkah penuh ($h = 0,1$) dan hanya mengandalkan arah setir saat pertama kali berangkat ($f(x_0, y_0)$). Karena jalanan sebenarnya melengkung, laju lurus tersebut sedikit meleset dari jalur asli.
2. **Metode Runge-Kutta Orde 4 (RK4)**
   * **Analogi Sederhana:** Seperti pengemudi yang mengecek arah belokan jalan sebanyak **empat kali** dalam satu langkah ($k_1$ di awal, $k_2$ & $k_3$ di tengah jalan, dan $k_4$ di ujung langkah), lalu menggabungkannya dengan bobot seimbang. Hasilnya, kendaraan mendarat tepat di atas jalur kurva sebenarnya dengan galat nyaris nol.

---

## Alur Kerja Kode

1. **Definisi Fungsi & Parameter Awal:** Mendefinisikan fungsi turunan `f(x, y) = x + y - x * y`, kondisi awal `x0 = 0.0`, `y0 = 1.0`, ukuran langkah `h = 0.1`, serta `nilai_acuan = 1.104817`.
2. **Perhitungan Metode Euler:**
   * Menghitung nilai baru secara langsung menggunakan rumus `y1 = y0 + h * f(x0, y0)`.
3. **Perhitungan Metode Runge-Kutta Orde 4:**
   * Menghitung empat gradien inkremen: `k1`, `k2`, `k3`, dan `k4`.
   * Menggabungkan keempat gradien menggunakan rata-rata terbobot `y1 = y0 + 1/6 * (k1 + 2 * k2 + 2 * k3 + k4)`.
4. **Evaluasi Galat Absolut:** Menghitung selisih mutlak `abs(nilai_acuan - y1)` dan mencetak hasil dalam format 6 digit desimal.

---

## Perbandingan Hasil & Tingkat Akurasi

| Metode Numerik | Orde Akurasi | Evaluasi Kemiringan | Estimasi $y_1$ ($x=0,1$) | Nilai Acuan | Galat Absolut |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Metode Euler** | $O(h)$ | 1 titik ($f(x_0, y_0)$) | `1.100000` | `1.104817` | `0.004817` |
| **Runge-Kutta Orde 4** | **$O(h^4)$** | 4 titik ($k_1, k_2, k_3, k_4$) | **`1.104817`** | `1.104817` | **`0.000000`** |

> **Catatan Akurasi:** Dengan ukuran langkah $h = 0,1$ yang sama, Metode Runge-Kutta Orde 4 menghasilkan nilai `1.104817` yang berimpit sempurna dengan nilai acuan hingga 6 angka di belakang koma (galat `0.000000`), jauh lebih teliti dibandingkan Metode Euler yang memiliki galat `0.004817`.

---

## Cara Menjalankan

* **Library:** Python standar (tanpa library eksternal)
* Simpan atau jalankan kode di **Google Colab** atau **Jupyter Notebook** lokal.