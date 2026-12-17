# 07. Utility Tree (Tabel 2.11) — Sistem Informasi PT Alexander Cipta Karya

Diagram **Utility Tree** ini menggunakan **PlantUML (`@startmindmap`)** dengan tema **Light** dan tata letak horizontal yang rapi (sesuai **Tabel 2.11 Utility Tree** pada Bab 2 dokumen SRS), sehingga saat dimasukkan ke Draw.io hasilnya melebar rapi ke samping tanpa teks terpotong.

> **Cara Pakai di Draw.io:**
> 1. Buka [draw.io](https://app.diagrams.net/).
> 2. Klik menu **Arrange** > **Insert** > **Advanced** > **PlantUML...**.
> 3. Salin (*copy*) seluruh kode di dalam blok di bawah ini (dari `@startmindmap` sampai `@endmindmap`) dan tempel (*paste*) ke Draw.io.
> 4. Klik **Insert**.

```plantuml
@startmindmap
skinparam shadowing false
<style>
mindmapDiagram {
  node {
    BackgroundColor #F8FAFC
    LineColor #64748B
    FontColor #0F172A
    RoundCorner 12
  }
}
</style>

*[#EDE7F6] **Utility Tree**\nSistem Informasi Work Order\n& Tracking Progress
**[#F1F5F9] **Security**
***[#E0F2FE] Authentication & Authorization
****[#FEE2E2] **(H, H)**\nPengguna tidak terautentikasi atau staf di luar hak aksesnya mencoba mengakses fitur/URL terbatas saat operasional normal;\nsistem menolak 100% akses lintas role, mewajibkan login untuk seluruh fitur internal,\ndan membatasi akses publik pelanggan via token QR (hanya baca progres/nota & unggah bukti pembayaran).\n//Ref: FR-002, FR-006, NFR-003, QA-03, ASR-01//
**[#F1F5F9] **Reliability**
***[#E0F2FE] Failure-Free Operation & Data Integrity
****[#FEE2E2] **(H, H)**\nAdmin, Marketing, Produksi, atau Pelanggan menyimpan data Work Order, mengunggah foto progres,\nmembuat nota, atau mengunggah/memvalidasi bukti pembayaran saat operasional normal;\nsistem memvalidasi dan menyimpan transaksi dengan 0% data loss dan kegagalan simpan <= 0,1%.\n//Ref: FR-003, FR-004, FR-009, NFR-004, QA-04, ASR-02//
**[#F1F5F9] **Performance**
***[#E0F2FE] Response Time & Concurrency
****[#FEF3C7] **(H, M)**\nHingga 60 pengguna bersamaan (staf internal dan pelanggan) mengakses halaman, mencari WO,\natau memindai QR Code pada beban puncak;\nsistem menampilkan data dalam waktu <= 2 detik.\n//Ref: FR-006, FR-007, NFR-002, QA-02, ASR-03//
**[#F1F5F9] **Availability**
***[#E0F2FE] Uptime & Failure Recovery
****[#FEF3C7] **(H, M)**\nLayanan web (Nginx/Laravel) atau basis data MySQL mengalami kegagalan mendadak pada jam operasional;\nsistem mencatat log error dan layanan pulih dengan MTTR <= 30 menit serta uptime >= 99%.\n//Ref: NFR-005, QA-05, ASR-04, Subbab 5.4//
**[#F1F5F9] **Maintainability (Modifiability)**
***[#E0F2FE] Modifiability & Extensibility
****[#FEF3C7] **(M, H)**\nPerusahaan meminta perubahan minor pada field Work Order atau format nota saat pengembangan/pemeliharaan;\npengembang mengubah modul terlokalisasi dan mengujinya dalam <= 2 person-days tanpa merusak modul lain.\n//Ref: NFR-007, QA-07, ASR-05//
**[#F1F5F9] **Usability**
***[#E0F2FE] Operability & Learnability
****[#DCFCE7] **(H, L)**\nPelanggan memindai QR Code pada kondisi normal dan melihat progres dalam <= 3 langkah tanpa login;\nstaf baru mampu mengoperasikan alur utama setelah pelatihan <= 1 hari kerja.\n//Ref: FR-001, FR-006, NFR-001, QA-01, ASR-06//
**[#F1F5F9] **Compatibility (Portability)**
***[#E0F2FE] Browser Compatibility
****[#DCFCE7] **(M, L)**\nStaf dan pelanggan mengakses aplikasi melalui Chrome, Firefox, Edge di Windows 10/11 atau browser smartphone;\n100% fitur utama tampil dan berfungsi konsisten.\n//Ref: NFR-006, QA-06//
@endmindmap
```

---

## Keterangan Warna Prioritas *(Light Theme)*

| Kode Prioritas | Warna Node | Makna | Daftar Skenario |
|:---:|:---|:---|:---|
| **(H, H)** | Merah Muda (*Soft Rose*) | Prioritas Kritis (*High Business, High Impact*) | ASR-01 (*Security*), ASR-02 (*Reliability*) |
| **(H, M) / (M, H)** | Kuning Lembut (*Soft Amber*) | Prioritas Tinggi–Menengah | ASR-03 (*Performance*), ASR-04 (*Availability*), ASR-05 (*Maintainability*) |
| **(H, L) / (M, L)** | Hijau Muda (*Soft Emerald*) | Prioritas Standar (*Low Technical Impact*) | ASR-06 (*Usability*), QA-06 (*Compatibility*) |
