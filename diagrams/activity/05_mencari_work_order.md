# Activity Diagram: Mencari Work Order (SRS 4.3.5 / Gambar 4.9)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-05: Mencari Work Order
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
:Masukkan kata kunci (ID WO / Nama Pelanggan);
:Tekan Enter atau klik ikon Cari;

|Sistem|
:Filter data Work Order sesuai kata kunci;
if () then ([Data Ditemukan])
  :Tampilkan daftar hasil pencarian yang relevan;
  stop
else ([Tidak Ditemukan])
  :Tampilkan pesan data tidak ditemukan;
  stop
endif
@enduml
```
