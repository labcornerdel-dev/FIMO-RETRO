# FIMO Retro – Kamera Film Analog

Aplikasi kamera film analog (HTML) yang dibungkus dengan Capacitor menjadi APK Android.
Semua aset (Tailwind CSS & font) sudah di-bundle, jadi aplikasi berjalan **offline**.

## Cara membuat APK

1. Buat repository baru di GitHub.
2. Upload **seluruh isi** folder ini (termasuk folder `.github`) ke repository, branch `main`.
3. Buka tab **Actions** → tunggu workflow **Build APK** selesai (± 5–8 menit).
   Bisa juga dijalankan manual lewat *Run workflow*.
4. Buka run yang berhasil → bagian **Artifacts** → unduh **FIMO-Retro-APK** (zip berisi `app-debug.apk`).
5. Ekstrak, kirim `app-debug.apk` ke HP, lalu instal (izinkan "Install dari sumber tidak dikenal").

## Struktur

- `www/` – aplikasi web (index.html, tailwind.css, fonts)
- `capacitor.config.json` – konfigurasi app (id `com.fimo.retro`)
- `.github/workflows/build-apk.yml` – build APK otomatis

## Catatan

- Izin kamera diminta saat aplikasi pertama dibuka.
- Tombol unduh foto di APK membuka menu Bagikan/Simpan Android.
- Untuk mengubah nama/ID aplikasi, edit `capacitor.config.json`.
