# 🖼️ Tugas Transformasi Geometri — Pengolahan Citra Digital (I246A)

> **Sesi 4** | Mata Kuliah Pengolahan Citra Digital | Teknik Informatika

---

## 📋 Deskripsi

Repository ini berisi tugas **Sesi 4 — Transformasi Geometri** pada mata kuliah Pengolahan Citra Digital (I246A). Tugas terdiri dari dua bagian:

- **Tugas Teori** → Jawaban 3 pertanyaan konseptual tentang transformasi geometri (format PDF/DOCX)
- **Tugas Praktik** → Script Python implementasi transformasi citra menggunakan OpenCV di Google Colab

---

## 📁 Struktur Repository

```
📦 tugas-transformasi-geometri/
├── 📓 Tugas PCD_Noval Suprayoga_I246A.py     # Script praktik (Google Colab)
├── 📄 Tugas PCD_Noval Suprayoga_I246A.pdf   # Jawaban teori (PDF)
└── 📖 README.md
```

---

## 🧪 Tugas Praktik — Transformasi Geometri dengan OpenCV

### Transformasi yang Diimplementasikan

| No | Transformasi | Detail |
|----|-------------|--------|
| 1 | **Translasi** | Geser citra ke berbagai arah (kanan, kiri, atas, bawah) |
| 2 | **Rotasi** | Putar citra dengan sudut 45°, 90°, dan 180° |
| 3 | **Scaling** | Perbesar (1.5x, 2x) dan perkecil (0.75x, 0.5x) citra |
| 4 | **Flipping** | Balik citra secara horizontal, vertikal, dan keduanya |

### Cara Menjalankan

1. Buka **Google Colab**: [colab.research.google.com](https://colab.research.google.com)
2. Upload file `Tugas PCD_Noval Suprayoga_I246A.py`
3. Jalankan semua cell secara berurutan
4. Saat diminta, upload gambar yang ingin ditransformasi
5. Hasil visualisasi akan ditampilkan langsung di notebook

### Dependensi

```python
opencv-python   # cv2 — sudah tersedia di Google Colab
numpy           # sudah tersedia di Google Colab
matplotlib      # sudah tersedia di Google Colab
```

> ✅ Semua library sudah pre-installed di Google Colab, tidak perlu instalasi tambahan.

---

## 📝 Tugas Teori — Ringkasan Jawaban

### Soal 1: Perbedaan Scaling dan Zoom
Scaling dan zoom **tidak sama**. Scaling adalah transformasi matematis yang mengubah ukuran piksel dengan faktor skala (sx, sy), sedangkan zoom adalah konsep tampilan yang biasanya hanya memperbesar. Zoom digital memanfaatkan upscaling, tapi scaling lebih umum karena bisa memperbesar maupun memperkecil.

### Soal 2: Kehilangan Informasi pada Rotasi
Rotasi menyebabkan kehilangan informasi karena:
1. **Cropping** — piksel di tepi keluar dari batas kanvas
2. **Interpolasi** — koordinat non-integer memaksa aproksimasi nilai piksel
3. **Area kosong** — sudut kanvas terisi nilai artifisial (hitam)

### Soal 3: Pemilihan Metode Interpolasi

| Metode | Cocok Untuk |
|--------|------------|
| Nearest Neighbor | Real-time, segmentasi/label, embedded system |
| Bilinear | Foto umum, keseimbangan kecepatan & kualitas |
| Bicubic | Foto kualitas tinggi, cetak profesional |
| Lanczos | Kualitas terbaik, downscaling foto profesional |

---

## 🛠️ Tools & Teknologi

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)

---

## 📚 Referensi

- Gonzalez, R. C., & Woods, R. E. — *Digital Image Processing*, 4th Edition
- [OpenCV Documentation — Geometric Transformations](https://docs.opencv.org/4.x/da/d6e/tutorial_py_geometric_transformations.html)
- Materi Kuliah Pengolahan Citra Digital (I246A) — Sesi 4

---

<div align="center">
  <sub>Tugas Sesi 4 · Pengolahan Citra Digital (I246A) · Teknik Informatika</sub>
</div>
