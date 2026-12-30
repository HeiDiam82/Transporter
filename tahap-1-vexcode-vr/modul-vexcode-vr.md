# Modul Belajar Mandiri — Tahap 1: VEXcode VR (Python)

> **Konteks:** Tahap 1 dari roadmap belajar **Robot Transporter** ([rencana.md](../rencana.md)).
> **Fokus:** Membangun insting *Sense – Think – Act*, penggunaan sensor & aktuator, fungsi, *loop*, serta **Finite State Machine (FSM)** — semua konsep ini nanti langsung kepakai saat pindah ke **ESP32 (Wokwi / Hardware Asli)**.
> **Platform:** [VEXcode VR](https://vr.vex.com) (Mode **Python**, Playground: **`Disk Mover`**) — 100% gratis di *browser*.

---

## 0. Persiapan Cepat (5 Menit)

1. Buka [https://vr.vex.com](https://vr.vex.com).
2. Buat proyek baru berbasis **Python** (*File → New Text Project*).
   - Kalau di halaman awal muncul mode *Blocks*, cari tombol **New Text Project** / *Switch to Python*.
3. Klik tombol **Select Playground** → pilih **`Disk Mover`**.
4. Kenali 2 alat bantu *debug* penting:
   - **Monitor Console:** lihat nilai sensor & posisi robot secara *real-time*.
   - **Print Console:** menampilkan teks dari perintah `brain.print(...)`.
5. **Info Arena `Disk Mover`:**
   - 1 kotak grid = **200 mm × 200 mm**.
   - Total ada **9 cakram**: 3 **Biru**, 3 **Merah**, 3 **Hijau**.
   - Robot mulai di **sudut kiri bawah (zona *Blue Goal*)**.

> [!TIP]
> Simpan setiap percobaan di folder lokal atau *File → Save to Your Device* agar mudah dibandingkan saat *debugging*.

---

## 1. Cheat Sheet Perintah Inti (VEXcode VR Python)

### A. Penggerak (`drivetrain`) — *Act*
| Perintah | Fungsi | Contoh |
| :--- | :--- | :--- |
| `drivetrain.set_drive_velocity(v, PERCENT)` | Atur kecepatan maju/mundur | `drivetrain.set_drive_velocity(60, PERCENT)` |
| `drivetrain.set_turn_velocity(v, PERCENT)` | Atur kecepatan putar | `drivetrain.set_turn_velocity(40, PERCENT)` |
| `drivetrain.drive(FORWARD)` / `REVERSE` | Jalan terus tanpa batas jarak | `drivetrain.drive(FORWARD)` |
| `drivetrain.drive_for(dir, dist, MM)` | Jalan sejauh jarak tertentu (mm) | `drivetrain.drive_for(FORWARD, 400, MM)` |
| `drivetrain.turn_for(dir, deg, DEGREES)` | Putar relatif (`RIGHT`/`LEFT`) | `drivetrain.turn_for(RIGHT, 90, DEGREES)` |
| `drivetrain.turn_to_heading(deg, DEGREES)` | Putar ke arah kompas absolut (`0–359.99°`) | `drivetrain.turn_to_heading(180, DEGREES)` |
| `drivetrain.stop()` | Berhentikan robot | `drivetrain.stop()` |

### B. Aktuator Elektromagnet (`magnet`) — *Act*
| Perintah | Fungsi |
| :--- | :--- |
| `magnet.energize(BOOST)` | Nyalakan elektromagnet untuk **mengambil** cakram |
| `magnet.energize(DROP)` | Matikan elektromagnet untuk **melepas** cakram |

### C. Sensor — *Sense*
| Perintah | Nilai Balik | Kegunaan |
| :--- | :--- | :--- |
| `down_eye.near_object()` | `True` / `False` | Cek apakah ada cakram tepat di bawah robot |
| `down_eye.detect(BLUE)` | `True` / `False` | Cek warna di bawah (`BLUE`, `RED`, `GREEN`) |
| `front_eye.near_object()` | `True` / `False` | Cek apakah ada objek di depan robot |
| `front_eye.detect(BLUE)` | `True` / `False` | Cek warna objek di depan robot |
| `front_distance.get_distance(MM)` | Angka (`mm`) | Jarak ke dinding/objek padat di depan |
| `location.position(X, MM)` / `(Y, MM)` | Angka (`mm`) | Koordinat posisi robot di arena |

### D. Utilitas & Loop Kontrol
| Perintah | Kegunaan |
| :--- | :--- |
| `wait(5, MSEC)` | Jeda kecil di dalam `while` agar simulasi responsif & tidak macet |
| `wait(0.5, SECONDS)` | Jeda singkat (mis. setelah mengaktifkan magnet) |
| `brain.print("teks")` & `brain.new_line()` | Cetak nilai debug ke layar konsol |
| `vr_thread(main)` | Wajib ada di baris paling bawah agar fungsi `main()` dijalankan |

> [!WARNING]
> **Koreksi Penting dari Draf Awal di `rencana.md`:**
> Di arena `Disk Mover`, robot **mulai di atas zona *Blue Goal***. Jadi, saat mencari cakram pertama, lebih aman pakai `down_eye.near_object()` (khusus mendeteksi objek/cakram) dibanding langsung memakai `down_eye.detect(BLUE)` yang bisa salah baca warna zona lantai jika sedang di area *goal*.

---

## 2. Alur Belajar 5 Sesi (Santai: ±30–60 Menit / Sesi)

### Sesi 1 — Kontrol Gerak Dasar (*Act*)
**Target:** Mengerti beda `turn_for` (relatif) dan `turn_to_heading` (absolut).

- **Eksperimen:** Jalankan kode berikut dan amati pergerakan robot di `Disk Mover`.
```python
def main():
    drivetrain.set_drive_velocity(60, PERCENT)
    drivetrain.set_turn_velocity(40, PERCENT)

    # Bentuk persegi 400 mm x 400 mm (2x2 kotak grid)
    for _ in range(4):
        drivetrain.drive_for(FORWARD, 400, MM)
        drivetrain.turn_for(RIGHT, 90, DEGREES)

vr_thread(main)
```
- **Tantangan Kecil:** Ubah `turn_for(RIGHT, 90, DEGREES)` menjadi `turn_to_heading(...)` untuk setiap sisi persegi. Pahami kenapa `turn_to_heading` biasanya lebih tahan *error* sudut dibanding `turn_for` berulang kali.

---

### Sesi 2 — Membaca Sensor & Debug (*Sense*)
**Target:** Bisa membaca jarak dinding, posisi `(X, Y)`, dan mendeteksi cakram lewat kode.

- **Eksperimen:**
```python
def main():
    drivetrain.set_drive_velocity(50, PERCENT)

    # Maju sampai sensor bawah mendeteksi cakram
    drivetrain.drive(FORWARD)
    while not down_eye.near_object():
        wait(5, MSEC)

    drivetrain.stop()

    # Cetak info posisi & jarak ke Console
    brain.print("Cakram terdeteksi!")
    brain.new_line()
    brain.print("X: " + str(location.position(X, MM)))
    brain.print(" | Y: " + str(location.position(Y, MM)))
    brain.new_line()
    brain.print("Jarak depan: " + str(front_distance.get_distance(MM)) + " mm")
    brain.new_line()

vr_thread(main)
```
- **Tantangan Kecil:**
  1. Ganti kondisi `while` menjadi `front_distance.get_distance(MM) > 200` (berhenti 1 kotak dari dinding depan — pastikan tidak ada cakram menghalangi atau biarkan robot melewatinya).
  2. Cek juga apa nilai `down_eye.detect(BLUE)` saat robot berada tepat di atas cakram biru!

---

### Sesi 3 — Pick & Drop 1 Cakram (*Sense – Think – Act*)
**Target:** Robot mengambil 1 cakram biru, kembali ke zona *Blue Goal*, dan menjatuhkannya.

- **Starter Code (Lengkapi bagian `# TODO`):**
```python
def main():
    drivetrain.set_drive_velocity(60, PERCENT)
    drivetrain.set_turn_velocity(40, PERCENT)

    # 1. SENSE + ACT: Maju sampai ketemu cakram
    drivetrain.drive(FORWARD)
    while not down_eye.near_object():
        wait(5, MSEC)
    drivetrain.stop()

    # 2. ACT: Ambil cakram dengan elektromagnet
    magnet.energize(BOOST)
    wait(0.3, SECONDS)

    # 3. THINK + ACT: Putar balik menghadap zona Blue Goal (180 derajat)
    drivetrain.turn_to_heading(180, DEGREES)

    # 4. TODO: Maju sampai jarak dinding belakang < 200 mm (masuk zona Blue Goal)
    # Petunjuk: pakai drivetrain.drive(FORWARD) dan while front_distance.get_distance(MM) > 200:

    # 5. TODO: Stop robot dan lepas cakram dengan magnet.energize(DROP)

    # 6. TODO: Putar balik menghadap depan (0 derajat) sebagai posisi siap siklus berikutnya

vr_thread(main)
```
- **Kriteria Selesai:** 1 cakram biru benar-benar terlepas di dalam kotak *Blue Goal* dan robot kembali menghadap ke atas (`0°`).

---

### Sesi 4 — Loop, Fungsi & Finite State Machine (3 Cakram Biru)
**Target:** Merapikan kode agar bisa mengambil **3 cakram biru** otomatis tanpa *copy-paste*.

1. **Level A (Fungsi + `for` loop):**
   - Bungkus logika Sesi 3 ke dalam fungsi `def ambil_satu_cakram():`.
   - Panggil 3 kali menggunakan `for i in range(3):`.
   - **Catat bug yang muncul!** (Mis. saat cakram ke-2 dan ke-3, apakah cakram yang sudah dijatuhkan di *goal* menghalangi atau ikut terdeteksi saat mundur/maju?)

2. **Level B (Bonus Penting — Finite State Machine / FSM):**
   Coba tulis ulang pakai pola *state* seperti ini:
   ```python
   # State konstanta sederhana
   SEARCHING = "SEARCHING"
   PICKING   = "PICKING"
   RETURNING = "RETURNING"
   DROPPING  = "DROPPING"
   DONE      = "DONE"

   def main():
       drivetrain.set_drive_velocity(60, PERCENT)
       drivetrain.set_turn_velocity(40, PERCENT)

       state = SEARCHING
       collected = 0
       target = 3

       while state != DONE:
           if state == SEARCHING:
               drivetrain.drive(FORWARD)
               if down_eye.near_object():
                   drivetrain.stop()
                   state = PICKING

           elif state == PICKING:
               magnet.energize(BOOST)
               wait(0.3, SECONDS)
               drivetrain.turn_to_heading(180, DEGREES)
               state = RETURNING

           elif state == RETURNING:
               drivetrain.drive(FORWARD)
               if front_distance.get_distance(MM) < 200:
                   drivetrain.stop()
                   state = DROPPING

           elif state == DROPPING:
               magnet.energize(DROP)
               wait(0.3, SECONDS)
               collected += 1
               if collected >= target:
                   state = DONE
               else:
                   # TODO: sedikit maju/mundur jika perlu agar cakram lama tidak menghalangi
                   drivetrain.turn_to_heading(0, DEGREES)
                   state = SEARCHING

           wait(5, MSEC)

       brain.print("Misi selesai! Total cakram: " + str(collected))

   vr_thread(main)
   ```
   > Perhatikan pola `while` + `if/elif state` + `wait(5, MSEC)` di atas. Pola *non-blocking* ini adalah arsitektur standar yang dipakai robotika asli agar robot selalu responsif terhadap sensor!

---

### Sesi 5 — Boss Challenge: Semua Warna (9 Cakram)
**Target:** Memindahkan **3 Biru + 3 Merah + 3 Hijau** ke zona warnanya masing-masing.

- **Strategi Bertahap:**
  1. Setelah 3 cakram biru selesai, cek posisi robot lalu geser ke lajur tengah (**Merah**) dengan mengukur jumlah kotak grid di layar (1 kotak = **200 mm**).
  2. Gunakan fungsi `pindah_ke_lajur_berikutnya()` agar perpindahan dari **Biru → Merah → Hijau** bersih dan mudah disetel.
  3. **Level Pro:** Tambahkan batas jarak/pengaman (*fail-safe*) — misalnya jika `front_distance.get_distance(MM) < 100` saat `SEARCHING`, berarti cakram di lajur itu sudah habis, sehingga state otomatis lanjut ke lajur berikutnya!

---

## 3. Troubleshooting Cepat

| Masalah | Kemungkinan Penyebab | Solusi |
| :--- | :--- | :--- |
| Simulasi terasa macet / *freeze* | Lupa `wait(5, MSEC)` di dalam `while` | Selalu beri `wait(5, MSEC)` di tiap iterasi *loop* |
| Cakram tidak terangkat | Robot berhenti terlalu cepat / jauh atau lupa jeda | Beri `wait(0.3, SECONDS)` setelah `magnet.energize(BOOST)`, cek posisi sensor |
| Cakram ke-2 nabrak / salah ambil cakram di *goal* | Belum keluar zona *goal* sebelum cek `near_object()` | Tambahkan `drive_for(FORWARD, 200, MM)` sebelum masuk mode *scanning* |
| Arah belok makin melenceng di siklus ke-3 | Akumulasi *error* dari `turn_for` | Ganti dengan `turn_to_heading(0/90/180/270, DEGREES)` |
| Nilai sensor tidak sesuai dugaan | Asumsi jarak/warna tanpa cek Monitor | Print nilai `front_distance`, `down_eye`, dan `location.position` ke Console |

---

## 4. Log Progres Belajar Mandiri

| Sesi | Materi | Status | Catatan / Bug yang Ditemukan |
| :--- | :--- | :---: | :--- |
| Sesi 1 | Gerak dasar (`drive_for`, `turn_to_heading`) | [ ] | |
| Sesi 2 | Sensor (`down_eye`, `front_distance`, `location`) | [ ] | |
| Sesi 3 | Pick & Drop 1 cakram biru | [ ] | |
| Sesi 4 | Loop, Fungsi & FSM (3 cakram biru) | [ ] | |
| Sesi 5 | Boss Challenge: 9 cakram (Biru, Merah, Hijau) | [ ] | |

---

## 5. Jembatan ke Tahap 2 (Wokwi & ESP32)

Kalau semua sesi di atas sudah beres, konsep yang barusan kamu pelajari langsung terpetakan ke hardware asli:

| Di VEXcode VR (Python) | Di ESP32 / Robot Asli (C++) |
| :--- | :--- |
| `drivetrain.set_drive_velocity()` | Sinyal **PWM** ke driver motor *H-Bridge* (L298N / TB6612 / BTS7960) |
| `magnet.energize()` | Kendali **servo *gripper*** atau modul relay/MOSFET elektromagnet |
| `front_distance.get_distance(MM)` | Sensor jarak **HC-SR04** (ultrasonik) atau **VL53L0X** (ToF laser) |
| `down_eye.detect(color)` | Sensor warna **TCS3200/TCS34725** atau sensor garis IR |
| `turn_to_heading()` | Sensor IMU (**MPU6050 / BNO055**) + *rotary encoder* |
| FSM `while` + `wait(5, MSEC)` | FSM `switch-case` *non-blocking* pakai `millis()` |
