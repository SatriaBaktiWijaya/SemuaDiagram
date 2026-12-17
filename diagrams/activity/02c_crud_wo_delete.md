# Activity Diagram: Hapus Work Order — Delete (SRS 4.3.2 / Gambar 4.5)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini (khusus **AD-02C: Delete** saja), tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-02C: Hapus Work Order (Delete)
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
:Pilih data Work Order;
:Klik tombol Hapus;

|Sistem|
:Tampilkan dialog konfirmasi hapus;

|Admin / Marketing|
if () then ([Batal])
  |Sistem|
  :Tutup dialog konfirmasi;
  stop
else ([Ya, Hapus])
  |Sistem|
  :Hapus data Work Order dari database;
  :Perbarui daftar Work Order;
  :Tampilkan notifikasi hapus berhasil;
  stop
endif
@enduml
```
