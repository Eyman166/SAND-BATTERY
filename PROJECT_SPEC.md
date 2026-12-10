Sila baca @PROJECT_SPEC.md sebagai rujukan utama projek ini.

Tugas anda:
1. Semak semua fail sedia ada di dalam folder `gui_app`, `esp32_firmware`, dan `requirements.txt`.
2. Kemas kini atau bina kod penuh supaya 100% selaras dengan spesifikasi perkakasan, pin ESP32, format data CSV serial (baud rate 115200), dan keperluan GUI dalam @PROJECT_SPEC.md.
3. Pastikan GUI mempunyai:
   - Simulation Mode (suis toggle supaya boleh diuji tanpa ESP32).
   - Paparan suhu masa nyata & amaran julat sasaran 37.5°C - 38.0°C.
   - Simpanan data automatik ke pangkalan data SQLite.
   - Butang "Export to Excel" untuk menjana fail .xlsx.
4. Selepas siap, pasang pustaka yang diperlukan dan jalankan GUI supaya saya boleh terus uji Simulation Mode.