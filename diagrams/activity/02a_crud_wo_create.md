# Activity Diagram: Tambah Work Order — Create (SRS 4.3.2 / Gambar 4.3)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini (khusus **AD-02A: Create** saja), tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-02A: Tambah Work Order (Create)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Admin / Marketing|
start
:Pilih menu Work Order;

|Sistem|
:Tampilkan daftar Work Order;

|Admin / Marketing|
:Klik tombol Tambah Work Order;

|Sistem|
:Tampilkan form Work Order kosong;

|Admin / Marketing|
repeat
  :Isi data pelanggan, barang, dan klik Simpan;
  |Sistem|
  :Validasi kelengkapan data Work Order;
  backward :Tampilkan pesan kesalahan input;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data Work Order & barang ke database;
:Auto generate QR Code tracking (1x di awal)\n& kirim tautan via Send Gateway API (lihat AD-06);
:Perbarui daftar Work Order;
:Tampilkan notifikasi berhasil;
stop
@enduml
```
