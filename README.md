# Flutter Login & Dashboard App

Aplikasi Flutter sederhana yang mengimplementasikan sistem autentikasi dasar (Login), pemulihan kata sandi (Forgot Password), dan Dashboard dinamis dengan 10 item.

## Fitur Utama

* **Login Page**: 
    * Validasi form (email dan password tidak boleh kosong).
    * Validasi format email menggunakan Regex.
    * Fitur *Show/Hide Password*.
    * Simulasi *Loading State* dengan `CircularProgressIndicator`.
    * Navigasi dengan pengiriman data (Email) ke Dashboard.
* **Forgot Password**: Halaman sederhana untuk simulasi reset password.
* **Dashboard**: 
    * Menampilkan ucapan selamat datang yang dipersonalisasi sesuai email yang diinput.
    * Integrasi gambar dari internet menggunakan `Image.network` dengan *error handling*.
    * Daftar item menggunakan `ListView.builder` dan `Card`.
* **Logout**: Fungsi untuk kembali ke halaman login dan membersihkan tumpukan navigasi.

## Tampilan Aplikasi

Aplikasi ini menggunakan tema warna hijau (`Colors.green`) untuk latar belakang halaman login dan elemen UI yang bersih di bagian Dashboard.

## Cara Menjalankan

1.  Pastikan kamu sudah menginstal [Flutter SDK](https://docs.flutter.dev/get-started/install).
2.  Clone repositori ini atau salin kode ke proyek Flutter baru kamu.
3.  Jalankan perintah berikut di terminal:
    ```bash
    flutter pub get
    flutter run
    ```

## Detail Teknis

### Kredensial Login (Hardcoded)
Untuk mencoba fitur login, gunakan kredensial berikut:
* **Email**: `radit@test.com`
* **Password**: `raditsalto123` (Minimal 8 karakter, mengandung huruf & angka).

### Widget yang Digunakan
* `TextFormField` dengan `Validator` untuk keamanan input.
* `Navigator.pushReplacementNamed` untuk perpindahan halaman yang aman.
* `ClipRRect` & `DecorationImage` untuk mempercantik tampilan gambar internet.
* `ModalRoute` untuk menangkap argumen antar halaman.

## Catatan
Proyek ini dikembangkan sebagai bagian dari pembelajaran pengembangan aplikasi mobile menggunakan Flutter, mencakup aspek UI/UX dasar dan logika navigasi.