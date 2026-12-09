# Sequence Diagram: Membuat Nota Pembayaran (SRS 3.2.7)

> **Standar BCE (1 Actor – 1 Boundary – 1 Control – 1 Entity)**
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
@startuml
title SD-07: Membuat Nota Pembayaran
autonumber
skinparam shadowing false

actor "Admin" as Admin
boundary "NotaPage" as NotaUI
control "NotaController" as NotaCtrl
entity "NotaPembayaran" as NotaModel

Admin -> NotaUI : Pilih Work Order yang selesai dikerjakan
NotaUI -> NotaCtrl : prepareInvoice(id_wo)
NotaCtrl -> NotaModel : getRincianBiaya(id_wo)
NotaModel --> NotaCtrl : Return rincian biaya pengerjaan
NotaCtrl --> NotaUI : Tampilkan rincian biaya pesanan

Admin -> NotaUI : Klik tombol "Buat / Cetak Nota"
NotaUI -> NotaCtrl : generateInvoice(id_wo)
NotaCtrl -> NotaCtrl : Cek kelengkapan rincian biaya

alt Rincian Biaya Belum Lengkap
    NotaCtrl --> NotaUI : Return peringatan data biaya belum lengkap
    NotaUI --> Admin : Tampilkan alert "Harap lengkapi rincian biaya dahulu!"
else Rincian Biaya Lengkap & Valid
    NotaCtrl -> NotaCtrl : Kalkulasi total biaya akhir
    NotaCtrl -> NotaModel : create(id_nota, id_wo, total_biaya)
    NotaModel --> NotaCtrl : Record nota tersimpan
    NotaCtrl -> NotaCtrl : Render dokumen PDF nota resmi
    NotaCtrl --> NotaUI : Kirim file PDF / pratinjau cetak
    NotaUI --> Admin : Tampilkan dokumen nota untuk konfirmasi / cetak
end
@enduml
```
