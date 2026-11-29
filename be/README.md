# NucleoMonitor API — Week 12

API NestJS + Prisma untuk dashboard NucleoMonitor. Registrasi dan login menerbitkan JWT HS256 selama satu jam; endpoint laporan membutuhkan Bearer token.

## Setup

1. Buat database PostgreSQL `nucleomonitor`.
2. Dari root project jalankan `npm install`.
3. Salin `be/.env.example` menjadi `be/.env`, atur `DATABASE_URL`, dan buat `JWT_SECRET` acak minimal 32 karakter.
4. Dari folder `be`, jalankan `npm run db:generate`, `npm run db:migrate`, `npm run db:seed`, lalu `npm run dev`.
5. Dari root project di terminal lain jalankan `npm run dev:fe`.

Base URL: `http://localhost:3000/api`.

## Endpoint

| Method | Path | Akses | Keterangan |
| --- | --- | --- | --- |
| POST | `/auth/register` | Publik | `name`, `email`, `password` (min. 8 karakter); membuat akun |
| POST | `/auth/login` | Publik | `email`, `password`; mengembalikan access token |
| GET | `/auth/me` | JWT | Profil akun aktif |
| GET | `/facilities` | Publik | Referensi fasilitas |
| GET | `/monitoring` | Publik | Referensi pemantauan, dapat difilter `?type=Udara` |
| GET | `/community-notes` | Publik | Catatan komunitas |
| GET/POST | `/reports` | JWT | Daftar atau buat laporan |
| GET/PUT/DELETE | `/reports/:id` | JWT | Baca, ubah, atau hapus laporan |

Kirim token sebagai `Authorization: Bearer <accessToken>`. Registrasi/login dibatasi 20 request per menit per IP. Body JSON divalidasi, field tambahan ditolak, CORS dibatasi ke `FRONTEND_ORIGIN`, serta respons memuat header keamanan dasar.
