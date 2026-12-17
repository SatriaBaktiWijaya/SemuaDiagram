# 📋 Master Kumpulan Semua Diagram (All-in-One)
### Sistem Informasi Work Order & Tracking Progress — PT Alexander Cipta Karya (SRS-BUBUT 2026)

> **💡 Petunjuk Cepat Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Untuk blok `plantuml` (Utility Tree, Use Case Opsi A, Activity Diagrams, Sequence Diagrams): klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Untuk blok `mermaid` (Use Case Opsi B/C, Class Diagram, Context Diagram, ERD): klik **Arrange** > **Insert** > **Advanced** > **Mermaid...**.
> 4. Salin (*copy*) kode di dalam blok yang diinginkan, tempel (*paste*), lalu klik **Insert**.

---

## 📑 Daftar Isi Cepat

0. [00. Utility Tree (Gambar 2.1 / Tabel 2.11)](#00-utility-tree-gambar-21--tabel-211)
1. [01. Use Case Diagram (Gambar 4.1)](#01-use-case-diagram-gambar-41)
2. [02. Class Diagram (Gambar 4.12)](#02-class-diagram-gambar-412)
3. [03. Context Diagram / DFD Level 0 (Gambar 4.13)](#03-context-diagram--dfd-level-0-gambar-413)
4. [04. Entity Relationship Diagram / ERD (Gambar 4.14)](#04-entity-relationship-diagram--erd-gambar-414)
5. **Activity Diagrams (Bab 4.3 — Gambar 4.2 s.d. 4.11)**:
   - [5.1 AD-01: Melakukan Login](#51-ad-01-melakukan-login)
   - [5.2A AD-02A: Tambah Work Order (Create)](#52a-ad-02a-tambah-work-order-create)
   - [5.2B AD-02B: Ubah Work Order (Update)](#52b-ad-02b-ubah-work-order-update)
   - [5.2C AD-02C: Hapus Work Order (Delete)](#52c-ad-02c-hapus-work-order-delete)
   - [5.2D AD-02D: Lihat Detail Work Order (Read)](#52d-ad-02d-lihat-detail-work-order-read)
   - [5.3 AD-03: Mengelola Progress (Produksi & End Progress Admin)](#53-ad-03-mengelola-progress-produksi--end-progress-admin)
   - [5.4 AD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran](#54-ad-04-melihat-progress-nota--unggah-bukti-pembayaran)
   - [5.5 AD-05: Mencari Work Order](#55-ad-05-mencari-work-order)
   - [5.6 AD-06: Mengenerate QR Code & Send Gateway API](#56-ad-06-mengenerate-qr-code--send-gateway-api)
   - [5.7 AD-07: Membuat Nota & Validasi Bukti Pembayaran](#57-ad-07-membuat-nota--validasi-bukti-pembayaran)
6. **Sequence Diagrams (Bab 4.7 — Gambar 4.15 s.d. 4.21)**:
   - [6.1 SD-01: Melakukan Login](#61-sd-01-melakukan-login)
   - [6.2 SD-02: Melakukan CRUD Work Order & Auto QR](#62-sd-02-melakukan-crud-work-order--auto-qr)
   - [6.3 SD-03: Mengelola Progress & End Progress Admin](#63-sd-03-mengelola-progress--end-progress-admin)
   - [6.4 SD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran](#64-sd-04-melihat-progress-nota--unggah-bukti-pembayaran)
   - [6.5 SD-05: Mencari Work Order](#65-sd-05-mencari-work-order)
   - [6.6 SD-06: Mengenerate QR Code & Send Gateway API](#66-sd-06-mengenerate-qr-code--send-gateway-api)
   - [6.7 SD-07: Membuat Nota & Validasi Bukti Pembayaran](#67-sd-07-membuat-nota--validasi-bukti-pembayaran)

---

## 00. Utility Tree (Gambar 2.1 / Tabel 2.11)

```plantuml
@startmindmap
skinparam shadowing false
<style>
mindmapDiagram {
  node {
    BackgroundColor #F8FAFC
    LineColor #64748B
    FontColor #0F172A
    RoundCorner 12
  }
}
</style>

*[#EDE7F6] **Utility Tree**\nSistem Informasi Work Order\n& Tracking Progress
**[#F1F5F9] **Security**
***[#E0F2FE] Authentication & Authorization
****[#FEE2E2] **(H, H)**\nPengguna tidak terautentikasi atau staf di luar hak aksesnya mencoba mengakses fitur/URL terbatas saat operasional normal;\nsistem menolak 100% akses lintas role, mewajibkan login untuk seluruh fitur internal,\ndan membatasi akses publik pelanggan via token QR (hanya baca progres/nota & unggah bukti pembayaran).\n//Ref: FR-002, FR-006, NFR-003, QA-03, ASR-01//
**[#F1F5F9] **Reliability**
***[#E0F2FE] Failure-Free Operation & Data Integrity
****[#FEE2E2] **(H, H)**\nAdmin, Marketing, Produksi, atau Pelanggan menyimpan data Work Order, mengunggah foto progres,\nmembuat nota, atau mengunggah/memvalidasi bukti pembayaran saat operasional normal;\nsistem memvalidasi dan menyimpan transaksi dengan 0% data loss dan kegagalan simpan <= 0,1%.\n//Ref: FR-003, FR-004, FR-009, NFR-004, QA-04, ASR-02//
**[#F1F5F9] **Performance**
***[#E0F2FE] Response Time & Concurrency
****[#FEF3C7] **(H, M)**\nHingga 60 pengguna bersamaan (staf internal dan pelanggan) mengakses halaman, mencari WO,\natau memindai QR Code pada beban puncak;\nsistem menampilkan data dalam waktu <= 2 detik.\n//Ref: FR-006, FR-007, NFR-002, QA-02, ASR-03//
**[#F1F5F9] **Availability**
***[#E0F2FE] Uptime & Failure Recovery
****[#FEF3C7] **(H, M)**\nLayanan web (Nginx/Laravel) atau basis data MySQL mengalami kegagalan mendadak pada jam operasional;\nsistem mencatat log error dan layanan pulih dengan MTTR <= 30 menit serta uptime >= 99%.\n//Ref: NFR-005, QA-05, ASR-04, Subbab 5.4//
**[#F1F5F9] **Maintainability (Modifiability)**
***[#E0F2FE] Modifiability & Extensibility
****[#FEF3C7] **(M, H)**\nPerusahaan meminta perubahan minor pada field Work Order atau format nota saat pengembangan/pemeliharaan;\npengembang mengubah modul terlokalisasi dan mengujinya dalam <= 2 person-days tanpa merusak modul lain.\n//Ref: NFR-007, QA-07, ASR-05//
**[#F1F5F9] **Usability**
***[#E0F2FE] Operability & Learnability
****[#DCFCE7] **(H, L)**\nPelanggan memindai QR Code pada kondisi normal dan melihat progres dalam <= 3 langkah tanpa login;\nstaf baru mampu mengoperasikan alur utama setelah pelatihan <= 1 hari kerja.\n//Ref: FR-001, FR-006, NFR-001, QA-01, ASR-06//
**[#F1F5F9] **Compatibility (Portability)**
***[#E0F2FE] Browser Compatibility
****[#DCFCE7] **(M, L)**\nStaf dan pelanggan mengakses aplikasi melalui Chrome, Firefox, Edge di Windows 10/11 atau browser smartphone;\n100% fitur utama tampil dan berfungsi konsisten.\n//Ref: NFR-006, QA-06//
@endmindmap
```

---

## 01. Use Case Diagram (Gambar 4.1)

### 🌟 Opsi A: PlantUML (Stickman Asli Draw.io — Direkomendasikan)

```plantuml
@startuml
left to right direction
skinparam shadowing false
skinparam actorStyle awesome
skinparam packageStyle rectangle
skinparam nodesep 28
skinparam ranksep 75
skinparam usecase {
  BackgroundColor White
  BorderColor #2C3E50
  ArrowColor #2C3E50
}

actor "Marketing\n(3 Pengguna)" as Marketing
actor "Produksi\n(45 Pengguna)" as Produksi
actor "Pelanggan / Customer\n(Publik)" as Customer
actor "Admin\n(10 Pengguna)" as Admin

rectangle "Sistem Informasi Work Order & Tracking Progress\nPT Alexander Cipta Karya" {
  usecase "UC-02: Melakukan CRUD Work Order" as UC2
  usecase "UC-05: Mencari Work Order" as UC5
  usecase "UC-01: Melakukan Login" as UC1
  usecase "UC-03: Mengelola Progress" as UC3
  usecase "UC-07: Membuat Nota" as UC7
  usecase "UC-04: Melihat Progress" as UC4
  usecase "UC-06: Mengenerate QR Code" as UC6

  ' <<include>> horizontal ke kanan, <<extend>> vertikal ke atas (terpisah penuh, 0 tabrakan)
  UC2 ..> UC6 : <<include>>
  UC5 .> UC2 : <<extend>>
}

Marketing --> UC2
Marketing --> UC5
Marketing --> UC1

Produksi --> UC1
Produksi --> UC3

Customer --> UC4

' 3 strip (<---) menempatkan Admin tepat di luar kotak sistem di sisi kanan
UC2 <--- Admin
UC5 <--- Admin
UC1 <--- Admin
UC3 <--- Admin
UC7 <--- Admin
@enduml
```

### 🌟 Opsi B: Mermaid Resmi Use Case (`usecase-beta`)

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

### 🌟 Opsi C: Mermaid Flowchart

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

## 02. Class Diagram (Gambar 4.12)

### 🌟 Opsi A: PlantUML Rasio A4 Portrait (Tajam & Jelas di Word — Direkomendasikan)

```plantuml
@startuml
top to bottom direction
skinparam shadowing false
skinparam linetype polyline
skinparam defaultFontName Arial
skinparam defaultFontSize 13
skinparam classFontSize 14
skinparam classFontStyle bold
skinparam classAttributeFontSize 12
skinparam nodesep 18
skinparam ranksep 30
skinparam packageStyle rectangle
skinparam class {
  BackgroundColor White
  BorderColor #1E293B
  ArrowColor #334155
  HeaderBackgroundColor #EFF6FF
}

package "1. Controller Layer (MVC)" as CtrlPkg #F8FAFC {
  abstract class BaseController {
    #currentRequest : Request
    #session : SessionManager
    #validator : Validator
    +validate(rules) : Boolean
    +middleware(name) : Void
    +sendResponse(data, msg) : Response
  }

  class AuthController {
    -userModel : User
    -guard : String
    -maxLoginAttempts : Int
    -redirectPath : String
    +showLoginForm() : View
    +authenticate(request) : Response
    +logout() : Redirect
  }

  class WorkOrderController {
    -workOrderModel : WorkOrder
    -barangModel : Barang
    -pelangganModel : Pelanggan
    -qrService : QRCodeGenerator
    -sendGatewayService : SendGatewayService
    -fileStorage : FileStorage
    +index() / create() / show(id_wo)
    +store(request) / edit(id_wo)
    +update(request, id_wo)
    +destroy(id_wo) / search(keyword)
  }

  class ProgresController {
    -progresModel : ProgresPengerjaan
    -workOrderModel : WorkOrder
    -fileStorage : FileStorage
    -allowedFileTypes : String
    +index(id_wo) : View
    +updateProgress(request) : Response
    +uploadMedia(file) : String
    +completeProgress(id_wo) : Response
  }

  class TrackingController {
    -progresModel : ProgresPengerjaan
    -workOrderModel : WorkOrder
    -notaModel : NotaPembayaran
    -fileStorage : FileStorage
    -publicQrToken : String
    +trackByQR(qr_token) : View
    +showPublicProgress(qr_token) : View
    +uploadBuktiPembayaran(qr_token, file)
  }

  class NotaController {
    -notaModel : NotaPembayaran
    -workOrderModel : WorkOrder
    -pdfService : PDFGenerator
    -defaultPpnRate : Decimal
    +create(id_wo) / store(request)
    +validasiPembayaran(id_nota, status)
    +exportPDF(id_nota) / preview(id_nota)
  }

  BaseController <|-- AuthController
  BaseController <|-- WorkOrderController
  BaseController <|-- ProgresController
  AuthController -[hidden]down- TrackingController
  WorkOrderController -[hidden]down- NotaController
  BaseController <|-- TrackingController
  BaseController <|-- NotaController
}

package "2. Service Layer (DIP)" as SvcPkg #FFFBEB {
  class QRCodeGenerator {
    -storagePath : String
    +generateQRCode(id_wo) : String
  }
  class SendGatewayService {
    -apiEndpoint : String
    -apiKey : String
    +sendTrackingLink(no_telp, url_tracking)
  }
  class PDFGenerator {
    -templatePath : String
    +generateNotaPDF(nota) : File
  }
}

package "3. Model Layer (Domain & Eloquent ORM)" as ModPkg #F0FDF4 {
  abstract class BaseModel {
    #primaryKey : String
    #created_at : DateTime
    #updated_at : DateTime
    +save() : Boolean
    +delete() : Boolean
    +find(id) : Object
  }

  class User {
    -id_user : String
    -username : String
    -password : String
    -nama_lengkap : String
    -role : String
    +login(username, password) : Boolean
    +logout() : Void
    +getRole() : String
  }

  class Pelanggan {
    -id_pelanggan : String
    -nama_pelanggan : String
    -nomor_telepon : String
    -alamat_pelanggan : Text
    +tambahPelanggan() : Boolean
    +updateProfil() : Boolean
    +getRiwayatPesanan() : List<WorkOrder>
  }

  class WorkOrder {
    -id_work_order : String
    -tanggal_wo : Date
    -id_pelanggan : String
    -id_user : String
    -status_wo : String
    -total_estimasi_biaya : Decimal
    -qr_code_path : String
    -qr_token : String
    +createWO() / updateWO() / deleteWO()
    +searchWO(keyword) / getDetailWO()
  }

  class Barang {
    -id_barang : String
    -id_work_order : String
    -nama_barang : String
    -spesifikasi_barang : Text
    -jumlah : Integer
    -satuan : String
    +simpanBarang() : Boolean
    +updateBarang() : Boolean
    +deleteBarang() : Boolean
  }

  class ProgresPengerjaan {
    -id_progres : String
    -id_work_order : String
    -id_user_produksi : String
    -tanggal_update : DateTime
    -status_progres : String
    -dokumentasi_progres : String
    -catatan_pengerjaan : Text
    +tambahProgres() : Boolean
    +updateStatus() : Boolean
    +uploadDokumentasi(file) : String
    +getRiwayatProgres()
  }

  class NotaPembayaran {
    -id_nota : String
    -id_work_order : String
    -id_user_admin : String
    -tanggal_nota : Date
    -rincian_biaya : Text
    -total_biaya : Decimal
    -status_pembayaran : String
    -bukti_pembayaran : String
    +kalkulasiTotal() : Decimal
    +generateNotaPDF() : File
    +simpanBuktiPembayaran(filePath)
    +validasiPembayaran(status)
    +cetakNota() : Void
  }

  BaseModel <|-- User
  BaseModel <|-- Pelanggan
  BaseModel <|-- WorkOrder
  User -[hidden]down- Barang
  Pelanggan -[hidden]down- ProgresPengerjaan
  WorkOrder -[hidden]down- NotaPembayaran
  BaseModel <|-- Barang
  BaseModel <|-- ProgresPengerjaan
  BaseModel <|-- NotaPembayaran

  User "1" --> "0..*" WorkOrder : input
  Pelanggan "1" --> "1..*" WorkOrder : pesan
  WorkOrder "1" *-- "1..*" Barang : item
  WorkOrder "1" *-- "1..*" ProgresPengerjaan : tahapan
  User "1" --> "0..*" ProgresPengerjaan : update
  WorkOrder "1" -- "0..1" NotaPembayaran : nota
  User "1" --> "0..*" NotaPembayaran : terbit/validasi
}

' Paksa 3 layer bertumpuk vertikal (rasio A4 Portrait)
TrackingController -[hidden]down- QRCodeGenerator
NotaController -[hidden]down- PDFGenerator
QRCodeGenerator -[hidden]down- BaseModel
SendGatewayService -[hidden]down- BaseModel
PDFGenerator -[hidden]down- BaseModel

' Dependensi Controller -> Service
WorkOrderController ..> QRCodeGenerator
WorkOrderController ..> SendGatewayService
NotaController ..> PDFGenerator

' Dependensi Controller -> Model
AuthController ..> User
WorkOrderController ..> WorkOrder
WorkOrderController ..> Barang
WorkOrderController ..> Pelanggan
ProgresController ..> ProgresPengerjaan
ProgresController ..> WorkOrder : end progress
TrackingController ..> ProgresPengerjaan
TrackingController ..> WorkOrder
TrackingController ..> NotaPembayaran
NotaController ..> NotaPembayaran
@enduml
```

### 🌟 Opsi B: Mermaid

```mermaid
classDiagram
    direction TB

    %% ==========================================
    %% 1. LAPISAN DASAR / PARENT CLASSES (TOP)
    %% ==========================================
    class BaseModel {
        #String primaryKey
        #DateTime created_at
        #DateTime updated_at
        +save() Boolean
        +delete() Boolean
        +find(id) Object
    }

    class BaseController {
        #Request currentRequest
        #SessionManager session
        #Validator validator
        +validate(rules) Boolean
        +middleware(name) Void
        +sendResponse(data, message) Response
    }

    %% ==========================================
    %% 2. LAPISAN MODEL DOMAIN (EXTENDS DARI ATAS)
    %% ==========================================
    class User {
        -String id_user
        -String username
        -String password
        -String nama_lengkap
        -String role
        +login(username, password) Boolean
        +logout() Void
        +getRole() String
    }

    class Pelanggan {
        -String id_pelanggan
        -String nama_pelanggan
        -String nomor_telepon
        -Text alamat_pelanggan
        +tambahPelanggan() Boolean
        +updateProfil() Boolean
        +getRiwayatPesanan() List~WorkOrder~
    }

    class WorkOrder {
        -String id_work_order
        -Date tanggal_wo
        -String id_pelanggan
        -String id_user
        -String status_wo
        -Decimal total_estimasi_biaya
        -String qr_code_path
        -String qr_token
        +createWO() Boolean
        +updateWO() Boolean
        +deleteWO() Boolean
        +searchWO(keyword) List~WorkOrder~
        +getDetailWO() WorkOrder
    }

    class Barang {
        -String id_barang
        -String id_work_order
        -String nama_barang
        -Text spesifikasi_barang
        -Integer jumlah
        -String satuan
        +simpanBarang() Boolean
        +updateBarang() Boolean
        +deleteBarang() Boolean
    }

    class ProgresPengerjaan {
        -String id_progres
        -String id_work_order
        -String id_user_produksi
        -DateTime tanggal_update
        -String status_progres
        -String dokumentasi_progres
        -Text catatan_pengerjaan
        +tambahProgres() Boolean
        +updateStatus() Boolean
        +uploadDokumentasi(file) String
        +getRiwayatProgres() List~ProgresPengerjaan~
    }

    class NotaPembayaran {
        -String id_nota
        -String id_work_order
        -String id_user_admin
        -Date tanggal_nota
        -Text rincian_biaya
        -Decimal total_biaya
        -String status_pembayaran
        -String bukti_pembayaran
        +kalkulasiTotal() Decimal
        +generateNotaPDF() File
        +simpanBuktiPembayaran(filePath) Boolean
        +validasiPembayaran(status) Boolean
        +cetakNota() Void
    }

    %% ==========================================
    %% 3. LAPISAN CONTROLLER DENGAN VARIABEL ATRIBUT
    %% ==========================================
    class AuthController {
        -User userModel
        -String guard
        -Int maxLoginAttempts
        -String redirectPath
        +showLoginForm() View
        +authenticate(Request request) Response
        +logout() Redirect
    }

    class WorkOrderController {
        -WorkOrder workOrderModel
        -Barang barangModel
        -Pelanggan pelangganModel
        -QRCodeGenerator qrService
        -SendGatewayService sendGatewayService
        -FileStorage fileStorage
        +index() View
        +create() View
        +store(Request request) Response
        +show(id_wo) View
        +edit(id_wo) View
        +update(Request request, id_wo) Response
        +destroy(id_wo) Response
        +search(keyword) View
    }

    class ProgresController {
        -ProgresPengerjaan progresModel
        -WorkOrder workOrderModel
        -FileStorage fileStorage
        -String allowedFileTypes
        +index(id_wo) View
        +updateProgress(Request request) Response
        +uploadMedia(File file) String
        +completeProgress(id_wo) Response
    }

    class TrackingController {
        -ProgresPengerjaan progresModel
        -WorkOrder workOrderModel
        -NotaPembayaran notaModel
        -FileStorage fileStorage
        -String publicQrToken
        +trackByQR(String qr_token) View
        +showPublicProgress(String qr_token) View
        +uploadBuktiPembayaran(qr_token, file) Response
    }

    class NotaController {
        -NotaPembayaran notaModel
        -WorkOrder workOrderModel
        -PDFGenerator pdfService
        -Decimal defaultPpnRate
        +create(id_wo) View
        +store(Request request) Response
        +validasiPembayaran(id_nota, status) Response
        +exportPDF(id_nota) File
        +preview(id_nota) View
    }

    %% ==========================================
    %% 4. LAPISAN SERVICE / LAYANAN EKSTERNAL (DIP)
    %% ==========================================
    class SendGatewayService {
        -String apiEndpoint
        -String apiKey
        +sendTrackingLink(no_telp, url_tracking) Boolean
    }

    class QRCodeGenerator {
        -String storagePath
        +generateQRCode(id_wo) String
    }

    class PDFGenerator {
        -String templatePath
        +generateNotaPDF(nota) File
    }

    %% ==========================================
    %% 5. PEWARISAN (INHERITANCE EXTENDS DARI ATAS KE BAWAH)
    %% ==========================================
    BaseModel <|-- User
    BaseModel <|-- Pelanggan
    BaseModel <|-- WorkOrder
    BaseModel <|-- Barang
    BaseModel <|-- ProgresPengerjaan
    BaseModel <|-- NotaPembayaran

    BaseController <|-- AuthController
    BaseController <|-- WorkOrderController
    BaseController <|-- ProgresController
    BaseController <|-- TrackingController
    BaseController <|-- NotaController

    %% ==========================================
    %% 6. RELASI ASOSIASI ANTAR MODEL DOMAIN
    %% ==========================================
    User "1" --> "0..*" WorkOrder : "membuat/menginput"
    Pelanggan "1" --> "1..*" WorkOrder : "memesan"
    WorkOrder "1" *-- "1..*" Barang : "terdiri atas (Komposisi)"
    WorkOrder "1" *-- "1..*" ProgresPengerjaan : "memiliki tahapan (Komposisi)"
    User "1" --> "0..*" ProgresPengerjaan : "memperbarui (Produksi)"
    WorkOrder "1" -- "0..1" NotaPembayaran : "menghasilkan"
    User "1" --> "0..*" NotaPembayaran : "menerbitkan/validasi (Admin)"

    %% ==========================================
    %% 7. RELASI DEPENDENCY CONTROLLER KE MODEL & SERVICE
    %% ==========================================
    AuthController ..> User : "mengautentikasi"
    WorkOrderController ..> WorkOrder : "mengelola"
    WorkOrderController ..> Barang : "mengelola"
    WorkOrderController ..> Pelanggan : "menghubungkan"
    WorkOrderController ..> QRCodeGenerator : "generate QR"
    WorkOrderController ..> SendGatewayService : "kirim tautan"
    ProgresController ..> ProgresPengerjaan : "mengelola progres"
    ProgresController ..> WorkOrder : "end progress (Admin)"
    TrackingController ..> ProgresPengerjaan : "menampilkan progres"
    TrackingController ..> WorkOrder : "validasi token"
    TrackingController ..> NotaPembayaran : "tampil nota & simpan bukti"
    NotaController ..> NotaPembayaran : "memproses & validasi"
    NotaController ..> PDFGenerator : "generate PDF"
```

---

## 03. Context Diagram / DFD Level 0 (Gambar 4.13)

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

## 04. Entity Relationship Diagram / ERD (Gambar 4.14)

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

## 5. Kumpulan Activity Diagram (Bab 4.3 SRS — PlantUML Swimlane)

### 5.1 AD-01: Melakukan Login

```plantuml
@startuml
title AD-01: Melakukan Login
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Pengguna (Admin / Marketing / Produksi)|
start
:Buka halaman login;

|Sistem|
:Tampilkan form login;

|Pengguna (Admin / Marketing / Produksi)|
repeat
  :Masukkan username dan password;
  :Klik tombol Login;
  |Sistem|
  :Validasi kredensial pengguna;
  backward :Tampilkan pesan kesalahan login;
repeat while () is ([Tidak Valid]) not ([Valid])

:Buat sesi dan identifikasi role;
:Tampilkan dashboard sesuai role;
stop
@enduml
```

### 5.2A AD-02A: Tambah Work Order (Create)

```plantuml
@startuml
title AD-02A: Tambah Work Order (Create)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Pilih menu Work Order;

|Sistem|
:Tampilkan daftar Work Order;

|Admin / Marketing|
:Klik tombol Tambah Work Order;

|Sistem|
:Tampilkan form Work Order kosong;

|Admin / Marketing|
repeat
  :Isi data pelanggan, barang, dan klik Simpan;
  |Sistem|
  :Validasi kelengkapan data Work Order;
  backward :Tampilkan pesan kesalahan input;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data Work Order & barang ke database;
:Auto generate QR Code tracking (1x di awal)\n& kirim tautan via Send Gateway API (lihat AD-06);
:Perbarui daftar Work Order;
:Tampilkan notifikasi berhasil;
stop
@enduml
```

### 5.2B AD-02B: Ubah Work Order (Update)

```plantuml
@startuml
title AD-02B: Ubah Work Order (Update)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Pilih baris data Work Order;
:Klik tombol Ubah;

|Sistem|
:Tampilkan form edit berisi data terpilih;

|Admin / Marketing|
repeat
  :Ubah data pesanan dan klik Simpan;
  |Sistem|
  :Validasi perubahan data Work Order;
  backward :Tampilkan pesan kesalahan input;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan perubahan data ke database;
:Perbarui daftar Work Order;
:Tampilkan notifikasi perubahan berhasil;
stop
@enduml
```

### 5.2C AD-02C: Hapus Work Order (Delete)

```plantuml
@startuml
title AD-02C: Hapus Work Order (Delete)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Pilih data Work Order;
:Klik tombol Hapus;

|Sistem|
:Tampilkan dialog konfirmasi hapus;

|Admin / Marketing|
if () then ([Batal])
  |Sistem|
  :Tutup dialog konfirmasi;
  stop
else ([Ya, Hapus])
  |Sistem|
  :Hapus data Work Order dari database;
  :Perbarui daftar Work Order;
  :Tampilkan notifikasi hapus berhasil;
  stop
endif
@enduml
```

### 5.2D AD-02D: Lihat Detail Work Order (Read)

```plantuml
@startuml
title AD-02D: Lihat Detail Work Order (Read)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Pilih data Work Order;
:Klik tombol Lihat Detail;

|Sistem|
:Ambil data lengkap Work Order & barang;
:Tampilkan halaman detail Work Order;
stop
@enduml
```

### 5.3 AD-03: Mengelola Progress (Produksi & End Progress Admin)

```plantuml
@startuml
title AD-03: Mengelola Progress (Update Produksi & End Progress Admin)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Bagian Produksi|
start
:Pilih Work Order yang sedang dikerjakan;

|Sistem|
:Tampilkan detail Work Order & form pembaruan progres;

|Bagian Produksi|
repeat
  :Isi keterangan tahapan pengerjaan\n(Antrean / Proses / Selesai);
  :Unggah foto atau dokumen pendukung;
  :Klik tombol Simpan Progres;
  |Sistem|
  :Validasi kelengkapan data &\nformat/ukuran berkas foto;
  backward :Tampilkan pesan kesalahan unggah;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data progres ke database &\nfoto dokumentasi ke server storage;
:Tampilkan notifikasi progres berhasil disimpan;

if () then ([Tahapan Belum Final])
  stop
else ([Siap Verifikasi End Progress])
  |Admin|
  :Pilih Work Order yang selesai\ndikerjakan Bagian Produksi;
  |Sistem|
  :Tampilkan riwayat progres &\nfoto dokumentasi pengerjaan;
  |Admin|
  :Periksa kelengkapan hasil pengerjaan;
  :Klik tombol "End Progress / Selesaikan Pekerjaan";
  |Sistem|
  :Tampilkan dialog konfirmasi\npenyelesaian akhir pekerjaan;
  |Admin|
  if () then ([Batal])
    |Sistem|
    :Tutup dialog konfirmasi &\npertahankan status_wo sebelumnya;
    stop
  else ([Ya, Selesaikan])
    |Sistem|
    :Ubah status_wo menjadi "Selesai" di database;
    :Tampilkan notifikasi pekerjaan telah selesai;
    stop
  endif
endif
@enduml
```

### 5.4 AD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran

```plantuml
@startuml
title AD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran (Pelanggan)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Pelanggan|
start
:Pindai QR Code atau buka tautan pelacakan\n(/tracking?token=...);

|Sistem|
:Validasi qr_token & ambil data progres\nserta nota pembayaran terkait;

if () then ([Data Belum Tersedia])
  :Tampilkan pesan informasi\ndata progres belum tersedia;
  stop
else ([Data Tersedia])
endif

|Sistem|
:Tampilkan halaman pelacakan pesanan\n(riwayat progres, foto dokumentasi,\n& rincian nota jika tersedia);

|Pelanggan|
:Pantau riwayat status progres &\nfoto dokumentasi pengerjaan;

if () then ([Lihat Rincian Nota])
  :Periksa rincian biaya, dokumen nota,\n& status pembayaran;
else ([Tidak])
endif

if () then ([Tidak Unggah Bukti])
  stop
else ([Unggah Bukti Pembayaran])
endif

|Pelanggan|
repeat
  :Pilih berkas bukti pembayaran\n(atau unggah ulang jika status "Ditolak");
  :Klik tombol "Unggah Bukti Pembayaran";
  |Sistem|
  :Validasi format & ukuran berkas\nbukti pembayaran;
  backward :Tampilkan pesan kesalahan unggahan\n& minta unggah ulang file valid;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan berkas bukti pembayaran ke server storage;
:Ubah status_pembayaran nota menjadi "Menunggu Validasi";
:Tampilkan notifikasi bukti pembayaran berhasil diunggah;
stop
@enduml
```

### 5.5 AD-05: Mencari Work Order

```plantuml
@startuml
title AD-05: Mencari Work Order
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Masukkan kata kunci (ID WO / Nama Pelanggan);
:Tekan Enter atau klik ikon Cari;

|Sistem|
:Filter data Work Order sesuai kata kunci;
if () then ([Data Ditemukan])
  :Tampilkan daftar hasil pencarian yang relevan;
  stop
else ([Tidak Ditemukan])
  :Tampilkan pesan data tidak ditemukan;
  stop
endif
@enduml
```

### 5.6 AD-06: Mengenerate QR Code & Send Gateway API

```plantuml
@startuml
title AD-06: Mengenerate QR Code & Pengiriman Tautan (Send Gateway API)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Submit form pembuatan Work Order baru;

|Sistem|
:Deteksi Work Order berhasil disimpan &\nambil id_work_order;
:Generate gambar QR Code unik &\ntoken pelacakan (qr_token);
:Simpan berkas gambar QR ke server storage &\ntautkan qr_code_path serta qr_token di database;
:Periksa ketersediaan & format\nnomor telepon pelanggan;

if () then ([Nomor Kosong / Tidak Valid])
  |Sistem|
  :Batalkan pengiriman tautan otomatis\n(WO & QR Code tetap tersimpan);
  :Tampilkan peringatan nomor tidak valid &\nsediakan opsi unduh QR / salin tautan manual;
else ([Nomor Valid])
  |Sistem|
  :Kirim request tautan pelacakan pesanan\nke Send Gateway API;
  |Send Gateway API|
  :Proses pengiriman pesan tautan tracking\nke nomor pelanggan;
  |Sistem|
  if () then ([Koneksi Gagal / Timeout])
    |Sistem|
    :Jalankan exception handling & catat error log\n(WO & QR Code tetap tersimpan);
    :Tampilkan notifikasi pengiriman gagal &\narahkan unduh QR / salin tautan manual;
  else ([Berhasil Terkirim])
    |Sistem|
    :Tampilkan notifikasi QR Code siap &\ntautan pelacakan berhasil terkirim;
  endif
endif

|Admin / Marketing|
:Lihat, unduh QR Code, atau\nsalin tautan pelacakan;
stop
@enduml
```

### 5.7 AD-07: Membuat Nota & Validasi Bukti Pembayaran

```plantuml
@startuml
title AD-07: Membuat Nota & Validasi Bukti Pembayaran
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin|
start
if () then ([Buat Nota Baru])
  :Pilih Work Order yang telah selesai\n(end progress);
  |Sistem|
  :Tampilkan rincian biaya pesanan pelanggan;
  |Admin|
  :Klik tombol "Buat Nota";
  |Sistem|
  :Periksa kelengkapan & validitas rincian biaya;
  if () then ([Belum Lengkap])
    :Tampilkan pesan peringatan\nlengkapi rincian biaya dahulu;
    stop
  else ([Lengkap & Valid])
    :Kalkulasi total biaya akhir;
    :Simpan data nota ke database\ndengan status awal "Belum Bayar";
    :Hasilkan dokumen nota resmi format PDF / cetak;
    :Tampilkan pratinjau dokumen nota;
  endif
  |Admin|
  :Konfirmasi, unduh, atau cetak nota pembayaran;
  stop
else ([Validasi Bukti Pembayaran])
endif

|Admin|
:Pilih data nota berstatus "Menunggu Validasi";
|Sistem|
:Tampilkan detail nota beserta\nberkas/foto bukti transfer pelanggan;
|Admin|
:Periksa kesesuaian nominal &\nkeabsahan bukti pembayaran;
:Kirim keputusan validasi\n("DP", "Lunas", atau "Ditolak");

|Sistem|
if () then ([Valid: DP / Lunas])
  :Perbarui status_pembayaran nota\nmenjadi "DP" atau "Lunas";
  :Tampilkan notifikasi status validasi\npembayaran berhasil diperbarui;
else ([Tidak Valid: Ditolak])
  :Perbarui status_pembayaran nota menjadi "Ditolak"\n(pelanggan dapat mengunggah ulang bukti);
  :Tampilkan notifikasi bukti pembayaran ditolak;
endif
stop
@enduml
```

---

## 6. Kumpulan Sequence Diagram (Bab 4.7 SRS — PlantUML MVC + Service + MySQL)

### 6.1 SD-01: Melakukan Login

```plantuml
@startuml
title SD-01: Melakukan Login
autonumber
skinparam shadowing false

actor "Pengguna\n(Admin / Marketing / Produksi)" as Pengguna
boundary "LoginPage" as LoginUI
control "AuthController" as AuthCtrl
entity "User" as UserModel
database "Database (MySQL)" as DB

Pengguna -> LoginUI : Buka halaman login
LoginUI --> Pengguna : Tampilkan form input kredensial
Pengguna -> LoginUI : Masukkan username & password, klik Login
LoginUI -> AuthCtrl : authenticate(request)
AuthCtrl -> UserModel : login(username, password)
UserModel -> DB : SELECT * FROM users WHERE username = ?
DB --> UserModel : Return record user / null
UserModel --> AuthCtrl : Return hasil validasi & objek User

alt Kredensial Valid & Password Cocok
    AuthCtrl -> AuthCtrl : Set session & identifikasi role
    AuthCtrl --> LoginUI : Redirect ke dashboard sesuai role
    LoginUI --> Pengguna : Tampilkan halaman Dashboard
else Kredensial Salah / Tidak Ditemukan
    AuthCtrl --> LoginUI : Return gagal otentikasi
    LoginUI --> Pengguna : Tampilkan pesan kesalahan login & minta input ulang
end
@enduml
```

### 6.2 SD-02: Melakukan CRUD Work Order & Auto QR

```plantuml
@startuml
title SD-02: Melakukan CRUD Work Order & Auto Generate QR di Awal
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel
entity "Barang" as BarangModel
control "QRCodeGenerator" as QRService
participant "Server File Storage" as Storage
control "SendGatewayService" as Gateway
database "Database (MySQL)" as DB

Staf -> WOUI : Buka menu Work Order
WOUI -> WOCtrl : index()
WOCtrl -> WOModel : getDetailWO() / all()
WOModel -> DB : SELECT * FROM work_orders ORDER BY created_at DESC
DB --> WOModel : Return daftar Work Order
WOModel --> WOCtrl : Return koleksi Work Order
WOCtrl --> WOUI : Render tabel Work Order
WOUI --> Staf : Tampilkan daftar Work Order

opt Tambah Work Order (Create), Auto Generate QR & Kirim Tautan
    Staf -> WOUI : Klik "Tambah Work Order"
    WOUI --> Staf : Tampilkan form WO kosong
    Staf -> WOUI : Input data pelanggan & barang, klik Simpan
    WOUI -> WOCtrl : store(request)
    WOCtrl -> WOCtrl : Validasi kelengkapan form
    WOCtrl -> WOModel : createWO(data_wo)
    WOModel -> DB : INSERT INTO work_orders (...)
    DB --> WOModel : Return id_work_order
    WOModel --> WOCtrl : Return id_wo
    WOCtrl -> BarangModel : simpanBarang(id_wo, data_barang)
    BarangModel -> DB : INSERT INTO barang (...)
    DB --> BarangModel : Barang tersimpan
    WOCtrl -> QRService : generateQRCode(id_wo)
    QRService -> Storage : Simpan berkas gambar QR Code
    Storage --> QRService : Return qr_code_path
    QRService --> WOCtrl : Return qr_code_path & qr_token
    WOCtrl -> WOModel : updateWO(id_wo, qr_code_path, qr_token)
    WOModel -> DB : UPDATE work_orders SET qr_code_path=?, qr_token=?
    DB --> WOModel : QR Code ditautkan
    WOCtrl -> Gateway : sendTrackingLink(no_telp, url_tracking)
    Gateway --> WOCtrl : Return status pengiriman tautan
    WOCtrl --> WOUI : Kirim notifikasi sukses & data QR Code
    WOUI --> Staf : Tampilkan WO baru & opsi unduh/cetak QR
end

opt Ubah Work Order (Update)
    Staf -> WOUI : Pilih baris data & klik "Ubah"
    WOUI -> WOCtrl : edit(id_wo)
    WOCtrl -> WOModel : find(id_wo)
    WOModel -> DB : SELECT * FROM work_orders WHERE id_work_order=?
    DB --> WOModel : Return data WO
    WOModel --> WOCtrl : Return objek WO
    WOCtrl --> WOUI : Tampilkan form edit WO
    Staf -> WOUI : Ubah atribut & klik Simpan
    WOUI -> WOCtrl : update(request, id_wo)
    WOCtrl -> WOModel : updateWO(data_perubahan)
    WOModel -> DB : UPDATE work_orders SET ... WHERE id_work_order=?
    DB --> WOModel : Pembaruan berhasil
    WOModel --> WOCtrl : Return status sukses
    WOCtrl --> WOUI : Tampilkan notifikasi perubahan berhasil
end

opt Hapus Work Order (Delete)
    Staf -> WOUI : Pilih data & klik "Hapus"
    WOUI --> Staf : Tampilkan dialog konfirmasi hapus
    Staf -> WOUI : Klik "Ya, Konfirmasi Hapus"
    WOUI -> WOCtrl : destroy(id_wo)
    WOCtrl -> WOModel : deleteWO(id_wo)
    WOModel -> DB : DELETE FROM work_orders WHERE id_work_order=?
    DB --> WOModel : Hapus berhasil
    WOModel --> WOCtrl : Return status sukses
    WOCtrl --> WOUI : Refresh tabel & tampilkan notifikasi berhasil
end

opt Lihat Detail Work Order (Read)
    Staf -> WOUI : Pilih data & klik "Lihat Detail"
    WOUI -> WOCtrl : show(id_wo)
    WOCtrl -> WOModel : getDetailWO(id_wo)
    WOModel -> DB : SELECT wo.*, b.* FROM work_orders wo JOIN barang b ...
    DB --> WOModel : Return detail lengkap WO & barang
    WOModel --> WOCtrl : Return detail WO
    WOCtrl --> WOUI : Tampilkan halaman detail Work Order
end
@enduml
```

### 6.3 SD-03: Mengelola Progress & End Progress Admin

```plantuml
@startuml
title SD-03: Mengelola Progress (Update Produksi & End Progress Admin)
autonumber
skinparam shadowing false

actor "Bagian Produksi" as Prod
actor "Admin" as Admin
boundary "ProgresPage" as ProgUI
control "ProgresController" as ProgCtrl
participant "Server File Storage" as Storage
entity "ProgresPengerjaan" as ProgModel
entity "WorkOrder" as WOModel
database "Database (MySQL)" as DB

Prod -> ProgUI : Pilih Work Order yang sedang dikerjakan
ProgUI -> ProgCtrl : index(id_wo)
ProgCtrl -> ProgModel : getRiwayatProgres(id_wo)
ProgModel -> DB : SELECT * FROM progres_pengerjaan WHERE id_work_order=?
DB --> ProgModel : Return detail & riwayat progres
ProgModel --> ProgCtrl : Return daftar progres
ProgCtrl --> ProgUI : Tampilkan detail pesanan & form update progres

Prod -> ProgUI : Isi keterangan status & unggah foto pengerjaan, klik Simpan
ProgUI -> ProgCtrl : updateProgress(request)
ProgCtrl -> ProgCtrl : Validasi kelengkapan data & format/ukuran berkas (JPG/PNG)

alt Data & Format Berkas Valid
    ProgCtrl -> Storage : uploadMedia(file)
    Storage --> ProgCtrl : Return foto_path
    ProgCtrl -> ProgModel : tambahProgres(id_wo, status_progres, foto_path, catatan)
    ProgModel -> DB : INSERT INTO progres_pengerjaan (...)
    DB --> ProgModel : Record progres tersimpan
    ProgModel --> ProgCtrl : Return status sukses
    ProgCtrl --> ProgUI : Notifikasi progres & dokumentasi berhasil diperbarui
    ProgUI --> Prod : Tampilkan riwayat progres terbaru
else Format / Ukuran Berkas Tidak Valid
    ProgCtrl --> ProgUI : Return pesan kesalahan format/ukuran file
    ProgUI --> Prod : Minta unggah ulang berkas yang valid
end

opt Konfirmasi Pengerjaan Selesai / End Progress (Admin)
    Admin -> ProgUI : Pilih WO selesai dikerjakan & tinjau riwayat progres/foto
    Admin -> ProgUI : Klik "End Progress / Selesaikan Pekerjaan"
    ProgUI --> Admin : Tampilkan dialog konfirmasi penyelesaian akhir

    alt Admin Konfirmasi ("Ya, Selesaikan")
        Admin -> ProgUI : Klik "Ya, Selesaikan"
        ProgUI -> ProgCtrl : completeProgress(id_wo)
        ProgCtrl -> WOModel : updateWO(id_wo, status_wo="Selesai")
        WOModel -> DB : UPDATE work_orders SET status_wo='Selesai' WHERE id_work_order=?
        DB --> WOModel : Status Work Order diperbarui
        WOModel --> ProgCtrl : Konfirmasi status_wo = "Selesai"
        ProgCtrl --> ProgUI : Notifikasi pekerjaan telah selesai (End Progress)
        ProgUI --> Admin : Tampilkan status Work Order "Selesai"
    else Admin Membatalkan
        Admin -> ProgUI : Klik "Batal"
        ProgUI --> Admin : Tutup dialog & pertahankan status_wo sebelumnya
    end
end
@enduml
```

### 6.4 SD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran

```plantuml
@startuml
title SD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran (Pelanggan)
autonumber
skinparam shadowing false

actor "Pelanggan" as Pelanggan
boundary "TrackingPublicPage" as TrackUI
control "TrackingController" as TrackCtrl
entity "ProgresPengerjaan" as ProgModel
entity "NotaPembayaran" as NotaModel
participant "Server File Storage" as Storage
database "Database (MySQL)" as DB

Pelanggan -> TrackUI : Pindai QR Code / buka URL (/tracking?token=...)
TrackUI -> TrackCtrl : showPublicProgress(qr_token)

opt Melihat Riwayat Progres
    TrackCtrl -> ProgModel : getRiwayatProgres(qr_token)
    ProgModel -> DB : SELECT p.*, w.* FROM progres_pengerjaan p JOIN work_orders w ... WHERE qr_token=?
    DB --> ProgModel : Return data progres & foto / null
    ProgModel --> TrackCtrl : Return objek Progres / null

    alt Data Progres Tersedia
        TrackCtrl --> TrackUI : Render riwayat status progres & foto dokumentasi
        TrackUI --> Pelanggan : Tampilkan perkembangan pengerjaan barang
    else Data Belum Tersedia / Token Tidak Dikenali
        TrackCtrl --> TrackUI : Return informasi data kosong
        TrackUI --> Pelanggan : Tampilkan pesan "Informasi progres belum tersedia"
    end
end

opt Melihat Rincian Nota Pembayaran
    Pelanggan -> TrackUI : Pilih lihat rincian nota pembayaran
    TrackUI -> TrackCtrl : trackByQR(qr_token)
    TrackCtrl -> NotaModel : findByWorkOrder(id_wo)
    NotaModel -> DB : SELECT * FROM nota_pembayaran WHERE id_work_order=?
    DB --> NotaModel : Return data nota (jika tersedia)
    NotaModel --> TrackCtrl : Return objek NotaPembayaran
    TrackCtrl --> TrackUI : Render rincian biaya, total, & status pembayaran
    TrackUI --> Pelanggan : Tampilkan rincian nota pembayaran
end

opt Mengunggah Bukti Pembayaran
    Pelanggan -> TrackUI : Pilih file bukti transfer & klik "Unggah Bukti Pembayaran"
    TrackUI -> TrackCtrl : uploadBuktiPembayaran(qr_token, file)
    TrackCtrl -> TrackCtrl : Validasi format & ukuran file bukti pembayaran

    alt Format & Ukuran File Valid
        TrackCtrl -> Storage : Simpan berkas bukti pembayaran
        Storage --> TrackCtrl : Return file_path
        TrackCtrl -> NotaModel : simpanBuktiPembayaran(id_wo, file_path)
        NotaModel -> DB : UPDATE nota_pembayaran SET bukti_pembayaran=?, status_pembayaran='Menunggu Validasi'
        DB --> NotaModel : Record nota diperbarui
        NotaModel --> TrackCtrl : Status nota = "Menunggu Validasi"
        TrackCtrl --> TrackUI : Kirim notifikasi unggah bukti berhasil
        TrackUI --> Pelanggan : Tampilkan status nota "Menunggu Validasi"
    else Format / Ukuran File Tidak Valid
        TrackCtrl --> TrackUI : Return pesan kesalahan format/ukuran file
        TrackUI --> Pelanggan : Tampilkan error & minta unggah ulang file valid
    end
end
@enduml
```

### 6.5 SD-05: Mencari Work Order

```plantuml
@startuml
title SD-05: Mencari Work Order
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel
database "Database (MySQL)" as DB

Staf -> WOUI : Masukkan kata kunci (ID WO / Nama Pelanggan) & tekan Cari
WOUI -> WOCtrl : search(keyword)
WOCtrl -> WOModel : searchWO(keyword)
WOModel -> DB : SELECT * FROM work_orders WHERE id_work_order LIKE ? OR nama_pelanggan LIKE ?
DB --> WOModel : Return dataset hasil pencarian (List / Empty)
WOModel --> WOCtrl : Return hasil pencarian

alt Data Ditemukan
    WOCtrl --> WOUI : Kirim daftar Work Order yang relevan
    WOUI --> Staf : Tampilkan baris data Work Order yang cocok
else Data Tidak Ditemukan
    WOCtrl --> WOUI : Kirim respon kosong
    WOUI --> Staf : Tampilkan pesan peringatan "Data tidak ditemukan"
end
@enduml
```

### 6.6 SD-06: Mengenerate QR Code & Send Gateway API

```plantuml
@startuml
title SD-06: Mengenerate QR Code & Pengiriman Tautan (Send Gateway API)
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel
control "QRCodeGenerator" as QRService
participant "Server File Storage" as Storage
database "Database (MySQL)" as DB
control "SendGatewayService" as Gateway

Staf -> WOUI : Input data pesanan & submit form Work Order
WOUI -> WOCtrl : store(request)
WOCtrl -> WOModel : createWO(data_wo)
WOModel -> DB : INSERT INTO work_orders (...)
DB --> WOModel : Return id_work_order
WOModel --> WOCtrl : Work Order tersimpan (id_wo terbit)

WOCtrl -> QRService : generateQRCode(id_wo)
QRService -> Storage : Simpan berkas gambar QR Code unik
Storage --> QRService : Return qr_code_path
QRService --> WOCtrl : Return qr_code_path & qr_token

WOCtrl -> WOModel : updateWO(id_wo, qr_code_path, qr_token)
WOModel -> DB : UPDATE work_orders SET qr_code_path=?, qr_token=? WHERE id_work_order=?
DB --> WOModel : QR Code & token tertaut ke Work Order
WOModel --> WOCtrl : Konfirmasi tersimpan

alt Nomor Telepon Pelanggan Valid
    WOCtrl -> Gateway : sendTrackingLink(no_telp, url_tracking)

    alt Pengiriman API Berhasil
        Gateway --> WOCtrl : Respon 200 OK (Tautan terkirim)
        WOCtrl --> WOUI : Notifikasi WO, QR Code & tautan berhasil dikirim
        WOUI --> Staf : Tampilkan QR Code (unduh/cetak) & status terkirim
    else Gangguan Koneksi / Timeout Send Gateway API
        Gateway --> WOCtrl : Error / Timeout
        WOCtrl -> WOCtrl : Exception handling & catat error log (WO & QR tetap tersimpan)
        WOCtrl --> WOUI : Notifikasi gagal kirim otomatis & opsi unduh/salin manual
        WOUI --> Staf : Arahkan unduh QR Code / salin tautan secara manual
    end
else Nomor Telepon Kosong / Tidak Valid
    WOCtrl -> WOCtrl : Batalkan pengiriman otomatis (WO & QR Code tetap tersimpan)
    WOCtrl --> WOUI : Peringatan nomor tidak valid & opsi unduh/salin manual
    WOUI --> Staf : Tampilkan QR Code untuk unduh / salin tautan manual
end
@enduml
```

### 6.7 SD-07: Membuat Nota & Validasi Bukti Pembayaran

```plantuml
@startuml
title SD-07: Membuat Nota Pembayaran
autonumber
skinparam shadowing false

actor "Admin" as Admin
boundary "NotaPage" as NotaUI
control "NotaController" as NotaCtrl
entity "NotaPembayaran" as NotaModel
control "PDFGenerator" as PDFService
database "Database (MySQL)" as DB

Admin -> NotaUI : Pilih Work Order yang telah selesai (end progress)
NotaUI -> NotaCtrl : create(id_wo)
NotaCtrl -> NotaModel : getRincianBiaya(id_wo)
NotaModel -> DB : SELECT * FROM work_orders / barang WHERE id_work_order=?
DB --> NotaModel : Return data rincian biaya pesanan
NotaModel --> NotaCtrl : Return rincian biaya
NotaCtrl --> NotaUI : Tampilkan rincian biaya pesanan

Admin -> NotaUI : Klik tombol "Buat Nota"
NotaUI -> NotaCtrl : store(request)
NotaCtrl -> NotaCtrl : Cek kelengkapan rincian biaya

alt Rincian Biaya Belum Lengkap
    NotaCtrl --> NotaUI : Return peringatan rincian biaya belum lengkap
    NotaUI --> Admin : Tampilkan alert "Harap lengkapi rincian biaya dahulu!"
else Rincian Biaya Lengkap & Valid
    NotaCtrl -> NotaModel : kalkulasiTotal()
    NotaModel --> NotaCtrl : Return total_biaya
    NotaCtrl -> NotaModel : save(id_nota, id_wo, id_user_admin, rincian_biaya, total_biaya, status="Belum Bayar")
    NotaModel -> DB : INSERT INTO nota_pembayaran (...)
    DB --> NotaModel : Record nota tersimpan
    NotaModel --> NotaCtrl : Return objek NotaPembayaran
    NotaCtrl -> PDFService : generateNotaPDF(nota)
    PDFService --> NotaCtrl : Return berkas PDF nota resmi
    NotaCtrl --> NotaUI : Kirim file PDF / pratinjau cetak
    NotaUI --> Admin : Tampilkan dokumen nota untuk konfirmasi / cetak
end

opt Validasi Bukti Pembayaran
    Admin -> NotaUI : Pilih nota berstatus "Menunggu Validasi"
    NotaUI -> NotaCtrl : preview(id_nota)
    NotaCtrl -> NotaModel : find(id_nota)
    NotaModel -> DB : SELECT * FROM nota_pembayaran WHERE id_nota=?
    DB --> NotaModel : Return detail nota & path bukti_pembayaran
    NotaModel --> NotaCtrl : Return objek NotaPembayaran
    NotaCtrl --> NotaUI : Tampilkan detail nota & berkas/foto bukti transfer
    Admin -> NotaUI : Periksa nominal/keabsahan & kirim keputusan validasi

    alt Bukti Valid (DP / Lunas)
        NotaUI -> NotaCtrl : validasiPembayaran(id_nota, "DP" / "Lunas")
        NotaCtrl -> NotaModel : validasiPembayaran("DP" / "Lunas")
        NotaModel -> DB : UPDATE nota_pembayaran SET status_pembayaran=? WHERE id_nota=?
        DB --> NotaModel : Status pembayaran diperbarui
        NotaModel --> NotaCtrl : Return sukses
        NotaCtrl --> NotaUI : Notifikasi status validasi berhasil ("DP" / "Lunas")
        NotaUI --> Admin : Tampilkan status nota terbaru
    else Bukti Tidak Valid (Ditolak)
        NotaUI -> NotaCtrl : validasiPembayaran(id_nota, "Ditolak")
        NotaCtrl -> NotaModel : validasiPembayaran("Ditolak")
        NotaModel -> DB : UPDATE nota_pembayaran SET status_pembayaran='Ditolak' WHERE id_nota=?
        DB --> NotaModel : Status diubah menjadi "Ditolak"
        NotaModel --> NotaCtrl : Return sukses
        NotaCtrl --> NotaUI : Notifikasi bukti ditolak (pelanggan dapat unggah ulang)
        NotaUI --> Admin : Tampilkan status nota "Ditolak"
    end
end
@enduml
```
