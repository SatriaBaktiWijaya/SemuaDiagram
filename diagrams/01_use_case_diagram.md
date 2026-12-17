# 01. Use Case Diagram — Sistem Informasi PT Alexander Cipta Karya

Diagram Use Case ini memodelkan 7 fungsionalitas utama (`UC-01` s.d. `UC-07`) Sistem Informasi Work Order dan Tracking Progress PT Alexander Cipta Karya (SRS-BUBUT) berdasarkan **Tabel 4.1 (Pemetaan FR ke Use Case)**, **Tabel 4.2 (Matriks Use Case)**, dan **Bab 4.2 (Pemodelan Analisis)** dokumen SRS terbaru.

> **Sinkronisasi Terbaru:**
> - **Admin** terhubung ke `UC-03: Mengelola Progress` untuk peran verifikasi dan penyelesaian akhir (*end progress*).
> - Arah relasi `<<extend>>` diperbaiki dari use case perluasan (`UC-05: Mencari Work Order`) menuju use case dasar (`UC-02: Melakukan CRUD Work Order`).
> - Fitur konsultasi internal/langsung telah dihapus sesuai Revisi K; pengiriman tautan pelacakan melalui **Send Gateway API** (`FR-010`) dipetakan pada `UC-06: Mengenerate QR Code` (`<<include>>` dari `UC-02`).

---

## 🌟 OPSI 1: Kode PlantUML (Langsung Jadi Stickman Asli di Draw.io — Direkomendasikan)
> **💡 Cara Pakai di Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin (*copy*) kode di bawah ini dan tempel (*paste*), lalu klik **Insert**.
> 4. Seluruh aktor otomatis berwujud **Stickman (UML Actor)** lengkap dengan oval use case dan panah `<<include>>` / `<<extend>>`.

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam actorStyle awesome
skinparam packageStyle rectangle
skinparam nodesep 25
skinparam ranksep 70
skinparam usecase {
  BackgroundColor White
  BorderColor #2C3E50
  ArrowColor #2C3E50
}

' Aktor sisi kiri (terurut atas ke bawah agar 0 persilangan)
actor "Marketing\n(3 Pengguna)" as Marketing
actor "Produksi\n(45 Pengguna)" as Produksi
actor "Pelanggan / Customer\n(Publik)" as Customer

' Aktor sisi kanan (Admin sendiri agar 0 persilangan)
actor "Admin\n(10 Pengguna)" as Admin

rectangle "Sistem Informasi Work Order & Tracking Progress\nPT Alexander Cipta Karya" {
  usecase "UC-06: Mengenerate QR Code" as UC6
  usecase "UC-02: Melakukan CRUD Work Order" as UC2
  usecase "UC-05: Mencari Work Order" as UC5
  usecase "UC-01: Melakukan Login" as UC1
  usecase "UC-03: Mengelola Progress" as UC3
  usecase "UC-07: Membuat Nota" as UC7
  usecase "UC-04: Melihat Progress" as UC4

  ' Kunci urutan vertikal 1 kolom agar tidak ada garis menembus oval
  UC6 -[hidden]down- UC2
  UC2 -[hidden]down- UC5
  UC5 -[hidden]down- UC1
  UC1 -[hidden]down- UC3
  UC3 -[hidden]down- UC7
  UC7 -[hidden]down- UC4

  ' Relasi internal antar use case (bersebelahan langsung, 0 silang)
  UC2 .up.> UC6 : <<include>>
  UC5 .up.> UC2 : <<extend>>
}

' Kunci urutan vertikal aktor sisi kiri
Marketing -[hidden]down- Produksi
Produksi -[hidden]down- Customer

' Relasi aktor sisi kiri (-->)
Marketing --> UC2
Marketing --> UC5
Marketing --> UC1

Produksi --> UC1
Produksi --> UC3

Customer --> UC4

' Relasi aktor sisi kanan (<-- agar Admin otomatis di kanan, panah tetap dari Admin ke UC)
UC2 <-- Admin
UC5 <-- Admin
UC1 <-- Admin
UC3 <-- Admin
UC7 <-- Admin
@enduml
```

---

## 🌟 OPSI 2: Kode Mermaid Resmi Use Case (`usecase-beta` dengan Stickman)
> **💡 Cara Pakai di Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **Mermaid**.
> 3. Salin kode di bawah ini dan klik **Insert**.

```mermaid
usecase-beta
    direction LR

    actor Admin("Admin")
    actor Marketing("Marketing")
    actor Produksi("Produksi")
    actor Customer("Pelanggan")

    systemBoundary "Sistem Informasi Work Order & Tracking Progress PT Alexander Cipta Karya"
        UC1("UC-01: Melakukan Login")
        UC2("UC-02: Melakukan CRUD Work Order")
        UC3("UC-03: Mengelola Progress")
        UC4("UC-04: Melihat Progress")
        UC5("UC-05: Mencari Work Order")
        UC6("UC-06: Mengenerate QR Code")
        UC7("UC-07: Membuat Nota")
    end

    Admin --> UC1
    Admin --> UC2
    Admin --> UC3
    Admin --> UC5
    Admin --> UC7

    Marketing --> UC1
    Marketing --> UC2
    Marketing --> UC5

    Produksi --> UC1
    Produksi --> UC3

    Customer --> UC4

    UC2 ..> : include UC6
    UC5 ..> : extend UC2
