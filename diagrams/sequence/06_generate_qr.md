# Sequence Diagram: Mengenerate QR Code (SRS 3.2.6 - Inklusi Otomatis Work Order)

> **Standar BCE (Boundary – Control – Entity):** Hanya menggunakan **Actor**, **Boundary**, **Control**, dan **Entity**.
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
@startuml
title SD-06: Mengenerate QR Code (Inklusi Otomatis Work Order)
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel

Staf -> WOUI : Input data pesanan & submit form Work Order
WOUI -> WOCtrl : store(request)
WOCtrl -> WOModel : create(data_wo)
WOModel --> WOCtrl : Work Order tersimpan (id_wo terbit)

WOCtrl -> WOCtrl : Deteksi WO dibuat & ambil id_wo
WOCtrl -> WOCtrl : Generate gambar QR Code terhubung ke id_wo

WOCtrl -> WOModel : updateQRCode(id_wo, qr_image_path, qr_token)
WOModel --> WOCtrl : QR Code tersimpan & tertaut ke data pesanan

WOCtrl --> WOUI : Kirim respon sukses & data QR Code
WOUI --> Staf : Sediakan QR Code untuk dilihat / diunduh / dicetak
@enduml
```
