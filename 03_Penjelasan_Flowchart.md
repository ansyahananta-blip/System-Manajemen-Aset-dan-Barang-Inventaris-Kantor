# Penjelasan Flowchart Sistem Manajemen Aset Kantor

## 🔐 **1. Login & Autentikasi**
```
START → Login → Login Berhasil? 
  ├─ Tidak → Kembali ke Login (loop)
  └─ Ya → Dashboard
```
**Penjelasan:** Sistem dimulai dengan pengguna melakukan login. Kredensial divalidasi di tabel **PENGGUNA**. Jika salah, pengguna diminta login ulang. Jika benar, masuk ke dashboard.

---

## 📊 **2. Dashboard Utama**
```
Dashboard → Pilih Menu Utama
  ├─ 1. Data Master
  ├─ 2. Peminjaman
  ├─ 3. Laporan
  └─ 4. Setting
```
**Penjelasan:** Dashboard menampilkan 4 menu pilihan utama. Pengguna bisa memilih salah satu sesuai kebutuhan.

---

## 📋 **3. Menu Data Master** (CRUD)
```
Data Master → Pilih Data
  ├─ Pegawai → Input Data → Valid? 
  ├─ Aset → Input Data → Valid?
  ├─ Barang → Input Data → Valid?
  ├─ Kategori → Input Data → Valid?
  ├─ Lokasi → Input Data → Valid?
  └─ Kondisi → Input Data → Valid?
```

### **Alur Detail untuk Setiap Data:**

#### **Contoh: Kelola ASET**
```
1. Pilih "Aset"
2. Input data:
   - ID Aset
   - Kode Aset
   - Nama Aset
   - Kategori
   - Harga
   - Kondisi

3. Validasi Data:
   ├─ VALID (semua field terisi dengan benar)
   │  └─ Simpan ke Database
   │     └─ Catat di LOG_AKTIVITAS & RIWAYAT_PERUBAHAN
   │        └─ Kembali ke Pilih Data
   │
   └─ TIDAK VALID (ada field kosong/error)
      └─ Tampilkan Error Message
         └─ Kembali ke Pilih Data (untuk input ulang)
```

**Relasi Database yang Digunakan:**
- ASET table menyimpan data aset
- KATEGORI table untuk referensi kategori aset
- LOKASI table untuk referensi lokasi penyimpanan
- KONDISI_ASET table untuk status kondisi

---

## 🔄 **4. Menu Peminjaman** (3 Aksi)

### **A. AJUKAN PEMINJAMAN**
```
Ajukan Peminjaman
    ↓
Pilih Pegawai (dari tabel PEGAWAI)
    ↓
Pilih Aset (dari tabel ASET)
    ↓
Cek: Apakah ASET tersedia?
    ├─ TIDAK (sedang dipinjam orang lain)
    │  └─ Tolak Peminjaman → Kembali ke Menu Peminjaman
    │
    └─ YA (aset tersedia)
       ├─ Buat Record PEMINJAMAN_ASET
       │  (tgl_peminjaman = hari ini, status = DIPINJAM)
       ├─ Update ASET status menjadi DIPINJAM
       ├─ Catat di LOG_AKTIVITAS & RIWAYAT_PERUBAHAN
       ├─ Konfirmasi Peminjaman (Cetak Bukti)
       └─ Kembali ke Menu Peminjaman
```

**Relasi Database:**
- PEMINJAMAN_ASET (primary)
- PEGAWAI (foreign key id_pegawai)
- ASET (foreign key id_aset)

**Contoh Data Tersimpan:**
| id_peminjaman | id_pegawai | id_aset | tgl_peminjaman | status |
|---|---|---|---|---|
| P001 | E001 | A005 | 2026-06-20 | DIPINJAM |

---

