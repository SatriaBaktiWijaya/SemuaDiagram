# Activity Diagram: Melihat Progress — Pelanggan (SRS 4.3.4 / Gambar 4.8)

Diagram ini memodelkan alur lengkap pelanggan pada halaman pelacakan publik berbasis `qr_token` tanpa login sesuai **Tabel 4.6** dan **Narasi 4.3.4** SRS: melihat riwayat progres & foto dokumentasi, melihat rincian biaya & nota pembayaran, serta mengunggah (atau mengunggah ulang jika ditolak) berkas bukti pembayaran.

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-04: Melihat Progress, Nota & Unggah Bukti Pembayaran (Pelanggan)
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
:Pindai QR Code atau buka tautan pelacakan\n(/tracking?token=...);

|Sistem|
:Validasi qr_token & ambil data progres\nserta nota pembayaran terkait;

if () then ([Data Belum Tersedia])
  :Tampilkan pesan informasi\ndata progres belum tersedia;
  stop
else ([Data Tersedia])
endif

|Sistem|
:Tampilkan halaman pelacakan pesanan\n(riwayat progres, foto dokumentasi,\n& rincian nota jika tersedia);

|Pelanggan|
:Pantau riwayat status progres &\nfoto dokumentasi pengerjaan;

if () then ([Lihat Rincian Nota])
  :Periksa rincian biaya, dokumen nota,\n& status pembayaran;
else ([Tidak])
endif

if () then ([Tidak Unggah Bukti])
  stop
else ([Unggah Bukti Pembayaran])
endif

|Pelanggan|
repeat
  :Pilih berkas bukti pembayaran\n(atau unggah ulang jika status "Ditolak");
  :Klik tombol "Unggah Bukti Pembayaran";
  |Sistem|
  :Validasi format & ukuran berkas\nbukti pembayaran;
  backward :Tampilkan pesan kesalahan unggahan\n& minta unggah ulang file valid;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan berkas bukti pembayaran ke server storage;
:Ubah status_pembayaran nota menjadi "Menunggu Validasi";
:Tampilkan notifikasi bukti pembayaran berhasil diunggah;
stop
@enduml
```