```

---

## 🌟 OPSI 3: Kode Mermaid Flowchart (Versi Visual dengan Ikon Orang)

```mermaid
flowchart LR
    %% Definisi Aktor Sisi Kiri (terurut atas ke bawah agar 0 persilangan)
    subgraph Kiri [" "]
        direction TB
        Marketing["👤<br/><b>Marketing</b><br/>(3 Pengguna)"]
        Produksi["👤<br/><b>Produksi</b><br/>(45 Pengguna)"]
        Customer["👤<br/><b>Pelanggan / Customer</b><br/>(Publik / Tamu)"]
    end

    %% Batasan Sistem (1 kolom terurut atas ke bawah)
    subgraph Sistem ["Sistem Informasi Work Order & Tracking Progress PT Alexander Cipta Karya"]
        direction TB
        UC6(["UC-06: Mengenerate QR Code"])
        UC2(["UC-02: Melakukan CRUD Work Order"])
        UC5(["UC-05: Mencari Work Order"])
        UC1(["UC-01: Melakukan Login"])
        UC3(["UC-03: Mengelola Progress"])
        UC7(["UC-07: Membuat Nota"])
        UC4(["UC-04: Melihat Progress"])
    end

    %% Definisi Aktor Sisi Kanan (Admin sendiri agar 0 persilangan)
    subgraph Kanan [" "]
        direction TB
        Admin["👤<br/><b>Admin</b><br/>(10 Pengguna)"]
    end

    %% Relasi Aktor Sisi Kiri ke Use Case
    Marketing --- UC2
    Marketing --- UC5
    Marketing --- UC1

    Produksi --- UC1
    Produksi --- UC3

    Customer --- UC4

    %% Relasi Use Case ke Aktor Sisi Kanan (Admin)
    UC2 --- Admin
    UC5 --- Admin
    UC1 --- Admin
    UC3 --- Admin
    UC7 --- Admin

    %% Relasi Antar Use Case (Include & Extend)
    UC2 -.->|&lt;&lt;include&gt;&gt;| UC6
    UC5 -.->|&lt;&lt;extend&gt;&gt;| UC2

    %% Styling
    classDef actorStyle fill:#E3F2FD,stroke:#1565C0,stroke-width:2px,color:#0D47A1,font-size:13px;
    classDef usecaseStyle fill:#FFFFFF,stroke:#37474F,stroke-width:2px,color:#263238,font-size:12px;
    classDef includeStyle fill:#FFF8E1,stroke:#FFA000,stroke-width:1.5px,color:#5D4037,stroke-dasharray: 4 4;
    classDef systemStyle fill:#FAFAFA,stroke:#90A4AE,stroke-width:2px,color:#37474F;

    class Produksi,Customer,Admin,Marketing actorStyle;
    class UC1,UC2,UC3,UC4,UC7 usecaseStyle;
    class UC5,UC6 includeStyle;
    class Sistem systemStyle;
```

---

## Matriks Pemetaan Use Case dan Aktor (Berdasarkan Tabel 4.1 & Tabel 4.2 SRS)

| Kode UC | Kode FR | Nama Use Case | Admin | Marketing | Produksi | Pelanggan | Keterangan Hubungan |
|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---|
| **UC-01** | FR-002 | Melakukan Login | **X** | **X** | **X** | - | Otentikasi hak akses sesuai peran (*role-based*) |
| **UC-02** | FR-003 | Melakukan CRUD Work Order | **X** | **X** | - | - | Tambah, ubah, hapus, dan lihat data pesanan kerja |
| **UC-03** | FR-004, FR-005 | Mengelola Progress | **X** | - | **X** | - | Produksi memperbarui progres & foto; Admin melakukan *end progress* |
| **UC-04** | FR-006, FR-008 | Melihat Progress | - | - | - | **X** | Pelanggan melihat progres/nota & mengunggah bukti pembayaran via QR/tautan tanpa login |
| **UC-05** | FR-007 | Mencari Work Order | **X** | **X** | - | - | `<<extend>>` menuju `UC-02` (pencarian kata kunci ID WO / nama pelanggan) |
| **UC-06** | FR-001, FR-010 | Mengenerate QR Code | **X** | **X** | - | - | `<<include>>` otomatis dari `UC-02` saat WO baru dibuat + pengiriman tautan via Send Gateway API |
| **UC-07** | FR-009 | Membuat Nota | **X** | - | - | - | Admin membuat nota pembayaran (PDF/cetak) dan memvalidasi bukti pembayaran pelanggan |
