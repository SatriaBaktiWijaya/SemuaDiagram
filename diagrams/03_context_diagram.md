# 03. Context Diagram (Diagram Konteks / DFD Level 0) — Sistem Informasi PT Alexander Cipta Karya

Diagram Konteks (*Context Diagram* / DFD Level 0) ini menggambarkan batasan sistem (*system boundary*), seluruh terminator yang berinteraksi langsung dengan sistem, serta aliran data masuk (*input*) dan aliran informasi keluar (*output*) sesuai **Bab 1.2**, **Subbab 1.3.2**, **Tabel 1.1**, **Bab 4.5**, dan **Tabel 5.2** dokumen SRS terbaru.

> **Sinkronisasi Terbaru:**
> - **Operator Produksi**: Aliran *Konfirmasi Penyelesaian Pekerjaan* dihapus (dipindahkan menjadi *End Progress* oleh Admin).
> - **Admin Bengkel**: Ditambahkan aliran masuk *Konfirmasi Penyelesaian Akhir (End Progress)* & *Keputusan Validasi Bukti Pembayaran (DP / Lunas / Ditolak)*, serta aliran keluar *Riwayat Progres & Foto Dokumentasi* & *Data Nota & Berkas Bukti Pembayaran Pelanggan*.
> - **Pelanggan / Customer**: Fitur konsultasi/bantuan langsung dihapus (Revisi F & K, Subbab 1.3.2); digantikan dengan aliran masuk *Berkas Bukti Pembayaran* serta aliran keluar *Tautan Pelacakan Pesanan (via Send Gateway API)* dan *Status Validasi Pembayaran*.
> - Tata letak menggunakan **`flowchart LR`** agar seluruh label panah terpisah rapi dan **tidak saling bertumpuk** saat diimpor ke Draw.io.

---

## 1. Kode Mermaid (Siap Di-import ke Draw.io)

> **Cara Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **Mermaid**.
> 3. Salin (*copy*) kode di dalam blok di bawah ini dan tempel (*paste*) ke Draw.io.
> 4. Klik **Insert**.

```mermaid
flowchart LR
    %% 1. Kelompok Pengguna Internal Perusahaan (Kiri)
    subgraph Pengguna_Internal ["Pengguna Internal Perusahaan"]
        direction TB
        Admin["Admin Bengkel"]
        Marketing["Tim Marketing"]
        Produksi["Operator Produksi"]
    end

    %% Entitas Sentral (Tengah)
    SistemCentral(("0.0<br/><b>Sistem Informasi Work Order<br/>& Tracking Progress</b><br/>PT Alexander Cipta Karya"))

    %% 2 & 3. Kelompok Eksternal (Kanan)
    subgraph Pihak_Eksternal ["Pengguna & Layanan Eksternal"]
        direction TB
        subgraph Pengguna_Eksternal ["Pengguna Eksternal"]
            Pelanggan["Pelanggan / Customer"]
        end
        subgraph Layanan_Eksternal ["Layanan Eksternal (Third-Party Gateway)"]
            SendGatewayAPI["Send Gateway API<br/>(Gateway Pengiriman Tautan Pelacakan)"]
        end
    end

    %% Aliran Data Admin Bengkel
    Admin -->|"1. Kredensial Login<br/>2. Data WO (CRUD) & Kata Kunci Cari<br/>3. Konfirmasi End Progress<br/>4. Rincian Biaya & Pembuatan Nota<br/>5. Validasi Bukti Bayar (DP/Lunas/Ditolak)"| SistemCentral
    SistemCentral -->|"1. Status Login & Hak Akses<br/>2. Daftar, Detail & Hasil Pencarian WO<br/>3. Riwayat Progres & Foto Dokumentasi<br/>4. Nota (PDF/Print) & Bukti Bayar Pelanggan"| Admin

    %% Aliran Data Tim Marketing
    Marketing -->|"1. Kredensial Login<br/>2. Data Pelanggan & WO Baru/Edit<br/>3. Kata Kunci Pencarian WO"| SistemCentral
    SistemCentral -->|"1. Status Login & Hak Akses<br/>2. Daftar & Detail Data WO<br/>3. Berkas Gambar / Link QR Tracking"| Marketing

    %% Aliran Data Operator Produksi
    Produksi -->|"1. Kredensial Login<br/>2. Pembaruan Status Progres Kerja<br/>3. Berkas Foto / Dokumentasi Pengerjaan"| SistemCentral
    SistemCentral -->|"1. Status Login & Hak Akses<br/>2. Daftar WO yang Sedang Dikerjakan<br/>3. Notifikasi Berhasil Update Progres"| Produksi

    %% Aliran Data Pelanggan (Pengguna Eksternal)
    Pelanggan -->|"1. Scan QR Code / Akses URL Pelacakan<br/>2. Berkas Bukti Pembayaran"| SistemCentral
    SistemCentral -->|"1. Tautan Pelacakan (via Send Gateway API)<br/>2. Status Progres Terkini & Foto Dokumentasi<br/>3. Rincian Biaya, Nota & Status Validasi Bayar"| Pelanggan

    %% Aliran Layanan Eksternal (Send Gateway API)
    SistemCentral -->|"Request Pengiriman Tautan Tracking<br/>(No. Telp Pelanggan, URL Pelacakan)"| SendGatewayAPI
    SendGatewayAPI -->|"Respon Status Pengiriman<br/>(Success / Failed / Timeout)"| SistemCentral

    %% Styling Warna dan Bentuk
    classDef systemProcess fill:#E3F2FD,stroke:#1565C0,stroke-width:3px,font-size:14px,color:#0D47A1;
    classDef internalEntity fill:#FFF3E0,stroke:#E65100,stroke-width:2px,font-size:12px,font-weight:bold,color:#BF360C;
    classDef externalUser fill:#E8F5E9,stroke:#2E7D32,stroke-width:2px,font-size:12px,font-weight:bold,color:#1B5E20;
    classDef externalService fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,font-size:12px,font-weight:bold,color:#311B92;

    class SistemCentral systemProcess;
    class Admin,Marketing,Produksi internalEntity;
    class Pelanggan externalUser;
    class SendGatewayAPI externalService;
```

