# 02. Class Diagram — Sistem Informasi PT Alexander Cipta Karya

Diagram Kelas (*Class Diagram*) ini memodelkan struktur berorientasi objek sistem berbasis arsitektur **MVC (Model-View-Controller)** pada kerangka kerja **Laravel (PHP)** sesuai **Bab 3.1 (Taktik M1 & P1)**, **Tabel 3.5 (Prinsip SOLID / DIP)**, **Bab 4.4**, **Bab 5.1 (Kebutuhan Data — 44 Atribut)**, dan **Bab 5.4 (Kebutuhan Perangkat Lunak)** dokumen SRS terbaru.

Hierarki pewarisan (*inheritance / generalization*) dirancang secara teratur **dari atas ke bawah (*Top to Bottom*)**, di mana setiap Model mewarisi `BaseModel` dan setiap Controller mewarisi `BaseController`, serta dilengkapi lapisan **Service** (`SendGatewayService`, `QRCodeGenerator`, `PDFGenerator`) sesuai prinsip *Dependency Inversion Principle (DIP)*.

---

## 🌟 OPSI 1: Kode PlantUML Rasio A4 Portrait (PALING TAJAM & JELAS DI WORD — Direkomendasikan)

Format **PlantUML** ini menyusun 3 lapisan secara vertikal (*Controller Layer → Service Layer → Model Layer*, maksimal 3 kelas per baris) sehingga menghasilkan proporsi **`1175 × 1702 px` (rasio `0.69`, persis area isi kertas A4 Portrait Word)** dengan teks **~2,5× lebih besar, kontras tinggi, dan tajam** dibanding layout lebar Mermaid.

> **Cara Import ke Draw.io & Ekspor Tajam ke Word:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin (*copy*) seluruh kode di bawah ini (dari `@startuml` sampai `@enduml`) dan klik **Insert**.
> 4. Saat ekspor untuk Word: klik **File** > **Export as** > **PNG...**, set **Zoom: `200%` atau `300%`** (atau ekspor **SVG** agar vektor 100% tajam tanpa pecah di Word).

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

---

## 🌟 OPSI 2: Kode Mermaid (Alternatif untuk Preview Browser / Mermaid)

> **Cara Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **Mermaid**.
> 3. Salin (*copy*) kode di dalam blok di bawah ini dan tempel (*paste*) ke Draw.io.
> 4. Klik **Insert**.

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

## 2. Deskripsi Elemen dan Struktur Kelas

### A. Lapisan Induk (*Base Classes*)
1. **`BaseModel`**: Kelas induk untuk semua entitas data domain yang menyediakan atribut audit bawaan (`created_at`, `updated_at`, `primaryKey`) serta fungsi dasar persistensi data (`save`, `delete`, `find`).
2. **`BaseController`**: Kelas induk bagi seluruh *Controller* aplikasi yang mewadahi variabel sesi pengguna (`session`), penanganan permintaan (`currentRequest`), validasi data formulir (`validator`), dan metode pengembalian respons standar (`sendResponse`, `middleware`).

### B. Lapisan Model (Data Domain — Sinkron Tabel 5.1)
1. **`User`**: Menyimpan akun pengguna internal (`Admin`, `Marketing`, `Produksi`) beserta autentikasi kata sandi terenkripsi.
2. **`Pelanggan`**: Menyimpan identitas pemesan (`nama_pelanggan`, `nomor_telepon`, `alamat_pelanggan`).
3. **`WorkOrder`**: Entitas sentral pesanan kerja yang menyimpan `status_wo`, `total_estimasi_biaya`, lokasi berkas gambar QR (`qr_code_path`), dan token unik pelacakan publik (`qr_token`).
4. **`Barang`**: Menyimpan daftar item barang pesanan beserta catatan/keterangan umum item barang (`spesifikasi_barang`), `jumlah`, dan `satuan` (*komposisi erat dengan WorkOrder*).
5. **`ProgresPengerjaan`**: Mencatat riwayat tahapan pengerjaan (`Antrean`, `Proses`, `Selesai`) oleh operator Produksi beserta path foto dokumentasi dan catatan pengerjaan.
6. **`NotaPembayaran`**: Menampung referensi Admin penerbit (`id_user_admin`), daftar rincian item biaya (`rincian_biaya: Text`), `total_biaya`, `status_pembayaran` (`Belum Bayar`, `Menunggu Validasi`, `DP`, `Lunas`, `Ditolak`), `bukti_pembayaran`, serta metode `simpanBuktiPembayaran(filePath)` dan `validasiPembayaran(status)`.

### C. Lapisan Controller & Service (Prinsip SOLID / DIP)
- **`AuthController`**: Mengelola autentikasi login dan sesi berbasis role (`authenticate`, `logout`).
- **`WorkOrderController`**: Mengelola CRUD Work Order, pencarian, pembangkitan QR Code melalui `QRCodeGenerator`, dan pengiriman tautan pelacakan melalui `SendGatewayService`.
- **`ProgresController`**: Menangani pembaruan progres & unggah foto oleh Produksi (`updateProgress`, `uploadMedia`) serta pengesahan penyelesaian akhir (*end progress*) oleh Admin (`completeProgress`) yang memperbarui `WorkOrder.status_wo` menjadi `"Selesai"`.
- **`TrackingController`**: Menangani akses publik pelanggan berbasis `qr_token` tanpa login untuk melihat progres (`showPublicProgress(qr_token)`), melihat rincian nota (`notaModel`), serta mengunggah bukti pembayaran (`uploadBuktiPembayaran(qr_token, file)`).
- **`NotaController`**: Menangani pembuatan nota PDF melalui `PDFGenerator` dan validasi bukti pembayaran pelanggan oleh Admin (`validasiPembayaran(id_nota, status)`).
- **`SendGatewayService`**, **`QRCodeGenerator`**, dan **`PDFGenerator`**: Enkapsulasi layanan eksternal dan utilitas sesuai prinsip *Dependency Inversion Principle (DIP)* dan Taktik M1.
