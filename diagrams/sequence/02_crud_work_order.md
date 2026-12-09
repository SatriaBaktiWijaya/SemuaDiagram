# Sequence Diagram: Melakukan CRUD Work Order & Auto Generate QR di Awal (SRS 3.2.2 & 3.2.6)

> **Standar BCE (1 Actor – 1 Boundary – 1 Control – 1 Entity)**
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

Staf -> WOUI : Buka menu Work Order
WOUI -> WOCtrl : index()
WOCtrl -> WOModel : getAllWorkOrders()
WOModel --> WOCtrl : Return daftar Work Order
WOCtrl --> WOUI : Render tabel Work Order
WOUI --> Staf : Tampilkan daftar Work Order

opt Tambah Work Order (Create) & Auto Generate QR di Awal
    Staf -> WOUI : Klik "Tambah Work Order"
    WOUI --> Staf : Tampilkan form WO kosong
    Staf -> WOUI : Input data pelanggan & barang, klik Simpan
    WOUI -> WOCtrl : store(request)
    WOCtrl -> WOCtrl : Validasi kelengkapan form
    WOCtrl -> WOModel : create(data_wo, data_barang)
    WOModel --> WOCtrl : Return id_wo
    WOCtrl -> WOCtrl : generateQRCode(id_wo) & simpan berkas QR
    WOCtrl -> WOModel : updateQRCode(id_wo, qr_path, qr_token)
    WOModel --> WOCtrl : QR Code ditautkan ke Work Order
    WOCtrl --> WOUI : Kirim notifikasi sukses & data QR Code
    WOUI --> Staf : Tampilkan WO baru & opsi cetak/unduh QR
end

opt Ubah Work Order (Update)
    Staf -> WOUI : Pilih baris data & klik "Ubah"
    WOUI -> WOCtrl : edit(id_wo)
    WOCtrl -> WOModel : find(id_wo)
    WOModel --> WOCtrl : Return data WO
    WOCtrl --> WOUI : Tampilkan form edit WO
    Staf -> WOUI : Ubah atribut & klik Simpan
    WOUI -> WOCtrl : update(id_wo, request)
    WOCtrl -> WOModel : update(data_perubahan)
    WOModel --> WOCtrl : Pembaruan berhasil
    WOCtrl --> WOUI : Tampilkan notifikasi perubahan berhasil
end

opt Hapus Work Order (Delete)
    Staf -> WOUI : Pilih data & klik "Hapus"
    WOUI --> Staf : Tampilkan dialog konfirmasi hapus
    Staf -> WOUI : Klik "Ya, Konfirmasi Hapus"
    WOUI -> WOCtrl : destroy(id_wo)
    WOCtrl -> WOModel : delete(id_wo)
    WOModel --> WOCtrl : Hapus berhasil
    WOCtrl --> WOUI : Refresh tabel & tampilkan notifikasi berhasil
end
@enduml
```
