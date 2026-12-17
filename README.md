<div align="center">

# 👁️ Hands-Free Quiz Control: Eye Gaze & Head Pose Tracking
### *Multimodal Accessibility System for Multiple-Choice Online Quizzes (A–E) using MediaPipe & Tampermonkey*

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Tasks%20API%20(478%20Landmarks)-0097A7?style=for-the-badge&logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![OpenCV](https://img.shields.io/badge/OpenCV-Real--Time%20CV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org/)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Userscript%20UI-00485B?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://www.tampermonkey.net/)

[![Accuracy](https://img.shields.io/badge/Quizizz%20%26%20Moodle%20Accuracy-100%25-success?style=flat-square)]( #-hasil-pengujian--evaluasi)
[![Google Forms](https://img.shields.io/badge/Google%20Forms%20Accuracy-95.6%25-brightgreen?style=flat-square)]( #-hasil-pengujian--evaluasi)
[![SUS Score](https://img.shields.io/badge/SUS%20Usability%20Score-71.5%20(Good)-blue?style=flat-square)]( #-evaluasi-usability-12-partisipan)
[![Course](https://img.shields.io/badge/Computer%20Vision-2026%20%7C%20Kelompok%2011-orange?style=flat-square)](#tim-pengembang)

[**Overview**](#-latar-belakang--solusi) •
[**Arsitektur**](#-arsitektur-sistem-hybrid) •
[**Cara Kerja**](#-bedah-algoritma) •
[**Hasil Uji**](#-hasil-pengujian--evaluasi) •
[**Instalasi**](#-quick-start) •
[**Tim**](#-tim-pengembang)

</div>

---

## 🎯 Latar Belakang & Solusi

Platform kuis daring seperti **Moodle**, **Google Forms**, dan **Quizizz / Wayground** masih bergantung penuh pada *mouse* dan *keyboard*, yang menjadi hambatan aksesibilitas nyata bagi penyandang disabilitas motorik.

Namun, menggunakan *eye gaze tracking* murni sebagai pengganti kursor memiliki 3 masalah klasik:
1. **Micro-saccades** → kursor bergetar (*jitter*) saat mata berusaha fokus.
2. **Eyelid Occlusion (Sumbu-Y)** → kelopak mata menutupi pupil saat melirik ke bawah layar, membuat estimasi vertikal tidak stabil.
3. **Midas Touch Problem** → kursor tidak sengaja mengklik opsi jawaban saat pengguna hanya sedang membaca soal.

### 💡 Pendekatan Kami: *Hybrid Multimodal Control*
Proyek ini menggabungkan **Python Computer Vision Backend** dan **Tampermonkey Browser Script** dengan tiga inovasi utama:
- **Eliminasi Sumbu-Y & Fixed Floating Bar (`86%` Tinggi Layar):** Tampermonkey menata ulang opsi jawaban `A–E` menjadi bar horizontal tetap di `20 px` dari bawah layar (`86%` tinggi layar), sehingga *eye tracking* cukup bekerja di **sumbu-X** saja.
- **Lock-on-Blink-Start (Anti-Midas Touch):** Kursor membeku pada zona pilihan tepat saat kelopak mata mulai menutup, dan membedakan kedipan refleks (`0.2–0.4s`), klik jawaban (`1.0–2.5s`), serta submit kuis (`3.2–5.0s`).
- **Head Pose Control (`Roll` & `Pitch`):** Gerakan kepala digunakan untuk navigasi diskret dan pengguliran halaman agar mata tidak cepat lelah.

---

## ✨ Fitur Utama

- **Real-Time 478 3D Face Landmarks + Iris Tracking** menggunakan model *pre-trained* `face_landmarker.task` (tanpa perlu *training* ulang atau dataset eksternal).
- **3-Point Personal Calibration (`A`, `C`, `E`)** dengan *Piecewise Linear Normalization* untuk menyesuaikan jarak interpupil dan posisi kamera tiap individu secara instan (~19.3 detik).
- **Multi-Platform Quiz Support:** Teruji pada **Quizizz / Wayground**, **Google Forms**, dan **Moodle**.
- **Viewport-Aware Floating Bar:** Menggunakan `IntersectionObserver` di sisi browser agar bar opsi jawaban hanya muncul untuk soal yang sedang aktif di layar.
- **Live Debug HUD & Hotkey Recalibration:** Jendela OpenCV *topmost* yang menampilkan zona terkunci, sudut *roll*, *offset* iris, nilai *EAR*, serta tombol kalibrasi ulang langsung (`a`, `c`, `e`).

---

## 🏗️ Arsitektur Sistem Hybrid

Sistem membagi tugas antara pemrosesan visi komputer di Python dan manipulasi tata letak DOM di peramban:

```mermaid
flowchart LR
    A[Webcam Feed] -->|OpenCV BGR→RGB| B[MediaPipe Face Landmarker<br/>478 Landmarks + Iris 468 & 473]
    B --> C{Mutual Exclusivity<br/>Head Pose Gate}
    
    C -->|1. Roll Tilt ±θ| D[Navigasi Halaman<br/>F8 Prev / F9 Next]
    C -->|2. Pitch >0.60 / <0.33| E[Smooth Scroll<br/>Down / Up]
    C -->|3. Head Straight| F[Piecewise Normalization<br/>Sumbu-X → Zona A-E]
    
    F --> G[Lock Cursor at Y = 86%<br/>X = 10%, 30%, 50%, 70%, 90%]
    B --> H[EAR Blink State Machine<br/>EAR < 0.18]
    
    H -->|1.0 - 2.5s| I[Click Opsi Terkunci]
    H -->|3.2 - 5.0s| J[Trigger F10 Submit]
    
    D & I & J -->|PyAutoGUI| K[Browser + Tampermonkey<br/>Fixed Floating Bar 86% & IntersectionObserver]
```

---

## 🔬 Bedah Algoritma

### 1. Pemetaan Zona Horizontal (*Piecewise Normalization*)
Alih-alih memetakan 2D penuh yang rentan *noise* kelopak mata, sistem menghitung selisih posisi pusat iris kanan (`468`) dan kiri (`473`) terhadap titik tengah sudut mata (`33, 133, 362, 263`), lalu menormalisasikannya ke rentang `0.0 – 1.0` dalam dua segmen linear (`A–C` dan `C–E`):

| Zona Jawaban | Rentang Normalisasi (`norm_offset`) | Koordinat Layar (`X`, `Y`) |
| :---: | :---: | :---: |
| **A** | `0.00 < norm ≤ 0.20` | `(10% W, 86% H)` |
| **B** | `0.20 < norm ≤ 0.42` | `(30% W, 86% H)` |
| **C** | `0.42 < norm ≤ 0.56` | `(50% W, 86% H)` |
| **D** | `0.56 < norm ≤ 0.78` | `(70% W, 86% H)` |
| **E** | `0.78 < norm ≤ 1.00` | `(90% W, 86% H)` |

### 2. Deteksi Kedipan Berbasis *Eye Aspect Ratio* (EAR)
Nilai EAR dihitung dari rasio jarak vertikal dan horizontal kelopak mata (ambang batas `EAR < 0.18`) dengan skema **Lock-on-Blink-Start**:
- **`< 1.0 detik` (Kedipan Refleks):** Diabaikan otomatis (mencegah *false activation*).
- **`1.0 – 2.5 detik`:** Eksekusi klik pada opsi jawaban yang terkunci sebelum mata menutup.
- **`3.2 – 5.0 detik`:** Mengirim sinyal `F10` untuk alur konfirmasi pengumpulan kuis bertahap.

### 3. Kendali Gestur Kepala (*Prioritas Bertingkat*)
Untuk mencegah konflik gestur, sistem menerapkan hierarki `Roll > Pitch > Gaze`:
- **Roll (Miring Kiri / Kanan):** Berpindah ke soal sebelumnya (`F8`) atau berikutnya (`F9`) dengan *cooldown* `1.2 detik`.
- **Pitch (Menunduk `> 0.60` / Menengadah `< 0.33`):** Menggulir halaman soal panjang secara halus dan kontinu.

---

## 📊 Hasil Pengujian & Evaluasi

### 1. Akurasi Klasifikasi Platform (250 Percobaan / Platform)
Pengujian dilakukan pada peramban Microsoft Edge dengan 50 sampel per opsi (`A–E`):

| Platform Kuis | Akurasi | Macro Precision | Macro Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Quizizz / Wayground** | **100.00%** | 1.00 | 1.00 | 1.00 |
| **Moodle** | **100.00%** | 1.00 | 1.00 | 1.00 |
| **Google Forms** | **95.60%** | 95.68% | 95.60% | 95.61% |

### 2. Evaluasi Usability (12 Partisipan)
Pengujian *task-based* melibatkan 12 partisipan (usia 19–22 tahun, pengguna berkacamata & tanpa kacamata):
- **Task Success Rate:** `86.7%` (`90–95%` tanpa kacamata | `80–85%` berkacamata)
- **Rata-rata Waktu Seleksi:** `2.50 detik / soal` | **Waktu Kalibrasi:** `19.3 detik`
- **System Usability Scale (SUS):** **`71.5 ± 5.3`** *(Kategori **"Good"**, melampaui standar kelayakan industri `68.0`)*
- **Beban Kerja (Skala Likert 1–5):**
  - Kemudahan Gestur Kepala: `3.8 / 5.0` (Kelelahan leher sangat rendah: `1.8 / 5.0`)
  - Kemudahan Eye Gaze: `3.4 / 5.0` (Kelelahan mata sedang: `2.6 / 5.0`)

### 3. Pengujian Ketahanan (*Robustness*)
- **Kondisi Optimal** (`300–500 lux`, jarak `60 cm`, kepala tegak): Akurasi **`92.0%–94.0%`** (`2.1–2.2s`).
- **Cahaya Rendah** (`< 100 lux`): `76.0%` (`3.4s`) akibat *sensor noise*.
- **Jarak Ekstrem** (`> 80 cm`): `74.0%` akibat penurunan kerapatan piksel area iris.

---

## 🚀 Quick Start

### 1. Prasyarat & Instalasi Backend (Python)
Pastikan Python 3.9+ dan webcam terpasang, lalu instal dependensi berikut:

```bash
pip install opencv-python numpy pyautogui mediapipe keyboard
```

Jalankan skrip utama Python (*model `face_landmarker.task` akan otomatis terunduh pada eksekusi pertama*):

```bash
python main.py
```

### 2. Instalasi Frontend (Tampermonkey)
1. Pasang ekstensi **[Tampermonkey](https://www.tampermonkey.net/)** pada peramban Anda (Chrome / Edge / Firefox).
2. Buat *userscript* baru dan salin kode dari skrip Tampermonkey pada repositori ini.
3. Buka halaman kuis **Moodle**, **Google Forms**, atau **Quizizz** dan pastikan *Fixed Floating Bar* muncul di bagian bawah layar.

### 3. Kontrol & Kalibrasi Singkat
- **Kalibrasi Manual Live:** Tatap titik opsi **A**, **C**, atau **E** di layar, lalu tekan tombol keyboard `a`, `c`, atau `e` pada jendela debug OpenCV.
- **Keluar Program:** Tekan `q` pada jendela OpenCV atau tekan **`Ctrl + Shift + Q`** kapan saja (darurat).

---

## ⚠️ Keterbatasan & Pengembangan Lanjutan

- Sensitif terhadap pencahayaan redup (`< 100 lux`), pantulan lensa kacamata, dan pergeseran jarak wajah dari posisi kalibrasi awal.
- **Rencana Pengembangan:** Penambahan *Kalman Filter* untuk meredam *jitter* pada kondisi redup serta kalibrasi dinamis berbasis jarak *inter-ocular*.

---

## 👥 Tim Pengembang

Proyek Mata Kuliah **Computer Vision (2026)** — **Kelompok 11**

| Nama | NIM | Peran |
| :--- | :---: | :--- |
| **M. Raihan A. A.** | `245150301111002` | Code & Report (Collaborative) |
| **Made Nugraha P.** | `245150307111012` | Code & Report (Collaborative) |

---

<div align="center">
  <sub>Dibangun dengan ❤️ untuk aksesibilitas digital yang lebih inklusif.</sub>
</div>
