Docker Image adalah *read-only template* yang berisi intruksi untuk membuat Docker Container. Image dapat dibuat sendiri menggunakan Dockerfile atau mengambil milik orang lain di Docker Hub atau bahkan memodifikasinya. Di dalam Docker Image berisi aplikasi dan *dependencies*. Sebelum menjalankan aplikasi di Docker, pastikan terlebih dahulu memiliki Docker Image aplikasi tersebut.

### Perintah Docker Image

Berikut beberapa perintah pada Docker Image.

> Penggunaan: `docker image COMMAND`

| Perintah  | Keterangan |
| --- | --- |
| `build` | Untuk membuat image dari Dockerfile |
| `history` | Untuk melihat history image |
| `import` | Untuk import image dari sebuah file |
| `inspect` | Untuk melihat informasi detail dari satu atau lebih image |
| `load` | Untuk memuat image dari sebuah arsip yang telah disimpan |
| `ls` | Untuk melihat daftar image yang telah terunduh  |
| `prune` | Untuk menghapus image yang tidak digunakan |
| `pull` | Untuk mengunduh image dari Registry |
| `push` | Untuk mengunggah image ke Regisry |
| `rm` | Untuk menghapus satu atau lebih image |
| `save` | Untuk menyimpan satu atau lebih image ke dalam sebuah arsip |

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

![docker search httpd](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-search-httpd.png)

![docker pull httpd](https://github.com/lab-kcks/Modul_Komputasi_Awan/raw/main/docker/images/docker-pull-httpd.png)