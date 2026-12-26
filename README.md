# Installer Aplikasi RT 01 Rejodani — GitHub Pages

Halaman installer web untuk aplikasi RT 01 Rejodani. Warga membuka alamat
halamannya, ketuk tombol unduh, pasang APK-nya. Update berikutnya cukup ganti
file APK di folder `apk/`, alamat halaman tidak berubah.

## Isi paket

```
index.html                      halaman installer (bahasa Indonesia)
assets/wallpaper-rejodani.jpg   latar tugu 81 Rt.01 Rw.18 Rejodani
apk/RT01-terbaru.apk            file APK terbaru yang diunduh warga
.nojekyll                       penanda GitHub Pages sajikan apa adanya
README.md                       file ini
```

APK yang terpasang sekarang: **2.0-vm26des-fix11** (26 Desember 2026, ±24 MB).

## Langkah Bang Angga — sekali saja

Syarat GitHub Pages gratis: repo harus **publik**. Artinya siapa pun yang tahu
alamatnya bisa mengunduh APK. Itu aman selama di repo **tidak ada** keystore,
password, atau data anggota — paket ini tidak berisi itu semua. Masuk aplikasi
tetap memakai kode login dari pengurus.

1. Buka github.com, login akun **anggasugiyono-dot**.
2. Ketuk **New repository**. Nama repo: `rt01-rejodani`. Pilih **Public**.
   Jangan centang "Add a README file". Ketuk **Create repository**.
3. Di halaman repo kosong, ketuk **uploading an existing file**.
4. Seret **isi** folder paket ini (file `index.html`, folder `assets`,
   folder `apk`, file `.nojekyll`, file `README.md`) ke kotak upload.
   Jangan seret folder luarnya — `index.html` harus berada di akar repo.
   Tunggu upload selesai (APK ±24 MB, agak lama di Wi-Fi).
5. Ketuk **Commit changes**.
6. Buka tab **Settings** repo → menu kiri **Pages**.
7. Di **Build and deployment → Source** pilih **Deploy from a branch**.
   Branch: **main**, folder: **/ (root)**. Ketuk **Save**.
8. Tunggu 1–2 menit, refresh halaman Pages. Alamat installer muncul:
   **https://anggasugiyono-dot.github.io/rt01-rejodani/**
9. Buka alamat itu di HP, tes tombol unduh dan pasang menimpa.
   **Jangan uninstall** aplikasi lama saat tes.

Alamat itu yang dibagikan ke warga (grup WA RT, pengumuman aplikasi).

## Cara update APK berikutnya

1. Ganti file `apk/RT01-terbaru.apk` dengan APK baru.
   Namanya tetap sama persis: `RT01-terbaru.apk`.
2. Edit `index.html`: ganti nama versi dan tanggal rilis di kotak "Versi terbaru".
3. Upload/commit kedua file itu ke repo (lewat web: buka file → ikon pensil
   untuk index.html; untuk APK: **Add file → Upload files**, timpa yang lama).
4. Tunggu 1–2 menit, halaman installer sudah menyajikan versi baru.
   Alamat halaman tidak berubah, warga tidak perlu alamat baru.

## Aturan aman

- **Jangan pernah** upload keystore (`.jks`), password, file konfigurasi
  server, atau data anggota ke repo publik ini.
- Repo ini hanya untuk halaman installer + APK. Source code aplikasi
  tempatnya repo lain (privat).
- APK di sini harus selalu yang bertanda tangan keystore RT yang sama,
  supaya warga bisa pasang menimpa tanpa uninstall.
