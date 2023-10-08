Dockerfile adalah sebuah file teks yang berisi serangkaian instruksi untuk membangun sebuah image Docker. Dockerfile digunakan untuk mendefinisikan bagaimana sebuah image Docker harus dibuat, konfigurasi kontainer, dan apa yang harus terdapat di dalam kontainer tersebut. Ketika Dockerfile dieksekusi dengan perintah **`docker build`**, Docker Engine akan membaca instruksi-instruksi dalam Dockerfile dan membangun image Docker yang sesuai.

### Perintah Dockerfile

Berikut beberapa perintah pada Dockerfile.

| Perintah  | Keterangan |
| --- | --- |
| `FROM` | Untuk menentukan base image yang akan digunakan |
| `COPY` | Untuk menyalin file atau folder dari host ke dalam image. |
| `ADD` | Untuk menyalin file atau folder dari host ke dalam image, bisa juga digunakan untuk men-download file dari URL dan mengekstraknya ke dalam image. |
| `RUN` | Untuk menjalankan perintah pada layer yang sedang dibangun dan membuat image baru. |
| `CMD` | Untuk menentukan perintah default yang akan dijalankan saat container di-start. |
| `ENTRYPOINT` | Untuk menentukan perintah yang akan dijalankan saat container di-start, dapat juga di-overwrite oleh perintah saat container di-run. |
| `ENV` | Untuk menentukan environment variable di dalam container. |
| `EXPOSE` | Untuk menentukan port yang akan di-expose dari container ke host. |
| `VOLUME` | Untuk menentukan direktori yang akan di-mount sebagai volume di dalam container. |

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
