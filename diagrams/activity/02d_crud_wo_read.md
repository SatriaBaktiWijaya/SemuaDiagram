# Activity Diagram: Lihat Detail Work Order — Read (SRS 4.3.2 / Gambar 4.6)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini (khusus **AD-02D: Read** saja), tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-02D: Lihat Detail Work Order (Read)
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
:Klik tombol Lihat Detail;

|Sistem|
:Ambil data lengkap Work Order & barang;
:Tampilkan halaman detail Work Order;
stop
@enduml
```
