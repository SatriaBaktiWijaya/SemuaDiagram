# 04. Entity Relationship Diagram (ERD) — Sistem Informasi PT Alexander Cipta Karya

Diagram Hubungan Entitas (*Entity Relationship Diagram* / ERD) ini memodelkan skema basis data fisik dan relasional sistem (*MySQL / MariaDB*) yang terdiri atas **6 entitas utama dan 44 atribut** sesuai **Tabel 5.1 (Kebutuhan Data)** dan **Bab 4.6** dokumen SRS terbaru.

### 🌟 Sinkronisasi Terbaru (Tabel 5.1 SRS):
1. **`WORK_ORDERS.qr_code_path`**: Diselaraskan dari `qr_code_tracking` menjadi `qr_code_path` (Tabel 5.1 No. 18 & Taktik P1).
2. **`NOTA_PEMBAYARAN.rincian_biaya`**: Tipe data diubah menjadi `text` untuk menampung daftar rincian item biaya layanan/bahan (Tabel 5.1 No. 40).
3. **`NOTA_PEMBAYARAN.status_pembayaran`**: Dilengkapi 5 status sesuai alur validasi bukti bayar: `Belum Bayar | Menunggu Validasi | DP | Lunas | Ditolak` (Tabel 5.1 No. 42).
4. **`PROGRES_PENGERJAAN.status_progres`**: Diseragamkan menjadi `Antrean | Proses | Selesai` (Tabel 5.1 No. 32).
5. **`BARANG.spesifikasi_barang`**: Deskripsi diselaraskan menjadi `"Catatan/Keterangan Umum Item Barang"` agar sesuai Tabel 5.1 No. 24 dan Revisi C.
6. **`USERS.created_at`**: Dipastikan tertulis `"Waktu Akun Dibuat"` tanpa salah ketik.

---

## 1. Kode Mermaid (Siap Di-import ke Draw.io)

> **Cara Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **Mermaid**.
> 3. Salin (*copy*) kode di dalam blok di bawah ini dan tempel (*paste*) ke Draw.io.
> 4. Klik **Insert**.

```mermaid
erDiagram
    %% ==========================================
    %% RELASI TINGKAT 1: MASTER DATA KE TRANSAKSI UTAMA
    %% ==========================================
    PELANGGAN ||--o{ WORK_ORDERS : "memesan"
    USERS ||--o{ WORK_ORDERS : "menginput"

    %% ==========================================
    %% RELASI TINGKAT 2: WORK ORDER KE RINCIAN DETAIL
    %% ==========================================
    WORK_ORDERS ||--|{ BARANG : "memiliki_item"
    WORK_ORDERS ||--o{ PROGRES_PENGERJAAN : "memiliki_tahapan"
    WORK_ORDERS ||--o| NOTA_PEMBAYARAN : "menghasilkan"

    %% ==========================================
    %% RELASI TINGKAT 3: OPERATOR & ADMIN KE DOKUMEN
    %% ==========================================
    USERS ||--o{ PROGRES_PENGERJAAN : "operator_mencatat"
    USERS ||--o{ NOTA_PEMBAYARAN : "admin_menerbitkan"

    %% ==========================================
    %% DEFINISI 6 TABEL ENTITAS (44 ATRIBUT - TABEL 5.1)
    %% ==========================================
    USERS {
        varchar id_user PK "ID Unik Pengguna"
        varchar username "Username Login"
        varchar password "Kata Sandi Terenkripsi"
        varchar nama_lengkap "Nama Lengkap Karyawan"
        varchar role "Admin | Marketing | Produksi"
        timestamp created_at "Waktu Akun Dibuat"
        timestamp updated_at "Waktu Pembaruan Terakhir Akun"
    }

    PELANGGAN {
        varchar id_pelanggan PK "ID Unik Pelanggan"
        varchar nama_pelanggan "Nama Lengkap Pelanggan"
        varchar nomor_telepon "Nomor Telepon/WA (Send Gateway API)"
        text alamat_pelanggan "Alamat Lengkap Pelanggan"
        timestamp created_at "Waktu Registrasi Data"
        timestamp updated_at "Waktu Pembaruan Terakhir Profil"
    }

    WORK_ORDERS {
        varchar id_work_order PK "ID Unik WO (Auto-generated)"
        varchar id_pelanggan FK "Relasi ke Pelanggan"
        varchar id_user FK "ID Staf Pembuat WO (Admin/Marketing)"
        date tanggal_wo "Tanggal Pembuatan Work Order"
        varchar status_wo "Antrean | Proses | Selesai"
        decimal total_estimasi_biaya "Estimasi Biaya Awal Pesanan"
        varchar qr_code_path "Path/Lokasi File Gambar QR Code"
        varchar qr_token "Token Unik URL Pelacakan Publik"
        timestamp created_at "Waktu WO Dibuat"
        timestamp updated_at "Waktu Pembaruan Terakhir WO"
    }

    BARANG {
        varchar id_barang PK "ID Unik Item Barang (Auto-generated)"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar nama_barang "Nama Barang/Benda Kerja"
        text spesifikasi_barang "Catatan/Keterangan Umum Item Barang"
        int jumlah "Kuantitas Barang"
        varchar satuan "Pcs | Unit | Set"
        timestamp created_at "Waktu Data Barang Dicatat"
        timestamp updated_at "Waktu Pembaruan Terakhir Barang"
    }

    PROGRES_PENGERJAAN {
        varchar id_progres PK "ID Unik Catatan Progres"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar id_user_produksi FK "ID Operator Produksi"
        timestamp tanggal_update "Waktu Pembaruan Progres"
        varchar status_progres "Antrean | Proses | Selesai"
        varchar dokumentasi_progres "Path/URL File Foto Dokumentasi"
        text catatan_pengerjaan "Keterangan Detail Kondisi Pengerjaan"
        timestamp created_at "Waktu Catatan Progres Dibuat"
        timestamp updated_at "Waktu Pembaruan Terakhir Progres"
    }

    NOTA_PEMBAYARAN {
        varchar id_nota PK "ID Unik Nota (Auto-generated)"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar id_user_admin FK "ID Admin Penerbit Nota"
        date tanggal_nota "Tanggal Penerbitan Nota"
        text rincian_biaya "Daftar Rincian Item Biaya Layanan/Bahan"
        decimal total_biaya "Total Akhir Tagihan"
        varchar status_pembayaran "Belum Bayar | Menunggu Validasi | DP | Lunas | Ditolak"
        varchar bukti_pembayaran "Path/URL File Bukti Transfer"
        timestamp created_at "Waktu Nota Diterbitkan"
        timestamp updated_at "Waktu Pembaruan Terakhir Nota"
    }
```

