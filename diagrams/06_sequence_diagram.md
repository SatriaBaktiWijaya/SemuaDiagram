# 06. Sequence Diagram — Sistem Informasi PT Alexander Cipta Karya

Dokumen ini memuat seluruh 7 *Sequence Diagram* sistem informasi PT Alexander Cipta Karya sesuai Bab 3.2 dokumen SRS (SKPL-BUBUT), dirancang ketat mengikuti standar **BCE 1–1–1 (*1 Actor, 1 Boundary, 1 Control, 1 Entity*)**:
- **Actor**: Pengguna sistem.
- **Boundary** (`boundary`): 1 halaman antarmuka per diagram.
- **Control** (`control`): 1 controller pengendali logika bisnis per diagram.
- **Entity** (`entity`): 1 entitas data utama per diagram.

> **💡 Cara Import ke Draw.io (Ikon UML BCE Asli):**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin salah satu blok kode `plantuml` di bawah ini (dari `@startuml` sampai `@enduml`), tempel, lalu klik **Insert**.

---

## 1. SD-01: Melakukan Login (SRS 3.2.1)

```plantuml
@startuml
title SD-01: Melakukan Login
autonumber
skinparam shadowing false

actor "Pengguna\n(Admin / Mkt / Prod)" as Pengguna
boundary "LoginPage" as LoginUI
control "AuthController" as AuthCtrl
entity "User" as UserModel

Pengguna -> LoginUI : Buka halaman login
LoginUI --> Pengguna : Tampilkan form input kredensial
Pengguna -> LoginUI : Masukkan username & password, klik Login
LoginUI -> AuthCtrl : submitLogin(username, password)
AuthCtrl -> UserModel : findByUsername(username)
UserModel --> AuthCtrl : Return objek User / null

alt Kredensial Valid & Password Cocok
    AuthCtrl -> AuthCtrl : Set session & identifikasi role
    AuthCtrl --> LoginUI : Redirect ke dashboard sesuai role
    LoginUI --> Pengguna : Tampilkan halaman Dashboard
else Kredensial Salah / Tidak Ditemukan
    AuthCtrl --> LoginUI : Return gagal otentikasi
    LoginUI --> Pengguna : Tampilkan pesan kesalahan login
end
@enduml
```

---

## 2. SD-02: Melakukan CRUD Work Order & Auto Generate QR di Awal (SRS 3.2.2)

```plantuml
@startuml
title SD-02: Melakukan CRUD Work Order & Auto Generate QR di Awal
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel

Staf -> WOUI : Buka menu Work Order
WOUI -> WOCtrl : index()
WOCtrl -> WOModel : getAllWorkOrders()
WOModel --> WOCtrl : Return daftar Work Order
WOCtrl --> WOUI : Render tabel Work Order
WOUI --> Staf : Tampilkan daftar Work Order

opt Tambah Work Order (Create) & Auto Generate QR di Awal
    Staf -> WOUI : Klik "Tambah Work Order"
    WOUI --> Staf : Tampilkan form WO kosong
    Staf -> WOUI : Input data pelanggan & barang, klik Simpan
    WOUI -> WOCtrl : store(request)
    WOCtrl -> WOCtrl : Validasi kelengkapan form
    WOCtrl -> WOModel : create(data_wo, data_barang)
    WOModel --> WOCtrl : Return id_wo
    WOCtrl -> WOCtrl : generateQRCode(id_wo) & simpan berkas QR
    WOCtrl -> WOModel : updateQRCode(id_wo, qr_path, qr_token)
    WOModel --> WOCtrl : QR Code ditautkan ke Work Order
    WOCtrl --> WOUI : Kirim notifikasi sukses & data QR Code
    WOUI --> Staf : Tampilkan WO baru & opsi cetak/unduh QR
end

opt Ubah Work Order (Update)
    Staf -> WOUI : Pilih baris data & klik "Ubah"
    WOUI -> WOCtrl : edit(id_wo)
    WOCtrl -> WOModel : find(id_wo)
    WOModel --> WOCtrl : Return data WO
    WOCtrl --> WOUI : Tampilkan form edit WO
    Staf -> WOUI : Ubah atribut & klik Simpan
    WOUI -> WOCtrl : update(id_wo, request)
    WOCtrl -> WOModel : update(data_perubahan)
    WOModel --> WOCtrl : Pembaruan berhasil
    WOCtrl --> WOUI : Tampilkan notifikasi perubahan berhasil
end

opt Hapus Work Order (Delete)
    Staf -> WOUI : Pilih data & klik "Hapus"
    WOUI --> Staf : Tampilkan dialog konfirmasi hapus
    Staf -> WOUI : Klik "Ya, Konfirmasi Hapus"
    WOUI -> WOCtrl : destroy(id_wo)
    WOCtrl -> WOModel : delete(id_wo)
    WOModel --> WOCtrl : Hapus berhasil
    WOCtrl --> WOUI : Refresh tabel & tampilkan notifikasi berhasil
end
@enduml
```

