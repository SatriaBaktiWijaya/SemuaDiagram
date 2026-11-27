# 04. Entity Relationship Diagram (ERD) — Sistem Informasi PT Alexander Cipta Karya

Diagram Hubungan Entitas (*Entity Relationship Diagram* / ERD) ini memodelkan skema basis data fisik dan relasional sistem (*MySQL / MariaDB*) sesuai dengan Bab 4.1 (Kebutuhan Data) dan Bab 4.4 (Kebutuhan Perangkat Lunak) pada dokumen SRS.

### 🌟 Pembaruan Kunci Skema:
1. **Atribut `updated_at` di Setiap Tabel**: Ditambahkan kolom `updated_at` (TIMESTAMP) pada seluruh tabel (`USERS`, `PELANGGAN`, `WORK_ORDERS`, `BARANG`, `PROGRES_PENGERJAAN`, `NOTA_PEMBAYARAN`). Khususnya pada `WORK_ORDERS` dan `PROGRES_PENGERJAAN`, atribut ini memastikan pelacakan pesanan (*tracking*) selalu dapat mendeteksi **posisi update pengerjaan terakhir** secara akurat dan tepat waktu.
2. **Struktur Relasi Bebas Tabrakan (*Collision-Free*)**: Relasi ditata secara bertingkat (*3-Tier Layout*) agar saat diimpor ke Draw.io garis relasi tidak saling silang menabrak kotak tabel.
3. **Integrasi Narasi Layanan Eksternal**: Nomor kontak pada entitas pelanggan diselaraskan untuk integrasi layanan *Send Gateway API*.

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
    %% DEFINISI TABEL ENTITAS LENGKAP DENGAN UPDATED_AT
    %% ==========================================
    USERS {
        varchar id_user PK "ID Unik Pengguna"
        varchar username "Username Login"
        varchar password "Kata Sandi Terenkripsi"
        varchar nama_lengkap "Nama Lengkap Karyawan"
        varchar role "Admin | Marketing | Produksi"
        timestamp created_at "Waktu Akun Dibuat"
        timestamp updated_at "Waktu Terakhir Akun Diperbarui"
    }

    PELANGGAN {
        varchar id_pelanggan PK "ID Unik Pelanggan"
        varchar nama_pelanggan "Nama Lengkap Pelanggan"
        varchar nomor_telepon "Nomor Kontak Send Gateway API"
        text alamat_pelanggan "Alamat Fisik Pelanggan"
        timestamp created_at "Waktu Pendaftaran Data"
        timestamp updated_at "Waktu Terakhir Profil Diperbarui"
    }

    WORK_ORDERS {
        varchar id_work_order PK "ID Unik WO (Auto-generated)"
        varchar id_pelanggan FK "Relasi ke Pelanggan"
        varchar id_user FK "ID Staf Pembuat WO"
        date tanggal_wo "Tanggal Registrasi WO"
        varchar status_wo "Antrean | Proses | Selesai"
        decimal total_estimasi_biaya "Estimasi Biaya Awal"
        varchar qr_code_tracking "Path Gambar QR Code Pelacakan"
        varchar qr_token "Token Unik QR Tracking"
        timestamp created_at "Waktu WO Dibuat"
        timestamp updated_at "Waktu Update Terakhir Status/Biaya"
    }

    BARANG {
        varchar id_barang PK "ID Unik Barang (Auto-generated)"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar nama_barang "Nama Komponen/Benda Kerja"
        text spesifikasi_barang "Detail Dimensi/Material/Teknis"
        int jumlah "Kuantitas Barang"
        varchar satuan "Pcs | Unit | Set"
        timestamp created_at "Waktu Barang Didaftarkan"
        timestamp updated_at "Waktu Spesifikasi Diperbarui"
    }

    PROGRES_PENGERJAAN {
        varchar id_progres PK "ID Unik Progres Pengerjaan"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar id_user_produksi FK "ID Operator Lapangan"
        timestamp tanggal_update "Waktu Riil Pengerjaan"
        varchar status_progres "Received | Process | Finished"
        varchar dokumentasi_progres "Path/URL File Foto Dokumentasi"
        text catatan_pengerjaan "Keterangan Kondisi Pekerjaan"
        timestamp created_at "Waktu Catatan Progres Dibuat"
        timestamp updated_at "Waktu Catatan Progres Diperbarui"
    }

    NOTA_PEMBAYARAN {
        varchar id_nota PK "ID Unik Nota (Auto-generated)"
        varchar id_work_order FK "Relasi ke Work Order"
        varchar id_user_admin FK "ID Admin Penerbit Nota"
        date tanggal_nota "Tanggal Penerbitan Faktur"
        decimal rincian_biaya "Rincian Biaya Jasa & Bahan"
        decimal total_biaya "Total Akhir Tagihan"
        varchar status_pembayaran "Belum Bayar | DP | Lunas"
        varchar bukti_pembayaran "Path/URL File Bukti Transfer"
        timestamp created_at "Waktu Nota Dibuat"
        timestamp updated_at "Waktu Status Pembayaran Diperbarui"
    }
