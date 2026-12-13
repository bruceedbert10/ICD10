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

3. MENGAKTIFKAN CLAUDE (hanya saat online)
   Cara A — "Analisis dengan Claude" (hasil tampil di aplikasi, dicek ke basis data):
     - Buat API key di https://console.anthropic.com (berbayar per pemakaian,
       terpisah dari langganan Claude Pro/Max).
     - Di aplikasi: Pengaturan Claude -> tempel API key -> Tes koneksi -> Simpan.
     - API key disimpan di browser perangkat itu saja. Ulangi di tiap perangkat.
   Cara B — "Tanya di Claude.ai" (tanpa API key):
     - Membuka Claude.ai dengan pertanyaan sudah terisi, memakai langganan Claude.
     - Bila kolomnya kosong, tempel (paste): pertanyaannya sudah tersalin.
   Saat offline, kedua tombol nonaktif; pencarian kode tetap jalan.

4. PRIVASI
   Isi kotak keluhan dikirim ke Anthropic saat memakai Claude. Jangan tulis nama,
   nomor rekam medis, atau identitas pasien. API key TIDAK ditulis di kode, jadi
   repo publik tetap aman. Jangan simpan API key di perangkat bersama.

5. MEMPERBARUI
   Ganti index.html di repo, lalu naikkan versi di baris kedua sw.js
   ('icd10-v2' -> 'icd10-v3'). Buka aplikasi 1-2 kali saat online.

6. BERKAS "ICD10 offline.html"
   Bisa dibuka langsung tanpa hosting (Android: Chrome; iPhone: Safari).
   Analisis Claude cara A juga berjalan di sini bila online dan API key diisi.

Kode mengacu ICD-10 WHO edisi 2010 (INA-CBG/BPJS). Pastikan kode final di
https://icd.who.int/browse10/2010/en sebelum dipakai untuk klaim.