### **B. LIHAT PEMINJAMAN**
```
Lihat Daftar Peminjaman
    ├─ Filter berdasarkan:
    │  ├─ Status (DIPINJAM / DIKEMBALIKAN)
    │  ├─ Nama Pegawai
    │  └─ Tanggal Peminjaman
    └─ Kembali ke Menu Peminjaman
```
**Fungsi:** Hanya menampilkan data peminjaman yang sudah ada, tanpa perubahan.

---

### **C. PROSES PENGEMBALIAN**
```
Proses Pengembalian
    ↓
Input Tanggal Pengembalian
    ↓
Masukkan Kondisi ASET:
    ├─ NORMAL (tidak rusak)
    │  ├─ Update ASET status = TERSEDIA
    │  └─ (Tidak perlu maintenance)
    │
    └─ RUSAK / PERBAIKAN DIPERLUKAN
       ├─ Buat Record MAINTENANCE
       │  (jenis_perbaikan, status = PENDING)
       └─ Update ASET status = MAINTENANCE
           (tidak tersedia sampai diperbaiki)

    ↓
Update PEMINJAMAN_ASET
  ├─ tgl_pengembalian = input user
  └─ status = DIKEMBALIKAN

    ↓
Catat di LOG_AKTIVITAS & RIWAYAT_PERUBAHAN
    ↓
Konfirmasi Pengembalian
    ↓
Kembali ke Menu Peminjaman
```

**Relasi Database yang Terlibat:**
- PEMINJAMAN_ASET (update)
- ASET (update status)
- MAINTENANCE (insert jika rusak)
- LOG_AKTIVITAS (insert)
- RIWAYAT_PERUBAHAN (insert)

---

## 📈 **5. Menu Laporan** (6 Jenis)

### **Alur Umum Laporan:**
```
Pilih Laporan
    ├─ Laporan DATA ASET
    ├─ Laporan DATA BARANG
    ├─ Laporan PEMINJAMAN
    ├─ Laporan MAINTENANCE
    ├─ Laporan RIWAYAT PERUBAHAN
    └─ Laporan LOG AKTIVITAS

    ↓ (untuk setiap laporan)

Pilih Format Export:
    ├─ PDF → Generate PDF → Download
    └─ Excel → Generate Excel → Download

    ↓
Kembali ke Pilih Laporan
```

### **Detail Setiap Laporan:**

| Laporan | Query Database | Isi |
|---------|---|---|
| **Data Aset** | ASET + KATEGORI + LOKASI | ID, Kode, Nama, Kategori, Harga, Kondisi, Lokasi |
| **Data Barang** | BARANG + KATEGORI | ID, Kode, Nama, Kategori, Stok, Harga |
| **Peminjaman** | PEMINJAMAN_ASET + PEGAWAI + ASET | Pegawai, Aset, Tgl Pinjam, Tgl Kembali, Status |
| **Maintenance** | MAINTENANCE + ASET | Aset, Jenis Perbaikan, Biaya, Status, Catatan |
| **Riwayat** | RIWAYAT_PERUBAHAN | Aset, Tanggal, Perubahan, Nilai Lama, Nilai Baru |
| **Log Aktivitas** | LOG_AKTIVITAS + PENGGUNA | User, Aktivitas, Tabel Target, Waktu, IP Address |

---

## ⚙️ **6. Menu Setting** (2 Fitur)

### **A. KELOLA PENGGUNA**
```
Kelola Pengguna
    ↓
Input/Edit Data Pengguna:
  ├─ Username
  ├─ Password
  ├─ Role (Admin, Operator, Viewer)
  └─ Status (Active/Inactive)

    ↓
Validasi Data:
  ├─ VALID → Simpan ke tabel PENGGUNA
  └─ TIDAK VALID → Tampilkan Error

    ↓
Catat di LOG_AKTIVITAS
    ↓
Kembali ke Setting
```

**Tabel yang Digunakan:**
- PENGGUNA (primary)
- LOG_AKTIVITAS (untuk audit)

---

