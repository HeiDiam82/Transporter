# Robot Transporter — Roadmap & Catatan Belajar Mekatronika

Repository dokumentasi **belajar mandiri** untuk memahami arsitektur **Robot Transporter** (**Mekanik – Elektrik – Pemrograman**) menggunakan pendekatan *Software-First* (simulasi gratis dulu sebelum perakitan *hardware*).

---

## Status Belajar Saat Ini

| Tahap | Fokus | Platform Utama | Status |
| :--- | :--- | :--- | :---: |
| **Tahap 1** | Logika Robot, Sensor, Line Follower & FSM | [GearsBot](https://gears.aposteriori.com.sg/) *(Python `ev3dev2`, 100% gratis)* | 🟡 **Aktif** |
| **Tahap 2** | Elektronika Dasar, PWM, Motor Driver & Firmware | [Wokwi](https://wokwi.com) / [Tinkercad](https://www.tinkercad.com) (ESP32) | ⚪ Belum mulai |
| **Tahap 3** | Desain Mekanik CAD, Kinematika & Simulasi 3D | [Onshape](https://www.onshape.com) / [FreeCAD](https://www.freecad.org) + [Webots](https://cyberbotics.com) | ⚪ Belum mulai |
| **Tahap 4** | Sistem Kendali & Navigasi (Teleop / Line / AMR) | ESP-NOW / PID Line / ROS 2 Nav2 | ⚪ Belum mulai |
| **Tahap 5** | Integrasi Hardware Fisik & Troubleshooting | Sasis DIY + ESP32 + Motor DC + Gripper | ⚪ Belum mulai |

---

## Struktur Repository

```text
Transporter/
├── README.md                          # Ringkasan & peta navigasi repo
├── rencana.md                         # Roadmap lengkap, cabang teknologi & referensi
├── TRACKER.md                         # Tracker progres harian & bukti screenshot (lokal)
├── bukti/                             # Penyimpanan screenshot bukti tiap sesi
├── tahap-1-gearsbot/
│   ├── modul-gearsbot.md              # Modul aktif Tahap 1 — GearsBot (Markdown)
│   └── Modul-Tahap-1-GearsBot.docx    # Modul aktif versi Word + visualisasi
└── tahap-1-vexcode-vr/                # Arsip modul awal VEXcode VR (mode Blocks di versi gratis)
    ├── modul-vexcode-vr.md
    └── Modul-Tahap-1-VEXcode-VR.docx
```

*(Folder `tahap-2-...`, `tahap-3-...`, dan folder kode eksperimen akan dibuat bertahap saat masuk ke masing-masing tahap.)*

---

## Mulai dari Sini

1. Baca peta jalan besarnya di [rencana.md](rencana.md).
2. Lanjutkan praktik aktif di [tahap-1-gearsbot/modul-gearsbot.md](tahap-1-gearsbot/modul-gearsbot.md).
3. Setor screenshot hasil tiap sesi untuk dicatat di [TRACKER.md](TRACKER.md) (tersimpan rapi di folder `bukti/`) agar progres harian tetap terpantau dan mudah diolah ulang jika nanti dijadikan materi pelatihan.

---

## Catatan Alur Tools (Anti Bingung)

Supaya tidak kebanyakan berpindah aplikasi, alur inti yang dipakai:
1. **Logika, Line Follower & Sensor:** [GearsBot](https://gears.aposteriori.com.sg/) (100% *open-source*, 3D di *browser*, Python murni gratis — menggantikan VEXcode VR yang mengunci mode teks Python di paket berbayar).
2. **Elektronika & Mikrokontroler:** Wokwi (simulasi ESP32 — C++ / MicroPython).
3. **Mekanik & Fisika 3D (opsional):** Onshape + Webots *(baru Gazebo + ROS 2 jika mengambil cabang AMR/AGV)*.
4. **Hardware Fisik:** Sasis 2WD/4WD/Mecanum DIY + ESP32.
