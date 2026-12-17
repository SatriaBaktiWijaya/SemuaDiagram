# Sequence Diagram: Melakukan Login (SRS 4.7.1 / Gambar 4.15)

> **Arsitektur MVC + Database (MySQL)** — Sinkron dengan Class Diagram (`AuthController.authenticate`, `User.login`).
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

```plantuml
@startuml
title SD-01: Melakukan Login
autonumber
skinparam shadowing false

actor "Pengguna\n(Admin / Marketing / Produksi)" as Pengguna
boundary "LoginPage" as LoginUI
control "AuthController" as AuthCtrl
entity "User" as UserModel
database "Database (MySQL)" as DB

Pengguna -> LoginUI : Buka halaman login
LoginUI --> Pengguna : Tampilkan form input kredensial
Pengguna -> LoginUI : Masukkan username & password, klik Login
LoginUI -> AuthCtrl : authenticate(request)
AuthCtrl -> UserModel : login(username, password)
UserModel -> DB : SELECT * FROM users WHERE username = ?
DB --> UserModel : Return record user / null
UserModel --> AuthCtrl : Return hasil validasi & objek User

alt Kredensial Valid & Password Cocok
    AuthCtrl -> AuthCtrl : Set session & identifikasi role
    AuthCtrl --> LoginUI : Redirect ke dashboard sesuai role
    LoginUI --> Pengguna : Tampilkan halaman Dashboard
else Kredensial Salah / Tidak Ditemukan
    AuthCtrl --> LoginUI : Return gagal otentikasi
    LoginUI --> Pengguna : Tampilkan pesan kesalahan login & minta input ulang
end
@enduml
```