---

## 2. Tabel Rincian Aliran Data (Data Flow Breakdown)

### A. Aliran Data Masuk (*Input Flows*)

| Entitas Asal | Kelompok Entitas | Nama Aliran Data (*Data Input*) | Deskripsi / Parameter Data |
|:---|:---|:---|:---|
| **Admin Bengkel** | Pengguna Internal | Kredensial Login | `username`, `password` |
| | | Input/Update/Hapus Work Order & Pencarian | Data pelanggan, item barang, `status_wo`, kata kunci pencarian |
| | | Konfirmasi Penyelesaian Akhir (*End Progress*) | Verifikasi kelengkapan hasil Produksi dan pengesahan `status_wo = Selesai` |
| | | Data Rincian Biaya & Pembuatan Nota | `id_work_order`, `rincian_biaya` (Text), konfirmasi penerbitan nota |
| | | Keputusan Validasi Bukti Pembayaran | Keputusan validasi bukti transfer pelanggan (`DP`, `Lunas`, atau `Ditolak`) |
| **Tim Marketing** | Pengguna Internal | Kredensial Login | `username`, `password` |
| | | Pembuatan / Pembaruan Work Order | Data pelanggan (`nama`, `nomor_telepon`, `alamat`), item barang pesanan |
| | | Kata Kunci Pencarian WO | Parameter teks pencarian (ID WO / Nama Pelanggan) |
| **Operator Produksi** | Pengguna Internal | Kredensial Login | `username`, `password` |
| | | Pembaruan Status Progres Kerja | `id_work_order`, `status_progres` (`Antrean`/`Proses`/`Selesai`), catatan pengerjaan |
| | | Dokumentasi Pengerjaan | Berkas foto/dokumen kondisi fisik pengerjaan barang |
| **Pelanggan** | Pengguna Eksternal | Scan QR Code / Akses URL Pelacakan | Parameter `qr_token` unik tanpa perlu login |
| | | Berkas Bukti Pembayaran | File unggahan bukti transfer pembayaran (termasuk unggah ulang jika ditolak) |
| **Send Gateway API** | Layanan Eksternal | Respon Status Pengiriman | Status callback HTTP/API (`Success`, `Failed`, atau `Timeout`) |

---

### B. Aliran Data Keluar (*Output Flows*)

| Entitas Tujuan | Kelompok Entitas | Nama Aliran Data (*Data Output*) | Deskripsi / Manfaat Informasi |
|:---|:---|:---|:---|
| **Admin Bengkel** | Pengguna Internal | Status Login & Dashboard | Otorisasi sesi sesuai peran Admin |
| | | Daftar, Detail & Hasil Pencarian WO | Data pesanan aktif dan arsip |
| | | Riwayat Progres & Foto Dokumentasi | Bahan verifikasi untuk pengesahan *end progress* (Tabel 5.2 No. 2) |
| | | Dokumen Nota (PDF/Print) & Bukti Bayar Pelanggan | Faktur tagihan resmi serta berkas bukti transfer untuk divalidasi |
| **Tim Marketing** | Pengguna Internal | Status Login & Dashboard | Otorisasi sesi sesuai peran Marketing |
| | | Daftar & Detail Data WO | Informasi pesanan untuk koordinasi pelayanan pelanggan |
| | | Berkas Gambar / Link QR Code Tracking | QR Code siap unduh/salin manual (fallback jika API gagal) |
| **Operator Produksi** | Pengguna Internal | Status Login & Dashboard | Otorisasi sesi sesuai peran Produksi |
| | | Daftar WO yang Sedang Dikerjakan | Antrean tugas pengerjaan barang di bengkel |
| | | Notifikasi Berhasil Update Progres | Konfirmasi penyimpanan catatan & foto progres |
| **Pelanggan** | Pengguna Eksternal | Tautan Pelacakan Pesanan | Link pelacakan pesanan yang dikirim melalui Send Gateway API |
| | | Status Progres Terkini & Foto Dokumentasi | Transparansi perkembangan pengerjaan barang tanpa login |
| | | Rincian Biaya, Nota & Status Validasi Pembayaran | Detail tagihan serta status validasi (`Belum Bayar`/`Menunggu Validasi`/`DP`/`Lunas`/`Ditolak`) |
| **Send Gateway API** | Layanan Eksternal | Request Pengiriman Tautan Pelacakan | Payload nomor telepon pelanggan dan URL tracking berisi `qr_token` |