```

---

## 2. 📐 Panduan Penataan di Draw.io Agar Tidak Bertabrakan (*3-Tier Layout*)

Saat mengimpor ERD ke Draw.io, sistem bawaan terkadang menempatkan tabel secara acak sehingga garis relasi tampak bertabrakan. Untuk tampilan diagram yang rapi, profesional, dan mudah dibaca penguji, susun posisi tabel menggunakan tata letak 3 tingkat (*3-Tier Grid Layout*):

```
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

- **Tingkat 1 (Atas)**: Tempatkan tabel master `PELANGGAN` di kiri atas dan `USERS` di kanan atas.
- **Tingkat 2 (Tengah)**: Tempatkan entitas transaksi sentral `WORK_ORDERS` tepat di tengah layar.
- **Tingkat 3 (Bawah)**: Tempatkan tiga entitas detail berjejer horizontal dari kiri ke kanan:
  1. Kiri Bawah: `BARANG`
  2. Tengah Bawah: `PROGRES_PENGERJAAN`
  3. Kanan Bawah: `NOTA_PEMBAYARAN`

Dengan susunan ini, semua garis kardinalitas mengalir searah dari atas ke bawah tanpa ada garis yang saling memotong (*zero overlapping connectors*).

---

## 3. Kamus Data & Deskripsi Atribut (Data Dictionary)

Berdasarkan tabel Kebutuhan Data pada Bab 4.1 dokumen SRS:

### 1. Entitas `USERS` (Pengguna Sistem Internal)
- `id_user` (VARCHAR(20), PK): Nomor induk / kode identifikasi unik untuk setiap pegawai.
- `username` (VARCHAR(50), UNIQUE): Kredensial masuk ke sistem.
- `password` (VARCHAR(255)): Kata sandi yang diamankan menggunakan fungsi hash (*bcrypt*).
- `nama_lengkap` (VARCHAR(100)): Nama staf bengkel yang bertugas.
- `role` (VARCHAR(20)): Hak akses peran: **Admin**, **Marketing**, atau **Produksi**.
- `created_at` (TIMESTAMP): Waktu akun pertama kali didaftarkan.
- `updated_at` (TIMESTAMP): Waktu terakhir data akun diperbarui.

### 2. Entitas `PELANGGAN`
- `id_pelanggan` (VARCHAR(20), PK): Kode identifikasi unik pelanggan.
- `nama_pelanggan` (VARCHAR(100)): Nama perorangan atau nama perusahaan pemesan jasa bubut.
- `nomor_telepon` (VARCHAR(20)): Nomor telepon aktif pelanggan untuk integrasi notifikasi dan layanan kontak *Send Gateway API*.
- `alamat_pelanggan` (TEXT): Alamat fisik pelanggan.
- `created_at` (TIMESTAMP): Waktu pertama kali data pelanggan disimpan.
- `updated_at` (TIMESTAMP): Waktu terakhir profil/kontak diperbarui.

### 3. Entitas `WORK_ORDERS` (Pesanan Kerja Utama)
- `id_work_order` (VARCHAR(30), PK): Kode unik pesanan kerja yang digenerate otomatis oleh sistem (misal: `WO-2026-001`).
- `id_pelanggan` (VARCHAR(20), FK): Kunci tamu yang menghubungkan pesanan ke tabel `PELANGGAN`.
- `id_user` (VARCHAR(20), FK): Kunci tamu ke staf Admin/Marketing yang mencatat pesanan.
- `tanggal_wo` (DATE): Tanggal saat pesanan kerja didaftarkan.
- `status_wo` (VARCHAR(30)): Status keseluruhan (*Menunggu, Sedang Dikerjakan, Siap Diambil, Selesai*).
- `total_estimasi_biaya` (DECIMAL(12,2)): Estimasi biaya pengerjaan awal.
- `qr_code_tracking` (VARCHAR(255)): Path berkas gambar QR Code pelacakan yang dibuat 1 kali di awal.
- `qr_token` (VARCHAR(100)): Token unik terenkripsi untuk keamanan akses tracking mandiri.
- `created_at` (TIMESTAMP): Waktu pendaftaran pesanan kerja.
- `updated_at` (TIMESTAMP): **Waktu pembaruan status pengerjaan terakhir**. Menjadi tolok ukur utama sistem tracking untuk mengetahui riwayat terbaru dari siklus hidup pesanan.