---

## 2. 📐 Panduan Penataan di Draw.io Agar Tidak Bertabrakan (*3-Tier Layout*)

Susun posisi tabel menggunakan tata letak 3 tingkat (*3-Tier Grid Layout*):

```text
       [PELANGGAN]                       [USERS]
            \                             / | \
             \                           /  |  \
              v                         v   |   v
              +-------------------------+   |    \
              |       WORK_ORDERS       |   |     \
              +-------------------------+   |      \
               /           |           \    |       \
              /            |            \   |        \
             v             v             v  v         v
         [BARANG]  [PROGRES_PENGERJAAN]  [NOTA_PEMBAYARAN]
```

- **Tingkat 1 (Atas)**: `PELANGGAN` di kiri atas dan `USERS` di kanan atas.
- **Tingkat 2 (Tengah)**: `WORK_ORDERS` tepat di tengah.
- **Tingkat 3 (Bawah)**: `BARANG` (kiri), `PROGRES_PENGERJAAN` (tengah), dan `NOTA_PEMBAYARAN` (kanan).

---

## 3. Kamus Data & Deskripsi Atribut (Sinkron Tabel 5.1 SRS)

### 1. Entitas `USERS` (7 Atribut — No. 1–6)
- `id_user` (VARCHAR, PK): Kode unik setiap pengguna sistem (*auto-generated*).
- `username` (VARCHAR, UNIQUE): Nama pengguna untuk login.
- `password` (VARCHAR): Kata sandi terenkripsi (*bcrypt*).
- `nama_lengkap` (VARCHAR): Nama lengkap karyawan.
- `role` (VARCHAR): Hak akses pengguna (`Admin`, `Marketing`, `Produksi`).
- `created_at` & `updated_at` (TIMESTAMP): Waktu akun dibuat dan waktu pembaruan terakhir.

### 2. Entitas `PELANGGAN` (6 Atribut — No. 7–11)
- `id_pelanggan` (VARCHAR, PK): Kode unik setiap pelanggan (*auto-generated*).
- `nama_pelanggan` (VARCHAR): Nama lengkap pelanggan.
- `nomor_telepon` (VARCHAR): Nomor telepon/WhatsApp pelanggan untuk pengiriman tautan pelacakan melalui *Send Gateway API*.
- `alamat_pelanggan` (TEXT): Alamat lengkap pelanggan.
- `created_at` & `updated_at` (TIMESTAMP): Waktu registrasi data dan waktu pembaruan terakhir.

