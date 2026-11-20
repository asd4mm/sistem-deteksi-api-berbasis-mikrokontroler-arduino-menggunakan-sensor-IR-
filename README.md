

https://github.com/user-attachments/assets/0d1be40c-7a08-4441-87bb-088b6ca029f5



https://github.com/user-attachments/assets/90dd944a-9122-49eb-b99e-3e0a3aadd694



https://github.com/user-attachments/assets/a695026d-3ed5-4e0e-b784-2c95f39fb29f

# Sistem Deteksi Api Berbasis Arduino

Sistem deteksi api menggunakan mikrokontroler Arduino Uno dan sensor IR / Flame Sensor dengan indikator modul Traffic Light.

## Komponen yang Digunakan
- Arduino Uno
- Sensor IR / Flame Sensor
- Modul Traffic Light (LED Merah, Kuning, Hijau)
- Kabel Jumper

## Cara Kerja
1. Kondisi Aman: LED Hijau menyala
2. Sensor mendeteksi api (LOW): LED Kuning menyala 0.5 detik sebagai peringatan
3. Lalu LED Merah menyala 2 detik sebagai tanda bahaya
4. Jika tidak ada api lagi: Kembali ke LED Hijau

## Wiring / Pin
- Sensor IR (OUT) -> Pin 2 Arduino
- LED Merah (R) -> Pin 3 Arduino
- LED Kuning (Y) -> Pin 4 Arduino
- LED Hijau (G) -> Pin 5 Arduino

## File
- Deteksi_API_UNO : Kode program utama Arduino
