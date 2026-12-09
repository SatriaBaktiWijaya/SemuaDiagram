# Activity Diagram: Melihat Progress (Pelanggan) (SRS 3.3.4)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-04: Melihat Progress (Pelanggan)
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Pelanggan|
start
:Pindai QR Code atau buka URL tracking;

|Sistem|
:Terima parameter token dan ambil data progres;
if () then ([Data Tersedia])
  :Tampilkan informasi progres dan foto dokumentasi;
  |Pelanggan|
  :Pantau status pengerjaan terkini;
  stop
else ([Data Belum Tersedia])
  |Sistem|
  :Tampilkan pesan data progres belum tersedia;
  stop
endif
@enduml
```
