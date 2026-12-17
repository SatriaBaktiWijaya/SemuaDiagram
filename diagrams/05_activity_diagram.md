# 05. Activity Diagram — Sistem Informasi PT Alexander Cipta Karya

Dokumen ini memuat seluruh 7 **UML Activity Diagram dengan Swimlane** sesuai **Bab 4.3** dokumen SRS (SKPL-BUBUT), dengan pemisahan 4 sub-diagram untuk AD-02 (`Create`, `Update`, `Delete`, `Read`) agar tidak terjadi duplikasi gambar maupun persilangan garis di Draw.io.

Format menggunakan **PlantUML** agar di Draw.io menghasilkan **notasi UML Activity Diagram asli** (kolom *swimlane* vertikal, *initial node* lingkaran hitam penuh, *final node* bullseye, *decision diamond* dengan kondisi guard, dan *action* bersudut tumpul).

> **💡 Cara Import ke Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin **satu blok** kode `plantuml` di bawah ini (dari `@startuml` sampai `@enduml`) lalu klik **Insert**.
>
> **File satuan mandiri** tersedia di direktori `diagrams/activity/` (`01_login.md`, `02a_crud_wo_create.md`, `02b_crud_wo_update.md`, `02c_crud_wo_delete.md`, `02d_crud_wo_read.md`, `03_mengelola_progres.md`, `04_melihat_progres.md`, `05_mencari_work_order.md`, `06_generate_qr.md`, `07_membuat_nota.md`).

---

## 1. AD-01: Melakukan Login (SRS 4.3.1 / Gambar 4.2)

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

## 2. AD-02: Melakukan CRUD Work Order (SRS 4.3.2 / Gambar 4.3–4.6)

Dipecah menjadi 4 sub-skenario berurutan **A → B → C → D** (`Create` → `Update` → `Delete` → `Read`) sesuai langkah 4a–4d pada Tabel 4.4 SRS.

### 2.1 AD-02A: Tambah Work Order (Create) — Gambar 4.3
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

### 2.2 AD-02B: Ubah Work Order (Update) — Gambar 4.4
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

### 2.3 AD-02C: Hapus Work Order (Delete) — Gambar 4.5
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

### 2.4 AD-02D: Lihat Detail Work Order (Read) — Gambar 4.6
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

## 3. AD-03: Mengelola Progress (SRS 4.3.3 / Gambar 4.7)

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

---

## 4. AD-04: Melihat Progress — Pelanggan (SRS 4.3.4 / Gambar 4.8)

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
  :Tampilkan halaman pelacakan pesanan;
  |Pelanggan|
  :Pilih informasi atau aksi pada halaman pelacakan;
  if () then ([Lihat Riwayat Progres])
    |Sistem|
    :Tampilkan riwayat status progres &\nfoto dokumentasi pengerjaan;
    |Pelanggan|
    :Pantau status pengerjaan terkini;
    stop
  elseif () then ([Lihat Rincian Nota])
    |Sistem|
    :Tampilkan rincian biaya & dokumen\nnota pembayaran (jika tersedia);
    |Pelanggan|
    :Periksa rincian biaya &\nstatus pembayaran nota;
    stop
  else ([Unggah Bukti Pembayaran])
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
  endif
endif
@enduml
```

---

## 5. AD-05: Mencari Work Order (SRS 4.3.5 / Gambar 4.9)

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

## 6. AD-06: Mengenerate QR Code — Inklusi Otomatis (SRS 4.3.6 / Gambar 4.10)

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

---

## 7. AD-07: Membuat Nota & Validasi Bukti Pembayaran (SRS 4.3.7 / Gambar 4.11)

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
