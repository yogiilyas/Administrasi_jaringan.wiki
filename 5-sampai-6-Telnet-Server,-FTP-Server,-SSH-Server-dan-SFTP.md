## **1. Konsep Remote Connection** 

Remote Server adalah sebuah server yang didedikasikan untuk menangani pengguna yang tidak pada LAN tapi membutuhkan akses jarak jauh untuk itu.
Remote akses server memungkinkan pengguna untuk mendapatkan akses ke file dan layanan cetak di LAN dari lokasi terpencil. Sebagai contoh, pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor. SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang memulainya ,remote server lebih terbatas dalam hal fungsionalitas dan sedikit lebih memakan waktu untuk membangunnya daripada linked server.
Dibawah ini adalah beberapa langkah untuk membangun remote server:
1. Tentukan local ataupun remote server di kedua server.
2. Konfigurasi setiap server untuk akses remote.
3. Pada remote server, tentukan metode untuk pemetaan login dan user ke login dan user milik server.
4. Tentukan pilihan remote untuk pengecekan password.

## **2. Instalasi dan kongigurasi Telnet**

-> Instalasi Telnet

apt-get -y install telnetd

-> Cara Remote Menggunakan Telnet

Dengan menggunakan aplikasi Puty Client dapat me remote server berbasis CLI, hanya dengan memasukan IP Server dan Port Telnetnya diaplikasi Puty dan Server pun dapat diremote oleh Client

Contoh Masukan IP Server 192.168.5.5 Port 23 diaplikasi Puty -> untuk telnet Port yang dipake 23

## **3. Konsep FTP Server**

Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut.

Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client.
Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

## **3. FTP Server**

-> Instalasi FTP Server

`apt-get install proftpd`

`apt-get install pure-ftpd`

`apt-get install vsftpd`

-> Masuk FTP Server

Download software FTP client seperti Winscp atau Filezilla

FTP Secara Default Login Menggunakan Linux Account

-> Membuat FTP Account

Secara default semua user pada linux mempunya FTP account, untuk menambahkan user bisa menggunakan perintah seperti dibawah

`adduser username`

Lalu akan diminta memasukkan password dan identitas lainnya, setelah itu directory user tersebut ada di `cd /home/username`

-> Cara Remote Menggunakan FTP

Dengan menggunakan aplikasi Puty Client dapat me remote server berbasis CLI, hanya dengan memasukan IP Server dan Port FTP nya diaplikasi Puty dan Server pun dapat diremote oleh Client.

Contoh Masukan IP Server 192.168.5.5 Port 22 diaplikasi Puty -> untuk FTP port yang dipake 22

## **4. Konsep SSH dan SFTP**

**-> SSH**

SSH merupakan protokol yang digunakan untuk melakukan remote login dengan memberikan tambahan layanan berupa keamanan informasi. Keamanan informasi SSH dilakukan dengan cara melakukan enkripsi data sehingga tidak sembarang orang bisa membaca informasi yang terkandung di dalamnya. Saat ini SSH sendiri sudah dikembangkan yaitu SSHv2. Nah, sebelum kita belajar bersama tentang apa perbedaan SSHv1 dan SSHv2 alangkah lebih baiknya kita tahu bagaimana SSH bekerja secara garis besarnya.

Langkah 1 : Client melakukan koneksi ke port SSH ( 22 ) dan mengirimkan sebuah pesan bahwa client ingin membentuk sebuah hubungan informasi yang aman

Langkah 2 : Client dan server menyetujui untuk menggunakan sesi SSH tertentu. nah, sesi disini dalam arti apakah menggunakan SSHv1 atau SSHv2. kedua belah pihak harus menggunakan versi SSH yang sama. Kemudian kedua belah pihak membentuk 2 key yang nantinya digunakan untuk mengamankan informasi yaitu Public key dan Private Key.

Langkah 3 : Client meminta Public Key dan Host Key milik Server begitu juga sebaliknya, Server meminta Public key dan Host Key milik Client.

Langkah 4 : Server-Client Setuju untuk menggunakan algoritma tertentu ketika melakukan enkripsi nantinya, misal menggunakan DES.

Langkah 5 : Client melakukan Enkripsi Host Key dengan Public Key Server kemudian dikirimkan ke Server dan Server melakukan Decrypt dengan mengggunakan Private Key yang dimiliki oleh Server hal yang sama juga di lakukan oleh Server. Hal ini dilakukan untuk proses otentikasi bahwa memang benar peer pasangannya lah yang hanya bisa melakukan proses pengaman informasi dengan SSH.

Langkah 6 : Informasi antar Client Sudah Bisa dilakukan 

**-> SFTP**

-> Pengertian SFTP

1. Adalah sebuah interactive file transfer program bisa dibilang semacam ftp
2. Semua operasi melalui enkripsi
3. Menggunakan beberapa fitur dari ssh seperti public key authentication dan kompresi
4. Konek dan me-log ke spesifik host diteruskan interactive command mode

-> Tujuan

Mengamankan proses transfer dan copy file dengan menggunakkan fitur yang ada pada ssh, baik secara enkripsi,kompersi dan public key.

## **5. Instalasi dan konfigurasi SSH dan SFTP**

**-> SSH Server**

-> Secara Default SSH Sudah Terinstall di Ubuntu Server, Jika Belum Install Dengan Perintah

`apt-get install openssh-server`

**-> SFTP Server**

-> Instalasi SFTPD

`apt-get install proftpd`

Pilih “stand alone” ketika muncul pilihan saat installasi.

-> Konfigurasi SFTPD

Setelah terinstall, pastikan sudah masuk sebagai akun root, edit file `nano /etc/proftpd/proftpd.conf`

Ubah ServerName dengan domain atau IP Server

ServerName "domain/IP"

Hilangkan `#` pada DefaultRoot

Sesudah itu save konfigurasinya dengan `ctrl+x` `y` `Enter`