# Sequence Diagram: Mengenerate QR Code & Send Gateway API (SRS 4.7.6 / Gambar 4.20)

> **Arsitektur MVC + Service + File Storage + Database (MySQL)** — Memodelkan `QRCodeGenerator`, `Server File Storage`, `WorkOrder` (`qr_code_path` & `qr_token`), `Database (MySQL)`, dan `SendGatewayService` beserta *exception handling* sesuai Tabel 4.8 & Narasi 4.7.6.
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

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
