# Activity Diagram: Membuat Nota & Validasi Bukti Pembayaran (SRS 4.3.7 / Gambar 4.11)

Diagram ini memodelkan dua alur aktivitas Admin pada pengelolaan nota sesuai **Tabel 4.9**, **Narasi 4.3.7**, dan **Tabel 5.1** SRS:
1. **Pembuatan Dokumen Nota Pembayaran** (status awal `"Belum Bayar"` + format PDF/cetak).
2. **Validasi Bukti Pembayaran Pelanggan** untuk nota berstatus `"Menunggu Validasi"` menjadi `"DP"`, `"Lunas"`, atau `"Ditolak"`.

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-07: Membuat Nota & Validasi Bukti Pembayaran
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
if () then ([Buat Nota Baru])
  :Pilih Work Order yang telah selesai\n(end progress);
  |Sistem|
  :Tampilkan rincian biaya pesanan pelanggan;
  |Admin|
  :Klik tombol "Buat Nota";
  |Sistem|
  :Periksa kelengkapan & validitas rincian biaya;
  if () then ([Belum Lengkap])
    :Tampilkan pesan peringatan\nlengkapi rincian biaya dahulu;
    stop
  else ([Lengkap & Valid])
    :Kalkulasi total biaya akhir;
    :Simpan data nota ke database\ndengan status awal "Belum Bayar";
    :Hasilkan dokumen nota resmi format PDF / cetak;
    :Tampilkan pratinjau dokumen nota;
    |Admin|
    :Konfirmasi, unduh, atau cetak nota pembayaran;
    stop
  endif
else ([Validasi Bukti Pembayaran])
  |Admin|
  :Pilih data nota berstatus "Menunggu Validasi";
  |Sistem|
  :Tampilkan detail nota beserta\nberkas/foto bukti transfer pelanggan;
  |Admin|
  :Periksa kesesuaian nominal &\nkeabsahan bukti pembayaran;
  if () then ([Valid: DP / Lunas])
    :Pilih keputusan validasi ("DP" atau "Lunas");
    |Sistem|
    :Perbarui status_pembayaran nota\nmenjadi "DP" atau "Lunas";
    :Tampilkan notifikasi status validasi\npembayaran berhasil diperbarui;
    stop
  else ([Tidak Valid: Ditolak])
    :Pilih keputusan validasi "Ditolak";
    |Sistem|
    :Perbarui status_pembayaran nota menjadi "Ditolak"\n(pelanggan dapat mengunggah ulang bukti);
    :Tampilkan notifikasi bukti pembayaran ditolak;
    stop
  endif
endif
@enduml
```