### 3. Entitas `WORK_ORDERS` (10 Atribut — No. 12–20)
- `id_work_order` (VARCHAR, PK): Kode unik Work Order (*auto-generated*).
- `id_pelanggan` (VARCHAR, FK): Relasi ke data pelanggan pemesan.
- `id_user` (VARCHAR, FK): Relasi ke staf (`Admin`/`Marketing`) pembuat WO.
- `tanggal_wo` (DATE): Tanggal pembuatan Work Order.
- `status_wo` (VARCHAR): Status pengerjaan keseluruhan (`Antrean`, `Proses`, `Selesai` — disahkan melalui *End Progress* oleh Admin).
- `total_estimasi_biaya` (DECIMAL): Estimasi biaya awal pesanan.
- `qr_code_path` (VARCHAR): Path/lokasi file gambar QR Code pelacakan di server storage (*auto-generated*).
- `qr_token` (VARCHAR): Token unik URL pelacakan publik QR Code (*auto-generated*).
- `created_at` & `updated_at` (TIMESTAMP): Waktu pembuatan WO dan waktu pembaruan terakhir.

### 4. Entitas `BARANG` (8 Atribut — No. 21–27)
- `id_barang` (VARCHAR, PK): Kode unik setiap item barang (*auto-generated*).
- `id_work_order` (VARCHAR, FK): Relasi ke Work Order terkait.
- `nama_barang` (VARCHAR): Nama barang/benda kerja yang dipesan.
- `spesifikasi_barang` (TEXT): Catatan/keterangan umum item barang pesanan (selaras Tabel 5.1 No. 24 & Revisi C).
- `jumlah` (INT): Kuantitas barang yang dikerjakan.
- `satuan` (VARCHAR): Satuan barang (`Pcs`, `Unit`, `Set`).
- `created_at` & `updated_at` (TIMESTAMP): Waktu data barang dicatat dan pembaruan terakhir.

### 5. Entitas `PROGRES_PENGERJAAN` (9 Atribut — No. 28–35)
- `id_progres` (VARCHAR, PK): Kode unik setiap catatan progres (*auto-generated*).
- `id_work_order` (VARCHAR, FK): Relasi ke Work Order yang dikerjakan.
- `id_user_produksi` (VARCHAR, FK): Relasi ke operator Produksi yang memperbarui progres.
- `tanggal_update` (TIMESTAMP): Waktu pembaruan progres oleh operator.
- `status_progres` (VARCHAR): Tahapan status pengerjaan (`Antrean`, `Proses`, `Selesai` sebagai penanda kesiapan untuk verifikasi *end progress* Admin).
- `dokumentasi_progres` (VARCHAR): Path/URL file foto atau dokumen bukti pengerjaan.
- `catatan_pengerjaan` (TEXT): Keterangan detail kondisi pengerjaan.
- `created_at` & `updated_at` (TIMESTAMP): Waktu riwayat progres dibuat dan pembaruan terakhir.

### 6. Entitas `NOTA_PEMBAYARAN` (10 Atribut — No. 36–44)
- `id_nota` (VARCHAR, PK): Kode unik nota pembayaran (*auto-generated*).
- `id_work_order` (VARCHAR, FK): Relasi ke Work Order yang ditagihkan.
- `id_user_admin` (VARCHAR, FK): Relasi ke Admin penerbit nota.
- `tanggal_nota` (DATE): Tanggal penerbitan nota pembayaran.
- `rincian_biaya` (TEXT): Daftar rincian item biaya layanan/bahan pesanan.
- `total_biaya` (DECIMAL): Total akhir tagihan yang harus dibayar pelanggan (*kalkulasi otomatis*).
- `status_pembayaran` (VARCHAR): Status pelunasan (`Belum Bayar`, `Menunggu Validasi`, `DP`, `Lunas`, `Ditolak`).
- `bukti_pembayaran` (VARCHAR): Path/URL file bukti transfer/pembayaran yang diunggah pelanggan.
- `created_at` & `updated_at` (TIMESTAMP): Waktu nota diterbitkan dan waktu pembaruan terakhir.

---

## 4. Kardinalitas dan Aturan Bisnis (*Business Rules*)

1. **`PELANGGAN` ke `WORK_ORDERS` (1:N)**: Satu pelanggan dapat memiliki banyak pesanan kerja, namun setiap *Work Order* dimiliki oleh tepat satu pelanggan.
2. **`WORK_ORDERS` ke `BARANG` (1:N — Komposisi)**: Satu *Work Order* terdiri atas satu atau lebih item barang.
3. **`WORK_ORDERS` ke `PROGRES_PENGERJAAN` (1:N)**: Satu pesanan memiliki riwayat pembaruan progres beruntun dari operator Produksi sebelum disahkan Admin (*end progress*).
4. **`WORK_ORDERS` ke `NOTA_PEMBAYARAN` (1:0..1)**: Satu *Work Order* yang telah selesai (*end progress*) menghasilkan paling banyak satu dokumen nota tagihan.
5. **`USERS` ke Transaksi Kerja**: Admin/Marketing membuat `WORK_ORDERS`, Produksi mencatat `PROGRES_PENGERJAAN`, dan Admin melakukan *end progress* pada `WORK_ORDERS` serta menerbitkan & memvalidasi `NOTA_PEMBAYARAN`.
