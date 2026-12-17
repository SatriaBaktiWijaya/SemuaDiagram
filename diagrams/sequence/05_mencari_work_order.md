# Sequence Diagram: Mencari Work Order (SRS 4.7.5 / Gambar 4.19)

> **Arsitektur MVC + Database (MySQL)** — Sinkron dengan Class Diagram (`WorkOrderController.search`, `WorkOrder.searchWO`).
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
