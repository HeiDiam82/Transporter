# Modul Belajar Mandiri — Tahap 1: GearsBot (Python)

> **Konteks:** Tahap 1 dari roadmap belajar **Robot Transporter** ([rencana.md](../rencana.md)).
> **Kenapa pindah ke GearsBot?** 100% gratis, *open-source*, berjalan langsung di *browser* dalam 3D, mendukung **Python murni (`ev3dev2`)** tanpa *paywall*, sekaligus punya arena **Line Following** dan **Pick & Drop Magnet** (*Fire Rescue*).
> **Platform:** [GearsBot](https://gears.aposteriori.com.sg/) *(mirror: [quirkycort.github.io/gears/public](https://quirkycort.github.io/gears/public/))*

---

## 0. Persiapan Cepat (5 Menit)

1. Buka [https://gears.aposteriori.com.sg/](https://gears.aposteriori.com.sg/).
2. Pastikan robot bawaan sudah aktif: **`Single Sensor Line Follower`** (cek lewat menu *Robot → Select Robot* jika perlu). Robot bawaan ini sudah lengkap punya:
   - 2 roda penggerak (`OUTPUT_A` kiri, `OUTPUT_B` kanan)
   - **Electromagnet** di bawah sasis (`OUTPUT_C`)
   - **Color Sensor** (`INPUT_1`), **Ultrasonic** (`INPUT_2`), **Gyro** (`INPUT_3`), **GPS** (`INPUT_4`), dan **Pen** (`INPUT_5`)
3. Klik tab **`Python`** di bagian kiri atas (kamu juga bisa lihat hasil konversi dari tab `Blocks` kapan saja kalau lupa sintaks!).
4. Untuk berpindah arena, klik menu **`Worlds → Select World`** di bagian atas:
   - **Sesi 1 & 2:** `Grid Map (20cm)` *(1 kotak besar = 20 cm, 1 kotak kecil = 5 cm)*
   - **Sesi 3:** `Line Following Challenges` → `Simple Curves`
   - **Sesi 4 & 5:** `Fire Rescue` → `Fire at the Grocers`
5. Klik tab **`Simulator`** di kanan (atau tampilkan sejajar) lalu tekan tombol **Play (▶)** untuk menjalankan kode. Buka panel **Sensors** di simulator untuk melihat nilai sensor *real-time* dan **Console** untuk melihat hasil `print(...)`.

---

## 1. Template Awal (Boilerplate) & Cheat Sheet Python (`ev3dev2`)

Saat membuka tab **Python**, GearsBot otomatis membuat inisialisasi port berikut (bisa langsung dipakai di semua sesi):

```python
#!/usr/bin/env python3
import time
from ev3dev2.motor import *
from ev3dev2.sensor import *
from ev3dev2.sensor.lego import *
from ev3dev2.sensor.virtual import *

tank_drive = MoveTank(OUTPUT_A, OUTPUT_B)
steering_drive = MoveSteering(OUTPUT_A, OUTPUT_B)
motorC = LargeMotor(OUTPUT_C)  # Electromagnet

color_sensor_in1 = ColorSensor(INPUT_1)
ultrasonic_sensor_in2 = UltrasonicSensor(INPUT_2)
gyro_sensor_in3 = GyroSensor(INPUT_3)
gps_sensor_in4 = GPSSensor(INPUT_4)
pen_in5 = Pen(INPUT_5)
```

### A. Penggerak (`steering_drive` & `tank_drive`) — *Act*
| Perintah | Fungsi | Contoh |
| :--- | :--- | :--- |
| `steering_drive.on_for_rotations(steer, speed, rot)` | Jalan sejumlah putaran roda (`steer=0` lurus) | `steering_drive.on_for_rotations(0, 40, 2)` |
| `steering_drive.on_for_degrees(steer, speed, deg)` | Jalan sejumlah derajat putaran roda | `steering_drive.on_for_degrees(0, 40, 720)` |
| `steering_drive.on(steer, speed)` | Jalan terus (`steer`: `-100` kiri s.d. `100` kanan) | `steering_drive.on(0, 35)` |
| `tank_drive.on(left_speed, right_speed)` | Atur kecepatan roda kiri & kanan terpisah | `tank_drive.on(25, -25)` *(putar di tempat)* |
| `tank_drive.off()` / `steering_drive.off()` | Berhentikan kedua roda | `tank_drive.off()` |

### B. Aktuator Elektromagnet (`motorC`) & Pen (`pen_in5`) — *Act*
| Perintah | Fungsi |
| :--- | :--- |
| `motorC.on(100)` | Nyalakan elektromagnet untuk **mengambil** objek magnetik |
| `motorC.off()` | Matikan elektromagnet untuk **melepas** objek |
| `pen_in5.down()` / `pen_in5.up()` | Turunkan / angkat pena untuk menggambar jejak lintasan robot |
| `pen_in5.setColor(0.1, 0.4, 0.9)` | Atur warna tinta pena (nilai RGB `0.0` s.d. `1.0`) |

### C. Sensor — *Sense*
| Perintah | Nilai Balik | Kegunaan |
| :--- | :--- | :--- |
| `color_sensor_in1.reflected_light_intensity` | `0`–`100` | Intensitas cahaya pantul (`~0` hitam, `~100` putih) — inti *line follower* |
| `color_sensor_in1.color_name` | Teks (`'Red'`, `'Green'`, `'Blue'`, `'Black'`, `'White'`) | Membaca nama warna permukaan di bawah robot |
| `ultrasonic_sensor_in2.distance_centimeters` | Angka (`cm`) | Jarak ke dinding atau halangan di depan |
| `gyro_sensor_in3.angle` & `.reset()` | Derajat (`°`) | Sudut putaran robot saat ini (reset ke `0` sebelum mulai) |
| `gps_sensor_in4.x` / `.y` | Angka (`cm`) | Koordinat posisi robot di arena |
| `time.sleep(0.01)` | Jeda `10 ms` | Wajib di dalam loop `while` agar simulasi halus dan responsif |

---

## 2. Alur Belajar 5 Sesi (Target: 1 Jam / Sesi)

### Sesi 1 — Gerak Dasar, Pen & Belok Presisi Gyro (*Act*)
- **World:** `Grid Map (20cm)`
- **Target:** Membuat robot menggambar persegi rapi memakai `Pen`, lalu mengganti belokan *tebak-tebakan* dengan fungsi belok presisi berbasis **`gyro_sensor_in3.angle`**.

```python
#!/usr/bin/env python3
import time
from ev3dev2.motor import *
from ev3dev2.sensor import *
from ev3dev2.sensor.lego import *
from ev3dev2.sensor.virtual import *

tank_drive = MoveTank(OUTPUT_A, OUTPUT_B)
steering_drive = MoveSteering(OUTPUT_A, OUTPUT_B)
gyro = GyroSensor(INPUT_3)
pen = Pen(INPUT_5)

def putar_ke_sudut(target_sudut, speed=20):
    """Belok presisi menuju sudut kompas absolut menggunakan Gyro."""
    while abs(gyro.angle - target_sudut) > 1.5:
        if gyro.angle < target_sudut:
            tank_drive.on(speed, -speed)   # Putar kanan
        else:
            tank_drive.on(-speed, speed)   # Putar kiri
        time.sleep(0.01)
    tank_drive.off()

# Mulai eksperimen: gambar persegi 4 sisi
gyro.reset()
pen.setColor(0.1, 0.3, 0.9)
pen.down()

for sudut in [90, 180, 270, 360]:
    steering_drive.on_for_rotations(0, 40, 2.5)
    putar_ke_sudut(sudut)

pen.up()
print("Selesai! Sudut akhir gyro:", gyro.angle)
```

- **Tantangan Kecil:**
  1. Ukur di `Grid Map (20cm)`: berapa `rotations` yang dibutuhkan supaya robot maju tepat **40 cm** (2 kotak besar)? *(Petunjuk: diameter roda = `5.6 cm`, jadi keliling roda $\approx 17.6\text{ cm}$ per rotasi!)*
  2. Buat fungsi `maju_cm(jarak_cm, speed=40)` agar kamu bisa menyuruh robot maju dalam satuan sentimeter, bukan rotasi.

---

### Sesi 2 — Membaca Sensor & Debug (*Sense*)
- **World:** `Grid Map (20cm)` — buka menu *Worlds → Select World → Grid Map (20cm)* lalu centang **`Wall Present`** agar ada dinding di sekeliling arena.
- **Target:** Membaca jarak dinding ultrasonik, GPS `(x, y)`, warna permukaan, dan berhenti otomatis tepat **20 cm** sebelum dinding.

```python
#!/usr/bin/env python3
import time
from ev3dev2.motor import *
from ev3dev2.sensor import *
from ev3dev2.sensor.lego import *
from ev3dev2.sensor.virtual import *

steering_drive = MoveSteering(OUTPUT_A, OUTPUT_B)
color = ColorSensor(INPUT_1)
ultra = UltrasonicSensor(INPUT_2)
gyro = GyroSensor(INPUT_3)
gps = GPSSensor(INPUT_4)

# Maju sampai jarak ke dinding <= 20 cm
steering_drive.on(0, 40)
while ultra.distance_centimeters > 20:
    time.sleep(0.01)

steering_drive.off()

print("Berhenti aman di depan dinding!")
print("Jarak dinding:", round(ultra.distance_centimeters, 1), "cm")
print("Posisi GPS: X =", round(gps.x, 1), "| Y =", round(gps.y, 1))
print("Warna lantai:", color.color_name, "| Intensitas:", color.reflected_light_intensity)
```

- **Tantangan Kecil:** Tambahkan logika: setelah berhenti 20 cm di depan dinding, putar kanan `90°` pakai `gyro` lalu maju lagi sampai dinding berikutnya — ulangi 4 kali untuk menyusuri 4 sisi dinding!

---

### Sesi 3 — Proportional Line Follower (Fondasi Cabang K2)
- **World:** `Line Following Challenges` → **`Simple Curves`**
- **Target:** Mengenal kendali proporsional (**P-Controller**, langkah pertama sebelum PID penuh) agar robot mengikuti tepi garis hitam secara mulus!

```python
#!/usr/bin/env python3
import time
from ev3dev2.motor import *
from ev3dev2.sensor import *
from ev3dev2.sensor.lego import *

steering_drive = MoveSteering(OUTPUT_A, OUTPUT_B)
color = ColorSensor(INPUT_1)

TARGET = 50    # Nilai tengah antara hitam (~5) dan putih (~95)
KP = 0.8       # Gain proporsional (coba ubah-ubah: 0.4, 0.8, 1.5!)
BASE_SPEED = 30

while True:
    light = color.reflected_light_intensity
    error = light - TARGET
    steer = max(-100, min(100, KP * error))

    steering_drive.on(steer, BASE_SPEED)
    time.sleep(0.01)
```

- **Eksperimen Wajib:**
  1. Jika robot justru keluar jalur (berbelok ke arah berlawanan), balik tanda `KP * error` menjadi `-KP * error` (tergantung kamu mengikuti tepi kiri atau tepi kanan garis!).
  2. Ubah nilai `KP` dari `0.3` → `0.8` → `1.8` dan amati perbedaannya (terlalu lambat merespons vs osilasi/goyang).
  3. **Bonus:** Coba pindah ke arena **`Sharp Turns`** — lihat kenapa nanti butuh suku **D (Derivative)** di PID!

---

### Sesi 4 — Pick & Drop Magnet + Finite State Machine (FSM)
- **World:** `Fire Rescue` → **`Fire at the Grocers`** *(korban berwarna **Merah** dan **Hijau** bersifat magnetik dan bisa diangkat memakai elektromagnet `motorC`!)*
- **Target:** Membangun alur *Pick – Transport – Drop* dengan pola **Finite State Machine (FSM)** non-blocking.

```python
#!/usr/bin/env python3
import time
from ev3dev2.motor import *
from ev3dev2.sensor import *
from ev3dev2.sensor.lego import *
from ev3dev2.sensor.virtual import *

tank_drive = MoveTank(OUTPUT_A, OUTPUT_B)
steering_drive = MoveSteering(OUTPUT_A, OUTPUT_B)
magnet = LargeMotor(OUTPUT_C)

color = ColorSensor(INPUT_1)
ultra = UltrasonicSensor(INPUT_2)
gyro = GyroSensor(INPUT_3)
gps = GPSSensor(INPUT_4)

SEARCHING, PICKING, RETURNING, DROPPING, DONE = (
    "SEARCHING", "PICKING", "RETURNING", "DROPPING", "DONE"
)

def putar_ke_sudut(target_sudut, speed=20):
    while abs(gyro.angle - target_sudut) > 1.5:
        if gyro.angle < target_sudut:
            tank_drive.on(speed, -speed)
        else:
            tank_drive.on(-speed, speed)
        time.sleep(0.01)
    tank_drive.off()

gyro.reset()
state = SEARCHING
start_x, start_y = gps.x, gps.y

while state != DONE:
    if state == SEARCHING:
        # TODO: arahkan robot menuju objek magnetik terdekat
        # Cek posisi & warna di panel Sensors agar tahu koordinat target!
        steering_drive.on(0, 30)
        if color.color_name in ("Red", "Green"):
            steering_drive.off()
            state = PICKING

    elif state == PICKING:
        magnet.on(100)          # Aktifkan elektromagnet
        time.sleep(0.4)
        putar_ke_sudut(180)     # Balik arah menuju titik start / zona rescue
        state = RETURNING

    elif state == RETURNING:
        steering_drive.on(0, 30)
        # TODO: sesuaikan kondisi berhenti dengan koordinat zona rescue (gps.x / gps.y)
        if abs(gps.y - start_y) < 10:
            steering_drive.off()
            state = DROPPING

    elif state == DROPPING:
        magnet.off()            # Lepaskan objek
        time.sleep(0.4)
        print("Objek berhasil dilepas di:", round(gps.x, 1), round(gps.y, 1))
        state = DONE

    time.sleep(0.01)
```

> **Tip Eksplorasi:** Di arena `Fire at the Grocers`, gerakkan robot atau amati peta dulu untuk mencatat koordinat `(x, y)` posisi 1 korban (merah/hijau) dan koordinat titik penyelamatan (*Red/Green rescue point*), lalu sesuaikan kondisi transisi FSM di atas!

---

### Sesi 5 — Boss Challenge: Autonomous Transporter
- **World:** `Fire Rescue` → **`Fire at the Grocers`** *(atau `Line Following Challenges` → **`Obstacles 1`** jika ingin fokus ke Line Follower)*
- **Target:**
  1. Memindahkan **minimal 2–3 objek magnetik** (mis. korban merah ke zona merah & korban hijau ke zona hijau) secara otomatis dalam satu kali jalankan program.
  2. Bungkus navigasi ke koordinat `(target_x, target_y)` dalam fungsi `pergi_ke(x, y)` memakai `gps` + `gyro` + `math.atan2(...)`!
  3. **Pengaman (*Fail-Safe*):** Jika `ultra.distance_centimeters < 15`, robot berhenti atau menghindar agar tidak menabrak tembok/rak.

---

## 3. Troubleshooting Cepat GearsBot

| Masalah | Kemungkinan Penyebab | Solusi |
| :--- | :--- | :--- |
| Error `Device is not connected` | Port sensor/motor di kode beda dengan konfigurasi robot | Cek panel **Sensors** atau *Robot → Configurator* untuk memastikan `INPUT_1..5` & `OUTPUT_A..C` cocok |
| Robot berputar terus di `putar_ke_sudut` | Arah putaran kiri/kanan terbalik terhadap tanda `gyro.angle` | Tukar `(speed, -speed)` menjadi `(-speed, speed)` atau cetak `gyro.angle` di Console |
| Line follower malah keluar garis | Tanda `KP * error` terbalik (sisi kiri vs kanan garis) | Balik tanda menjadi `-KP * error` dan mulai dari `BASE_SPEED = 25` |
| Objek magnet tidak terangkat | Posisi elektromagnet di bawah tengah bodi belum tepat di atas objek | Maju sedikit (`~5 cm`) setelah sensor warna mendeteksi objek sebelum memanggil `magnet.on(100)` |
| Browser terasa lambat / lag | Loop `while` tanpa jeda | Selalu sertakan `time.sleep(0.01)` di dalam setiap loop `while` |

---

## 4. Jembatan ke Tahap 2 (Wokwi & Hardware ESP32)

Semua yang kamu kerjakan di GearsBot langsung terhubung ke robot fisik ESP32:

| Di GearsBot (`ev3dev2` Python) | Di ESP32 / Robot Asli (C++) |
| :--- | :--- |
| `tank_drive.on(left, right)` | Sinyal **PWM** ke driver motor *H-Bridge* (L298N / TB6612 / BTS7960) |
| `motorC.on(100)` / `.off()` | **Servo *gripper*** atau modul relay/MOSFET elektromagnet |
| `color_sensor.reflected_light_intensity` | Array sensor garis IR (**Pololu QTR-8A / TCRT5000**) |
| `KP * error` (*Line Follower*) | **PID Line Follower** penuh (`Kp`, `Ki`, `Kd`) pada ESP32 |
| `ultrasonic_sensor.distance_centimeters` | Sensor ultrasonik **HC-SR04** atau laser ToF **VL53L0X** |
| `gyro_sensor.angle` & `gps_sensor` | Sensor IMU (**MPU6050 / BNO055**) + *rotary encoder* (*wheel odometry*) |
| FSM `while` + `time.sleep(0.01)` | FSM `switch-case` *non-blocking* pakai `millis()` |
