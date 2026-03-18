# Pengolahan Citra Digital - Praktikum & Assignment Minggu 5
**Topik: Spatial Filtering & Image Restoration**

Repository ini berisi kumpulan kode program untuk mata kuliah Pengolahan Citra Digital (PCD) pada Minggu ke-5. Fokus utama pada minggu ini adalah mendalami teknik pemfilteran spasial (Spatial Filtering) untuk mengurangi noise dan melakukan restorasi citra. Berbagai algoritma filter dievaluasi, mulai dari konvolusi manual, filter linear, filter non-linear, hingga filter adaptif dan hybrid.

## 👤 Informasi Mahasiswa

*   **Nama:** Muhammad Rafi Fatihul Ihsan
*   **NIM:** 24343016
*   **Sesi/Kelas:** 202523430039

## 📂 Struktur Project

```text
program/
├── src/
│   ├── assignment/
│   │   ├── assignment.ipynb    # Assignment: Evaluasi Spatial Filtering untuk Restorasi
│   │   └── output/             # Folder hasil output assignment
│   ├── img/                    # Folder aset citra (jika ada input gambar external)
│   └── praktikum/
│       ├── praktikum1.py       # Implementasi Konvolusi Manual & Kernel Filtering
│       ├── praktikum2.py       # Perbandingan Filter Linear (Gaussian Noise)
│       ├── praktikum3.py       # Filter Non-Linear (Salt-and-Pepper Noise)
│       ├── praktikum4.py       # Adaptive & Hybrid Filtering (Mixed Noise)
│       └── output/             # Folder hasil output praktikum
├── requirements.txt            # Daftar dependensi Python
└── README.md                   # Dokumentasi proyek
```

## 🚀 Fitur & Modul Praktikum

**1. Implementasi Konvolusi Manual (`praktikum1.py`)**
Implementasi dasar operasi konvolusi padding citra dari nol (tanpa menggunakan fungsi instan seperti `cv2.filter2D`). Modul ini menguji berbagai kernel konvolusi seperti:
*   Identity
*   Mean 3x3
*   Sharpen
*   Edge Detection
*   Gaussian 3x3

**2. Perbandingan Filter Linear (`praktikum2.py`)**
Evaluasi efektivitas dan batas kemampuan filter linear dalam mereduksi Gaussian Noise.
*   Menggunakan filter Mean dan Gaussian dengan variasi ukuran kernel (3x3, 5x5, dan 7x7).
*   Melakukan kalkulasi nilai Mean Squared Error (MSE) dan Peak Signal-to-Noise Ratio (PSNR) untuk membandingkan mana yang terbaik.

**3. Filter Non-Linear untuk Salt-and-Pepper Noise (`praktikum3.py`)**
Fokus pada penanganan *impulse noise* atau *salt-and-pepper noise*.
*   Menganalisis performa filter non-linear (Median 3x3, Median 5x5, Min, Max).
*   Mengobservasi bahwa filter Median sangat andal menangani salt-and-pepper, sementara filter linear seperti homogeny dan gaussian hanya akan membuat *image blur* tanpa membersihkan letupan bintik secara maksimal.

**4. Adaptive & Hybrid Filtering (`praktikum4.py`)**
Implementasi tingkat lanjut yang mendemonstrasikan perbaikan gambar dengan gangguan *mixed noise* (kombinasi Gaussian & Salt-and-Pepper).
*   **Adaptive Mean Filter:** Bekerja secara prediktif menyesuaikan respon berdasarkan variansi spektral lokal.
*   **Hybrid Filter:** Menggabungkan Median pass dilanjutkan dengan Gaussian filter.
*   **Bilateral Filter:** Menghaluskan permukaan namun menjaga *edges* agar tetap tajam (*edge-preserving filtering*).
*   Evaluasi komprehensif memakai *MSE*, *PSNR*, serta perhitungan kustom sederhana untuk fitur metrik *SSIM (Structural Similarity Index)* berbentuk radar chart secara visual.

## 📝 Assignment Utama: Evaluasi Restorasi Citra
Berada pada berkas Jupyter Notebook `assignment.ipynb`, assignment minggu ini adalah **Evaluasi Spesifik Spatial Filter untuk Restorasi Citra**.
Pengujian ditekankan pada analisis noise yang lebih destruktif, seperti *Speckle noise* dan validasi hasil pemulihan (restorasi citra) secara saintifik menggunakan parameter `PSNR` dan module `structural_similarity` (SSIM) dari library `scikit-image` demi keakuratan evaluasi gambar.

## 🛠️ Cara Menjalankan Program

### 1. Instalasi Dependensi
Pastikan Python telah terinstal, lalu instal seluruh pustaka yang dibutuhkan menggunakan `pip`:
```bash
pip install -r requirements.txt
```
*Catatan: Pastikan `scikit-image` telah terinstall atau tambahkan command `pip install scikit-image` jika terdapat modul metrik SSIM tidak ditemukan dari skrip python.*

### 2. Menjalankan Skrip Praktikum
Masuk ke direktori `program` lalu jalankan langsung setiap file praktikum (Pastikan menjalankan terminal di ROOT folder project supaya path aman).
```bash
python src/praktikum/praktikum1.py
python src/praktikum/praktikum2.py
python src/praktikum/praktikum3.py
python src/praktikum/praktikum4.py
```

### 3. Membuka Assignment
Anda bisa menggunakan ekstensi Jupyter pada VS Code atau menjalankan jupyter lab di command line:
```bash
jupyter notebook src/assignment/assignment.ipynb
```
Lalu jalankan sell kode secara berurutan.
