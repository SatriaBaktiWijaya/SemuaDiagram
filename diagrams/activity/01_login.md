# Activity Diagram: Melakukan Login (SRS 4.3.1)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-01: Melakukan Login
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Pengguna (Admin / Marketing / Produksi)|
start
:Buka halaman login;

|Sistem|
:Tampilkan form login;

|Pengguna (Admin / Marketing / Produksi)|
repeat
  :Masukkan username dan password;
  :Klik tombol Login;
  |Sistem|
  :Validasi kredensial pengguna;
  backward :Tampilkan pesan kesalahan login;
repeat while () is ([Tidak Valid]) not ([Valid])

:Buat sesi dan identifikasi role;
:Tampilkan dashboard sesuai role;
stop
@enduml
```
