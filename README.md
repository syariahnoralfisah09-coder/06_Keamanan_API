# Praktikum 06 – Keamanan Dasar Web Service

Proyek praktikum Web Service Engineering tentang penerapan keamanan dasar pada REST API menggunakan Node.js dan Express.

## 1. Identitas Praktikan

- Nama: Syariah Nor Alfisah
- NIM: 240104040130
- Kelas: TI24A
- Program Studi: Teknologi Informasi
- Mata Kuliah: Web Service Engineering

## 2. Tujuan Praktikum

Menerapkan keamanan dasar pada Web Service melalui autentikasi API Key, login pengguna, pengelolaan token, Role-Based Access Control (RBAC), HTTPS, validasi input, serta pengujian keamanan API.

## 3. Teknologi yang Digunakan

- Node.js 24.x
- Express 5.3.0
- Swagger UI Express 5.0.1
- OpenSSL
- OpenAPI 3.1.0
- Visual Studio Code

## 4. Fitur Keamanan

1. API Key untuk autentikasi akses login.
2. Password disimpan menggunakan hashing scrypt.
3. Token untuk autentikasi pengguna.
4. Role-Based Access Control (RBAC) untuk membedakan hak akses admin dan pembaca.
5. HTTPS untuk komunikasi terenkripsi.
6. Validasi input dan pembatasan ukuran request.
7. Rate limiting untuk membatasi percobaan login.
8. Logout untuk mencabut token.

## 5. Cara Menjalankan Proyek

1. Instal dependensi menggunakan `npm install`.
2. Siapkan file `.env` berdasarkan `.env.example`.
3. Buat sertifikat HTTPS lokal.
4. Jalankan `npm run docs`.
5. Jalankan server dengan `npm start`.
6. Buka `https://localhost:3443/docs` untuk mengakses dokumentasi Swagger UI.
7. Jalankan pengujian otomatis menggunakan `npm run testapi` dari terminal kedua.

## 6. Struktur Proyek

- `app.cjs` – konfigurasi aplikasi dan endpoint API.
- `server.cjs` – menjalankan server HTTPS.
- `client.cjs` – pengujian API otomatis.
- `src/` – modul keamanan, buku, dan penanganan error.
- `scripts/` – generator dokumentasi OpenAPI.
- `docs/` – dokumentasi OpenAPI.
- `samples/` – contoh data JSON.
- `certs/` – sertifikat HTTPS lokal.

## 7. Batasan Implementasi

Proyek ini merupakan latihan keamanan Web Service secara lokal dan belum ditujukan untuk penggunaan produksi. Data buku dan token disimpan dalam memori proses sehingga dapat hilang ketika server dihentikan atau dijalankan ulang.

## 8. Kesimpulan

Praktikum ini memberikan pemahaman mengenai penerapan keamanan dasar pada Web Service, mulai dari autentikasi, otorisasi, HTTPS, validasi input, hingga pengujian berbagai kemungkinan ancaman pada API.