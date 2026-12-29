<div align="center">

# KopiRute — SPK Pemilihan Lokasi Usaha Gerobak Kopi Keliling (TOPSIS)

**Sistem Pendukung Keputusan (*Decision Support System*) berbasis web & PWA untuk menentukan titik mangkal paling strategis bagi usaha gerobak kopi keliling menggunakan metode *Technique for Order of Preference by Similarity to Ideal Solution* (TOPSIS).**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-C67D3B?style=for-the-badge&logo=githubpages&logoColor=white)](https://mistekom.github.io/spk-topsis-kopirute/)
[![Method](https://img.shields.io/badge/Metode-TOPSIS_(MADM)-23140C?style=for-the-badge)](https://mistekom.github.io/spk-topsis-kopirute/)
[![PWA Ready](https://img.shields.io/badge/PWA-Installable_App-10B981?style=for-the-badge&logo=pwa&logoColor=white)](https://mistekom.github.io/spk-topsis-kopirute/)
[![Zero Backend](https://img.shields.io/badge/Storage-LocalStorage_%2B_JSON-6366F1?style=for-the-badge)](#arsitektur--teknologi)

[Buka Aplikasi Live](https://mistekom.github.io/spk-topsis-kopirute/) · [Cara Kerja TOPSIS](#metodologi-topsis-7-tahap) · [Hasil Simulasi](#kriteria--hasil-simulasi-default) · [Tim Pengembang](#tim-pengembang)

</div>

---

## Ringkasan Proyek

Pemilihan lokasi berjualan (*titik mangkal*) merupakan faktor krusial bagi operasional usaha gerobak kopi keliling. Keputusan yang hanya mengandalkan intuisi sering kali mengabaikan keseimbangan antara keramaian pengunjung, akses parkir, biaya retribusi, keamanan area, dan jumlah kompetitor.

**KopiRute** hadir sebagai aplikasi *Multi-Attribute Decision Making* (MADM) interaktif yang mengimplementasikan seluruh **7 tahapan perhitungan metode TOPSIS** secara transparan dan *real-time* di sisi klien (*browser*), dilengkapi visualisasi grafik, simulasi sensitivitas bobot, serta dukungan instalasi **PWA (*Progressive Web App*)** agar dapat dijalankan layaknya aplikasi desktop maupun mobile.

---

## Fitur Utama

- **Dashboard Bento Grid & Visualisasi Interaktif**: Menampilkan rekomendasi lokasi terbaik dengan *radial score gauge*, rasio kriteria *Benefit* vs *Cost*, podium mini Top-3, grafik batang nilai preferensi ($V_i$), serta perbandingan jarak ideal ($D^+$ vs $D^-$).
- **Preset Strategi Cepat & Simulasi Bobot (*Sensitivity Analysis*)**: Uji perubahan peringkat secara instan menggunakan skenario *Seimbang (Standar)*, *Fokus Ramai*, *Hemat Biaya Sewa*, *Minim Kompetitor*, maupun *slider* bobot kustom.
- **CRUD Data Alternatif & Kriteria Penuh**: Tambah, ubah, atau hapus lokasi kandidat dan kriteria penilaian secara dinamis dengan penyimpanan otomatis di `localStorage`.
- **Transparansi 7 Tahap Perhitungan TOPSIS**: Seluruh matriks (Keputusan $X$, Normalisasi $R$, Terbobot $Y$, Solusi Ideal $A^+/A^-$, Jarak Euclidean $D^+/D^-$, hingga Nilai Preferensi $V_i$) ditampilkan lengkap untuk kemudahan audit dan validasi akademik.
- **Ekspor CSV Siap Excel & Backup/Restore JSON**: Ekspor hasil pemeringkatan dengan format `sep=;` + UTF-8 BOM agar langsung rapi per kolom di Microsoft Excel regional Indonesia, serta fitur *backup/restore* dataset JSON.
- **Tema Adaptif & PWA Installable**: Mendukung mode **Espresso Dark** dan **Oat Light**, animasi latar SVG kopi yang dapat diaktifkan/nonaktifkan dari panel Pengaturan, serta dapat di-install ke *Home Screen* HP atau Desktop.

---

## Metodologi TOPSIS (7 Tahap)

Perhitungan di dalam mesin TOPSIS KopiRute mengikuti formulasi standar **Hwang & Yoon (1981)**:

1. **Matriks Keputusan ($X$)**: Menyusun nilai penilaian setiap alternatif $A_i$ terhadap kriteria $C_j$.
2. **Normalisasi Matriks ($R$)**:
   $$r_{ij} = \frac{x_{ij}}{\sqrt{\sum_{i=1}^{m} x_{ij}^2}}$$
3. **Normalisasi Bobot ($w_j$) & Matriks Terbobot ($Y$)**:
   $$w_j = \frac{W_j}{\sum_{j=1}^{n} W_j}, \qquad y_{ij} = w_j \cdot r_{ij}$$
4. **Solusi Ideal Positif ($A^+$) & Negatif ($A^-$)**:
   - Kriteria **Benefit**: $y_j^+ = \max_i(y_{ij})$, $y_j^- = \min_i(y_{ij})$
   - Kriteria **Cost**: $y_j^+ = \min_i(y_{ij})$, $y_j^- = \max_i(y_{ij})$
5. **Jarak Solusi Ideal Positif ($D_i^+$)**:
   $$D_i^+ = \sqrt{\sum_{j=1}^{n} (y_{ij} - y_j^+)^2}$$
6. **Jarak Solusi Ideal Negatif ($D_i^-$)**:
   $$D_i^- = \sqrt{\sum_{j=1}^{n} (y_{ij} - y_j^-)^2}$$
7. **Nilai Preferensi ($V_i$) & Pemeringkatan**:
   $$V_i = \frac{D_i^-}{D_i^- + D_i^+}, \qquad 0 \le V_i \le 1$$

Alternatif dengan nilai $V_i$ terbesar merupakan rekomendasi lokasi paling optimal.

---

## Kriteria & Hasil Simulasi Default

### Daftar Kriteria Penilaian

| Kode | Nama Kriteria | Tipe | Bobot Awal ($W_j$) | Bobot Normalisasi ($w_j$) |
| :--- | :--- | :---: | :---: | :---: |
| **C1** | Kepadatan Pengunjung | Benefit | 5 | `0.25` (25%) |
| **C2** | Aksesibilitas & Parkir | Benefit | 4 | `0.20` (20%) |
| **C3** | Biaya Sewa / Retribusi | Cost | 4 | `0.20` (20%) |
| **C4** | Keamanan & Penerangan | Benefit | 3 | `0.15` (15%) |
| **C5** | Jumlah Kompetitor | Cost | 4 | `0.20` (20%) |

### Hasil Pemeringkatan TOPSIS (Terverifikasi 100% dengan Excel)

| Peringkat | Kode | Alternatif Lokasi | Jarak Ideal Positif ($D^+$) | Jarak Ideal Negatif ($D^-$) | Nilai Preferensi ($V_i$) |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **#1** | `A4` | **Taman Kota / Jogging Track** | `0.040348` | `0.111720` | **`0.734673`** |
| #2 | `A5` | Simpang Perumahan & Ruko | `0.052690` | `0.131796` | `0.714395` |
| #3 | `A3` | Kawasan Perkantoran | `0.064912` | `0.093054` | `0.589077` |
| #4 | `A1` | Gerbang Kampus Utama | `0.063156` | `0.090061` | `0.587801` |
| #5 | `A6` | Area Kuliner Alun-Alun | `0.112625` | `0.054746` | `0.327092` |
| #6 | `A2` | Pelataran Dekat Stasiun | `0.133184` | `0.060419` | `0.312077` |

---

## Arsitektur & Teknologi

Aplikasi dirancang dengan arsitektur **Client-Side Static Web App + PWA** (tanpa ketergantungan server/database eksternal sehingga ringan, cepat, dan gratis di-hosting di GitHub Pages):

- **Frontend**: HTML5, Vanilla JavaScript (ES6+), Tailwind CSS
- **Visualisasi**: Chart.js 4, Custom SVG Radial Gauge & Bento Telemetry
- **Tipografi & Ikon**: Plus Jakarta Sans, Inter, JetBrains Mono, Lucide Icons, Custom Vector SVG Logo
- **Persistensi Data**: Browser `localStorage` + Ekspor/Impor JSON & CSV (`sep=;`)
- **PWA**: Web App Manifest (`manifest.json`) + Service Worker (`sw.js`)

### Struktur Repositori

```text
spk-topsis-kopirute/
├── index.html        # Aplikasi utama KopiRute (UI, TOPSIS Engine, & Grafik)
├── manifest.json     # Konfigurasi Progressive Web App (PWA)
├── sw.js             # Service Worker untuk caching & mode installable
├── icon-192.png      # Ikon aplikasi PWA (192x192)
├── icon-512.png      # Ikon aplikasi PWA (512x512)
└── README.md         # Dokumentasi proyek
```

---

## Cara Menggunakan & Instalasi

### 1. Akses Langsung via Browser
Buka tautan berikut tanpa perlu instalasi apa pun:
> **https://mistekom.github.io/spk-topsis-kopirute/**

### 2. Install sebagai Aplikasi (Mode Desktop / Mobile PWA)
- **Desktop (Chrome / Edge)**: Klik ikon **Install** di pojok kanan bilah alamat (*address bar*) saat membuka situs.
- **Android (Chrome)**: Ketuk menu titik tiga (`⋮`) → pilih **Tambahkan ke layar utama / Install app**.
- **iOS (Safari)**: Ketuk tombol **Share** → pilih **Add to Home Screen**.

### 3. Menjalankan Secara Lokal
```bash
git clone https://github.com/Mistekom/spk-topsis-kopirute.git
cd spk-topsis-kopirute
# Buka index.html langsung di browser atau jalankan local server:
npx serve .
```

---

## Tim Pengembang

Proyek ini dikembangkan untuk memenuhi tugas mata kuliah **TIF 341 – Sistem Pakar dan Penunjang Keputusan**, Program Studi **Teknik Informatika**, Fakultas Teknik & Sains, **Universitas Ibn Khaldun Bogor**.

- **Dosen Pengampu**: Dr. Erwin Hermawan, S.Si, M.Sc
- **Anggota Kelompok**:
  - **Nazri**
  - **Yoga**
  - **Rehan**
  - **Virgi**
  - **Zatia**

---

## Referensi

1. Hwang, C. L., & Yoon, K. (1981). *Multiple Attribute Decision Making: Methods and Applications*. Springer-Verlag Berlin Heidelberg. [https://doi.org/10.1007/978-3-642-48318-9](https://doi.org/10.1007/978-3-642-48318-9)
2. Isyriyah, L., Maulidi, R., & Fandi, A. Z. S. A. (2024). Implementasi Metode TOPSIS dalam Pemilihan Lokasi Usaha Strategis. *Jurnal Teknologi dan Manajemen Informatika (JTMI)*, 10(2), 176–186.
3. Murdani, & Sayuthi, M. (2024). Sistem Pendukung Keputusan Pemilihan Lokasi Usaha Menggunakan Metode TOPSIS. *Jurnal Ilmu Komputer dan Literasi Digital (JIL)*, 1(1), 18–21.
4. Zunanda, O., et al. (2025). Penerapan Metode TOPSIS pada Sistem Pendukung Keputusan Penentuan Lokasi Usaha. *Jurnal AI dan Sistem Penunjang Keputusan*, 510–514.
