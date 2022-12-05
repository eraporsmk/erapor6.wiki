Solusi Permasalahan

1. [Cara menggunakan database versi 5.x di versi 6.x](#cara-menggunakan-database-versi-5.x-di-versi-6.x)
2. [composer update gagal (part 1)](#composer-update-gagal)
3. [git pull gagal (part 1)](#git-pull-gagal-part-1)
4. [git pull gagal (part 2)](#git-pull-gagal-part-2)
5. [git pull gagal (part 3)](#git-pull-gagal-part-3)
6. [git pull gagal (part 4)](#git-pull-gagal-part-4)

## Cara menggunakan database versi 5.x di versi 6.x
* Matikan services eRaporSMKDB
* copy folder eRaporSMK di drive C, amankan di drive lain
* Uninstall e-Rapor SMK versi 5
* Restart Komputer/Laptop
* Install eRapor SMK versi 6
* Matikan services eRaporSMKDB
* Hapus folder database di folder C:\eRaporSMK
* Copy folder database hasil backup di atas dan paste di folder C:\eRaporSMK
* Jalankan services eRaporSMKDB
* Buka folder C:\eRaporSMK\updater
* Klik kanan file update-erapor.bat dan pilih Run as Administrator
* Klik kanan file symlink.bat dan pilih Run as Administrator
* Selesai

## composer update gagal
Jika saat menjalankan perintah `composer update` tampil seperti gambar dibawah ini:
![git pull part 1](http://app.erapor-smk.net/images/composer-update.png)

Silahkan download aplikasi composer [disini](https://getcomposer.org/download/)

Tutup CMD nya kemudian buka kembali dan ulangi dari awal

## git pull gagal (part 1)
Jika saat menjalankan perintah `git pull` tampil seperti gambar dibawah ini:
![git pull part 1](http://app.erapor-smk.net/images/git-pull-part-1.jpeg)

Silahkan ketik ulang `git config --global --add safe.directory C:/eRaporSMK/dataweb` [enter]

Kemudian ketik lagi `git pull` [enter]

## git pull gagal (part 2)
Jika saat menjalankan perintah `git pull` tampil seperti gambar dibawah ini:
![git pull part 2](http://app.erapor-smk.net/images/git-pull-part-2.jpeg)

Silahkan ketik `git stash` [enter]

Kemudian ketik lagi `git pull` [enter]

## git pull gagal (part 3)
Jika saat menjalankan perintah `git pull` tampil seperti gambar dibawah ini:
![git pull part 3](http://app.erapor-smk.net/images/git-pull-part-3.jpeg)

Silahkan ketik `git clean -df` [enter]

Kemudian ketik lagi `git pull` [enter]

## git pull gagal (part 5)
Jika saat menjalankan perintah `git pull` tampil seperti gambar dibawah ini:
![git pull part 3](http://app.erapor-smk.net/images/git-pull-part-4.png)

Silahkan download dulu aplikasi git melalui [disini](https://git-scm.com/download/win)

Tutup CMD nya kemudian buka kembali dan ulangi dari awal