### **B. KELOLA ROLE & PERMISSION**
```
Kelola Role & Permission
    ↓
Assign akses menu untuk setiap role:
  ├─ Admin → Akses semua menu
  ├─ Operator → Akses Data + Peminjaman + Laporan
  └─ Viewer → Hanya Laporan

    ↓
Validasi & Simpan Permission
    ↓
Catat di LOG_AKTIVITAS
    ↓
Kembali ke Setting
```

---

## 🔄 **7. Alur Kembali ke Dashboard**
```
Dari Menu Manapun:
  └─ Klik "Kembali"
     └─ Kembali ke Dashboard
        └─ Bisa pilih menu lain atau Logout
```

---

## 🔓 **8. Proses Logout**
```
Di Dashboard:
  ├─ Keluar Sistem?
  │  ├─ Tidak → Tetap di Dashboard
  │  └─ Ya → Logout
  │
  └─ Logout:
     ├─ Update status_pengguna = OFFLINE
     ├─ Catat di LOG_AKTIVITAS
     └─ END (kembali ke halaman login)
```

---

## 📊 **Ringkasan Relasi Database**

```
┌─────────────────────────────────────┐
│    PEGAWAI                          │
│  (Master Data Karyawan)             │
└──────────────┬──────────────────────┘
               │ 1:M (Memiliki)
               ↓
┌─────────────────────────────────────┐
│    PEMINJAMAN_ASET                  │
│  (Transaksi Peminjaman)             │
└──────────────┬──────────────────────┘
               │ M:1 (Mereferensi)
               ↓
┌─────────────────────────────────────┐
│    ASET / BARANG                    │
│  (Master Data Aset & Barang)        │
└──────────────┬──────────────────────┘
               │ M:1 (Mereferensi)
     ┌─────────┴──────────┐
     ↓                    ↓
┌──────────────┐  ┌──────────────────┐
│  KATEGORI    │  │    LOKASI        │
│              │  │                  │
└──────────────┘  └──────────────────┘

ASET → MAINTENANCE (1:M - Perawatan Aset)
ASET → RIWAYAT_PERUBAHAN (1:M - Audit Trail)
PENGGUNA → LOG_AKTIVITAS (1:M - Logging Aktivitas)
```

---

## 🎯 **Fitur Keamanan & Audit**

Setiap kali ada perubahan data:
1. ✅ Data disimpan ke database
2. 📝 Aktivitas dicatat di **LOG_AKTIVITAS** dengan:
   - Username pengguna
   - Jenis aktivitas (Create/Read/Update/Delete)
   - Tabel yang diubah
   - Tanggal & Waktu
   - IP Address
3. 🔄 Perubahan detail dicatat di **RIWAYAT_PERUBAHAN** dengan:
   - ID Aset yang diubah
   - Tanggal perubahan
   - Nilai lama vs Nilai baru
   - Keterangan perubahan

---

## 📌 **Tabel Ringkas - Setiap Menu & Fungsinya**

| Menu | Fungsi | Tabel yang Digunakan | Output |
|------|--------|---|---|
| **Login** | Autentikasi pengguna | PENGGUNA | Session Active |
| **Data Master** | CRUD 6 data master | ASET, BARANG, PEGAWAI, KATEGORI, LOKASI, KONDISI_ASET | Data tersimpan + Log |
| **Peminjaman** | Kelola peminjaman aset | PEMINJAMAN_ASET, PEGAWAI, ASET, MAINTENANCE | Record peminjaman |
| **Laporan** | Export data laporan | Semua tabel | PDF/Excel |
| **Setting** | Manajemen user & role | PENGGUNA, Permission | User terdaftar |
| **Logout** | Keluar sistem | LOG_AKTIVITAS | Session OFF |

---

**Keseluruhan Flowchart ini memastikan sistem berjalan dengan aman, terstruktur, dan semua aktivitas tercatat untuk keperluan audit!** 🎉
