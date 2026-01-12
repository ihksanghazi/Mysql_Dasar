# 🟦 Modul 1 — Apa itu Database

**🎯 Tujuan Modul**

Setelah mengikuti modul ini, siswa mampu:

- Memahami konsep database dan kegunaannya
- Membedakan data, informasi, database, dan spreadsheet
- Menyusun data mentah menjadi struktur tabel database yang rapi
- Memahami peran database dalam aplikasi web modern

## 1️⃣ Pengertian Database

**📘 Teori**

**Database** adalah kumpulan data yang:

- Tersusun secara terstruktur
- Disimpan secara sistematis
- Bisa diakses, dikelola, dan diperbarui dengan mudah menggunakan sistem tertentu

📌 Intinya:

- **Database = tempat penyimpanan data yang rapi dan terorganisir**

Contoh:

- Database mahasiswa
- Database produk toko online
- Database akun pengguna aplikasi

**🛠️ Memahami Database dari Kehidupan Nyata**

Bayangkan:

- Buku absensi siswa
- Buku kas keuangan
- Buku daftar pelanggan

👉 Semua itu **adalah database manual**.
Database di komputer hanyalah **versi digital yang lebih rapi dan cepat**.

**✍️ Tugas kecil**
Tuliskan 3 contoh data yang menurutmu cocok disimpan dalam database.

## 2️⃣ Data vs Informasi

**📘 Teori**
| Data | Informasi |
| -------------- | -------------------------------- |
| Fakta mentah | Data yang sudah diolah |
| Belum bermakna | Sudah punya arti |
| Contoh: 80 | Contoh: Nilai ujian = 80 (Lulus) |

📌 Database **menyimpan data**,
aplikasi **mengolah data menjadi informasi**.

**🛠️ Data vs Informasi**
**Data mentah:**

```txt
Nama: Andi
Nilai: 85
```

**Informasi:**

```txt
Andi lulus mata pelajaran Pemrograman dengan nilai 85
```

**✍️ Tugas**
Ubah data berikut menjadi informasi:

```txt
Produk: Mouse
Harga: 50000
Stok: 20
```

## 3️⃣ Database vs Spreadsheet (Excel)

**📘 Teori**
| Database | Spreadsheet |
| ---------------------- | ---------------------- |
| Cocok untuk data besar | Cocok untuk data kecil |
| Bisa multi-user | Biasanya 1 user |
| Aman (hak akses) | Mudah rusak |
| Dipakai aplikasi web | Dipakai laporan manual |

📌 **Excel bukan database**, tapi bisa dipakai **meniru database sederhana**.

**🛠️ Simulasi Database dengan Excel / Tabel Manual**

Buat tabel seperti ini di kertas atau Excel:
| ID | Nama | Umur | Jurusan |
| -- | ---- | ---- | ---------------- |
| 1 | Andi | 20 | Informatika |
| 2 | Budi | 21 | Sistem Informasi |

👉 Ini adalah **bentuk dasar tabel database**.

## 4️⃣ Contoh Database dalam Kehidupan Nyata

**📘 Teori**

### 🔹 Database Siswa

Menyimpan:

- Nama
- NIS
- Kelas
- Alamat

### 🔹 Database Produk Toko

Menyimpan:

- Nama produk
- Harga
- Stok
- Kategori

📌 Hampir semua aplikasi **butuh database**.

**🛠️ Studi Kasus Data Siswa (Data Mentah)**

Data mentah (acak):

```txt
Andi, X RPL, 08123, Bandung
Budi, XI RPL, 08222, Jakarta
Cici, X RPL, 08333, Surabaya
```

Masalah:

- Tidak rapi
- Sulit dicari
- Tidak terstruktur

## 5️⃣ Komponen Database

**📘 Teori**

### 🔹 Tabel

- Tempat menyimpan data
- Seperti lembar kerja Excel

### 🔹 Record (Baris)

- 1 baris = 1 data lengkap
- Contoh: 1 siswa

### 🔹 Field (Kolom)

- Jenis data
- Contoh: nama, kelas, umur

📌 **1 tabel → banyak record → tiap record punya field**

**🛠️ Mengidentifikasi Komponen**
Dari tabel ini:
| id | nama | kelas |
| -- | ---- | ----- |
| 1 | Andi | X RPL |

Jawaban:

- Tabel: siswa
- Record: baris Andi
- Field: id, nama, kelas

**✍️ Tugas**
Sebutkan:

- Mana field?
- Mana record?

## 6️⃣ Jenis Database (Overview)

**📘 Teori**

### 🔹 Relational Database

- Menggunakan tabel
- Punya relasi antar tabel
- Contoh: MySQL, PostgreSQL

**👉 Ini yang akan kita pelajari**

### 🔹 Non-Relational (NoSQL)

- Tidak selalu tabel
- Fleksibel
- Contoh: MongoDB

📌 Untuk pemula dan web PHP → **MySQL paling tepat**

**🛠️ Identifikasi Jenis Database**
| Kasus | Jenis |
| ------------------ | ---------- |
| Data siswa sekolah | Relational |
| Chat realtime | NoSQL |
| Toko online | Relational |

## 7️⃣ Kenapa Database Penting untuk Aplikasi Web

**📘 Teori**

Tanpa database:

- Data hilang saat refresh
- Tidak bisa login
- Tidak bisa simpan transaksi

Dengan database:

- Login & register
- Data tersimpan permanen
- Aplikasi dinamis

📌 **Website tanpa database = website statis**

**Analisis Aplikasi**
Pilih satu:

- Instagram
- Shopee
- Gojek

Jawab:

- Data apa saja yang disimpan?
- Kira-kira ada berapa tabel?

## 8️⃣ Mengubah Data Mentah → Struktur Tabel

### 🔹 Data Mentah

```txt
Andi, X RPL, 08123, Bandung
Budi, XI RPL, 08222, Jakarta
```

### 🔹 Struktur Tabel Database

**Nama Tabel: siswa**
| id | nama | kelas | no_hp | alamat |
| -- | ---- | ------ | ----- | ------- |
| 1 | Andi | X RPL | 08123 | Bandung |
| 2 | Budi | XI RPL | 08222 | Jakarta |
📌 Inilah **dasar perancangan database**

## 📝 Tugas Mandiri

1. Buat data mentah minimal 5 siswa

   **Contoh Data Mentah (Sebelum Disusun)**
   Andi, X RPL, 08123456789, Bandung
   Budi, XI RPL, 08129876543, Jakarta
   Cici, X RPL, 08211222333, Surabaya
   Dina, XII RPL, 08137778899, Semarang
   Eko, XI RPL, 08219998877, Yogyakarta

   **📌 Catatan:**
   Data ini masih **acak**, belum rapi, dan belum cocok langsung masuk database.

2. Tentukan:

   - Nama tabel
   - Field yang dibutuhkan

3. Susun menjadi tabel database

4. Jelaskan:
   - Mana field
   - Mana record
