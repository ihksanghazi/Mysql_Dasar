# 🟦 Modul 3 — Tabel & Relasi

**🎯 Tujuan Modul**
Setelah modul ini, siswa mampu:

- Memahami apa itu tabel database dan strukturnya
- Menentukan tipe data yang tepat
- Menggunakan **Primary Key** dan **Auto Increment**
- Menerapkan **best practice penamaan**
- Membuat tabel `siswa` dan `kelas`
- Mengisi data manual melalui phpMyAdmin
- Memahami konsep dasar relasi antar tabel

## 1️⃣ Apa itu Tabel

**📘 Teori**
**Tabel** adalah tempat penyimpanan data dalam database yang:

- Berbentuk baris dan kolom
- Mirip spreadsheet, tapi lebih terstruktur dan aman

📌 Analogi:

- Database = lemari arsip
- Tabel = laci
- Record = satu map
- Field = informasi di map

**🛠️ Mengenali Tabel**
Buka **phpMyAdmin** → db_sekolah
Jika belum ada tabel, itu **normal**.

✍️ Pertanyaan:

- Kenapa satu database bisa punya banyak tabel?

## 2️⃣ Struktur Tabel

**📘 Teori**

### 🔹 Nama Kolom (Field)

Adalah jenis data yang disimpan, contoh:

- nama
- kelas
- alamat

### 🔹 Tipe Data

Menentukan jenis **isi kolom**.
| Tipe Data | Fungsi | Contoh |
| --------- | ------------ | ---------- |
| INT | Angka | 1, 25 |
| VARCHAR | Teks pendek | Andi |
| TEXT | Teks panjang | Alamat |
| DATE | Tanggal | 2026-01-01 |

📌 Salah tipe data = database tidak optimal.

**🛠️ Menentukan Tipe Data**

Tentukan tipe data yang tepat:
| Data | Tipe Data |
| ------------- | --------- |
| Nama siswa | VARCHAR |
| Nomor absen | INT |
| Tanggal lahir | DATE |

## 3️⃣ Primary Key

**📘 Teori**
**Primary Key (PK)** adalah:

- Kolom identitas unik
- Tidak boleh sama
- Tidak boleh kosong

📌 Biasanya:

- `id`

Fungsi Primary Key:

- Membedakan setiap record
- Digunakan untuk relasi antar tabel

**🛠️ Menentukan Primary Key**

Contoh:
| id | nama |
| -- | ---- |
| 1 | Andi |
| 2 | Budi |

✔️ `id` cocok jadi Primary Key
❌ `nama` tidak cocok (bisa sama)

## 4️⃣ Auto Increment

**📘 Teori**

**Auto Increment** membuat nilai kolom:

- Bertambah otomatis
- Tidak perlu diisi manual

Contoh:

```txt
1 → 2 → 3 → 4
```

📌 Biasanya dipakai pada **Primary Key**

**🛠️ Simulasi Auto Increment**
Jika kita menambah data baru:

- MySQL otomatis mengisi id
- Developer fokus ke data lain

## 5️⃣ Aturan Penamaan Tabel & Kolom (Best Practice)

**📘 Teori**

### 🔹 Aturan Umum

✅ Huruf kecil
✅ Tanpa spasi
✅ Gunakan underscore \_
❌ Hindari kata ambigu

### 🔹 Contoh Benar & Salah

| Benar         | Salah     |
| ------------- | --------- |
| siswa         | DataSiswa |
| no_hp         | nomor hp  |
| tanggal_lahir | tglLhr    |

📌 Penamaan rapi = SQL lebih mudah dibaca

**🛠️ Evaluasi Penamaan**

Perbaiki:

- `Nama Siswa` → `nama_siswa`
- `KelasSiswa` → `kelas`

## 6️⃣ Contoh Tabel: siswa & kelas

**📘 Teori**

### 🔹 Tabel `kelas`

| Kolom      | Tipe    |
| ---------- | ------- |
| id         | INT     |
| nama_kelas | VARCHAR |

### 🔹 Tabel `siswa`

| Kolom    | Tipe    |
| -------- | ------- |
| id       | INT     |
| nama     | VARCHAR |
| kelas_id | INT     |

📌 `kelas_id` akan digunakan untuk **relasi**

## 7️⃣ Praktik

### Membuat Tabel kelas

**🛠️ Langkah-langkah**

1. Buka **db_sekolah**
2. Klik **Create Table**
3. Nama tabel:

```txt
kelas
```

4. Jumlah kolom: **2**
5. Klik **Create**

Isi kolom:

- `id` → INT → PRIMARY KEY → AUTO INCREMENT
- `nama_kelas` → VARCHAR(50)

✔️ Simpan

### Membuat Tabel `siswa`

**🛠️ Langkah-langkah**

1. Klik **Create Table**
2. Nama tabel:

```txt
siswa
```

3. Jumlah kolom: **4**
   Isi kolom:
   | Nama | Tipe | Keterangan |
   | -------- | ------------ | ------------------- |
   | id | INT | PK + Auto Increment |
   | nama | VARCHAR(100) | Nama siswa |
   | kelas_id | INT | Relasi ke kelas |
   | alamat | TEXT | Alamat |
   ✔️ Simpan

## Mengisi Data Manual lewat phpMyAdmin

**🛠️ Insert Data kelas**

1. Klik tabel kelas
2. Tab Insert
3. Isi:

```txt
RPL X
RPL XI
RPL XII
```

**🛠️ Insert Data siswa**

1. Klik tabel siswa
2. Tab Insert
3. Isi:
   ```txt
   Nama: Andi
   kelas_id: 1
   alamat: Bandung
   ```
   📌 `id` otomatis terisi

## Pengenalan Relasi Antar Tabel

**📘 Teori**

Relasi = hubungan antar tabel

Contoh:

- 1 kelas → banyak siswa
- kelas.id ↔ siswa.kelas_id

📌 Ini disebut **One-to-Many**

**🛠️ Memahami Relasi**

Jawab:

- Jika kelas RPL X dihapus, apa dampaknya ke siswa?
- Kenapa tidak menyimpan nama kelas langsung di tabel siswa?

## 📝 Tugas

**🎯 Instruksi**

1. Buat tabel kelas & siswa
2. Tentukan primary key
3. Aktifkan auto increment
4. Isi minimal:
   - 3 kelas
   - 5 siswa
