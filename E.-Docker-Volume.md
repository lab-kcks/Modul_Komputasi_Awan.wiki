Docker tidak menyimpan state atau data apapun di dalam container. Sehingga apabila container mati kemudian dinyalakan lagi maka state akan kembali seperti semula. Semua perubahan tidak tersimpan, berbeda dengan virtual mesin yang menyimpan data dan state. Untuk mengatasi hal tersebut, docker memiliki fungsi volume untuk menyimpan perubahan data pada komputer hostnya. Sehingga ketika kontainer mati atau dihapus, data tetap tersimpan di komputer host dan dapat digunakan kembali oleh kontainer yang sama atau berbeda. Untuk mengaktifkan eksternal volume ikuti langkah-langkah berikut:

1. Matikan dan hapus kotnainer yang telah kita buat sebelumnya.
    
    ```docker
     docker stop tka
     docker rm tka
    ```
    
2. Buat folder baru bernama src dan tambahkan file `index.html`
    
    ```docker
     mkdir tka
     echo "Hello kelas Teknologi Komputasi Awan!" > tka/index.html
    ```
    
3. Buat dan jalankan container.
    
    ```docker
    # linux
    docker run --name tka -v "$PWD"/tka:/usr/local/apache2/htdocs/ -p 9000:80 -d httpd
    
    # windows
    docker run --name tka -v %CD%/tka:/usr/local/apache2/htdocs/ -p 9000:80 -d httpd
    ```
    
    Keterangan:
    
    - Argument -v untuk menambahkan docker volume.
    - perintah **"$PWD"/src:/usr/local/apache2/htdocs/**, akan menghubungkan folder src ke folder htdocs pada kontainer. Perintah **"$PWD"** digunakan untuk mendapatkan posisi folder saat ini.
4. Buka browser dan akses **[http://localhost:9000](http://localhost:9000/)**

![Untitled](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-volume.png)

### Perintah Docker Volume

> Penggunaan: `docker volume COMMAND`

| Perintah | Keterangan |
| --- | --- |
| `create` | Untuk membuat sebuah volume |
| `inspect` | Untuk menampilkan detail informasi satu atau lebih volume |
| `ls` | Untuk melihat daftar volume |
| `prune` | Untuk menghapus volume yang tidak digunakan |
| `rm` | Untuk menghapus satu atau lebih volume |

Contoh:

```docker
docker volume ls
docker volume create tka
```