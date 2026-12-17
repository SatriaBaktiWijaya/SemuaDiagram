# Activity Diagram: Mengenerate QR Code — Inklusi Otomatis Work Order (SRS 4.3.6 / Gambar 4.10)

Diagram ini memodelkan pembangkitan QR Code otomatis beserta penyimpanan `qr_code_path` dan `qr_token`, serta pengiriman tautan pelacakan melalui **Send Gateway API** lengkap dengan *exception handling* untuk nomor telepon tidak valid maupun gangguan/timeout API sesuai **FR-010**, **Tabel 4.8**, dan **Narasi 4.3.6** SRS.

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-06: Mengenerate QR Code & Pengiriman Tautan (Send Gateway API)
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
:Deteksi Work Order berhasil disimpan &\nambil id_work_order;
:Generate gambar QR Code unik &\ntoken pelacakan (qr_token);
:Simpan berkas gambar QR ke server storage &\ntautkan qr_code_path serta qr_token di database;
:Periksa ketersediaan & format nomor telepon pelanggan;

if () then ([Nomor Kosong / Tidak Valid])
  :Batalkan pengiriman tautan otomatis\n(WO & QR Code tetap tersimpan);
  :Tampilkan peringatan nomor tidak valid &\nsediakan opsi unduh QR / salin tautan manual;
  |Admin / Marketing|
  :Unduh gambar QR Code atau\nsalin tautan pelacakan manual;
  stop
else ([Nomor Valid])
  |Sistem|
  :Kirim request tautan pelacakan pesanan\nke Send Gateway API;
  |Send Gateway API|
  :Proses pengiriman pesan tautan tracking\nke nomor pelanggan;
  |Sistem|
  if () then ([Koneksi Gagal / Timeout])
    :Jalankan exception handling & catat error log\n(jangan batalkan simpan WO & QR Code);
    :Tampilkan notifikasi pengiriman gagal &\narahkan unduh QR / salin tautan manual;
    |Admin / Marketing|
    :Unduh gambar QR Code atau\nsalin tautan pelacakan manual;
    stop
  else ([Berhasil Terkirim])
    :Tampilkan notifikasi QR Code siap &\ntautan pelacakan berhasil terkirim;
    |Admin / Marketing|
    :Lihat, unduh, atau cetak QR Code;
    stop
  endif
endif
@enduml
```
