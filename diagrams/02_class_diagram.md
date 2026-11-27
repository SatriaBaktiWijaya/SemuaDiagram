# 02. Class Diagram — Sistem Informasi PT Alexander Cipta Karya

Diagram Kelas (*Class Diagram*) ini memodelkan struktur berorientasi objek sistem berbasis arsitektur **MVC (Model-View-Controller)** pada kerangka kerja **Laravel (PHP)** sesuai dengan Bab 4.1 (Kebutuhan Data) dan Bab 4.4 (Kebutuhan Perangkat Lunak) pada dokumen SRS.

Hierarki pewarisan (*inheritance / generalization*) dirancang secara teratur **dari atas ke bawah (*Top to Bottom*)**, di mana setiap Model mewarisi `BaseModel` dan setiap Controller mewarisi `BaseController`. Seluruh Controller kini dilengkapi atribut variabel yang merepresentasikan dependensi model, *services*, *guards*, dan *configuration state*.

---

## 1. Kode Mermaid (Siap Di-import ke Draw.io)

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
        -String alamat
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
        -Decimal total_biaya
        -String qr_code_tracking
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
        -String spesifikasi_barang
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
        -String catatan_pengerjaan
        +tambahProgres() Boolean
        +updateStatus() Boolean
        +uploadDokumentasi(file) String
        +getRiwayatProgres() List~ProgresPengerjaan~
    }

    class NotaPembayaran {
        -String id_nota
        -String id_work_order
        -String id_admin
        -Date tanggal_nota
        -Decimal rincian_biaya
        -Decimal total_biaya
        -String status_pembayaran
        -String bukti_pembayaran
        +kalkulasiTotal() Decimal
        +generateNotaPDF() File
        +konfirmasiPembayaran() Boolean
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
        -String publicQrToken
        +trackByQR(String qr_token) View
        +showPublicProgress(String id_wo) View
    }

    class NotaController {
        -NotaPembayaran notaModel
        -WorkOrder workOrderModel
        -PDFGenerator pdfService
        -Decimal defaultPpnRate
        +create(id_wo) View
        +store(Request request) Response
        +exportPDF(id_nota) File
        +preview(id_nota) View
    }

    %% ==========================================
    %% 4. PEWARISAN (INHERITANCE EXTENDS DARI ATAS KE BAWAH)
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
    %% 5. RELASI ASOSIASI ANTAR MODEL DOMAIN
    %% ==========================================
    User "1" --> "0..*" WorkOrder : "membuat/menginput"
    Pelanggan "1" --> "1..*" WorkOrder : "memesan"
    WorkOrder "1" *-- "1..*" Barang : "terdiri atas (Komposisi)"
    WorkOrder "1" *-- "1..*" ProgresPengerjaan : "memiliki tahapan (Komposisi)"
    User "1" --> "0..*" ProgresPengerjaan : "memperbarui (Produksi)"
    WorkOrder "1" -- "0..1" NotaPembayaran : "menghasilkan"
    User "1" --> "0..*" NotaPembayaran : "menerbitkan (Admin)"

    %% ==========================================
    %% 6. RELASI DEPENDENCY CONTROLLER KE MODEL
    %% ==========================================
    AuthController ..> User : "mengautentikasi"
    WorkOrderController ..> WorkOrder : "mengelola"
    WorkOrderController ..> Barang : "mengelola"
    ProgresController ..> ProgresPengerjaan : "mengelola"
    TrackingController ..> ProgresPengerjaan : "menampilkan"
    NotaController ..> NotaPembayaran : "memproses"
```

---

## 2. Deskripsi Elemen dan Struktur Kelas

### A. Lapisan Induk (*Base Classes*)
1. **`BaseModel`**: Kelas abstrak induk untuk semua entitas data domain yang menyediakan atribut audit bawaan (`created_at`, `updated_at`, `primaryKey`) serta fungsi dasar persistensi data (`save`, `delete`, `find`).
2. **`BaseController`**: Kelas abstrak induk bagi seluruh *Controller* aplikasi yang mewadahi variabel sesi pengguna (`session`), penanganan permintaan (`currentRequest`), validasi data formulir (`validator`), dan metode pengembalian respons standar (`sendResponse`, `middleware`).

### B. Lapisan Model (Data Domain)
1. **`User`**: Menyimpan akun pengguna bengkel dengan peran (*role*: Admin, Marketing, Produksi) serta enkripsi kata sandi.
2. **`Pelanggan`**: Menyimpan identitas pemesan (nama, kontak telepon/gateway, alamat).
3. **`WorkOrder`**: Entitas sentral transaksi bengkel yang menampung status pengerjaan, estimasi biaya, serta string token dan berkas matriks QR Code pelacakan yang digenerate 1 kali di awal.
4. **`Barang`**: Menyimpan spesifikasi teknis benda kerja bubut (*komposisi erat dengan WorkOrder*).
5. **`ProgresPengerjaan`**: Mencatat setiap riwayat tahapan pengerjaan riil dari operator lapangan beserta tautan foto dokumentasi.
6. **`NotaPembayaran`**: Menampung kalkulasi biaya pengerjaan, rincian biaya bahan, dan status pelunasan faktur.

### C. Lapisan Controller & Variabel Dependensi
- **`AuthController`**:
  - `userModel`: Objek entitas User untuk proses query data akun.
  - `guard`: Konfigurasi *session guard* autentikasi.
  - `maxLoginAttempts`: Batas maksimal percobaan login untuk keamanan brute-force.
  - `redirectPath`: URL dashboard tujuan pasca-autentikasi sukses.
- **`WorkOrderController`**:
  - `workOrderModel`: Instance model WorkOrder untuk manipulasi data pesanan.
  - `barangModel`: Instance model Barang untuk penyimpanan detail benda kerja.
  - `pelangganModel`: Instance model Pelanggan untuk menghubungkan pemesan.
  - `qrService`: Service *dependency injection* untuk mengenerate gambar QR Code pelacakan di awal pembuatan WO.
  - `fileStorage`: Service penyimpanan file server.
- **`ProgresController`**:
  - `progresModel`: Model riwayat tahapan kerja teknisi bengkel.
  - `workOrderModel`: Model status induk pesanan kerja.
  - `fileStorage`: Handler penyimpanan berkas foto pengerjaan.
  - `allowedFileTypes`: Validasi ekstensi berkas gambar yang diizinkan (JPG/PNG).
- **`TrackingController`**:
  - `progresModel`: Model progres untuk pengambilan riwayat pelacakan publik.
  - `workOrderModel`: Model WO untuk verifikasi kesesuaian token.
  - `publicQrToken`: Variabel penampung token publik dari hasil pemindaian kamera.
- **`NotaController`**:
  - `notaModel`: Model transaksi faktur nota pembayaran.
  - `workOrderModel`: Model WO terkait biaya pengerjaan.
  - `pdfService`: Generator dokumen cetak PDF (*DomPDF*).
  - `defaultPpnRate`: Variabel kalkulasi tarif pajak atau biaya operasional tambahan.