### 4. Entitas `BARANG` (Spesifikasi Benda Kerja)
- `id_barang` (VARCHAR(30), PK): Kode unik barang yang diproses.
- `id_work_order` (VARCHAR(30), FK): Kunci tamu ke dokumen pesanan induk.
- `nama_barang` (VARCHAR(100)): Nama komponen/benda kerja (misal: Poros Bubut, Gear Custom, Flange).
- `spesifikasi_barang` (TEXT): Rincian spesifikasi teknis barang (dimensi diameter, toleransi, jenis material).
- `jumlah` (INT): Jumlah fisik barang yang diproduksi.
- `satuan` (VARCHAR(20)): Satuan kuantitas (*Pcs, Unit, Set*).
- `created_at` (TIMESTAMP): Waktu data barang dimasukkan ke dalam pesanan.
- `updated_at` (TIMESTAMP): Waktu spesifikasi teknis atau jumlah barang terakhir diubah.

### 5. Entitas `PROGRES_PENGERJAAN` (Pelacakan Tahapan Kerja)
- `id_progres` (VARCHAR(30), PK): Kode unik riwayat tahapan pengerjaan.
- `id_work_order` (VARCHAR(30), FK): Kunci tamu ke pesanan yang sedang diproses.
- `id_user_produksi` (VARCHAR(20), FK): Kunci tamu ke operator bagian produksi yang memperbarui status.
- `tanggal_update` (TIMESTAMP): Waktu riil saat status fisik pengerjaan diperbarui di bengkel.
- `status_progres` (VARCHAR(50)): Tahapan pekerjaan terkini (*Received / Process / Finished*).
- `dokumentasi_progres` (VARCHAR(255)): Alamat penyimpanan berkas foto pengerjaan di server.
- `catatan_pengerjaan` (TEXT): Keterangan teknis dari operator bengkel bubut.
- `created_at` (TIMESTAMP): Waktu pencatatan progres dibuat di sistem.
- `updated_at` (TIMESTAMP): Waktu terakhir catatan atau dokumentasi progres diperbarui.

### 6. Entitas `NOTA_PEMBAYARAN` (Faktur / Tagihan)
- `id_nota` (VARCHAR(30), PK): Kode unik faktur pembayaran (misal: `INV-2026-001`).
- `id_work_order` (VARCHAR(30), FK): Kunci tamu ke pesanan kerja yang telah selesai.
- `id_user_admin` (VARCHAR(20), FK): Kunci tamu ke staf Admin yang menerbitkan nota.
- `tanggal_nota` (DATE): Tanggal nota diterbitkan.
- `rincian_biaya` (DECIMAL(12,2)): Rincian biaya jasa pengerjaan dan bahan baku.
- `total_biaya` (DECIMAL(12,2)): Total nominal tagihan akhir.
- `status_pembayaran` (VARCHAR(30)): Status pelunasan (*Belum Bayar, Uang Muka / DP, Lunas*).
- `bukti_pembayaran` (VARCHAR(255)): Berkas unggahan bukti transfer pembayaran dari pelanggan.
- `created_at` (TIMESTAMP): Waktu penerbitan nota pertama kali.
- `updated_at` (TIMESTAMP): Waktu terakhir status pelunasan pembayaran diperbarui oleh Admin.

---

## 4. Kardinalitas dan Aturan Bisnis (*Business Rules*)

1. **`PELANGGAN` ke `WORK_ORDERS` (1:N)**: Satu pelanggan dapat memiliki banyak pesanan kerja, namun setiap *Work Order* wajib tercatat atas nama tepat satu pelanggan.
2. **`WORK_ORDERS` ke `BARANG` (1:N - Komposisi)**: Satu *Work Order* terdiri atas satu atau lebih benda kerja. Jika dokumen *Work Order* dihapus, seluruh data barang di dalamnya ikut terhapus (*Cascade*).
3. **`WORK_ORDERS` ke `PROGRES_PENGERJAAN` (1:N)**: Satu pesanan memiliki riwayat pembaruan progres beruntun dari waktu ke waktu.
4. **`WORK_ORDERS` ke `NOTA_PEMBAYARAN` (1:0..1)**: Satu *Work Order* yang rampung dikerjakan akan menghasilkan tepat satu dokumen nota tagihan.
5. **`USERS` ke Transaksi Kerja**:
   - Staf Admin/Marketing menginput data `WORK_ORDERS`.
   - Operator Produksi mencatat setiap `PROGRES_PENGERJAAN`.
   - Staf Admin menerbitkan dan memvalidasi `NOTA_PEMBAYARAN`.
