# 06. Sequence Diagram — Sistem Informasi PT Alexander Cipta Karya

Dokumen ini memuat seluruh 7 *Sequence Diagram* Sistem Informasi PT Alexander Cipta Karya sesuai **Bab 4.7** dokumen SRS (SKPL-BUBUT), memodelkan interaksi kronologis antarobjek dalam arsitektur **MVC + Service + Server File Storage + Database (MySQL)** (sinkron 100% dengan Class Diagram Bab 4.4 dan Tabel 5.1):
- **Actor**: Pengguna sistem (`Admin`, `Marketing`, `Bagian Produksi`, `Pelanggan`).
- **Boundary** (`boundary`): Halaman antarmuka (View Laravel).
- **Control** (`control`): Controller pengendali logika bisnis & Service eksternal (`QRCodeGenerator`, `SendGatewayService`, `PDFGenerator`).
- **Entity** (`entity`): Model domain (`User`, `WorkOrder`, `Barang`, `ProgresPengerjaan`, `NotaPembayaran`).
- **Storage & Database**: `Server File Storage` dan `Database (MySQL)`.

> **💡 Cara Import ke Draw.io (Ikon UML Asli):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin salah satu blok kode `plantuml` di bawah ini (dari `@startuml` sampai `@enduml`), tempel, lalu klik **Insert**.

---

## 1. SD-01: Melakukan Login (SRS 4.7.1 / Gambar 4.15)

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

---

## 2. SD-02: Melakukan CRUD Work Order & Auto Generate QR di Awal (SRS 4.7.2 / Gambar 4.16)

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

---

## 3. SD-03: Mengelola Progress (SRS 4.7.3 / Gambar 4.17)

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

---

## 4. SD-04: Melihat Progress — Pelanggan (SRS 4.7.4 / Gambar 4.18)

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

---

## 5. SD-05: Mencari Work Order (SRS 4.7.5 / Gambar 4.19)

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

---

## 6. SD-06: Mengenerate QR Code — Inklusi Otomatis Work Order (SRS 4.7.6 / Gambar 4.20)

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

---

## 7. SD-07: Membuat Nota & Validasi Bukti Pembayaran (SRS 4.7.7 / Gambar 4.21)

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
