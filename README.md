# AA-Karbit

**Android Auto Bridge – Indonesian Edition**

AA-Karbit membantu menghadirkan Android Auto pada head unit mobil yang mendukung CarbitLink, EasyConnection, atau phone mirroring yang kompatibel.

Aplikasi berjalan di smartphone Android dan menghubungkannya ke head unit melalui USB atau Wireless.

## Download

[**Download AA-Karbit – Latest Release**](https://github.com/usmanargit/AA-Karbit-releases/releases/latest)

## Requirements

Sebelum memulai, pastikan kamu memiliki:

- Smartphone Android 10 atau lebih baru.
- Android Auto tersedia di smartphone.
- Head unit mobil dengan CarbitLink, EasyConnection, atau sistem phone mirroring yang kompatibel.
- Kabel USB yang mendukung transfer data untuk koneksi USB.
- Wi-Fi dan Bluetooth aktif untuk koneksi Wireless.

## Installation Guide

### 1. Download dan Install APK

1. Buka [AA-Karbit Latest Release](https://github.com/usmanargit/AA-Karbit-releases/releases/latest).
2. Download file `AA-Karbit-vX.X.X.apk` pada bagian **Assets**.
3. Buka file APK yang sudah diunduh.
4. Jika muncul peringatan keamanan, aktifkan izin **Install unknown apps** untuk browser atau aplikasi yang digunakan mengunduh APK.
5. Kembali ke installer dan pilih **Install**.
6. Setelah selesai, buka aplikasi AA-Karbit.

### 2. Initial Setup

Saat pertama kali membuka AA-Karbit:

1. Ikuti petunjuk setup yang ditampilkan aplikasi.
2. Berikan permission yang diminta, seperti:
   - Notifications
   - Location
   - Microphone
3. Pastikan Bluetooth dan Wi-Fi smartphone dalam keadaan aktif.

Nama dan jenis permission dapat berbeda tergantung versi Android dan perangkat.

### 3. Enable Android Auto Developer Mode

Android Auto memerlukan Developer Mode untuk menjalankan Head Unit Server.

1. Buka **Android Auto Settings** di smartphone.
2. Cari bagian **Version**.
3. Ketuk tulisan Version sebanyak 10 kali hingga Developer Mode aktif.
4. Buka menu titik tiga (⋮) di Android Auto Settings.
5. Pilih **Start head unit server**.

Jika menu tersebut belum muncul, pastikan Developer Mode sudah berhasil diaktifkan.

### 4. Connect to Car

Pilih salah satu metode koneksi berikut.

#### Option A — USB Connection

1. Nyalakan head unit mobil.
2. Buka aplikasi **EasyConnection / CarbitLink** pada head unit.
3. Hubungkan smartphone ke port USB head unit menggunakan kabel data.
4. Jika Android menampilkan pilihan aplikasi untuk menangani koneksi USB, pilih **AA-Karbit**.
5. Pilih **Always** jika ingin menggunakan AA-Karbit sebagai aplikasi default untuk koneksi tersebut.
6. Tunggu hingga Android Auto muncul pada layar head unit.

#### Option B — Wireless Connection

1. Nyalakan head unit mobil.
2. Buka halaman **EasyConnection / CarbitLink** pada head unit.
3. Pastikan Bluetooth dan Wi-Fi smartphone aktif.
4. Buka AA-Karbit.
5. Pilih **Connect without a cable**.
6. Pilih head unit atau perangkat mobil yang ditemukan.
7. Tunggu hingga proses koneksi selesai dan Android Auto muncul pada layar head unit.

Pastikan smartphone berada dekat dengan head unit selama proses pairing dan koneksi awal.

### 5. Bluetooth Audio

Untuk memastikan musik, navigasi, dan panggilan telepon menggunakan audio mobil:

1. Buka Bluetooth Settings pada smartphone.
2. Pair smartphone dengan Bluetooth head unit mobil.
3. Pastikan status perangkat sudah Connected.
4. Pilih Bluetooth head unit sebagai output audio jika diperlukan.

**Catatan:** Koneksi Bluetooth ke mobil tetap diperlukan untuk audio dan panggilan, meskipun Android Auto menggunakan koneksi USB atau Wireless.

## Daily Usage

Setelah setup pertama berhasil:

**USB**
- Hubungkan smartphone ke port USB head unit.
- Android Auto akan memulai koneksi secara otomatis jika konfigurasi USB sudah tersimpan.

**Wireless**
- Nyalakan Bluetooth dan Wi-Fi.
- Buka AA-Karbit.
- Pilih koneksi Wireless dan tunggu hingga terhubung.

## Troubleshooting

| Problem | Solution |
|---|---|
| Android Auto needs a tap | Buka notifikasi Android Auto, lalu jalankan kembali Start head unit server. |
| Stuck on Starting | Buka Settings → Apps → Android Auto → Force stop, kemudian jalankan server kembali. |
| Head unit tidak ditemukan | Pastikan layar head unit berada di halaman EasyConnection dan Wi-Fi aktif. |
| USB tidak terdeteksi | Gunakan kabel USB yang mendukung data transfer, bukan kabel charging-only. |
| Audio tidak keluar dari speaker mobil | Periksa koneksi Bluetooth smartphone dengan head unit. |
| Koneksi terputus | Buka kembali AA-Karbit dan ulangi proses koneksi. |

*Menu Android dapat berbeda tergantung merek smartphone dan versi sistem operasi.*

## Compatibility

Kompatibilitas dapat berbeda tergantung smartphone, versi Android, firmware head unit, dan implementasi EasyConnection atau CarbitLink.

Belum semua kombinasi perangkat dan head unit diuji.

## About Developer

Developed by **Usman AR**

Software Engineer focused on Industrial IoT, software development, and system integration.

Website: [https://usmanar.com/](https://usmanar.com/)

## Disclaimer

AA-Karbit is an independent community project and is not affiliated with, endorsed by, or officially associated with Google, Android Auto, or any vehicle manufacturer.

Please configure and operate the application while the vehicle is safely parked. Do not interact with the application while driving.
