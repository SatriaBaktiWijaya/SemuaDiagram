# Activity Diagram: Mengelola Progress (SRS 4.3.3 / Gambar 4.7)

Diagram ini menggunakan **3 swimlane** (`Bagian Produksi`, `Sistem`, dan `Admin`) sesuai **Tabel 4.5** dan **Narasi 4.3.3** SRS:
- **Bagian Produksi** hanya memperbarui catatan progres pengerjaan dan mengunggah foto/dokumen pendukung.
- **Admin** memeriksa riwayat progres & foto dokumentasi, lalu melakukan pengesahan penyelesaian akhir (**End Progress**) untuk mengubah `status_wo` menjadi `"Selesai"`.

> **Cara Pakai di Draw.io (Hasil Asli UML Swimlane):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin kode di bawah ini, tempel (*paste*), lalu klik **Insert**.

```plantuml
@startuml
title AD-03: Mengelola Progress (Update Produksi & End Progress Admin)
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
:Tampilkan detail Work Order & form pembaruan progres;

|Bagian Produksi|
repeat
  :Isi keterangan tahapan pengerjaan\n(Antrean / Proses / Selesai);
  :Unggah foto atau dokumen pendukung;
  :Klik tombol Simpan Progres;
  |Sistem|
  :Validasi kelengkapan data &\nformat/ukuran berkas foto;
  backward :Tampilkan pesan kesalahan unggah;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data progres ke database &\nfoto dokumentasi ke server storage;
:Tampilkan notifikasi progres berhasil disimpan;

if () then ([Tahapan Belum Final])
  stop
else ([Siap Verifikasi End Progress])
  |Admin|
  :Pilih Work Order yang selesai\ndikerjakan Bagian Produksi;
  |Sistem|
  :Tampilkan riwayat progres &\nfoto dokumentasi pengerjaan;
  |Admin|
  :Periksa kelengkapan hasil pengerjaan;
  :Klik tombol "End Progress / Selesaikan Pekerjaan";
  |Sistem|
  :Tampilkan dialog konfirmasi\npenyelesaian akhir pekerjaan;
  |Admin|
  if () then ([Batal])
    |Sistem|
    :Tutup dialog konfirmasi &\npertahankan status_wo sebelumnya;
    stop
  else ([Ya, Selesaikan])
    |Sistem|
    :Ubah status_wo menjadi "Selesai" di database;
    :Tampilkan notifikasi pekerjaan telah selesai;
    stop
  endif
endif
@enduml
```
