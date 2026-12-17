# EduBridge — Ruang Belajar Web Adaptif & Inklusif

> Platform pembelajaran digital berbahasa Indonesia berstandar **CAST Universal Design for Learning (UDL)** dan **WCAG 2.1 AAA** yang menyesuaikan tampilan baca, kontras visual, navigasi, suara, dan ritme evaluasi dengan kebutuhan setiap pelajar.

Proyek Ujian Akhir Praktikum (UAP / Tugas 16) Mata Kuliah **Pemrograman Web III (Kelas 3A - Manajemen Informatika)** — **Politeknik Negeri Lampung**  
**Dosen Pengampu:** Dwi Handoko, S.Kom., M.T.I.

---

## Tautan Resmi Proyek & HKI

- **Aplikasi Live (Vercel Production):** https://edubridge-jv2isr2b5-razzi-ronaldis-projects.vercel.app
- **Repositori GitHub:** https://github.com/razzironaldi/EduBridge
- **Pencatatan HKI (DJKI Kemenkum RI):** Surat Pencatatan Ciptaan No. **001688671** / Permohonan **EC002026266076** (Program Komputer, berlaku 50 tahun)

---

## Konteks Mata Kuliah & Implementasi SDGs

**EduBridge** (sebelumnya **EduMind**) dikembangkan sebagai proyek akhir mata kuliah **Pemrograman Web III** Program Studi Manajemen Informatika, Politeknik Negeri Lampung, dengan fokus implementasi:
- **SDG Tujuan 4 (Pendidikan Berkualitas — Target 4.5 & 4.a):** Menjamin akses materi pembelajaran teknologi dan literasi digital yang setara bagi pelajar dengan variasi pemrosesan bacaan (disleksia, ADHD, kelelahan fokus) maupun keterbatasan penglihatan ringan hingga sedang (*low vision*).
- **SDG Tujuan 10 (Berkurangnya Kesenjangan — Target 10.2):** Menghapus hambatan biaya dan perangkat melalui arsitektur web ringan berbasis penyimpanan lokal (*local-first*) yang langsung aktif di peramban tanpa wajib registrasi akun.

---

## Fitur Utama

1. **Studio Kalibrasi Kognitif (`/onboarding`):**
   - Simulasi baca interaktif 10 detik dan preset profil instan (*Standar Nyaman*, *Ramah Disleksia & Fokus*, dan *Low Vision / Kontras Maks*).
2. **Ruang Baca Adaptif & Kendali Keyboard Penuh (`/materials/:id`):**
   - **Bionic Reading (45% Fixation):** Penebalan otomatis bagian awal kata untuk memandu lompatan fokus mata.
   - **Penggaris Fokus Baris (*Reading Ruler*):** Menyorot baris aktif dan meredupkan baris di sekitarnya.
   - **4 Tema Visual Inklusif:** *Terang*, *Kertas Lembut* (krem hangat bebas silau), *Gelap Nyaman*, dan *Kontras Tinggi WCAG AAA* (rasio kontras 21:1).
   - **Pintasan Keyboard Tanpa Mouse:** `Alt+B` (Bionic), `Alt+R` (Penggaris Fokus), `Alt+S` (Tandai Selesai), dan `Alt+←/→` (Pindah Subbab).
3. **Glosarium Interaktif 1-Klik & Pembaca Suara Bahasa Indonesia (`id-ID`):**
   - Penjelasan istilah kontekstual tanpa berpindah halaman serta sintesis suara Web Speech API dengan pengaturan kecepatan `0.75x`–`1.5x` dan penyorotan kata aktif.
4. **Pendamping Belajar Kontekstual Aksa AI:**
   - Terhubung ke Google Gemini API melalui Vercel Serverless Proxy (`api/companion/index.js`) dan server Node.js (`server/index.mjs`) dengan rantai fallback model serta pencarian materi lokal otomatis (`src/data/materials.ts`) saat luring.
5. **Kuis Dua Mode & Penjadwalan Ulang Otomatis (*Spaced Repetition*):**
   - **Mode Santai** (tanpa hitung mundur, dilengkapi petunjuk bertahap) dan **Mode Tantangan** (20 detik/soal) dengan interval latihan ulang otomatis (`1–14 hari`).
6. **Portofolio Belajar, Sertifikat & Cadangan Data (`/profile` & `/bookmarks`):**
   - Cetak sertifikat penyelesaian (`EB-UDL`), unduh kompilasi catatan dalam format Markdown (`.md`), serta ekspor/impor cadangan progres dalam format `.json`.

---

## Arsitektur & Teknologi

- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router DOM v7
- **State & Penyimpanan Lokal:** Zustand 5 (`persist` v4 pada `localStorage` dengan key `edubridge-storage` dan ekspor/impor `.json`)
- **Aksesibilitas & Audio:** Web Speech API (`speechSynthesis` `id-ID`), dukungan penuh `prefers-reduced-motion`, dan navigasi keyboard global
- **Server & AI Proxy:** Vercel Serverless (`api/companion/index.js`) dan Node.js HTTP Server (`server/index.mjs`) untuk mengisolasi `GEMINI_API_KEY` dari kode klien

---

## Cara Menjalankan Proyek Secara Lokal

### Prasyarat
- **Node.js** (v20 atau lebih baru) dan **npm**

### 1. Instalasi Dependensi
```bash
npm install
```

### 2. Menjalankan Mode Pengembangan
```bash
npm run dev
```
Aplikasi dapat diakses di `http://localhost:5173`.
*(Opsional)* Apabila ingin mengaktifkan koneksi daring Gemini API pada Aksa AI, salin `.env.example` menjadi `.env.local` dan isi `GEMINI_API_KEY`. Tanpa kunci API, Aksa AI otomatis berjalan menggunakan mesin pencocokan materi lokal (`src/data/materials.ts`).

### 3. Kompilasi & Menjalankan Server Produksi
```bash
npm run build
npm start
```

---

## Struktur Direktori Utama

```text
EduBridge/
├── .github/             # Konfigurasi workflow CI GitHub Actions
├── api/companion/       # Vercel Serverless Function proxy Gemini AI & status
├── public/              # Aset ikon & favicon
├── server/
│   └── index.mjs        # Server produksi lokal & proxy aman Gemini API
├── src/
│   ├── components/      # Ruang Baca, Studio Kalibrasi, Penggaris Fokus, Aksa AI, Kuis
│   ├── data/            # Kurikulum 19 modul (59 subbab), tema inklusif, & konfigurasi mode
│   ├── lib/             # Utilitas kelas CSS (cn.ts)
│   ├── pages/           # 9 halaman rute aplikasi utama
│   ├── App.tsx          # Konfigurasi rute lazy-loading & observer aksesibilitas
│   └── store.ts         # Manajemen state lokal Zustand (persist v4)
├── index.html
├── package.json
├── railway.json
├── vercel.json          # Konfigurasi SPA rewrite (negative lookahead /api & /assets)
└── vite.config.ts
```

---

## Tim Pengembang & Pencipta Karya (Kelas 3A - MI)

1. **Putri Aulia Rahmatilah** (`25781018`) — *UI/UX Aksesibilitas & Konten Kurikulum UDL*
2. **Rafi Aditya Hakim** (`25781019`) — *Frontend Engineering & Fitur Kuis/Audio*
3. **Razzi Ronaldi** (`25781020`) — *Arsitektur Sistem, Backend API & Deployment*
4. **Riski Winata** (`25781021`) — *Quality Assurance, WCAG Audit & Dokumentasi*
