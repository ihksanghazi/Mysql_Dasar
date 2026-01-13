# 🟦 Modul 4 — SQL Dasar (CRUD)

**🎯 Tujuan Modul**
Setelah modul ini, siswa mampu:

- Mengambil data dari database (SELECT)
- Menambahkan data baru (INSERT)
- Mengubah data yang sudah ada (UPDATE)
- Menghapus data (DELETE)
- Menjalankan query SQL dengan aman dan benar

## 🔹 A. SELECT — Mengambil Data

### 1️⃣ Fungsi SELECT

**📘 Teori**

`SELECT` digunakan untuk **mengambil / menampilkan data** dari tabel.
📌 Tanpa SELECT, kita **tidak bisa melihat isi database**.

**🛠️ Masuk ke SQL Tab**

1. Buka **phpMyAdmin**
2. Pilih database db_sekolah
3. Klik tab **SQL**
4. Semua query ditulis di sini

### 2️⃣ SELECT Semua Data

**📘 Teori**
Untuk menampilkan **seluruh kolom dan seluruh baris**.

**🛠️ Praktik**

```sql
SELECT * FROM siswa;
```

✔️ Output:

- Semua data siswa
- Semua kolom ditampilkan

📌 `*` artinya **semua kolom**

### 3️⃣ SELECT Kolom Tertentu

**📘 Teori**
Digunakan jika kita **tidak butuh semua kolom**.

**🛠️ Praktik**

```sql
SELECT nama, alamat FROM siswa;
```

✔️ Output:

- Hanya kolom `nama` dan `alamat`

📌 Lebih efisien dan rapi

### 4️⃣ WHERE (Filter Data)

**📘 Teori**
`WHERE` digunakan untuk **menyaring data berdasarkan kondisi**.

**🛠️ Praktik — Siswa Berdasarkan Kelas**

```sql
SELECT * FROM siswa
WHERE kelas_id = 1;
```

✔️ Output:

- Hanya siswa yang kelasnya kelas_id = 1

### 5️⃣ ORDER BY (Mengurutkan Data)

**📘 Teori**
Mengurutkan data:

- `ASC` → A–Z / kecil–besar
- `DESC` → Z–A / besar–kecil

**🛠️ Praktik**

```sql
SELECT * FROM siswa
ORDER BY nama ASC;
```

✔️ Output:

- Data diurutkan berdasarkan nama

### 6️⃣ LIMIT (Membatasi Data)

**📘 Teori**

Digunakan untuk:

- Menampilkan sebagian data saja
- Pagination

**🛠️ Praktik**

```sql
SELECT * FROM siswa
LIMIT 3;
```

✔️ Output:

- Hanya 3 data pertama

### ✅ Praktik Gabungan SELECT

```sql
SELECT nama, alamat FROM siswa
WHERE kelas_id = 2
ORDER BY nama ASC
LIMIT 2;
```

## 🔹 B. INSERT — Menambah Data

### 1️⃣ Fungsi INSERT

**📘 Teori**

`INSERT` digunakan untuk **menambahkan data baru** ke tabel.

### 2️⃣ INSERT Satu Data

**🛠️ Praktik**

```sql
INSERT INTO siswa (nama, kelas_id, alamat)
VALUES ('Rina', 1, 'Bandung');
```

✔️ Output:

- 1 row inserted

📌 `id` tidak diisi karena **auto increment**

### 3️⃣ INSERT Banyak Data Sekaligus

**📘 Teori**
Lebih efisien daripada satu per satu.

**🛠️ Praktik**

```sql
INSERT INTO siswa (nama, kelas_id, alamat)
VALUES
('Doni', 2, 'Jakarta'),
('Sari', 1, 'Surabaya'),
('Fajar', 3, 'Malang');
```

✔️ Output:

- 3 rows inserted

### 4️⃣ INSERT via SQL vs Form

| SQL               | Form phpMyAdmin |
| ----------------- | --------------- |
| Cepat             | Lebih visual    |
| Dipakai developer | Cocok pemula    |
| Bisa bulk data    | Manual          |

📌 Developer **wajib bisa SQL**

## 🔹 C. UPDATE — Mengubah Data

### 1️⃣ Fungsi UPDATE

**📘 Teori**

`UPDATE` digunakan untuk **mengubah data yang sudah ada**.

### 2️⃣ UPDATE dengan WHERE

**🛠️ Praktik — Mengubah Nama**

```sql
UPDATE siswa
SET nama = 'Rina Putri'
WHERE id = 1;
```

✔️ Output:

- 1 row affected

**🛑 Bahaya UPDATE Tanpa WHERE**

❌ SALAH:

```sql
UPDATE siswa
SET kelas_id = 2;
```

⚠️ Dampak:

- SEMUA siswa pindah kelas

📌 **Wajib pakai WHERE**

**🛠️ Praktik Aman**

```sql
UPDATE siswa
SET kelas_id = 3
WHERE nama = 'Doni';
```

## 🔹 D. DELETE — Menghapus Data

### 1️⃣ Fungsi DELETE

**📘 Teori**
`DELETE` digunakan untuk **menghapus data dari tabel**.

### 2️⃣ DELETE dengan WHERE

**🛠️ Praktik — Hapus Satu Siswa**

```sql
DELETE FROM siswa
WHERE id = 5;
```

✔️ Output:

- 1 row deleted

### 3️⃣ DELETE Berdasarkan Kondisi

**🛠️ Praktik**

```sql
DELETE FROM siswa
WHERE kelas_id = 3;
```

✔️ Output:

- Semua siswa kelas 3 terhapus

### 4️⃣ DELETE vs TRUNCATE

| DELETE           | TRUNCATE         |
| ---------------- | ---------------- |
| Bisa pakai WHERE | Tidak bisa WHERE |
| Hapus sebagian   | Hapus semua      |
| Lebih aman       | Sangat berbahaya |

❌ TRUNCATE:

```sql
TRUNCATE TABLE siswa;
```

⚠️ Semua data hilang!

## 📝 Tugas

**🎯 Instruksi**

1. Tampilkan semua data siswa
2. Tampilkan siswa dengan kelas_id = 1
3. Tambahkan 2 siswa baru
4. Ubah alamat salah satu siswa
5. Hapus satu siswa berdasarkan id
