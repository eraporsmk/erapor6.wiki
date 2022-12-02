Tata Cara Update Aplikasi e-Rapor SMK

1. Pengguna Windows
Manual
        Buka Command Prompt (CMD) Run as Administrator
        Ketik cd C:\eRaporSMK\dataweb [enter]
        Ketik git stash [enter]
        Ketik git clean -df [enter]
        Ketik git pull origin main [enter]. Tunggu sampai proses update file dari github selesai
        Ketik composer update [enter]
        Ketik php artisan erapor:update. Tunggu sampai proses update versi aplikasi selesai.
        Pastikan di akhir informasi di Command Prompt, versi aplikasi sudah berubah
        Cek kembali aplikasi e-Rapor SMK, jika ada yang gagal silahkan laporkan ke Tim Helpdesk
    Menggunakan file .bat
        Silahkan download file updater e-Rapor SMK V6.0.1.bat [disini](https://drive.google.com/file/d/1cBZWtlGqv_bgRFa3CJnVCXzpaGVlg1u1/view).
        Buka file updater e-Rapor SMK V6.0.1.bat dengan cara klik kanan dan pilih Run as Administartor.
        Tunggu sampai proses update versi aplikasi selesai.
a. Manual
- Buka Command Prompt (CMD) Run as Administrator
- Ketik `cd C:\eRaporSMK\dataweb` [enter]
- Ketik `git stash` [enter]
- Ketik `git clean -df` [enter]
- Ketik `git pull origin main` [enter]. Tunggu sampai proses update file dari github selesai
- Ketik `composer update` [enter]
- Ketik `php artisan erapor:update`. Tunggu sampai proses update versi aplikasi selesai.
- Pastikan di akhir informasi di Command Prompt, versi aplikasi sudah berubah
- Cek kembali aplikasi e-Rapor SMK, jika ada yang gagal silahkan laporkan ke Tim Helpdesk

b. Menggunakan file .bat
- Silahkan download file **updater e-Rapor SMK V6.0.1.bat** [disini](https://drive.google.com/file/d/1cBZWtlGqv_bgRFa3CJnVCXzpaGVlg1u1/view).
- Buka file **updater e-Rapor SMK V6.0.1.bat** dengan cara klik kanan dan pilih Run as Administartor.
- Tunggu sampai proses update versi aplikasi selesai.


2. Pengguna Linux
- Buka aplikasi SSH (contoh: PuTTY)
- Login ke SSH menggunakan username & password yang dimiliki
- Masuk ke root direktori aplikasi e-Rapor SMK di install.(Contoh `cd /var/www/html/erapor` [enter])
- Ketik `git stash` [enter]
- Ketik `git clean -df` [enter]
- Ketik `git pull origin main` [enter]. Tunggu sampai proses update file dari github selesai.
- Ketik `composer update` [enter]
- Ketik `php artisan erapor:update`. Tunggu sampai proses update versi aplikasi selesai.
- Pastikan di akhir informasi di SSH, versi aplikasi sudah berubah
- Cek kembali aplikasi e-Rapor SMK, jika ada yang gagal silahkan laporkan ke Tim Helpdesk