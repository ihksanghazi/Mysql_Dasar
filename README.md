# 🟦 Modul 2 — MySQL & phpMyAdmin

**🎯 Tujuan Modul**

Setelah menyelesaikan modul ini, siswa mampu:

- Memahami peran MySQL dan phpMyAdmin
- Menjalankan server database lokal
- Membuat, mengakses, dan menghapus database
- Mengenal konsep user & password database

## 1️⃣ Apa itu MySQL (DBMS)

**📘 Teori**

**MySQL** adalah:

- Sistem manajemen database **(DBMS – Database Management System)**
- Digunakan untuk menyimpan dan mengelola data
- Berbasis **relational database** (data disimpan dalam tabel)

📌 MySQL **bukan bahasa pemrograman**, tapi **mesin pengelola data**.

Contoh data yang disimpan MySQL:

- Data user
- Data siswa
- Data produk
- Data transaksi

**🛠️ Mengenali Peran MySQL**

Jawab secara lisan / tertulis:

- Tanpa MySQL, data aplikasi disimpan di mana?
- Apa yang terjadi jika server mati?

👉 Kesimpulan: **MySQL membuat data tersimpan permanen**.

## 2️⃣ Apa itu phpMyAdmin

**📘 Teori**
**phpMyAdmin** adalah:

- Aplikasi berbasis web
- Digunakan untuk mengelola MySQL

Bisa:

- Membuat database
- Membuat tabel
- Menjalankan SQL
- Melihat data

📌 phpMyAdmin = **dashboard / panel kontrol MySQL**

**🛠️ Akses phpMyAdmin**

1. Jalankan XAMPP / Laragon
2. Aktifkan Apache & MySQL
3. Buka browser
4. Akses:

```txt
http://localhost/phpmyadmin
```

✔️ Jika tampil halaman phpMyAdmin → berhasil

## 3️⃣ Peran MySQL dalam Web (PHP + MySQL)

**📘 Teori**

Arsitektur web sederhana:

```txt
User → Browser → PHP → MySQL
```

- PHP: logika aplikasi
- MySQL: penyimpanan data
- phpMyAdmin: alat bantu developer

📌 Website tanpa MySQL:

- Tidak bisa login
- Tidak bisa simpan data

**🛠️ — Analisis Aplikasi**
Pilih satu:

- Website kampus
- Website toko online

Tuliskan:

- Data apa saja yang pasti disimpan di MySQL?

## 4️⃣ Instalasi Lingkungan (XAMPP / Laragon)

**📘 Teori**

Kita butuh:

- Apache → server web
- MySQL → database
- PHP → bahasa server

Tool yang menyediakan semuanya:

- **XAMPP**
- **Laragon**

📌 Pilih **salah satu saja**, tidak perlu dua-duanya.

**🛠️ Menjalankan Server**

1. Buka XAMPP / Laragon
2. Start:
   - Apache
   - MySQL
3. Pastikan status RUNNING

✔️ Jika MySQL tidak error → siap lanjut

## 5️⃣ Mengenal Interface phpMyAdmin

**📘 Teori**

### 🔹 Database List

- Daftar semua database
- Contoh:
  - information_schema
  - mysql
  - test

### 🔹 Table List

- Muncul setelah database dipilih
- Menampilkan tabel di database

### 🔹 SQL Tab

- Tempat menulis perintah SQL
- Digunakan developer profesional

**🛠️ Eksplorasi Interface**

1. Klik salah satu database
2. Lihat tab:
   - Structure
   - SQL
   - Operations

✍️ Tugas kecil:

- Sebutkan minimal 3 menu yang kamu lihat

## 6️⃣ Membuat Database Baru

**📘 Teori**
Database baru digunakan untuk:

- Memisahkan data tiap aplikasi
- Menjaga kerapian & keamanan

📌 Satu aplikasi → satu database (best practice)

**🛠️ Membuat Database db_sekolah**

1. Buka phpMyAdmin
2. Klik **New**
3. Nama database:

```txt
db_sekolah
```

4. Klik **Create**

✔️ Jika muncul di database list → berhasil

## 7️⃣ Mengakses Database lewat phpMyAdmin

**📘 Teori**
Setelah database dibuat, kita bisa:

- Menambahkan tabel
- Melihat struktur
- Menjalankan SQL

**🛠️ Akses Database**

1. Klik database **db_sekolah**
2. Pastikan:
   - Halaman kosong (belum ada tabel)
   - Ada menu Create Table

📌 Database kosong = **normal**

## 8️⃣ Menghapus Database

**📘 Teori**
Database perlu dihapus jika:

- Salah buat
- Database dummy
- Project sudah tidak dipakai

⚠️ **Hati-hati!**
Database yang dihapus **tidak bisa dikembalikan**.

**🛠️ Menghapus Database Dummy**

1. Buat database:

```txt
db_test
```

2. Klik database tersebut
3. Pilih tab **Operations**
4. Klik **Drop the database**
5. Konfirmasi

✔️ Database hilang dari list → sukses

## 9️⃣ Konsep User & Password Database (Intro)

**📘 Teori**
MySQL menggunakan:

- **User**
- **Password**

Default (local):

- User: `root`
- Password: (kosong)

📌 Nantinya:

- Setiap aplikasi punya user sendiri
- Demi keamanan

**🛠️ Melihat User Database**

1. Buka phpMyAdmin
2. Klik tab User Accounts
3. Lihat user root

✍️ Catatan:

- Jangan ubah dulu (akan dibahas lanjut)

## 📝 Tugas

**🎯 Instruksi**

1. Jalankan MySQL & Apache
2. Buat database:

```txt
db_kampus
```

3. Akses database tersebut
4. Buat database dummy:

```txt
db_dummy
```

5. Hapus database dummy
