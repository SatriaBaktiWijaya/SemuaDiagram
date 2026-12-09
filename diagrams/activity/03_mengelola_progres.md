# Activity Diagram: Mengelola Progress (SRS 3.3.3)

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-03: Mengelola Progress
skinparam shadowing false
skinparam activity {
  BackgroundColor White
  BorderColor #222222
  ArrowColor #222222
  DiamondBackgroundColor White
  DiamondBorderColor #222222
}

|Bagian Produksi|
start
:Pilih Work Order yang sedang dikerjakan;

|Sistem|
:Tampilkan detail Work Order dan form progres;

|Bagian Produksi|
repeat
  :Isi keterangan tahapan pengerjaan;
  :Unggah foto dokumentasi pengerjaan;
  :Klik tombol Simpan Progres;
  |Sistem|
  :Validasi data dan format berkas foto;
  backward :Tampilkan pesan kesalahan unggah;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data progres dan foto ke server;
:Tampilkan notifikasi progres berhasil disimpan;

|Bagian Produksi|
if () then ([Belum Selesai])
  stop
else ([Pekerjaan Selesai])
  :Klik tombol Selesaikan Pekerjaan;
  |Sistem|
  :Tampilkan dialog konfirmasi penyelesaian;
  |Bagian Produksi|
  if () then ([Batal])
    |Sistem|
    :Tutup dialog dan pertahankan status;
    stop
  else ([Ya, Selesai])
    |Sistem|
    :Ubah status Work Order menjadi Selesai;
    :Tampilkan notifikasi pekerjaan selesai;
    stop
  endif
endif
@enduml
```
