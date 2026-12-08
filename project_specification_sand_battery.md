# PROJECT_SPEC.md — Sistem Pemantauan Suhu Sand Battery untuk Pengeraman Telur Ayam

> **Nota untuk Ejen AI (Google Antigravity & Gemini):**  
> Fail ini ialah dokumen rujukan induk (*single source of truth*) bagi keseluruhan projek. Sila baca spesifikasi perkakasan, format data, dan keperluan perisian di bawah sebelum menjana atau mengubah suai sebarang kod. Kemas kini bahagian **Log Perubahan (Changelog)** setiap kali satu fasa atau ciri baharu selesai dibina.

---

## 1. Maklumat Asas Projek
* **Tajuk Projek:** Sistem Pemantauan Suhu *Sand Battery* untuk Pengeraman Telur Ayam Berasaskan Tenaga Solar (SCADA / HMI)
* **Subjek:** *Embedded System Programming*
* **Kursus:** *Industrial Automation Electronic*
* **Objektif Utama:**
  1. Memanaskan pasir silika pada waktu siang menggunakan tenaga solar.
  2. Mengekalkan suhu ruang pengeraman telur ayam secara stabil dalam julat sasaran **$37.5^\circ\text{C} - 38.0^\circ\text{C}$** dari pagi hingga malam.
  3. Memantau bacaan suhu dan kuasa solar secara masa nyata (*real-time*) melalui antara muka GUI (SCADA/HMI), merekod data ke pangkalan data **SQLite**, dan mengeksport laporan ke **Excel (`.xlsx`)**.
  4. *(Eksperimen Tambahan)* Menguji modul TEG / Peltier untuk menukar semula sebahagian haba pasir kepada tenaga elektrik kecil sebagai bukti konsep.

---

## 2. Spesifikasi Perkakasan (Hardware)

### A. Sistem Tenaga & Pemanas
* **Panel Solar PV:** 20W ($P_{max} = 20\text{W}$, $V_{oc} = 21.6\text{V}$, $I_{sc} = 1.22\text{A}$, $V_{mp} = 18\text{V}$, $I_{mp} = 1.11\text{A}$).
* **Elemen Pemanas (Terkini):** Perintang Kuasa Aluminium **$10\,\Omega$ 25W** (menjana $\sim 14.9\text{W}$ / $\sim 75\%$ kuasa penuh panel; selamat di bawah had $25\text{W}$).  
  *(Nota: Jika terdapat 2 unit $10\,\Omega$ 25W disambung secara siri menjadi $20\,\Omega$, kuasa haba yang terhasil ialah $\sim 16.2\text{W}$ dengan agihan haba lebih sekata. Perintang $100\,\Omega$ 200W tidak digunakan kerana hanya menjana $\sim 3.24\text{W}$.)*
* **Perlindungan & Kawalan:** Fius sebaris (*Inline Fuse*) 2A, Suis Toggle SPST, dan Modul Relay/MOSFET (untuk kawalan suhu ruang telur).
* **Bekalan Kuasa Mikropengawal:** Power Bank USB 5V (berasingan daripada litar solar).

### B. Struktur Fizikal (*Sand Battery*)
* **Bekas Dalaman (*Inner Vessel*):** Tin keluli saiz 400g–800g (diameter $\sim 10\text{ cm}$, tinggi $\sim 12\text{ cm}$).
* **Medium Penyimpan Haba:** Pasir silika halus kering ($\sim 1\text{ kg}$ atau isipadu $1.2 - 1.5\text{ Liter}$).
* **Penebat Haba:** *Fiberglass* atau habuk kayu (*sawdust*) setebal $\sim 5\text{ cm}$ di dalam kotak luar berpenebat ($\sim 25 \times 25 \times 25\text{ cm}$) dengan penutup longgar (*loose lid*).

### C. Mikropengawal, Sensor & Storan
* **Mikropengawal Utama:** ESP32 DevKit V1.
* **Sensor Kuasa Solar:** Modul INA219 (mengukur Voltan, Arus, dan Kuasa).
* **Sensor Suhu Pasir:** 2x Modul Termokopel MAX6675 + Prob Termokopel Jenis-K:
  * `T_Core` (*T1*): 1 cm dari elemen pemanas.
  * `T_Wall` (*T2*): 1 cm dari dinding dalam tin.
* **Sensor Suhu Persekitaran:** DHT22 (`T_Ambient`).
* **Sensor Suhu Ruang Telur:** Sensor suhu tambahan (`T_Incubator`) untuk sasaran $37.5^\circ\text{C} - 38.0^\circ\text{C}$.
* **Storan Sandaran Tempatan:** Modul Kad MicroSD.

---

