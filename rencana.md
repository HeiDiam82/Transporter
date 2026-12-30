# Rencana Pelatihan & Roadmap Mekatronika: Robot Transporter

## 1. Pendekatan Utama
- **Strategi:** *Software-First* (simulasi gratis berbasis *browser* pada pertemuan awal sebelum perakitan perangkat keras).
- **Tujuan:** Membangun pemahaman arsitektur robot transporter (**Mekanik – Elektrik – Pemrograman**) melalui alur kerja *Sense – Think – Act*.

---

## 2. Roadmap Belajar Mekatronika Transporter (100% Gratis)

### Fase 1: Fondasi Elektronika & Aktuator
- **Materi:** Sinyal PWM, *H-Bridge motor driver* (L298N, BTS7960), kendali motor DC, servo/stepper (*gripper*/*lifter*), *rotary encoder*, dan kendali kecepatan PID.
- **Referensi:**
  - [DroneBot Workshop](https://dronebotworkshop.com)
  - [Last Minute Engineers](https://lastminuteengineers.com)
  - [Robotics Project Hub](https://roboticsprojecthub.com/tutorials)

### Fase 2: Desain Mekanik, CAD, & Kinematika Roda
- **Materi:** Desain 3D sasis, mekanisme angkut (*gripper* / *scissor lift*), perhitungan torsi, dan kinematika penggerak.
- **Percabangan Sistem Penggerak:**
  - **Cabang M1 (Differential Drive):** 2 roda penggerak independen + *caster wheel* (torsi besar, konstruksi sederhana, tidak bisa bergerak menyamping).
  - **Cabang M2 (Omnidirectional / Mecanum):** 3–4 roda *omni*/*mecanum* (bisa *strafing* di ruang sempit, memerlukan matriks kinematika).
- **Referensi:**
  - [Onshape Free Plan](https://www.onshape.com) / [FreeCAD](https://www.freecad.org)
  - [GrabCAD Community Library](https://grabcad.com/library)
  - [How To Mechatronics](https://howtomechatronics.com)
  - [Modern Robotics – Northwestern University](http://hades.mech.northwestern.edu/index.php/Modern_Robotics)

### Fase 3: Simulasi Fisika & Uji Algoritma
- **Referensi:**
  - [VEXcode VR](https://vr.vex.com) (simulasi misi transporter berbasis *browser*)
  - [Tinkercad Circuits](https://www.tinkercad.com) & [Wokwi](https://wokwi.com) (simulasi mikrokontroler, sensor, dan motor)
  - [Robot Benchmark](https://robotbenchmark.net), [Webots](https://cyberbotics.com), & [Gazebo](https://gazebosim.org)

### Fase 4: Percabangan Sistem Kendali & Navigasi
- **Cabang K1 — Teleoperated (Manual Remote):**
  - *Fokus:* Komunikasi nirkabel latensi rendah (ESP-NOW/Bluetooth) dan presisi mekanisme *gripper*.
  - *Referensi:* DroneBot Workshop, Robotics Project Hub.
- **Cabang K2 — Line / Grid Transporter:**
  - *Fokus:* PID *line following*, deteksi persimpangan (*intersection counting*), dan *Pick-and-Place State Machine*.
  - *Referensi:* Robotics Project Hub, Pololu QTR Sensor Docs.
- **Cabang K3 — Autonomous Mobile Robot (AMR / AGV):**
  - *Fokus:* LiDAR 2D, *wheel odometry*, IMU, *Sensor Fusion* (EKF), SLAM, dan navigasi otonom (ROS 2 Nav2).
  - *Referensi:* [Articulated Robotics](https://articulatedrobotics.xyz), [The Construct](https://www.theconstruct.ai), [Nav2 Docs](https://docs.nav2.org).

### Fase 5: Integrasi Sistem & Troubleshooting
- **Checklist Teknis:**
  - Pemisahan *power rail* motor arus besar dengan suplai mikrokontroler (*buck converter* / BEC + kapasitor *decoupling*).
  - Kalibrasi batas mekanis (*end-stop*) agar aktuator tidak mengalami *stall current* berlebih.
  - Implementasi logika *fail-safe* saat objek terlepas atau koneksi terputus.

---

## 3. Silabus & Tugas Pertemuan Pertama (Fokus Pengkodean)

### Platform & Arena
- **Platform:** [VEXcode VR](https://vr.vex.com) (Mode **Python**)
- **Playground:** `Disk Mover`

### Susunan Waktu (90 Menit)
1. **00–20 Menit:** Pengenalan anatomi robot transporter (Mekanik, Elektrik, Pemrograman) & konsep *Sense – Think – Act*.
2. **20–35 Menit:** Pengenalan antarmuka VEXcode VR Python (`drivetrain`, `magnet`, sensor warna/jarak, `while`/`for` loop, dan pengantar *Finite State Machine* / FSM).
3. **35–75 Menit:** Pengerjaan mini-proyek **"Autonomous Disk Transporter"**.
4. **75–90 Menit:** *Showcase* singkat dan evaluasi (jembatan menuju pemrograman C++/ESP32 di pertemuan berikutnya).

### Mini-Proyek: Autonomous Disk Transporter
Memindahkan **3 cakram berwarna biru** ke dalam zona tujuan (*Blue Goal*) secara bertingkat:
- **Level 1:** Gerak menggunakan jarak dan sudut tetap (`drive_for` & `turn_for`).
- **Level 2:** Berhenti menggunakan pembacaan sensor warna bawah (`down_eye.detect(BLUE)`) + aktivasi elektromagnet.
- **Level 3:** Membungkus siklus *Pick – Transport – Drop* ke dalam perulangan (`for` loop) atau struktur FSM.

### Starter Code (VEXcode VR Python)
```python
def main():
    # Pengaturan kecepatan awal
    drivetrain.set_drive_velocity(60, PERCENT)
    drivetrain.set_turn_velocity(40, PERCENT)
    
    # Siklus 1 cakram (Peserta diminta melengkapi & membuat loop untuk 3 cakram)
    while not down_eye.detect(BLUE):
        drivetrain.drive(FORWARD)
        wait(5, MSEC)
    
    drivetrain.stop()
    magnet.energize(BOOST) # Mengambil objek
    
    # TODO: Putar balik 180 derajat, kembali ke zona biru, dan jatuhkan objek (magnet.energize(DROP))

vr_thread(main)
