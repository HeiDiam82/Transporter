# Roadmap Belajar Mekatronika: Robot Transporter

> **Mode saat ini:** Belajar mandiri (*self-learning*).
> **Catatan:** Draf awal ini sebelumnya juga memuat ide silabus pelatihan 90 menit — struktur pelatihan tersebut disimpan sebagai referensi di bagian akhir agar tetap mudah dipakai ulang jika nanti ingin diajarkan ke orang lain.

---

## 1. Pendekatan Utama
- **Strategi:** *Software-First* (simulasi gratis berbasis *browser* sebelum merakit perangkat keras).
- **Tujuan:** Membangun pemahaman arsitektur robot transporter (**Mekanik – Elektrik – Pemrograman**) melalui alur kerja *Sense – Think – Act*.

---

## 2. Roadmap Belajar (100% Gratis)

### Tahap 1: Logika Robot, Sensor & Simulator Pemula
- **Fokus:** *Drive control*, sensor jarak/warna/gyro/GPS, *proportional line follower*, aktuator elektromagnet, fungsi, *loop*, dan *Finite State Machine* (FSM).
- **Platform:**
  - [GearsBot](https://gears.aposteriori.com.sg/) — simulator 3D *open-source* berbasis **Python (`ev3dev2`)**, 100% gratis tanpa *paywall* *(platform utama saat ini)*.
  - [VEXcode VR](https://vr.vex.com) — arena `Disk Mover` *(catatan: versi gratis hanya mendukung mode Blocks; teks Python terkunci di paket Enhanced)*.
  - [Open Roberta Lab](https://lab.open-roberta.org) — alternatif simulator 2D *open-source* berbasis blok.
- **Modul aktif:** [tahap-1-gearsbot/modul-gearsbot.md](tahap-1-gearsbot/modul-gearsbot.md).

### Tahap 2: Fondasi Elektronika, Aktuator & Firmware
- **Materi:** Sinyal PWM, *H-Bridge motor driver* (L298N, TB6612, BTS7960), kendali motor DC, servo/stepper (*gripper*/*lifter*), *rotary encoder*, dan kendali kecepatan PID.
- **Platform Simulasi:**
  - [Wokwi](https://wokwi.com) (ESP32, Arduino, Pico — C++ / MicroPython)
  - [Tinkercad Circuits](https://www.tinkercad.com) (dasar rangkaian & Arduino)
- **Referensi:**
  - [DroneBot Workshop](https://dronebotworkshop.com)
  - [Last Minute Engineers](https://lastminuteengineers.com)
  - [Robotics Project Hub](https://roboticsprojecthub.com/tutorials)

### Tahap 3: Desain Mekanik, CAD, Kinematika & Simulasi 3D
- **Materi:** Desain 3D sasis, mekanisme angkut (*gripper* / *scissor lift*), perhitungan torsi, dan kinematika penggerak.
- **Percabangan Sistem Penggerak** *(belum dikunci — pilih nanti saat masuk tahap ini)*:
  - **Cabang M1 — Differential Drive:** 2 roda penggerak independen + *caster wheel* (torsi besar, konstruksi sederhana, tidak bisa bergerak menyamping).
  - **Cabang M2 — Omnidirectional / Mecanum:** 3–4 roda *omni*/*mecanum* (bisa *strafing* di ruang sempit, memerlukan matriks kinematika).
- **Platform & Referensi:**
  - CAD: [Onshape Free Plan](https://www.onshape.com), [FreeCAD](https://www.freecad.org), [GrabCAD Community Library](https://grabcad.com/library)
  - Simulasi 3D: [Robot Benchmark](https://robotbenchmark.net), [Webots](https://cyberbotics.com), [CoppeliaSim](https://www.coppeliarobotics.com), [Gazebo](https://gazebosim.org)
  - Materi & GitHub: [How To Mechatronics](https://howtomechatronics.com), [Modern Robotics – Northwestern University](http://hades.mech.northwestern.edu/index.php/Modern_Robotics), [NxRLab/ModernRobotics](https://github.com/NxRLab/ModernRobotics), [AtsushiSakai/PythonRobotics](https://github.com/AtsushiSakai/PythonRobotics) (algoritma navigasi, PID, path planning & SLAM), [kiloreux/awesome-robotics](https://github.com/kiloreux/awesome-robotics)

### Tahap 4: Percabangan Sistem Kendali & Navigasi
*(Pilih 1 jalur utama dulu; jalur lain opsional setelah jalur utama jalan.)*

- **Cabang K1 — Teleoperated (Manual Remote):**
  - *Fokus:* Komunikasi nirkabel latensi rendah (ESP-NOW/Bluetooth) dan presisi mekanisme *gripper*.
  - *Referensi:* DroneBot Workshop, Robotics Project Hub.
  - *GitHub:* [izzumhd/r_transporter-un](https://github.com/izzumhd/r_transporter-un) (ESP32 + L298N + 2-servo *gripper* + PS3 Bluetooth), [khalid999devs/Food_Delivery_Robot_IOT](https://github.com/khalid999devs/Food_Delivery_Robot_IOT) (ESP32/Arduino transporter + web/MQTT).
- **Cabang K2 — Line / Grid Transporter:**
  - *Fokus:* PID *line following*, deteksi persimpangan (*intersection counting*), dan *Pick-and-Place State Machine*.
  - *Referensi:* Robotics Project Hub, Pololu QTR Sensor Docs.
  - *GitHub:* [pololu/qtr-sensors-arduino](https://github.com/pololu/qtr-sensors-arduino) (library standar sensor garis IR), [youcefboubidi/pid-line-follower-esp32-mini](https://github.com/youcefboubidi/pid-line-follower-esp32-mini), [amjed-ali-k/ESP-32-Line-Follower](https://github.com/amjed-ali-k/ESP-32-Line-Follower).
- **Cabang K3 — Autonomous Mobile Robot (AMR / AGV):**
  - *Fokus:* LiDAR 2D, *wheel odometry*, IMU, *Sensor Fusion* (EKF), SLAM, dan navigasi otonom (ROS 2 Nav2).
  - *Referensi:* [Articulated Robotics](https://articulatedrobotics.xyz), [The Construct](https://www.theconstruct.ai), [Nav2 Docs](https://docs.nav2.org).
  - *GitHub:* [joshnewans/articubot_one](https://github.com/joshnewans/articubot_one) (template mobile robot ROS 2 + Gazebo), [linorobot/linorobot2](https://github.com/linorobot/linorobot2) & [linorobot/linorobot2_hardware](https://github.com/linorobot/linorobot2_hardware) (ROS 2 + ESP32 `micro-ROS`, mendukung 2WD/4WD/Mecanum).

### Tahap 5: Integrasi Hardware & Troubleshooting
- **Checklist Teknis:**
  - Pemisahan *power rail* motor arus besar dengan suplai mikrokontroler (*buck converter* / BEC + kapasitor *decoupling*).
  - Kalibrasi batas mekanis (*end-stop*) agar aktuator tidak mengalami *stall current* berlebih — referensi library: [twrackers/Gripper-library](https://github.com/twrackers/Gripper-library) (proteksi *stall-timeout* servo *gripper*).
  - Implementasi logika *fail-safe* saat objek terlepas atau koneksi terputus.

---

## 3. Keputusan Terbuka (Diisi Seiring Progres)

| Topik | Pilihan | Keputusan Saat Ini |
| :--- | :--- | :--- |
| Simulator Tahap 1 | GearsBot / VEXcode VR / Open Roberta | **GearsBot (Python `ev3dev2`)** |
| Mikrokontroler Tahap 2 | ESP32 / Arduino / Raspberry Pi Pico | *Belum dikunci (rekomendasi: ESP32)* |
| Penggerak (M1/M2) | Differential / Omni-Mecanum | *Belum dipilih* |
| Kendali Utama (K1/K2/K3) | Teleop / Line-Grid / AMR ROS 2 | *Belum dipilih* |

---

## 4. Arsip Ide: Format Pelatihan 90 Menit (Untuk Nanti)

Jika suatu saat materi belajar mandiri ini ingin diadaptasi menjadi kelas/pelatihan singkat di VEXcode VR (`Disk Mover`, Python):
- **00–20 Menit:** Anatomi robot transporter (Mekanik, Elektrik, Pemrograman) & konsep *Sense – Think – Act*.
- **20–35 Menit:** Pengenalan antarmuka VEXcode VR Python (`drivetrain`, `magnet`, sensor warna/jarak, `while`/`for`, pengantar FSM).
- **35–75 Menit:** Mini-proyek **"Autonomous Disk Transporter"** (3 cakram biru: Level 1 jarak tetap → Level 2 deteksi sensor + magnet → Level 3 loop / FSM).
- **75–90 Menit:** *Showcase* singkat & evaluasi (jembatan ke C++/ESP32).

> **Catatan teknis:** Di `Disk Mover`, robot mulai di atas kotak *Blue Goal*, jadi gunakan `down_eye.near_object()` saat mendeteksi cakram agar tidak salah baca warna lantai zona awal. Detail kode dan *starter* lengkapnya ada di [tahap-1-vexcode-vr/modul-vexcode-vr.md](tahap-1-vexcode-vr/modul-vexcode-vr.md).
