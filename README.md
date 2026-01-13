# 🟦 Modul 5 — Relasi One-to-Many

**🎯 Tujuan Modul**

Setelah modul ini, siswa mampu:

- Memahami apa itu relasi database
- Membedakan jenis-jenis relasi
- Menerapkan **foreign key**
- Menghubungkan tabel **kelas & siswa**
- Mengambil data relasi menggunakan **INNER JOIN**
- Menampilkan data siswa per kelas

## 1️⃣ Apa itu Relasi Database

**📘 Teori**
**Relasi database** adalah **hubungan antar tabel** yang saling terhubung melalui kolom tertentu.

📌 Kenapa perlu relasi?

- Menghindari data duplikat
- Database lebih rapi & efisien
- Mudah dikembangkan

Analogi:

- Kelas dan siswa
- Satu kelas berisi banyak siswa
- Nama kelas tidak perlu ditulis berulang di tabel siswa

**🛠️ Identifikasi Relasi**

Jawab secara logika:

- Apakah satu siswa bisa punya banyak kelas?
- Apakah satu kelas bisa punya banyak siswa?

👉 Jawaban ini menentukan **jenis relasi**

## 2️⃣ Jenis-Jenis Relasi Database

### 🔹 One-to-One (Overview)

- 1 data ↔ 1 data
- Contoh:
  - User ↔ Profile

📌 Jarang dipakai untuk pemula

### 🔹 One-to-Many (FOKUS)

- 1 data ↔ banyak data
- Contoh:
  - 1 kelas → banyak siswa
  - 1 kategori → banyak produk

📌 **Relasi paling sering dipakai**

### 🔹 Many-to-Many (Overview)

- Banyak ↔ banyak
- Contoh:
  - Mahasiswa ↔ Mata kuliah

📌 Butuh tabel penghubung (lanjutan materi)

**🛠️ Klasifikasi Relasi**
Tentukan jenis relasi:

- Kelas ↔ Siswa → ?
- Produk ↔ Kategori → ?
- User ↔ Alamat → ?

## 3️⃣ Konsep Foreign Key

**📘 Teori**

**Foreign Key (FK)** adalah:

- Kolom penghubung antar tabel
- Mengacu ke **Primary Key** tabel lain

📌 Aturan penting:

- FK harus sama tipe datanya dengan PK yang dituju

Contoh:

- kelas.id → PK
- siswa.kelas_id → FK

**🛠️ Menentukan Foreign Key**

Dari tabel:

- kelas(id)
- siswa(kelas_id)

Jawaban:

- siswa.kelas_id adalah **Foreign Key**

## 4️⃣ Contoh Kasus: 1 Kelas → Banyak Siswa

**📘 Teori**

Struktur relasi:

```txt
kelas
-----
id (PK)
nama_kelas

siswa
-----
id (PK)
nama
kelas_id (FK)
```

📌 Satu kelas bisa direferensikan oleh banyak siswa.

## Praktik Menghubungkan Tabel dengan Foreign Key

**🛠️ Langkah 1 Pastikan Engine InnoDB**

1. Klik tabel `siswa`
2. Tab **Operations**
3. Storage Engine: **InnoDB**

📌 Foreign key hanya bekerja di InnoDB

**🛠️ Langkah 2 Menambahkan Foreign Key**

Buka **SQL Tab**, jalankan:

```sql
ALTER TABLE siswa
ADD CONSTRAINT fk_siswa_kelas
FOREIGN KEY (kelas_id)
REFERENCES kelas(id);
```

✔️ Jika tidak ada error → relasi berhasil dibuat

## Aturan Foreign Key

**📘 Teori**

### 🔹 ON DELETE

Menentukan apa yang terjadi jika data di tabel induk dihapus.
Pilihan:

- RESTRICT → ditolak
- CASCADE → ikut terhapus
- SET NULL → jadi NULL

### 🔹 ON UPDATE

Menentukan apa yang terjadi jika PK diubah.

### 🛠️ Praktik Foreign Key dengan Aturan

```sql
ALTER TABLE siswa
DROP FOREIGN KEY fk_siswa_kelas;

ALTER TABLE siswa
ADD CONSTRAINT fk_siswa_kelas
FOREIGN KEY (kelas_id)
REFERENCES kelas(id)
ON DELETE CASCADE
ON UPDATE CASCADE;
```

📌 Artinya:

- Jika kelas dihapus → siswa ikut terhapus
- Jika id kelas berubah → otomatis update

## JOIN Dasar — INNER JOIN

**📘 Teori**

**JOIN** digunakan untuk:

- Menggabungkan data dari lebih dari satu tabel

**INNER JOIN**:

- Hanya menampilkan data yang saling berhubungan

**🛠️ Praktik INNER JOIN Sederhana**

```sql
SELECT siswa.nama, kelas.nama_kelas
FROM siswa
INNER JOIN kelas
ON siswa.kelas_id = kelas.id;
```

✔️ Output:

- Nama siswa
- Nama kelas masing-masing

📌 Ini **inti relasi database**

## Praktik Menampilkan Nama Siswa + Nama Kelas

**🛠️ Query Lengkap**

```sql
SELECT
  siswa.id,
  siswa.nama,
  kelas.nama_kelas,
  siswa.alamat
FROM siswa
INNER JOIN kelas
ON siswa.kelas_id = kelas.id;
```

✔️ Data tampil rapi & informatif

## Studi Kasus Mini — Data Siswa per Kelas

**📘 Kasus**
Guru ingin melihat:
“Daftar siswa untuk setiap kelas”

🛠️ Praktik Filter per Kelas

```sql
SELECT siswa.nama, kelas.nama_kelas
FROM siswa
INNER JOIN kelas
ON siswa.kelas_id = kelas.id
WHERE kelas.nama_kelas = 'RPL X';
```

✔️ Output:

- Hanya siswa kelas RPL X

**🛠️ Praktik Hitung Jumlah Siswa per Kelas**

```sql
SELECT kelas.nama_kelas, COUNT(siswa.id) AS jumlah_siswa
FROM kelas
INNER JOIN siswa
ON kelas.id = siswa.kelas_id
GROUP BY kelas.nama_kelas;
```

📌 Ini sering dipakai di laporan

## 📝 Tugas Mandiri

**🎯 Instruksi**

1. Pastikan tabel kelas & siswa terhubung FK
2. Tampilkan:
   - Nama siswa + nama kelas
3. Tampilkan siswa hanya dari 1 kelas tertentu
4. Hitung jumlah siswa per kelas
