# Low Coffe — Aplikasi Pemesanan Kopi dan Makanan dengan Dashboard Admin

Implementasi Tugas Ujian Akhir Semester (UAS) Mata Kuliah **Konsep dan Pengembangan Aplikasi Web dan Mobile (252TI24)** menggunakan framework **React Native (Expo)** untuk platform **Web & Mobile**, dilengkapi **Backend Express REST API** dengan **Middleware Auth** dan operasi **CRUD lengkap**.

---

## 👥 Identitas Kelompok 5
* **Dosen Pengampu**: Rahmad Ade Akbar, S.Pd., M.Pd
* **Semester**: 5 — Program Studi Teknologi Informasi, UIN Ar-Raniry Banda Aceh

| NIM | Nama Anggota | Peran / Kontribusi |
|---|---|---|
| **240705049** | Annisa Sri Mentari | Onboarding, Register/Login & Design System |
| **240705090** | Syahri Ramadhan | Katalog Menu, Pencarian, Filter & Favorit *(Owner)* |
| **240705103** | Putroe Balqis | Keranjang, Kustomisasi Kopi, Checkout & Profil Akun |
| **240705114** | Latifah Annum HSB | Dashboard Admin & Manajemen Pesanan |
| **240705128** | Kaisar Nahara Akbar | Laporan Penjualan & CRUD Produk Menu |
| **240705166** | Maulana Raju | Pengaturan Kedai, Middleware Auth & Uji Responsif Web/Mobile |

---

## 🔐 Fitur Wajib UAS yang Diimplementasikan

### 1. Autentikasi & Otorisasi (Middleware Auth)
* **Register & Login** (`POST /api/auth/register`, `POST /api/auth/login`) dengan validasi input, hashing kata sandi (`crypto.scryptSync`), dan penerbitan token Bearer HMAC-SHA256.
* **Middleware Auth Backend** ([`backend/middleware/auth.js`](backend/middleware/auth.js)): Fungsi `requireAuth` memproteksi seluruh endpoint Dashboard, Reports, Settings, serta operasi CRUD Menu dan Orders. Permintaan tanpa token atau dengan token yang sudah logout otomatis ditolak (`401 Unauthorized`).
* **Middleware Auth Frontend** ([`src/middleware/AuthGuard.js`](src/middleware/AuthGuard.js)): Memblokir akses ke seluruh halaman Dashboard & CRUD jika pengguna belum terautentikasi dan mengarahkan ke halaman Login.
* **Logout** (`POST /api/auth/logout`): Mencabut/memblokir token sesi di server dan menghapus sesi dari `AsyncStorage`.

### 2. CRUD Lengkap (Create, Read, Update, Delete)
* **CRUD Produk Menu Kopi & Makanan** ([`src/screens/AdminMenuScreen.js`](src/screens/AdminMenuScreen.js)):
  - **Create**: Tambah menu kopi/makanan baru ke database (`POST /api/menu`).
  - **Read**: Tampilkan katalog menu dari database dengan pencarian & filter kategori (`GET /api/menu`).
  - **Update**: Edit data menu (nama, kategori, harga, deskripsi, gambar) serta toggle status stok (`PUT /api/menu/:id`).
  - **Delete**: Hapus menu dari database (`DELETE /api/menu/:id`).
* **CRUD Pesanan (Orders)** ([`src/screens/CartScreen.js`](src/screens/CartScreen.js), [`src/screens/ProfileScreen.js`](src/screens/ProfileScreen.js), [`src/screens/AdminOrdersScreen.js`](src/screens/AdminOrdersScreen.js)):
  - **Create**: Pelanggan membuat pesanan baru dari keranjang (`POST /api/orders`).
  - **Read**: Pelanggan & Admin melihat daftar dan riwayat pesanan (`GET /api/orders`).
  - **Update**: Admin memproses/menyelesaikan pesanan & pelanggan dapat membatalkan pesanan (`PUT /api/orders/:id/status`).
  - **Delete**: Menghapus data pesanan dari database (`DELETE /api/orders/:id`).

---

## 🚀 Cara Menjalankan Aplikasi

### 1. Instalasi Dependensi
```bash
npm install
```

### 2. Menjalankan Backend API & React Native Web Sekaligus
```bash
npm run dev
```
Perintah di atas menjalankan:
- **Backend API + Auth Middleware** di `http://localhost:3000/api`
- **React Native Web (Expo)** di browser (biasanya `http://localhost:8081`)

### 3. Menjalankan Secara Terpisah (Opsional)
* **Jalankan Backend saja**:
  ```bash
  npm run server
  ```
* **Jalankan React Native Web saja**:
  ```bash
  npm run web
  ```
* **Jalankan di HP (Expo Go Android/iOS)**:
  ```bash
  npm start
  ```
* **Reset Database ke Data Awal**:
  ```bash
  npm run seed
  ```

---

## 🔑 Akun Demo Pengujian
Di halaman Login tersedia tombol isi otomatis (**Pelanggan** / **Espresso Admin**), atau gunakan kredensial berikut:
* **Admin Kedai**: `syahri.ramadhan@lowcoffe.com` / `admin123`
* **Pelanggan**: `danesyya.q@email.com` / `user123`
* Anda juga dapat mendaftarkan akun baru melalui tab **Daftar** (tersedia pilihan peran *Pelanggan* atau *Admin Kedai*).

---

## 📂 Struktur Proyek
* [`App.js`](App.js) — Entry point React Native (Web & Mobile) + Router + Responsive Frame
* [`src/middleware/AuthGuard.js`](src/middleware/AuthGuard.js) — Middleware proteksi halaman Dashboard & CRUD
* [`src/context/AuthContext.js`](src/context/AuthContext.js) & [`src/context/CartContext.js`](src/context/CartContext.js) — State manajemen sesi & keranjang
* [`src/screens/`](src/screens/) — Seluruh layar Pelanggan & Espresso Admin
* [`backend/server.js`](backend/server.js) — Express REST API Server
* [`backend/middleware/auth.js`](backend/middleware/auth.js) — Middleware autentikasi Bearer Token & password hashing
* [`backend/data/db.json`](backend/data/db.json) & [`backend/database.sql`](backend/database.sql) — Penyimpanan database JSON & skema MySQL
