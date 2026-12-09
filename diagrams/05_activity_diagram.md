# 05. Activity Diagram — Sistem Informasi PT Alexander Cipta Karya

Dokumen ini memuat seluruh 7 **UML Activity Diagram dengan Swimlane** sesuai Bab 3.3 dokumen SRS (SKPL-BUBUT).

Format menggunakan **PlantUML** karena di Draw.io, PlantUML menghasilkan **notasi UML Activity Diagram asli** (kolom *swimlane* vertikal Aktor vs Sistem, *initial node* lingkaran hitam penuh, *final node* bullseye, *decision diamond* kosong dengan kondisi pada panah, dan *action* kotak bersudut tumpul) — sehingga tidak lagi menyerupai *flowchart* biasa.

> **💡 Cara Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML**.
> 3. Salin salah satu blok kode `plantuml` di bawah ini (dari `@startuml` sampai `@enduml`) lalu klik **Insert**.

---

## 1. AD-01: Melakukan Login (SRS 3.3.1)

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

---

## 2. AD-02: Melakukan CRUD Work Order (SRS 3.3.2)

Dipecah menjadi 4 sub-skenario (`Create`, `Update`, `Delete`, `Read`) agar tata letak *swimlane* di Draw.io tampil rapi tanpa ada kotak yang bertumpuk.

### 2.1 AD-02A: Tambah Work Order (Create)
```plantuml
@startuml
title AD-02A: Tambah Work Order (Create)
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
:Pilih menu Work Order;

|Sistem|
:Tampilkan daftar Work Order;

|Admin / Marketing|
:Klik tombol Tambah Work Order;

|Sistem|
:Tampilkan form Work Order kosong;

|Admin / Marketing|
repeat
  :Isi data pelanggan, barang, dan klik Simpan;
  |Sistem|
  :Validasi kelengkapan data Work Order;
  backward :Tampilkan pesan kesalahan input;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan data Work Order baru ke database;
:Auto generate QR Code tracking (1x di awal);
:Perbarui daftar Work Order;
:Tampilkan notifikasi berhasil;
stop
@enduml
```

### 2.2 AD-02B: Ubah Work Order (Update)
```plantuml
@startuml
title AD-02B: Ubah Work Order (Update)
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
:Pilih baris data Work Order;
:Klik tombol Ubah;

|Sistem|
:Tampilkan form edit berisi data terpilih;

|Admin / Marketing|
repeat
  :Ubah data pesanan dan klik Simpan;
  |Sistem|
  :Validasi perubahan data Work Order;
  backward :Tampilkan pesan kesalahan input;
repeat while () is ([Tidak Valid]) not ([Valid])

:Simpan perubahan data ke database;
:Perbarui daftar Work Order;
:Tampilkan notifikasi perubahan berhasil;
stop
@enduml
```

### 2.3 AD-02C: Hapus Work Order (Delete)
```plantuml
@startuml
title AD-02C: Hapus Work Order (Delete)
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
:Klik tombol Hapus;

|Sistem|
:Tampilkan dialog konfirmasi hapus;

|Admin / Marketing|
if () then ([Batal])
  |Sistem|
  :Tutup dialog konfirmasi;
  stop
else ([Ya, Hapus])
  |Sistem|
  :Hapus data Work Order dari database;
  :Perbarui daftar Work Order;
  :Tampilkan notifikasi hapus berhasil;
  stop
endif
@enduml
```

### 2.4 AD-02D: Lihat Detail Work Order (Read)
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

---

## 3. AD-03: Mengelola Progress (SRS 3.3.3)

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

---

## 4. AD-04: Melihat Progress — Pelanggan (SRS 3.3.4)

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

---

## 5. AD-05: Mencari Work Order (SRS 3.3.5)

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

---

## 6. AD-06: Mengenerate QR Code — Inklusi Otomatis (SRS 3.3.6)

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

---

## 7. AD-07: Membuat Nota Pembayaran (SRS 3.3.7)

```plantuml
@startuml
title AD-07: Membuat Nota Pembayaran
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
:Pilih Work Order yang siap ditagihkan;

|Sistem|
:Tampilkan rincian biaya pesanan pelanggan;

|Admin|
:Klik tombol Buat / Cetak Nota;

|Sistem|
:Periksa kelengkapan dan validitas rincian biaya;
if () then ([Belum Lengkap])
  :Tampilkan peringatan lengkapi rincian biaya dahulu;
  stop
else ([Lengkap & Valid])
  :Hitung total biaya akhir;
  :Simpan data nota ke database;
  :Hasilkan dokumen nota resmi format PDF;
  :Tampilkan pratinjau dokumen nota;
  |Admin|
  :Konfirmasi dan cetak nota pembayaran;
  stop
endif
@enduml
```