---

## 3. SD-03: Mengelola Progress (SRS 3.2.3)

```plantuml
@startuml
title SD-03: Mengelola Progress
autonumber
skinparam shadowing false

actor "Bagian Produksi" as Prod
boundary "ProgresPage" as ProgUI
control "ProgresController" as ProgCtrl
entity "ProgresPengerjaan" as ProgModel

Prod -> ProgUI : Pilih Work Order yang sedang dikerjakan
ProgUI -> ProgCtrl : getDetail(id_wo)
ProgCtrl -> ProgModel : getByWorkOrder(id_wo)
ProgModel --> ProgCtrl : Return detail & riwayat progres
ProgCtrl --> ProgUI : Tampilkan detail pesanan & form update progres

Prod -> ProgUI : Input keterangan & unggah foto pengerjaan, klik Simpan
ProgUI -> ProgCtrl : storeProgres(id_wo, file, status, keterangan)
ProgCtrl -> ProgCtrl : Validasi format gambar (JPG/PNG) & simpan file
ProgCtrl -> ProgModel : insertProgres(id_wo, status, foto_path, keterangan)
ProgModel --> ProgCtrl : Return status sukses
ProgCtrl --> ProgUI : Notifikasi progres & dokumentasi berhasil diperbarui
ProgUI --> Prod : Tampilkan riwayat progres terbaru

opt Konfirmasi Pengerjaan Selesai (Finish)
    Prod -> ProgUI : Klik "Selesaikan Pekerjaan"
    ProgUI --> Prod : Tampilkan dialog konfirmasi
    Prod -> ProgUI : Klik "Ya, Pekerjaan Selesai"
    ProgUI -> ProgCtrl : markAsComplete(id_wo)
    ProgCtrl -> ProgModel : completeProgress(id_wo, 'Selesai')
    ProgModel --> ProgCtrl : Konfirmasi status selesai diperbarui
    ProgCtrl --> ProgUI : Notifikasi status pengerjaan selesai
    ProgUI --> Prod : Perbarui status Work Order menjadi "Selesai"
end
@enduml
```

---

## 4. SD-04: Melihat Progress — Pelanggan (SRS 3.2.4)

```plantuml
@startuml
title SD-04: Melihat Progress (Pelanggan)
autonumber
skinparam shadowing false

actor "Pelanggan" as Pelanggan
boundary "TrackingPublicPage" as TrackUI
control "TrackingController" as TrackCtrl
entity "ProgresPengerjaan" as ProgModel

Pelanggan -> TrackUI : Pindai QR Code / buka URL (/tracking?token=...)
TrackUI -> TrackCtrl : showPublicProgress(qr_token)
TrackCtrl -> ProgModel : findProgressByToken(qr_token)
ProgModel --> TrackCtrl : Return data progres & foto / null

alt Data Progres Ditemukan & Tersedia
    TrackCtrl --> TrackUI : Render informasi progres, foto, & status terkini
    TrackUI --> Pelanggan : Tampilkan riwayat pengerjaan barang
else Data Belum Tersedia / Kode Tidak Dikenali
    TrackCtrl --> TrackUI : Return status 404 / data kosong
    TrackUI --> Pelanggan : Tampilkan pesan "Informasi progres belum tersedia"
end
@enduml
```

