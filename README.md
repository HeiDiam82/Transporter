# Robot Transporter — Roadmap & Catatan Belajar Mekatronika

Repository dokumentasi **belajar mandiri** untuk memahami arsitektur **Robot Transporter** (**Mekanik – Elektrik – Pemrograman**) menggunakan pendekatan *Software-First* (simulasi gratis dulu sebelum perakitan *hardware*).

---

## Status Belajar Saat Ini

| Tahap | Fokus | Platform Utama | Status |
| :--- | :--- | :--- | :---: |
| **Tahap 1** | Logika Robot, Sensor, Aktuator & FSM | [VEXcode VR](https://vr.vex.com) *(alt: GearsBot)* | 🟡 **Aktif** |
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
├── TRACKER.md                         # Tracker progres harian & bukti screenshot
├── bukti/                             # Penyimpanan screenshot bukti tiap sesi
└── tahap-1-vexcode-vr/
    ├── modul-vexcode-vr.md            # Modul belajar mandiri VEXcode VR (Markdown)
    └── Modul-Tahap-1-VEXcode-VR.docx  # Modul belajar versi Word + visualisasi
```

*(Folder `tahap-2-...`, `tahap-3-...`, dan folder kode eksperimen akan dibuat bertahap saat masuk ke masing-masing tahap.)*

---

## Mulai dari Sini

1. Baca peta jalan besarnya di [rencana.md](rencana.md).
2. Lanjutkan praktik aktif di [tahap-1-vexcode-vr/modul-vexcode-vr.md](tahap-1-vexcode-vr/modul-vexcode-vr.md).
3. Setor screenshot hasil tiap sesi untuk dicatat di [TRACKER.md](TRACKER.md) (tersimpan rapi di folder `bukti/`) agar progres harian tetap terpantau dan mudah diolah ulang jika nanti dijadikan materi pelatihan.

---

## Catatan Alur Tools (Anti Bingung)

Supaya tidak kebanyakan berpindah aplikasi, alur inti yang dipakai:
1. **Logika & Sensor:** VEXcode VR Python *(atau [GearsBot](https://gears.aposteriori.com.sg/) jika ingin 100% open-source & bebas ubah konfigurasi sensor/robot)*.
2. **Elektronika & Mikrokontroler:** Wokwi (simulasi ESP32 — C++ / MicroPython).
3. **Mekanik & Fisika 3D (opsional):** Onshape + Webots *(baru Gazebo + ROS 2 jika mengambil cabang AMR/AGV)*.
4. **Hardware Fisik:** Sasis 2WD/4WD/Mecanum DIY + ESP32.
