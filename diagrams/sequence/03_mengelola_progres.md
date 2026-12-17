# Sequence Diagram: Mengelola Progress (SRS 4.7.3 / Gambar 4.17)

> **Arsitektur MVC + File Storage + Database (MySQL)** — Memisahkan peran **Bagian Produksi** (update progres & unggah foto ke `ProgresPengerjaan`) dan **Admin** (*End Progress* yang memperbarui `status_wo` pada model `WorkOrder` menjadi `"Selesai"`).
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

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
