# Activity Diagram: Melakukan CRUD Work Order (SRS 4.3.2)

**AD-02** dipecah menjadi **4 diagram skenario terpisah** sesuai urutan langkah **4a–4d pada Tabel 4.4** (`Create` → `Update` → `Delete` → `Read` / `A → B → C → D`) agar tata letak *swimlane* di Draw.io tampil 100% rapi dan tidak terjadi duplikasi gambar atau urutan kode yang melompat.

> **Catatan Urutan di Dokumen Word:**
> - **Gambar 4.3**: `AD-02A` — Tambah Work Order (Create) → file terpisah: [`02a_crud_wo_create.md`](./02a_crud_wo_create.md)
> - **Gambar 4.4**: `AD-02B` — Ubah Work Order (Update) → file terpisah: [`02b_crud_wo_update.md`](./02b_crud_wo_update.md)
> - **Gambar 4.5**: `AD-02C` — Hapus Work Order (Delete) → file terpisah: [`02c_crud_wo_delete.md`](./02c_crud_wo_delete.md)
> - **Gambar 4.6**: `AD-02D` — Lihat Detail Work Order (Read) → file terpisah: [`02d_crud_wo_read.md`](./02d_crud_wo_read.md)
>
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin **satu per satu** blok `@startuml ... @enduml` di bawah ini (jangan gabungkan dua blok sekaligus).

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

:Simpan data Work Order & barang ke database;
:Auto generate QR Code tracking (1x di awal)\n& kirim tautan via Send Gateway API (lihat AD-06);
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
