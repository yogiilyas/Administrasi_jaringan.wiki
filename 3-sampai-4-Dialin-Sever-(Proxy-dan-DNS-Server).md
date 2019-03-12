## **3. Prinsip Kerja DNS Server**

Prinsip kerja dari DNS Server adalah dengan menerjemahkan sebuah nama jaringan komputer ke dalam bentuk IP Address, bisa juga dengan memetakan nama dari jaringan komputer tadi ke dalam alamat IP. Adapun DNS Server dan Client DNS sendiri dinamakan sebagai name servers. Client atau revolver mengirimkan sebuah permintaan menuju name servers berbent queries. Name Server sendiri nantinya memproses melalui cara pengecekan menuju local database DNS. Kemudian jika yang dicari ternyata tak ada dalam local database, sehingga name servers tadilah yang nantinya menghubungi jaringan name servers yang lainnya. Bisa juga DNS yang bertugas mengirimkan sebuah message failure apabila permintaan pada client tak ditemukan. Biasanya proses yang terjadi di atas dinamakan Forward Lookup Query, di mana permintaan client akan di proses melalui pemetaan host ke dalam IP Address.

## **Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16.04**

-> Konfigurasi Ip Address

`nano /etc/network/interfaces`

Isikan konfigurasi Ip Address seperti dibawah

`#The primary network interface`

`auto enp0s3`

`iface enp0s3 inet static <- Alamat Ip Server`

      `address 192.168.5.5`

      `netmask 255.255.255.0`

      `network 192.168.5.0`

      `dns-nameservers 192.168.5.5`

      `dns-search bem.poltektedc.org`

`auto enp0s8`

`iface enp0s8 inet dhcp <- Alamat Ip ISP Untuk Koneksi ke Internet`

-> Install DNS Server

`apt-get install bind9`

-> Masuk ke Direktori Bind9

`cd /etc/bind`

-> konfigurasi File named.conf.local

`nano named.conf.local`

Isikan konfigurasi Seperti Dibawah

`zone "bem.poltektedc.org" {`

`type master;`

`file "/etc/bind/db.1";`

`};`

`zone "5.168.192.in-addr.arpa" {`

`type master;`

`file "/etc/bind/db.2";`

`};`

Sesudah itu save konfigurasinya dengan `ctrl+x` `y` `Enter`

-> Copykan file db.local ke db.1 dan db.127 ke db.2

`cp db.local db.1`

`cp db.127 db.2`

-> Lalu Konfigurasi File db.1

`nano db.1`

Lalu Sesuaikan konfigurasi seperti dibawah

`;`

`; BIND data file for local loopback interface`

`;`

`$TTL 604800`

`@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (`

                          `2         ; Serial`

                     `604800         ; Refresh`

                      `86400         ; Retry``

                    `2419200         ; Expire`

                   `604800 )         ; Negative Cache TTL`
`;`

`@ IN NS bem.poltektedc.org.`

`IN A 192.168.5.5`

`IN A 192.168.5.5`

`www IN A 192.168.5.5`

Sesudah Itu Save Konfigurasinya Tekan `ctrl+x` `y` `enter`

-> Lalu Konfigurasi File db.2

`nano db.2`

Lalu Sesuaikan konfigurasi seperti dibawah

`;`

`; BIND reverse data file for local loopback interface`

`;`

`$TTL 604800`

`@ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (`

                          `1         ; Serial`

                     `604800         ; Refresh`

                      `86400         ; Retry`

                    `2419200         ; Expire`

                     `604800 )       ; Negative Cache TTL`
`;`

`@ IN NS bem.poltektedc.org.`

`5 IN PTR bem.poltektedc.org.`

Sesudah Itu Save Konfigurasinya Tekan `ctrl+x` `y` `enter`

-> Lalu Konfigurasi Hosts Server

Lalu Sesuaikan Konfigurasinya Seperti Dibawah

`127.0.0.1 localhost`

`192.168.5.5 bem.poltektedc.org`

`# The following lines are desirable for IPv6 capable hosts`

