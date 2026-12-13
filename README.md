<p align="center">
  <img src="docs/assets/velora-logo.jpg" alt="Velora ID" width="180" />
</p>

# Velora TaskFlow

Manajemen tugas dan tim dengan daftar tugas, papan Kanban, penjadwalan, pengingat, serta laporan beban kerja.

## Preview aplikasi dan stack

Tampilan `/login` diambil dari aplikasi lokal pada 13 Desember 2026, tanpa login atau data operasional. Integrasi eksternal dan alur setelah login belum diuji pada preview ini.

![Preview Velora TaskFlow](docs/assets/ui-preview.png)

### Stack diagram

![Stack Velora TaskFlow](docs/assets/stack-diagram.png)

Diagram menunjukkan dependensi yang dideklarasikan di `package.json`. Garis putus-putus menunjukkan hubungan dependensi, bukan bukti panggilan runtime atau deployment.

| Komponen | Versi/rentang pada manifest |
|---|---|
| Svelte | `^5.57.3` |
| SvelteKit | `^3.1.1` |
| Drizzle ORM | `^0.45.4` |
| Tailwind CSS | `^4.3.3` |
| Vite | `^8.3.5` |

Lihat [hasil verifikasi preview](docs/VERIFICATION.md) dan [sumber aset diagram](docs/ASSET-SOURCES.md). Folder paket ini bernama `Velora-TaskFlow`; nama remote GitHub pada panduan clone mengikuti repositori asal.

## Fitur

- Peran Owner dan User, registrasi, login, dan pengelolaan sesi.
- Tugas dengan status TODO, IN_PROGRESS, DONE, prioritas, penanggung jawab, waktu mulai, dan tenggat.
- Tampilan tabel dan Kanban, filter, pencarian, serta ekspor CSV.
- Dashboard, pengingat, laporan, pengelolaan pengguna, dan pengaturan profil.

## System requirements

Node.js dan npm yang kompatibel dengan dependensi terkunci. Lingkungan preview dokumentasi menggunakan Node.js 26.15.0. Siapkan database PostgreSQL/Neon terpisah untuk migrasi dan pengujian fitur yang memakai data.

## Instalasi dan environment

```bash
npm ci
cp .env.example .env
```

Isi `DATABASE_URL`, `SESSION_COOKIE_NAME`, dan `SESSION_TTL_DAYS` sesuai `.env.example`. Simpan kredensial hanya pada environment lokal atau secret hosting.

## Database setup

Tinjau konfigurasi dan migrasi di `drizzle/`, lalu jalankan pada database pengujian kosong:

```bash
npm run db:migrate
```

`npm run db:seed` mengisi data awal. Tinjau data dan akun yang dibuat sebelum menjalankannya. `npm run db:reset` menjalankan migrasi dan seeder; gunakan hanya pada database uji yang boleh diubah.

## Menjalankan aplikasi

```bash
npm run dev
```

Alamat lokal bawaan tersedia pada output Vite. Skrip development membaca `.env`.

## Testing dan build

```bash
npm run check
npm run build
```

Skrip `test` tidak tercantum di manifest. Pemeriksaan dokumentasi sesi ini mencakup halaman login; login berhasil, akses Owner/User, migrasi, dan transaksi tugas belum diuji ulang. Lihat [verifikasi preview](docs/VERIFICATION.md).

## Deployment

Adapter Cloudflare diaktifkan dalam `vite.config.ts`; konfigurasi target tersedia pada `wrangler.jsonc`. Manifest juga memuat adapter Node.js, tetapi keberadaan dependency tersebut tidak berarti kedua target aktif bersamaan. Jalankan `npm run build`, atur secrets di hosting, lalu uji registrasi, sesi, serta hak akses pada staging sebelum deployment. Jangan menerbitkan `.env` atau memasukkan kredensial ke konfigurasi yang dilacak Git.

## Troubleshooting

- Jika proses development gagal membaca `.env`, salin `.env.example` dan isi variabel yang dibutuhkan.
- Jika koneksi database gagal, periksa `DATABASE_URL`, konfigurasi TLS, dan ketersediaan database uji.
- Jika halaman login tampil tetapi fitur tugas gagal, periksa migrasi dan sesi. Preview login tidak menguji kueri tugas.
- Jika `npm run check` gagal, periksa diagnostik yang muncul sebelum deployment.

## Lisensi dan dukungan

Ketentuan komersial pada [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) masih berstatus `PENDING OWNER APPROVAL`. Pertahankan atribusi pada [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Velora ID, Your Digital Solution Partner, Bandung, Indonesia.

- Website: https://ve-lora.my.id
- GitHub: https://github.com/velora-1d
- WhatsApp: 085117776596
- Email: velora648@gmail.com