---

## 5. SD-05: Mencari Work Order (SRS 3.2.5)

```plantuml
@startuml
title SD-05: Mencari Work Order
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel

Staf -> WOUI : Masukkan kata kunci (ID WO / Nama Pelanggan) & tekan Cari
WOUI -> WOCtrl : search(keyword)
WOCtrl -> WOModel : searchWorkOrders(keyword)
WOModel --> WOCtrl : Return hasil pencarian (List / Empty)

alt Data Ditemukan
    WOCtrl --> WOUI : Kirim daftar Work Order yang relevan
    WOUI --> Staf : Tampilkan baris data Work Order yang cocok
else Data Tidak Ditemukan
    WOCtrl --> WOUI : Kirim respon kosong
    WOUI --> Staf : Tampilkan pesan peringatan "Data tidak ditemukan"
end
@enduml
```

---

## 6. SD-06: Mengenerate QR Code — Inklusi Otomatis Work Order (SRS 3.2.6)

```plantuml
@startuml
title SD-06: Mengenerate QR Code (Inklusi Otomatis Work Order)
autonumber
skinparam shadowing false

actor "Admin / Marketing" as Staf
boundary "WorkOrderPage" as WOUI
control "WorkOrderController" as WOCtrl
entity "WorkOrder" as WOModel

Staf -> WOUI : Input data pesanan & submit form Work Order
WOUI -> WOCtrl : store(request)
WOCtrl -> WOModel : create(data_wo)
WOModel --> WOCtrl : Work Order tersimpan (id_wo terbit)

WOCtrl -> WOCtrl : Deteksi WO dibuat & ambil id_wo
WOCtrl -> WOCtrl : Generate gambar QR Code terhubung ke id_wo

WOCtrl -> WOModel : updateQRCode(id_wo, qr_image_path, qr_token)
WOModel --> WOCtrl : QR Code tersimpan & tertaut ke data pesanan

WOCtrl --> WOUI : Kirim respon sukses & data QR Code
WOUI --> Staf : Sediakan QR Code untuk dilihat / diunduh / dicetak
@enduml
```

---

## 7. SD-07: Membuat Nota Pembayaran (SRS 3.2.7)

        ```plantuml
        @startuml
        title SD-07: Membuat Nota P embayaran
        autonumber
        skinparam shadowing false

        actor "Admin" as Admin
        boundary "NotaPage" as NotaUI
        control "NotaController" as NotaCtrl
        entity "NotaPembayaran" as NotaModel

        Admin -> NotaUI : Pilih Work Order yang selesai dikerjakan
        NotaUI -> NotaCtrl : prepareInvoice(id_wo)
        NotaCtrl -> NotaModel : getRincianBiaya(id_wo)
        NotaModel --> NotaCtrl : Return rincian biaya pengerjaan
        NotaCtrl --> NotaUI : Tampilkan rincian biaya pesanan

        Admin -> NotaUI : Klik tombol "Buat / Cetak Nota"
        NotaUI -> NotaCtrl : generateInvoice(id_wo)
        NotaCtrl -> NotaCtrl : Cek kelengkapan rincian biaya

        alt Rincian Biaya Belum Lengkap
            NotaCtrl --> NotaUI : Return peringatan data biaya belum lengkap
            NotaUI --> Admin : Tampilkan alert "Harap lengkapi rincian biaya dahulu!"
        else Rincian Biaya Lengkap & Valid
            NotaCtrl -> NotaCtrl : Kalkulasi total biaya akhir
            NotaCtrl -> NotaModel : create(id_nota, id_wo, total_biaya)
            NotaModel --> NotaCtrl : Record nota tersimpan
            NotaCtrl -> NotaCtrl : Render dokumen PDF nota resmi
            NotaCtrl --> NotaUI : Kirim file PDF / pratinjau cetak
            NotaUI --> Admin : Tampilkan dokumen nota untuk konfirmasi / cetak
        end
        @enduml
```
