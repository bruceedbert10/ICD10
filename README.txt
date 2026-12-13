PENCARI KODE ICD-10 — OFFLINE + ANALISIS CLAUDE SAAT ONLINE
===========================================================

ISI FOLDER (semua sejajar, tanpa subfolder)
index.html, sw.js, manifest.webmanifest, icon-192.png, icon-512.png,
icon-maskable-512.png, apple-touch-icon.png

1. UNGGAH KE GITHUB PAGES
   a. Buat repo publik baru, misalnya "icd10", di akun bruceedbert10.
   b. Add file -> Upload files -> pilih SEMUA berkas sekaligus -> Commit.
   c. Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
   d. Buka https://bruceedbert10.github.io/icd10/ (tunggu 1-2 menit).

2. PASANG SEBAGAI APLIKASI
   - Android (Chrome)   : tombol "Pasang aplikasi", atau menu ⋮ -> Instal aplikasi
   - iPhone/iPad (Safari): Bagikan -> Tambah ke Layar Utama
   - Windows (Edge)     : ⋯ -> Aplikasi -> Instal situs ini sebagai aplikasi
   - Windows (Chrome)   : ikon pasang di bilah alamat

3. ANALISIS CLAUDE (hanya saat online, tanpa API key)
   - Tekan "Analisis dengan Claude". Pertanyaan berisi keluhan pasien dikirim ke
     aplikasi Claude bila terpasang di perangkat; bila tidak, terbuka di claude.ai.
     Masuk dengan akun Claude Anda sekali saja.
   - Bila kolom pesan kosong, tempel (paste): pertanyaannya sudah tersalin otomatis.
   - Ingin hasil yang langsung dicek ke basis data kode? Pakai tautan
     "Buka versi Claude dari alat ini" (keluhan otomatis disalin, tinggal tempel).
   Saat offline, tombol Claude nonaktif; pencarian kode tetap jalan.

4. PRIVASI
   Saat memakai Claude, isi kotak keluhan terkirim ke Claude. Jangan tulis nama,
   nomor rekam medis, atau identitas pasien.

5. MEMPERBARUI
   Ganti index.html di repo, lalu naikkan versi di baris kedua sw.js
   ('icd10-v4' -> 'icd10-v5'). Buka aplikasi 1-2 kali saat online.

6. BERKAS "ICD10 offline.html"
   Bisa dibuka langsung tanpa hosting (Android: Chrome; iPhone: Safari).
   Tombol Analisis dengan Claude juga berjalan di sini saat online.

Kode mengacu ICD-10 WHO edisi 2010 (INA-CBG/BPJS). Pastikan kode final di
https://icd.who.int/browse10/2010/en sebelum dipakai untuk klaim.