`::1 localhost ip6-localhost ip6-loopback`

`ff02::1 ip6-allnodes`

`ff02::2 ip6-allrouters`

Sesudah Itu Save Konfigurasinya Tekan `ctrl+x` `y` `enter`

-> Sesudah Semuanya Selesai Restart Service Bind9 dan Network Interfaces

`/etc/init.d/bind9 restart`

`/etc/init.d/networking restart`

-> Lalu Coba DNS Server Yang Telah Dibuat Dengan Perintah nslookup

`nslookup bem.poltektedc.org`

Kalau Berhasil Maka Hasilnya Akan Sama Seperti Dibawah

`Server: 192.168.5.5`

`Address: 192.168.5.5#53`

`Name: bem.poltektedc.org`

`Address: 192.168.5.5`

-> Coba nslookup Lagi Dengan Menggunakan Ip Server

`nslookup 192.168.5.5`

Kalau Berhasil Maka Hasilnya Akan Sama Seperti Dibawah

`Server: 192.168.5.5`

`Address: 192.168.5.5#53`

`5.5.168.192.in-addr.arpa name = bem.poltektedc.org.`

## **4. Konsep dan prinsip kerja Proxy Server**

**Konsep Proxy Server**

Proxy merupakan pihak ketiga yang berdiri ditengah-tengah antara kedua pihak yang saling berhubungan dan berfungsi sebagai perantara Secara prinsip pihak pertama dan pihak kedua tidak secara langsung berhubungan, akan tetapi masing-masing berhubungan dengan perantara

**Prinsip kerja Proxy Server**

Proxy server memotong hubungan langsung antara pengguna dan layanan yang diakases. Caranya pertama-tama melakukan perubahan alamat IP, membuat pemetaan dari alamat IP jaringan lokal (alamat IP privat) ke suatu alamat IP proxy, yang digunakan untuk jaringan luar atau internet (alamat IP Publik). Pada prinsipnya hanya lamat IP proxy tersebut yang akan diketahui secara umum di internet, proxy juga berfungsi sebagai network address translator (NAT).

**Installasi dan konfigurasi Proxy Server**

-> Instalasi Squid Proxy

apt-get install squid 3

-> Konfigurasi Squid Proxy

nano /etc/squid/squid.conf

Lalu tekan ctrl+w lalu ketikan cache_mgr lalu ubah cache_mgr namadomain

Lalu tekan ctrl+w lalu ketikan visible_hostname lalu uabh visible_hostname namadomain

Lalu tekan ctrl+w lalu ketikan cache_dir ufs /var lalu hapus tanda #

Lalu tekan ctrl+w lalu ketikan cache_mem lalu ubah cache_mem 512 mb

Lalu tekan ctrl+w lalu ketikan http_access deny all lalu hapus tanda #

Lalu tekan ctrl+w lalu ketikan acl CONNECT lalu tambhakan dibawahnya

acl local src 192.168.5.0/24 -> (sesuaikan dengan IP Server Network Anda)

acl blokir dstdomain "/etc/squid3/blokir"

acl blokkey url_regex -i "/etc/squid3/kata.txt"

http_access deny blokir

http_access deny blokkey

http_access allow local

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Lalu Masuk Kedirektori Home Buat Sebuah File Text Untuk Membuat List Situs Yang Ingin Diblokir

nano /home/user/

nano kata.txt

Lalu isikan situs yang ingin diblokir

www.google.com

www.facebook.com

www.detik.com

Sesudah itu save konfigurasinya dengan ctrl+x y Enter

-> Restart Service Squid Proxy

/etc/init.d/squid restart

-> Setting Browser

Buka browsernya lalu ke setting Proxy -> pilih yang manual configuration lalu masukan IP Server dan Port Squid Proxy nya

Contoh IP Server 192.168.5.5 Port 3128

Sesudah disetting coba buka situs yang tadi telah diblokir diserver apakah terblokir atau tidak.

 Add a custom footer
