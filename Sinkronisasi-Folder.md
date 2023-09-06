Ketika kita ingin mengembangkan aplikasi menggunakan editor favorit seperti Sublime Text, NetBeans, atau lainnya, namun ingin agar kode aplikasi tersebut berada di dalam virtualisasi, terdapat beberapa cara untuk mencapai hal tersebut. Salah satunya adalah dengan menggunakan fitur sinkronisasi pada Vagrant. Sinkronisasi folder memungkinkan folder di dalam virtualisasi dapat diakses melalui komputer host. Fitur ini memastikan bahwa perubahan yang terjadi pada kode melalui komputer host atau dalam virtualisasi akan secara otomatis terjadi sinkronisasi, sehingga data dalam folder tetap sama.

Untuk mengaktifkan sinkronisasi folder di Vagrant, ikuti langkah-langkah berikut:
1. Buka file Vagrantfile ubah baris berikut.<br>
`# config.vm.synced_folder "../data", "/vagrant_data"` <br>
Menjadi seperti berikut: <br>
`config.vm.synced_folder "src/", "/var/www"`
2. Simpan file Vagrantfile. src/ adalah folder pada komputer host, sedangkan /var/www adalah folder pada virtual machine.
3. Buat folder src di dalam folder projek vagrant example kemudian tambahkan file index.html
   ```
   mkdir src
   echo "hello world" >> src/index.html
   ```
4. Jalankan virtualisasi. <br>
`vagrant up`
5. Masuk ke dalam virtualisasi. <br>
`vagrant ssh`
6. Lakukan perubahan pada file src/index.html di komputer host, kemudian cek file index.html yang berada pada folder /var/www di virtual machine. Kedua file akan berisi data yang sama, karena telah tersinkronisasi.