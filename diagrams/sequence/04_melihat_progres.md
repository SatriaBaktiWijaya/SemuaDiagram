# Sequence Diagram: Melihat Progress, Nota & Unggah Bukti Pembayaran (SRS 4.7.4 / Gambar 4.18)

> **Arsitektur MVC + File Storage + Database (MySQL)** — Terbagi dalam 3 blok `opt` sesuai Tabel 4.6 & Narasi 4.7.4: melihat riwayat progres, melihat rincian nota pembayaran, dan mengunggah bukti pembayaran.
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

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
