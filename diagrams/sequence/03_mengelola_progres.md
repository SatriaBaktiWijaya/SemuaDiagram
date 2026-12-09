# Sequence Diagram: Mengelola Progress (SRS 3.2.3)

> **Standar BCE (1 Actor – 1 Boundary – 1 Control – 1 Entity)**
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
    @startuml
    title SD-03: Mengelola Progress
    autonumber
    skinparam shadowing false

    actor "Bagian Produksi" as Prod
    boundary "ProgresPage" as ProgUI
    control "ProgresController" as ProgCtrl
    entity "ProgresPengerjaan" as ProgModel

    Prod -> ProgUI : Pilih Work Order yang sedang dikerjakan
    ProgUI -> ProgCtrl : getDetail(id_wo)
    ProgCtrl -> ProgModel : getByWorkOrder(id_wo)
    ProgModel --> ProgCtrl : Return detail & riwayat progres
    ProgCtrl --> ProgUI : Tampilkan detail pesanan & form update progres

    Prod -> ProgUI : Input keterangan & unggah foto pengerjaan, klik Simpan
    ProgUI -> ProgCtrl : storeProgres(id_wo, file, status, keterangan)
    ProgCtrl -> ProgCtrl : Validasi format gambar (JPG/PNG) & simpan file
    ProgCtrl -> ProgModel : insertProgres(id_wo, status, foto_path, keterangan)
    ProgModel --> ProgCtrl : Return status sukses
    ProgCtrl --> ProgUI : Notifikasi progres & dokumentasi berhasil diperbarui
    ProgUI --> Prod : Tampilkan riwayat progres terbaru

    opt Konfirmasi Pengerjaan Selesai (Finish)
        Prod -> ProgUI : Klik "Selesaikan Pekerjaan"
        ProgUI --> Prod : Tampilkan dialog konfirmasi
        Prod -> ProgUI : Klik "Ya, Pekerjaan Selesai"
        ProgUI -> ProgCtrl : markAsComplete(id_wo)
        ProgCtrl -> ProgModel : completeProgress(id_wo, 'Selesai')
        ProgModel --> ProgCtrl : Konfirmasi status selesai diperbarui
        ProgCtrl --> ProgUI : Notifikasi status pengerjaan selesai
        ProgUI --> Prod : Perbarui status Work Order menjadi "Selesai"
    end
    @enduml
```
