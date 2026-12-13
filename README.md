# API Relasi Perpustakaan + Swagger

Project Express.js dan Sequelize dengan relasi Penulis, Komik, Genre serta autentikasi JWT.

## Menjalankan di lokal

1. Ekstrak ZIP dan buka folder `API_relasi` di VS Code.
2. Jalankan `npm ci` (atau `npm install`).
3. Salin `.env.example` menjadi `.env`, lalu isi konfigurasi PostgreSQL dan JWT sendiri. Pastikan database sudah dibuat.
   Jika memperbarui project lama, gunakan `.env` milik Anda yang sudah ada.
4. Jalankan `npm start` (atau `node index.js`).
5. Buka http://localhost:3000/api-docs. JSON OpenAPI tersedia di http://localhost:3000/openapi.json.

## Pengujian melalui Swagger UI

1. Buka `POST /register`, klik **Try it out**, isi nama, email, password, kemudian **Execute**.
2. Buka `POST /login`, isi email/password yang sama, lalu salin nilai `token` dari response.
3. Klik **Authorize**, masukkan token saja (tanpa awalan `Bearer `), klik **Authorize**, lalu **Close**.
4. Tambahkan genre melalui `POST /genre`, catat ID hasilnya.
5. Tambahkan komik melalui `POST /komik`. Isi `penulis_id` dengan ID penulis yang sudah terdaftar dan `genre_ids` dengan ID genre yang sudah ada. Contoh:

```json
{
  "judul": "Petualangan Nusantara",
  "sinopsis": "Perjalanan ke dunia fantasi.",
  "tahun_terbit": 2026,
  "penulis_id": 1,
  "genre_ids": [1, 2]
}
```

Ganti ID sesuai data database. Uji GET, PUT, dan DELETE sesuai kebutuhan. Untuk menghapus genre yang masih dipakai, lepaskan relasinya terlebih dahulu.

## Deployment Vercel

Gunakan project Vercel yang sudah ada, commit/push perubahan ke GitHub, lalu redeploy. Pastikan konfigurasi `POSTGRES_URL`, `JWT_SECRET`, `JWT_EXPIRES`, dan environment production sesuai project lama. Express app tetap diekspor melalui `module.exports = app`. Akses `https://DOMAIN-VERCEL-ANDA/api-docs` dan `/openapi.json`. Server relatif `/api` membuat Swagger mengikuti domain yang sedang dibuka. Aset Swagger UI versi 5.36.0 dimuat dari jsDelivr, sehingga browser membutuhkan akses internet/CDN. Tidak ada dependensi npm tambahan untuk Swagger.

## Requirement

- `docs/openapi.json`: OpenAPI 3.0.3, 10 operasi yang sesuai router, schema, request, response, parameter ID, status code, JWT bearer security.
- `docs/swagger.js`: menyajikan Swagger UI dan JSON OpenAPI sebagai route Express.
- `index.js`: memasang dokumentasi sebelum middleware database; menambahkan listener lokal dengan tetap mengekspor app untuk Vercel.
- `controller/komikController.js`: membatasi atribut penulis pada respons create dan update menjadi id, nama, email agar hash password tidak terekspos (sesuai getAll).
- `.env.example`: contoh konfigurasi tanpa credential asli.
- `tests/swagger.test.js`: smoke test menggunakan database initializer mock. Jalankan `npm test`.
- `package.json`: mengarahkan script test ke smoke test.

Endpoint, skema tabel, middleware autentikasi, dan business logic selain pembatasan atribut respons tetap sama. Dokumentasi tidak menambahkan fitur refresh token, pencarian, upload file, atau role yang memang belum tersedia pada project ini.

## Batas pengujian

Smoke test memeriksa HTTP 200 untuk dokumentasi, kesesuaian 10 operasi dengan router, referensi schema, proteksi JWT tanpa token (401), dan validasi login kosong (400). Tidak menguji database sebenarnya, login dengan credential asli, render browser/CDN, atau deployment Vercel langsung. Folder node_modules, .git, dan file .env asli sengaja tidak disertakan. Jangan mengunggah credential ke GitHub.
