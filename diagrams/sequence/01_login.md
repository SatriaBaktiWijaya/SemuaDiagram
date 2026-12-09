# Sequence Diagram: Melakukan Login (SRS 3.2.1)

> **Standar BCE (1 Actor – 1 Boundary – 1 Control – 1 Entity)**
> **Cara Pakai di Draw.io:** Klik **Arrange** > **Insert** > **Advanced** > **PlantUML...**, lalu salin kode di bawah.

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
