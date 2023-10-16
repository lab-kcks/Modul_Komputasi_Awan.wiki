Docker dapat menghasilkan gambar secara otomatis dengan memproses instruksi yang terkandung dalam Dockerfile. Dockerfile adalah sebuah dokumen berbasis teks yang berisi serangkaian perintah yang mengarah pada pembuatan gambar Docker. Dalam Dockerfile, terdapat urutan langkah yang harus dijalankan oleh Docker Engine untuk menciptakan sebuah gambar yang dapat digunakan sebagai dasar untuk menjalankan kontainer. Dockerfile berfungsi sebagai panduan yang merincikan konfigurasi dan dependensi yang diperlukan untuk menjalankan aplikasi atau layanan dalam lingkungan kontainer.

### Perintah Dockerfile

Berikut beberapa perintah pada Dockerfile.

| Perintah  | Keterangan |
| --- | --- |
| `FROM` | Untuk menentukan base/parent image yang akan digunakan |
| `COPY` | Untuk menyalin file atau folder ke dalam image |
| `ADD` | Untuk menyalin file atau folder ke dalam image |
| `RUN` | Untuk menjalankan perintah shell di dalam gambar selama proses build |
| `CMD` | Untuk mendefinisikan perintah default saat menjalankan container |
| `ENTRYPOINT` | Untuk mendefinisikan perintah yang akan dijalankan (perintah inti) |
| `ENV` | Untuk mendefinisikan environment variable |
| `EXPOSE` | Untuk mendefinisikan port yang akan di-expose dari container ke host |
| `VOLUME` | Untuk mendefinisikan volume yang akan digunakan container |

[Penjelasan lebih lanjut](https://docs.docker.com/engine/reference/builder/)

### Contoh Dockerfile

1. Buatlah folder bernama `www`
    
    ```docker
     mkdir www
    
    ```
    
2. Buatlah file `index.php` di dalam folder `www`
    
    ```docker
     echo "<?php phpinfo(); ?>" > www/index.php
    
    ```
    
3. Buat Dockerfile dengan isi sebagai berikut:
    
    ```docker
     FROM ubuntu:16.04
    
     RUN apt-get update && apt-get install -y apache2 php7.0 php7.0-fpm libapache2-mod-php && apt-get clean && rm -rf /var/lib/apt/lists/*
    
     COPY www/index.php /var/www/html
    
     WORKDIR /var/www/html
    
     RUN rm index.html
    
     WORKDIR /
    
     CMD ["apachectl", "-D", "FOREGROUND"]
    
     EXPOSE 80
    
    ```
    
4. Buat image dengan perintah
    
    ```docker
     docker build -t ubuntu-tka-image ./
    
    ```
    
5. Buat container baru dengan perintah
    
    ```docker
     docker run --name ubuntu-tka-container -p 9001:80 -d ubuntu-tka-image
    ```
    
6. Cek pada browser

    ![Untitled](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-dockerfile.png)
