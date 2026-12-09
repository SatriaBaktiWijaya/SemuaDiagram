# Sequence Diagram: Mencari Work Order (SRS 3.2.5)

> **Standar BCE (Boundary – Control – Entity):** Hanya menggunakan **Actor**, **Boundary**, **Control**, dan **Entity**.
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
@startuml
title SD-05: Mencari Work Order
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel

Staf -> WOUI : Masukkan kata kunci (ID WO / Nama Pelanggan) & tekan Cari
WOUI -> WOCtrl : search(keyword)
WOCtrl -> WOModel : searchWorkOrders(keyword)
WOModel --> WOCtrl : Return hasil pencarian (List / Empty)

alt Data Ditemukan
    WOCtrl --> WOUI : Kirim daftar Work Order yang relevan
    WOUI --> Staf : Tampilkan baris data Work Order yang cocok
else Data Tidak Ditemukan
    WOCtrl --> WOUI : Kirim respon kosong
    WOUI --> Staf : Tampilkan pesan peringatan "Data tidak ditemukan"
end
@enduml
```
