# Panduan Lengkap Diagram & Integrasi Draw.io
## Sistem Informasi Work Order dan Tracking Progress — PT Alexander Cipta Karya (SRS-BUBUT 2026)

Dokumen ini merupakan panduan indeks dan petunjuk praktis untuk mengimpor, mengedit, dan memvisualisasikan seluruh **21 gambar/diagram** perangkat lunak yang telah disinkronkan 100% terhadap dokumen **Software Requirements Specification (SRS / SKPL-BUBUT)** terbaru (`diagrams/Docs/SRS ADEKPEEL.docx`).

---

## 1. Daftar Berkas Diagram (Sitemap)

Seluruh diagram telah dipisahkan menjadi file `.md` tersendiri agar Anda dapat langsung menyalin kode PlantUML / Mermaid per diagram tanpa perlu memotong (*crop*) kode secara manual.

### A. Diagram Utama (Kategori Induk)
| No | Kode Gambar SRS | Nama Diagram | Format | Path Berkas Markdown | Deskripsi Singkat |
|:---:|:---|:---|:---:|:---|:---|
| 0 | **Gambar 2.1** | **Utility Tree (Tabel 2.11)** | PlantUML | [07_utility_tree.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/07_utility_tree.md) | 7 cabang atribut kualitas (Security, Reliability, Performance, Availability Subbab 5.4, Maintainability, Usability, Compatibility) lengkap dengan ASR & prioritas. |
| 1 | **Gambar 4.1** | **Use Case Diagram** | PlantUML / Mermaid | [01_use_case_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/01_use_case_diagram.md) | 4 aktor (Admin, Marketing, Produksi, Pelanggan) dengan 7 UC (`UC-01` s.d. `UC-07`), Admin → `UC-03` (*end progress*), `UC-02 ..> UC-06 <<include>>`, `UC-05 ..> UC-02 <<extend>>`. |
| 2 | **Gambar 4.12** | **Class Diagram** | Mermaid | [02_class_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/02_class_diagram.md) | Arsitektur MVC Laravel (`BaseModel`, `BaseController`, 6 Model, 5 Controller, dan 3 Service DIP: `SendGatewayService`, `QRCodeGenerator`, `PDFGenerator`). |
| 3 | **Gambar 4.13** | **Context Diagram (DFD L0)** | Mermaid | [03_context_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/03_context_diagram.md) | 3 kelompok terminator (Internal, Pelanggan, Send Gateway API) tanpa fitur konsultasi; mencakup *end progress* Admin & unggah/validasi bukti pembayaran. |
| 4 | **Gambar 4.14** | **Entity Relationship Diagram (ERD)** | Mermaid | [04_erd_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/04_erd_diagram.md) | 6 entitas & 44 atribut sesuai Tabel 5.1 (`qr_code_path`, `rincian_biaya: text`, 5 status pembayaran, `Antrean \| Proses \| Selesai`, `created_at` & `updated_at`). |
| 5 | **Gambar 4.2–4.11** | **Activity Diagram (Kompilasi)** | PlantUML | [05_activity_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/05_activity_diagram.md) | Kompilasi seluruh Activity Diagram UML Swimlane sesuai Bab 4.3 dokumen SRS. |
| 6 | **Gambar 4.15–4.21** | **Sequence Diagram (Kompilasi)** | PlantUML | [06_sequence_diagram.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/06_sequence_diagram.md) | Kompilasi seluruh 7 Sequence Diagram (MVC + Service + File Storage + MySQL) sesuai Bab 4.7 dokumen SRS. |

---

### B. Berkas Satuan Activity Diagram (Direktori `diagrams/activity/`)
1. **Gambar 4.2 — AD-01 (Login)**: [01_login.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/01_login.md)
2. **Gambar 4.3 — AD-02A (CRUD WO — Create)**: [02a_crud_wo_create.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/02a_crud_wo_create.md)
3. **Gambar 4.4 — AD-02B (CRUD WO — Update)**: [02b_crud_wo_update.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/02b_crud_wo_update.md)
4. **Gambar 4.5 — AD-02C (CRUD WO — Delete)**: [02c_crud_wo_delete.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/02c_crud_wo_delete.md)
5. **Gambar 4.6 — AD-02D (CRUD WO — Read)**: [02d_crud_wo_read.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/02d_crud_wo_read.md) *(gabungan 4 blok terpisah juga tersedia di [02_crud_work_order.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/02_crud_work_order.md))*
6. **Gambar 4.7 — AD-03 (Mengelola Progress — 3 Swimlane: Produksi, Sistem, Admin)**: [03_mengelola_progres.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/03_mengelola_progres.md)
7. **Gambar 4.8 — AD-04 (Melihat Progress, Nota & Unggah Bukti Pembayaran)**: [04_melihat_progres.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/04_melihat_progres.md)
8. **Gambar 4.9 — AD-05 (Mencari Work Order)**: [05_mencari_work_order.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/05_mencari_work_order.md)
9. **Gambar 4.10 — AD-06 (Generate QR & Send Gateway API)**: [06_generate_qr.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/06_generate_qr.md)
10. **Gambar 4.11 — AD-07 (Membuat Nota & Validasi Bukti Pembayaran)**: [07_membuat_nota.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/activity/07_membuat_nota.md)

