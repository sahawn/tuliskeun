# Tuliskeun

Tuliskeun adalah ruang kerja akademik gratis dan ringan untuk membaca, meneliti, dan menulis. Proyek ini dimulai dengan React, TypeScript, Vite, TipTap, dan Firebase.

## Kebutuhan
- Node.js 20 atau lebih baru
- npm
- Akun Firebase untuk mengaktifkan login dan database

## Menjalankan lokal
```bash
npm install
cp .env.example .env.local
npm run dev
```
Buka alamat lokal yang ditampilkan Vite.

## Mengaktifkan Google Login
1. Buat project di Firebase Console.
2. Tambahkan aplikasi Web.
3. Salin konfigurasi Firebase ke `.env.local`.
4. Di Authentication > Sign-in method, aktifkan Google.
5. Tambahkan domain pengembangan dan domain hosting ke Authorized domains.

Nama variabel yang dibutuhkan tersedia di `.env.example`.

## Status fondasi v0.1
- [x] React + TypeScript + Vite
- [x] Indigo responsive shell
- [x] Dashboard awal
- [x] TipTap rich-text editor
- [x] Firebase client initialization
- [x] Google sign-in handler (menunggu konfigurasi Firebase)
- [ ] Penyimpanan dokumen Firestore
- [ ] PDF reader dan split view
- [ ] Reference manager dan citation engine
- [ ] Export DOCX/PDF

## Catatan
Saat ini editor adalah preview interaktif lokal. Dokumen belum tersimpan ke cloud. Jangan masukkan data pribadi atau dokumen penting sebelum penyimpanan dan aturan keamanan Firebase selesai dikonfigurasi.
