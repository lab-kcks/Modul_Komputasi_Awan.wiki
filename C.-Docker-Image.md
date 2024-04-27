Docker Image adalah *read-only template* yang berisi instruksi untuk membuat Docker Container. Image berisi intruksi untuk menjalankan aplikasi bersama dengan konfigurasi yang diperlukan. Image dapat mengambil milik orang lain di Docker Hub atau dapat dibuat sendiri menggunakan Dockerfile. Pastikan mempunyai Image aplikasi sebelum aplikasi tersebut dijalankan di Docker.

### Perintah Docker Image

Berikut beberapa perintah pada Docker Image untuk mengelola image.

> Penggunaan: `docker image COMMAND`

| Perintah  | Keterangan |
| --- | --- |
| `build` | Untuk membuat sebuah image dari sebuah Dockerfile |
| `history` | Untuk melihat history sebuah image |
| `import` | Untuk import image untuk membuat sebuah filesystem image |
| `inspect` | Untuk melihat informasi detail dari satu atau beberapa image |
| `load` | Untuk memuat image dari sebuah tar arsip atau STDIN |
| `ls` | Untuk melihat daftar image |
| `prune` | Untuk menghapus image yang tidak digunakan |
| `pull` | Untuk mengunduh image dari registry |
| `push` | Untuk mengunggah image ke regisry |
| `rm` | Untuk menghapus satu atau beberapa image |
| `save` | Untuk menyimpan satu atau lebih image ke dalam sebuah tar arsip |
| `tag` | Untuk membuat sebuah tag TARGET_IMAGE yang merujuk ke SOURCE_CODE |

Contoh:

```docker
# mencari image
docker search [imageName]

# list image
docker image ls

# download image
docker image pull [imageName]:[tag] 
docker pull [imageName]:[tag] 
docker pull httpd
```
![docker image ls](https://github.com/lab-kcks/Modul_Komputasi_Awan/blob/main/docker/images/Docker%20Image.png)

![docker search httpd](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-search-httpd.png)

![docker pull httpd](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-pull-httpd.png)