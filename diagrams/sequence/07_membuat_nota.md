# Sequence Diagram: Membuat Nota & Validasi Bukti Pembayaran (SRS 4.7.7 / Gambar 4.21)

> **Arsitektur MVC + Service + Database (MySQL)** — Memodelkan pembuatan nota melalui `PDFGenerator` (`generateNotaPDF()`) dengan status awal `"Belum Bayar"` serta blok `opt [Validasi Bukti Pembayaran]` sesuai Tabel 4.9 & Narasi 4.7.7.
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
control "PDFGenerator" as PDFService
database "Database (MySQL)" as DB

Admin -> NotaUI : Pilih Work Order yang telah selesai (end progress)
NotaUI -> NotaCtrl : create(id_wo)
NotaCtrl -> NotaModel : getRincianBiaya(id_wo)
NotaModel -> DB : SELECT * FROM work_orders / barang WHERE id_work_order=?
DB --> NotaModel : Return data rincian biaya pesanan
NotaModel --> NotaCtrl : Return rincian biaya
NotaCtrl --> NotaUI : Tampilkan rincian biaya pesanan

Admin -> NotaUI : Klik tombol "Buat Nota"
NotaUI -> NotaCtrl : store(request)
NotaCtrl -> NotaCtrl : Cek kelengkapan rincian biaya

alt Rincian Biaya Belum Lengkap
    NotaCtrl --> NotaUI : Return peringatan rincian biaya belum lengkap
    NotaUI --> Admin : Tampilkan alert "Harap lengkapi rincian biaya dahulu!"
else Rincian Biaya Lengkap & Valid
    NotaCtrl -> NotaModel : kalkulasiTotal()
    NotaModel --> NotaCtrl : Return total_biaya
    NotaCtrl -> NotaModel : save(id_nota, id_wo, id_user_admin, rincian_biaya, total_biaya, status="Belum Bayar")
    NotaModel -> DB : INSERT INTO nota_pembayaran (...)
    DB --> NotaModel : Record nota tersimpan
    NotaModel --> NotaCtrl : Return objek NotaPembayaran
    NotaCtrl -> PDFService : generateNotaPDF(nota)
    PDFService --> NotaCtrl : Return berkas PDF nota resmi
    NotaCtrl --> NotaUI : Kirim file PDF / pratinjau cetak
    NotaUI --> Admin : Tampilkan dokumen nota untuk konfirmasi / cetak
end

opt Validasi Bukti Pembayaran
    Admin -> NotaUI : Pilih nota berstatus "Menunggu Validasi"
    NotaUI -> NotaCtrl : preview(id_nota)
    NotaCtrl -> NotaModel : find(id_nota)
    NotaModel -> DB : SELECT * FROM nota_pembayaran WHERE id_nota=?
    DB --> NotaModel : Return detail nota & path bukti_pembayaran
    NotaModel --> NotaCtrl : Return objek NotaPembayaran
    NotaCtrl --> NotaUI : Tampilkan detail nota & berkas/foto bukti transfer
    Admin -> NotaUI : Periksa nominal/keabsahan & kirim keputusan validasi

    alt Bukti Valid (DP / Lunas)
        NotaUI -> NotaCtrl : validasiPembayaran(id_nota, "DP" / "Lunas")
        NotaCtrl -> NotaModel : validasiPembayaran("DP" / "Lunas")
        NotaModel -> DB : UPDATE nota_pembayaran SET status_pembayaran=? WHERE id_nota=?
        DB --> NotaModel : Status pembayaran diperbarui
        NotaModel --> NotaCtrl : Return sukses
        NotaCtrl --> NotaUI : Notifikasi status validasi berhasil ("DP" / "Lunas")
        NotaUI --> Admin : Tampilkan status nota terbaru
    else Bukti Tidak Valid (Ditolak)
        NotaUI -> NotaCtrl : validasiPembayaran(id_nota, "Ditolak")
        NotaCtrl -> NotaModel : validasiPembayaran("Ditolak")
        NotaModel -> DB : UPDATE nota_pembayaran SET status_pembayaran='Ditolak' WHERE id_nota=?
        DB --> NotaModel : Status diubah menjadi "Ditolak"
        NotaModel --> NotaCtrl : Return sukses
        NotaCtrl --> NotaUI : Notifikasi bukti ditolak (pelanggan dapat unggah ulang)
        NotaUI --> Admin : Tampilkan status nota "Ditolak"
    end
end
@enduml
```
