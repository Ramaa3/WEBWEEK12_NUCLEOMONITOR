# NucleoMonitor — Week 12

Project NucleoMonitor melanjutkan aplikasi Week 10 dengan autentikasi JWT dan pengamanan dasar API. Akun dapat mendaftar dan masuk; endpoint laporan memerlukan token Bearer.

## Menjalankan aplikasi

1. Pasang Node.js dan PostgreSQL, lalu buat database `nucleomonitor`.
2. Jalankan `npm install` dari folder project.
3. Salin `be/.env.example` menjadi `be/.env`. Sesuaikan `DATABASE_URL` dan isi `JWT_SECRET` dengan nilai acak rahasia minimal 32 karakter.
4. Dari folder `be`, jalankan `npm run db:generate`, `npm run db:migrate`, `npm run db:seed`, lalu `npm run dev`.
5. Di terminal lain, dari folder project jalankan `npm run dev:fe`.
6. Buka `http://localhost:5173`, pilih **Daftar sekarang** untuk membuat akun, lalu masuk.

Frontend tersedia di port 5173 dan API di port 3000. Endpoint API dan contoh pemanggilan tersedia di [panduan backend](be/README.md).

## Fitur keamanan

- Password disimpan sebagai hash PBKDF2 dengan salt acak, bukan teks asli.
- JWT HS256 berlaku satu jam dan dikirim melalui header `Authorization: Bearer ...`.
- Endpoint laporan dilindungi guard JWT; `GET /api/auth/me` menampilkan profil token aktif.
- Validasi request menolak field yang tidak dikenal. CORS dibatasi ke origin frontend.
- Endpoint autentikasi dibatasi 20 request per menit per alamat IP dan API menambahkan header keamanan dasar.
- Token frontend disimpan di `sessionStorage` dan dibersihkan saat keluar.

`GET /api/catalog/*` tetap publik untuk data referensi. Gunakan HTTPS dan secret JWT unik di deployment.
