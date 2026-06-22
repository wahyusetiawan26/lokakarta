# 🔷 GeoLab 3D — Media Pembelajaran Geometri Interaktif

Media pembelajaran matematika berbasis web untuk topik **Geometri Bangun Ruang**, dirancang untuk siswa SMP/SMA. Berjalan langsung di browser tanpa instalasi apapun.

---

## 📋 Deskripsi

GeoLab 3D adalah aplikasi single-file HTML yang memungkinkan siswa mengeksplorasi bangun ruang tiga dimensi secara interaktif — memutar, memperbesar, melihat wireframe, menghitung volume dan luas permukaan, serta mengerjakan soal latihan langsung di halaman yang sama.

Dikembangkan sebagai komponen media pembelajaran berbasis IT, cocok untuk:
- Pembelajaran tatap muka dengan proyektor
- Pembelajaran mandiri siswa di rumah (offline)
- Bahan ajar digital dalam LMS (Moodle, Google Classroom, dll.)

---

## ✨ Fitur Utama

### Visualisasi 3D Interaktif
- **6 bangun ruang** tersedia: Kubus, Balok, Bola, Tabung, Kerucut, Limas Segi-4
- Render 3D menggunakan **Three.js r128** dengan pencahayaan realistis
- Animasi float halus dan auto-rotate
- Drag mouse untuk memutar, scroll untuk zoom

### Panel Kontrol Kamera
| Tombol | Fungsi |
|--------|--------|
| ⬡ Perspektif | Sudut pandang 3/4 (default) |
| □ Depan | Tampak depan (proyeksi ortogonal) |
| △ Atas | Tampak atas |
| ◁ Samping | Tampak samping kiri |
| ⟳ | Toggle auto-rotate |
| ⌖ | Reset posisi kamera |

### Mode Tampilan
- **Wireframe** — tampilkan kerangka rusuk bangun
- **Explode View** — perbesar visual untuk memperjelas bentuk

### Kalkulator Rumus Otomatis
Input dimensi bangun → **Volume** dan **Luas Permukaan** langsung dihitung secara real-time.

### Soal Latihan Interaktif
- Bank soal per bangun ruang
- Pilihan ganda dengan **feedback penjelasan** jawaban
- Skor ditampilkan real-time
- Soal diacak setiap sesi baru

---

## 🗂️ Struktur Aplikasi

```
geometri-3d.html          ← file utama (standalone, semua-dalam-satu)
README.md                 ← dokumentasi ini
```

Semua kode (HTML, CSS, JavaScript) terkandung dalam **satu file `.html`**. Tidak ada dependensi lokal — hanya membutuhkan koneksi internet untuk memuat:
- `Three.js r128` (dari cdnjs.cloudflare.com)
- `Space Grotesk` & `JetBrains Mono` (dari Google Fonts)

> **Catatan offline:** Jika digunakan tanpa internet, tampilan font akan fallback ke system font, tetapi semua fungsi 3D dan kalkulator tetap berjalan normal jika Three.js sudah pernah di-cache browser.

---

## 🚀 Cara Penggunaan

### Membuka File
1. Unduh file `geometri-3d.html`
2. Buka dengan browser modern (Chrome, Firefox, Edge, atau Safari)
3. Aplikasi langsung berjalan — tidak perlu server, tidak perlu install

### Navigasi Bangun Ruang
1. Pilih bangun ruang dari tab di bagian atas
2. Gunakan mouse untuk berinteraksi dengan model 3D:
   - **Klik + drag** → putar bangun
   - **Scroll** → zoom in / zoom out
3. Gunakan tombol sudut pandang di kanan atas kanvas untuk tampilan spesifik

### Menggunakan Kalkulator
1. Masukkan nilai dimensi (panjang rusuk, jari-jari, tinggi, dll.) di panel kiri bawah
2. Hasil Volume dan Luas Permukaan diperbarui otomatis

### Soal Latihan
1. Panel kanan menampilkan soal latihan sesuai bangun yang dipilih
2. Klik salah satu opsi jawaban
3. Penjelasan langsung muncul setelah menjawab
4. Klik **Soal Baru** untuk mengacak soal berbeda
5. Klik **↺ Ulangi** untuk mengulang soal yang sama dari awal

---

## 📐 Konten Matematika

### Bangun Ruang yang Tersedia

| Bangun | Rumus Volume | Rumus Luas Permukaan |
|--------|-------------|----------------------|
| **Kubus** | V = s³ | LP = 6s² |
| **Balok** | V = p × l × t | LP = 2(pl + pt + lt) |
| **Bola** | V = ⁴⁄₃πr³ | LP = 4πr² |
| **Tabung** | V = πr²t | LP = 2πr(r + t) |
| **Kerucut** | V = ⅓πr²t | LP = πr(r + s), s = √(r²+t²) |
| **Limas Segi-4** | V = ⅓ × La × t | LP = La + ½ × Kll × ts |

### Bank Soal
Setiap bangun memiliki 2–4 soal latihan yang mencakup:
- Menghitung volume dari dimensi yang diketahui
- Menghitung luas permukaan
- Identifikasi unsur-unsur bangun (rusuk, titik sudut, sisi)
- Penerapan rumus turunan (diagonal ruang, garis pelukis, dll.)

---

## 🛠️ Teknologi

| Komponen | Teknologi |
|----------|-----------|
| Render 3D | Three.js r128 |
| Bahasa | HTML5, CSS3, Vanilla JavaScript |
| Tipografi | Space Grotesk (display), JetBrains Mono (formula) |
| Hosting | Tidak diperlukan — file lokal atau GitHub Pages |

---

## 🌐 Deployment ke GitHub Pages

Jika ingin membagikan via link publik:

1. Buat repositori baru di GitHub
2. Upload `geometri-3d.html` dan ganti nama menjadi `index.html`
3. Masuk ke **Settings → Pages**
4. Pilih branch `main`, folder `/ (root)`, klik **Save**
5. Aplikasi dapat diakses di `https://username.github.io/nama-repo`

---

## 🖥️ Kompatibilitas Browser

| Browser | Status |
|---------|--------|
| Chrome 90+ | ✅ Penuh |
| Firefox 88+ | ✅ Penuh |
| Edge 90+ | ✅ Penuh |
| Safari 14+ | ✅ Penuh |
| Browser mobile | ✅ (touch drag didukung) |

---

## 📎 Referensi Kurikulum

Konten diselaraskan dengan:
- **Kurikulum Merdeka** — Capaian Pembelajaran (CP) Fase D
- **Tujuan Pembelajaran (TP)** Matematika: Geometri dan Pengukuran
- Kompetensi: memahami unsur, sifat, luas permukaan, dan volume bangun ruang sisi datar dan sisi lengkung

---

## 👤 Pengembang

Dikembangkan sebagai media pembelajaran pendukung penelitian disertasi di bidang **Pendidikan Matematika**, dengan pendekatan multimedia interaktif berbasis prinsip Mayer (2021) — *dual coding*, *segmenting*, dan *interactivity principle*.

---

## 📄 Lisensi

Bebas digunakan untuk keperluan **pendidikan non-komersial**. Modifikasi dan distribusi ulang diperbolehkan dengan mencantumkan sumber.

