# Activity Diagram: Melakukan CRUD Work Order (SRS 3.3.2)

Karena PlantUML *swimlane* akan menumpuk kotak di kolom `Sistem` jika 4 cabang paralel (`Tambah`, `Ubah`, `Hapus`, `Lihat`) digabung dalam satu diagram, maka **AD-02** dipecah menjadi **4 diagram skenario terpisah** (Create, Update, Delete, Read) agar seluruh kotak dan panah di Draw.io tampil **100% rapi tanpa ada yang bertumpuk**.

> **Cara Pakai di Draw.io:**
> Klik **Arrange** > **Insert** > **Advanced** > **PlantUML**, lalu salin masing-masing blok `@startuml ... @enduml` di bawah ini.

---

## AD-02A: Tambah Work Order (Create)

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

---

## AD-02B: Ubah Work Order (Update)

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

---

## AD-02C: Hapus Work Order (Delete)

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

---

## AD-02D: Lihat Detail Work Order (Read)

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
