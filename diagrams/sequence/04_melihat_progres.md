# Sequence Diagram: Melihat Progress (Pelanggan / Public Tracking) (SRS 3.2.4)

> **Standar BCE (1 Actor – 1 Boundary – 1 Control – 1 Entity)**
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
@startuml
title SD-04: Melihat Progress (Pelanggan)
autonumber
skinparam shadowing false

actor "Pelanggan" as Pelanggan
boundary "TrackingPublicPage" as TrackUI
control "TrackingController" as TrackCtrl
entity "ProgresPengerjaan" as ProgModel

Pelanggan -> TrackUI : Pindai QR Code / buka URL (/tracking?token=...)
TrackUI -> TrackCtrl : showPublicProgress(qr_token)
TrackCtrl -> ProgModel : findProgressByToken(qr_token)
ProgModel --> TrackCtrl : Return data progres & foto / null

alt Data Progres Ditemukan & Tersedia
    TrackCtrl --> TrackUI : Render informasi progres, foto, & status terkini
    TrackUI --> Pelanggan : Tampilkan riwayat pengerjaan barang
else Data Belum Tersedia / Kode Tidak Dikenali
    TrackCtrl --> TrackUI : Return status 404 / data kosong
    TrackUI --> Pelanggan : Tampilkan pesan "Informasi progres belum tersedia"
end
@enduml
```
