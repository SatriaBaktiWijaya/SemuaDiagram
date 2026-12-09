# Activity Diagram: Membuat Nota Pembayaran (SRS 3.3.7)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-07: Membuat Nota Pembayaran
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin|
start
:Pilih Work Order yang siap ditagihkan;

|Sistem|
:Tampilkan rincian biaya pesanan pelanggan;

|Admin|
:Klik tombol Buat / Cetak Nota;

|Sistem|
:Periksa kelengkapan dan validitas rincian biaya;
if () then ([Belum Lengkap])
  :Tampilkan peringatan lengkapi rincian biaya dahulu;
  stop
else ([Lengkap & Valid])
  :Hitung total biaya akhir;
  :Simpan data nota ke database;
  :Hasilkan dokumen nota resmi format PDF;
  :Tampilkan pratinjau dokumen nota;
  |Admin|
  :Konfirmasi dan cetak nota pembayaran;
  stop
endif
@enduml
```