---

### C. Berkas Satuan Sequence Diagram (Direktori `diagrams/sequence/`)
1. **Gambar 4.15 — SD-01 (Login)**: [01_login.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/01_login.md)
2. **Gambar 4.16 — SD-02 (CRUD Work Order & Auto QR)**: [02_crud_work_order.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/02_crud_work_order.md)
3. **Gambar 4.17 — SD-03 (Mengelola Progress & End Progress Admin)**: [03_mengelola_progres.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/03_mengelola_progres.md)
4. **Gambar 4.18 — SD-04 (Melihat Progress, Nota & Unggah Bukti Bayar)**: [04_melihat_progres.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/04_melihat_progres.md)
5. **Gambar 4.19 — SD-05 (Mencari Work Order)**: [05_mencari_work_order.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/05_mencari_work_order.md)
6. **Gambar 4.20 — SD-06 (Generate QR & Send Gateway API)**: [06_generate_qr.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/06_generate_qr.md)
7. **Gambar 4.21 — SD-07 (Membuat Nota & Validasi Bukti Pembayaran)**: [07_membuat_nota.md](file:///e:/Coding/PermodelanPerangkatLunak/diagrams/sequence/07_membuat_nota.md)

---

## 2. Langkah-Langkah Mengimpor ke Draw.io

1. **Buka Draw.io** ([app.diagrams.net](https://app.diagrams.net/) atau versi Desktop).
2. **Pilih Menu Import Sesuai Format Blok Kode**:
   - Untuk blok ` ```plantuml ` (Utility Tree, Use Case Opsi 1, Activity Diagrams, Sequence Diagrams): klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
   - Untuk blok ` ```mermaid ` (Use Case Opsi 2/3, Class Diagram, Context Diagram, ERD): klik **Arrange** > **Insert** > **Advanced** > **Mermaid...**.
3. **Salin & Tempel Kode** (tanpa tanda backtick pembungkus), lalu klik **Insert**.
4. **Setelah Mengganti Gambar di Dokumen Word (`SRS ADEKPEEL.docx`)**:
   - Klik kanan pada **Daftar Gambar** → pilih **Update Field** → **Update entire table** agar seluruh nomor halaman dan judul gambar tetap sinkron.

---

## 3. Matriks Kepatuhan dan Konsistensi dengan SRS PT Alexander Cipta Karya

| Aspek SRS | Bagian Dokumen | Implementasi Diagram | Status |
|:---|:---|:---|:---:|
| **Aktor & Batasan** | Bab 1.2, 1.3.2, Tabel 1.1 | 4 Peran Aktor (Admin, Marketing, Produksi, Pelanggan) tanpa live chat/konsultasi; Admin *end progress* & validasi bukti bayar; Pelanggan unggah bukti bayar | **Sinkron 100%** |
| **Utility Tree & NFR** | Bab 2 (Tabel 2.11) | 7 cabang kualitas lengkap (Security, Reliability, Performance, Availability Subbab 5.4, Maintainability, Usability, Compatibility) | **Sinkron 100%** |
| **Kebutuhan Fungsional & UC** | Tabel 2.1, Tabel 4.1, Tabel 4.2 | 10 FR (`FR-001` s.d. `FR-010`) dipetakan ke 7 UC (`UC-01` s.d. `UC-07`), `Admin --> UC-03`, `UC-05 ..> UC-02 <<extend>>`, `UC-02 ..> UC-06 <<include>>` | **Sinkron 100%** |
| **Activity & Sequence** | Bab 4.2, 4.3, 4.7 | Seluruh skenario utama & eksepsional (termasuk *end progress* Admin, unggah/validasi bukti bayar, & *exception handling* Send Gateway API) | **Sinkron 100%** |
| **Kebutuhan Data (44 Atribut)** | Tabel 5.1, Bab 4.4, 4.6 | 6 entitas lengkap (`qr_code_path`, `qr_token`, `id_user_admin`, `rincian_biaya: text`, 5 status bayar, `Antrean/Proses/Selesai`, `created_at`/`updated_at`) | **Sinkron 100%** |
| **Arsitektur & Teknologi** | Bab 3 (SOLID/DIP), Tabel 5.4 | MVC Laravel, MySQL, Nginx, `QRCodeGenerator`, `PDFGenerator` (DomPDF), `Server File Storage`, dan `SendGatewayService` | **Sinkron 100%** |