## 3. Pemetaan Pin ESP32 (Pinout Reference)

| Komponen / Modul | Pin Modul | Pin ESP32 DevKit V1 | Protokol / Fungsi |
| :--- | :--- | :--- | :--- |
| **INA219** | `SDA` / `SCL` | `GPIO 21` / `GPIO 22` | I2C (Data & Jam) |
| **MAX6675 #1 (Teras)** | `SCK` / `SO` / `CS` | `GPIO 18` / `GPIO 19` / `GPIO 5` | SPI (Suhu Teras) |
| **MAX6675 #2 (Dinding)** | `SCK` / `SO` / `CS` | `GPIO 18` / `GPIO 19` / `GPIO 17` | SPI (Suhu Dinding) |
| **MicroSD Module** | `SCK` / `MISO` / `MOSI` / `CS` | `GPIO 18` / `GPIO 19` / `GPIO 23` / `GPIO 4` | SPI (Log Sandaran) |
| **DHT22** | `DATA` | `GPIO 27` | Digital (Suhu Luar) |
| **Kuasa Modul** | `VCC` / `GND` | `3V3` / `GND` (*Common Ground*) | Agihan Kuasa 3.3V |

> **Peringatan Keselamatan:** Laluan positif panel solar ($18\text{V} - 21.6\text{V}$) hanya melalui `Fius 2A` ➔ `Suis SPST` ➔ `INA219 (VIN+ / VIN-)` ➔ `Perintang Pemanas`. Semua wayar negatif (`GND`) mesti disambung pada satu *Common Ground*.

---

## 4. Seni Bina Aliran Data & Protokol Komunikasi

**Aliran Keseluruhan:**  
`Sensor & Pemanas` ➔ `ESP32` ➔ `USB Serial (UART)` ➔ `GUI SCADA/HMI (Laptop)` ➔ `SQLite DB` ➔ `Excel (.xlsx)`

* **Tetapan Serial:** Baud rate `115200`, penghantaran automatik setiap `1000 ms` (1 saat).
* **Format Paket Data (CSV satu baris):**
  ```text
  T_Core,T_Wall,T_Incubator,T_Ambient,Solar_Voltage,Solar_Current,Solar_Power,Heater_Status
  ```
* **Contoh Data Masuk:**
  ```text
  68.5,42.1,37.8,29.5,18.2,1.10,20.02,1
  ```
  *(Nota: `Heater_Status`: `1` = ON, `0` = OFF)*

---

## 5. Keperluan Perisian GUI, Database & Excel (Google Antigravity)

1. **Sambungan & Mod Simulasi:**
   * Menu pilihan port COM (`COM3`, `COM4`, dll.) beserta butang **Connect / Disconnect** menggunakan pustaka `pyserial`.
   * Suis **Simulation Mode** untuk menjana data rawak yang realistik semasa membangunkan atau membentangkan GUI tanpa perkakasan ESP32 disambungkan.
2. **Paparan Papan Pemuka (SCADA / HMI):**
   * Kad bacaan masa nyata bagi `T_Core`, `T_Wall`, `T_Incubator`, `T_Ambient`, `Solar_Voltage`, `Solar_Current`, dan `Solar_Power`.
   * Penunjuk amaran visual (**Hijau** jika `T_Incubator` dalam julat $37.5^\circ\text{C} - 38.0^\circ\text{C}$; **Merah** jika di luar julat).
   * Penunjuk status pemanas (**ON / OFF**).
   * Graf garis masa nyata (*real-time trend chart*) bagi membandingkan `T_Core`, `T_Wall`, dan `T_Incubator`.
3. **Pangkalan Data & Eksport Excel:**
   * Simpan setiap bacaan yang diterima secara automatik ke dalam fail **SQLite (`sand_battery.db`)** beserta `timestamp`.
   * Sediakan butang **"Export to Excel"** untuk menukar keseluruhan data SQLite ke fail **`.xlsx`** yang kemas menggunakan `pandas` dan `openpyxl` (elakkan menulis terus ke `.xlsx` setiap saat bagi mengelakkan ralat *file locked*).

---

## 6. Log Perubahan (Changelog)
* **[Fasa 1 - Selesai]:** Penentuan spesifikasi perkakasan, pemilihan perintang $10\,\Omega$ 25W, pemetaan pin ESP32, dan definisi format data CSV.
* **[Fasa 2 - Sedang Berjalan]:** Pembangunan GUI SCADA/HMI, integrasi SQLite, dan fungsi eksport Excel di Google Antigravity.
* **[Fasa 3 - Akan Datang]:** Pemrograman kod ESP32 (Arduino IDE), ujian integrasi perkakasan penuh, dan pengumpulan data eksperimen.
