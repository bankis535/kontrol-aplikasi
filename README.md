# Kontrol Operasional HP & Masa Aktif Kartu

Aplikasi web mandiri berbasis `localStorage` dan PWA untuk memantau hitung mundur operasional **6 HP** (`Kucing`, `Bebek`, `Kelinci`, `Wedos`, `Sapi`, `Kebo`) serta masa aktif **7 nomor kartu SIM** (`4 Telkomsel` & `3 XL`) dengan pencatatan isi pulsa **Rp 5.000**.

## Isi File
- `index.html` — Aplikasi utama hitung mundur 6 HP, pemantauan 7 kartu SIM, pengaturan durasi, ekspor/impor JSON, dan registrasi Service Worker.
- `logo.svg` — Logo aplikasi.
- `manifest.json` — Konfigurasi PWA agar bisa di-install ke layar utama HP.
- `sw.js` — Service worker untuk caching aset aplikasi.

## Cara Menggunakan & Install di HP
1. Unggah semua file ke repositori GitHub.
2. Aktifkan **GitHub Pages** pada menu **Settings > Pages**.
3. Buka tautan GitHub Pages di browser HP lalu pilih **Install app** / **Tambahkan ke layar utama**.
