# Activity Diagram: Mengenerate QR (Inklusi Otomatis Work Order) (SRS 3.3.6)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-06: Mengenerate QR Code (Inklusi Otomatis Work Order)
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
:Submit form pembuatan Work Order baru;

|Sistem|
:Deteksi Work Order berhasil dibuat;
:Ambil nomor ID Work Order yang sedang diproses;
:Generate gambar QR Code terhubung ke ID WO;
:Simpan dan tautkan QR Code ke database pesanan;
:Sediakan QR Code untuk dilihat atau diunduh;

|Admin / Marketing|
:Lihat, unduh, atau cetak QR Code;
stop
@enduml
```
