# Sequence Diagram: Melakukan CRUD Work Order (SRS 4.7.2 / Gambar 4.16)

> **Arsitektur MVC + Service + File Storage + Database (MySQL)** — Meliputi `WorkOrder`, `Barang`, `QRCodeGenerator`, `Server File Storage`, `SendGatewayService`, dan `Database (MySQL)`.
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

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
