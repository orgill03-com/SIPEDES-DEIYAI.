# SIPEDES DEIYAI

Sistem Informasi Pendataan Desa Kabupaten Deiyai (frontend demonstrasi: HTML, CSS, JavaScript murni).

## Menjalankan
Ekstrak ZIP, lalu buka `index.html` di browser. Tidak perlu instalasi.

| Peran | Username | Kata sandi |
|---|---|---|
| Admin Kabupaten | admin | admin123 |
| Admin Distrik (Tigi) | distrik | distrik123 |
| Petugas Kampung (Amago) | petugas | petugas123 |

Ganti kata sandi ini lewat menu Manajemen Admin/Petugas.

## Struktur
- `index.html` login, `dashboard.html` aplikasi
- `css/` gaya; `js/` data, penyimpanan, utilitas, grafik, router
- `components/` sidebar dan header; `pages/` satu modul per kelompok menu
- `assets/` logo sementara

## Status data
- Daftar 5 distrik dan 67 kampung: Wikipedia bahasa Indonesia dan situs kode pos. **Belum diverifikasi** ke Kemendagri/BPS/Pemkab.
- Data warga, bantuan, kesehatan, dan infrastruktur masih kosong. NIK/KK wajib diawali `00` sampai backend aman tersedia.
- Logo resmi belum disertakan: unggah lewat Pengaturan Website.
- Peta batas kosong sampai GeoJSON resmi (koordinat lon/lat) diunggah.
- PDF dibuat lewat dialog cetak browser (pilih "Simpan sebagai PDF").

## Belum siap produksi
localStorage hanya untuk demonstrasi lokal: data tersimpan per browser, kata sandi tidak terenkripsi,
dan pembatasan hak akses dapat ditembus lewat alat pengembang. Jangan memasukkan data pribadi nyata.
Pemakaian oleh banyak admin dan petugas membutuhkan:
1. Backend (API) yang memeriksa hak akses di server.
2. Database pusat dengan cadangan.
3. Autentikasi aman (hash kata sandi, sesi, pembatasan percobaan login).
4. Hosting dengan HTTPS, penyimpanan file untuk foto, dan log aktivitas.
5. Kepatuhan pada UU Pelindungan Data Pribadi (UU 27/2022).
