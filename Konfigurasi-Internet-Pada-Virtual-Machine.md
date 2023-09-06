Pada vagrant terdapat 3 jenis konfigurasi agar virtual machine dapat diakses dari host maupun dari luar host.

1. Port Forwarders <br>
Dalam lingkungan produksi, untuk mengakses aplikasi yang berjalan di dalam virtualisasi, perlu dilakukan mekanisme port forwarders. Mekanisme ini berfungsi untuk meneruskan akses dari port komputer host ke port khusus di dalam virtualisasi. Untuk memahami konsep ini secara visual, berikut adalah ilustrasi gambar yang menjelaskan penggunaan port forwarders dalam lingkungan tersebut. <br><br>
![contoh-port-forwarders](https://github.com/fathoniadi/cloud-2018/raw/master/vagrant/assets/port_forwarder.png) <br>
<br>Klien mengakses port 8080/8443 pada komputer host, kemudian akan diteruskan menuju port 80/443 pada virtualisasi vagrant. Untuk mengaktifkan port forwarders, terdapat step-step sebagai berikut: <br>
    - Uncomment baris agar port 80 VM dapat diakses melalui port 8080 host<br>
   `config.vm.network "forwarded_port", guest: 80, host: 8080, host_ip: "127.0.0.1"` <br>
   Dan hapus bagian: <br>
   `host_ip: "127.0.0.1` <br>
   Agar bisa diakses dari luar host. Sehingga menjadi seperti berikut:<br>
   `config.vm.network "forwarded_port", guest: 80, host: 8080` <br>
    - Tambahkan baris <br>
   `config.vm.network "forwarded_port", guest: 443, host: 8443` <br>
   Agar port 443 pada virtual machine dapat diakses melalui port 8443

2. Static Local IP <br>
Ketika banyak virtualisasi yang dijalankan, kita membutuhkan alamat IP lokal agar antar virtualisasi dapat saling berkomunikasi. IP lokal hanya dapat diakses oleh komputer host dan virtualisasi pada komputer host yang sama. Untuk menentukan alamat IP pada virtualisasi lakukan step-step berikut:
    - Uncomment baris : <br>
   `config.vm.network "private_network", ip: "192.168.33.10"` <br>
   Virtual machine dapat kita akses melalui ip 192.168.33.10

   Untuk pemilihan IP, pilihlah ip dengan angka belakang 2-254, karena ip dengan angka belakang 1 sudah digunakan oleh komputer host sebagai router antar virtualisasi. Alamat IP lokal antar virtualisasi tidak perlu harus dalam subnet yang sama. Alamat IP pada subnet yang berbeda tetap bisa berkomunikasi, karena mekanisme routing telah diatur oleh vagrant.

3. Bridged IP <br>
Pada kondisi tertentu dibutuhkan virtualisasi yang dapat di akses dari luar, contohnya pada layanan cloud vps(virtual private server). Untuk membuat virtualisasi dapat diakses dari luar, dibutuhkan mekanisme yang disebut bridging . Mekanisme bridging ini telah ditangani oleh vagrant. Untuk mengaktifkan fungsi bridged ikuti langkah-langkah berikut:
    - Uncomment baris : <br>
   `config.vm.network "public_network"` <br>
    - Untuk konfigurasi IP static pada virtualiasasi gunakan konfigurasi berikut:<br>
   `config.vm.network "public_network", ip: "10.151.36.225"` <br>
   Ip tergantung subnet dari host







