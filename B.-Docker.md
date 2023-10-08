![docker-logo](https://raw.githubusercontent.com/lab-kcks/Modul_Komputasi_Awan/main/docker/images/docker-logo.png)

### B.1 Apa itu Docker?

Docker adalah platform *open source* untuk mengembangkan, mengirim, dan menjalankan aplikasi. Docker memungkinkan untuk memisahkan aplikasi dari infrastruktur menggunakan container sehingga dapat mengirimkan *software* lebih cepat. Container berfungsi sebagai lingkungan eksekusi terisolasi untuk menjalankan aplikasi, termasuk *source code*, *runtime*, dan *dependencies* yang diperlukan.

Docker memungkinkan *developer* dapat membuat container portabel yang konsisten yang dapat berjalan di berbagai lingkungan komputasi, termasuk *local machine*, server cloud, atau lingkungan pengembangan dan produksi lainnya secara bersamaan. Docker membantu mengisolasi aplikasi dan *dependencies*, sehingga aplikasi dapat berjalan secara konsisten di seluruh lingkungan tanpa mengganggu sistem operasi host atau aplikasi lainnya.

### B.2 Arsitektur Docker

![docker-architecture](https://raw.githubusercontent.com/lab-kcks/Modul_Komputasi_Awan/main/docker/images/docker-arsitektur.png)

Docker menggunakan arsitektur *client-server*. Docker client menerima perintah dan mengirimkannya ke Docker daemon untuk menjalan perintah tersebut seperti *building*, *running*, dan *distributing* Docker container. Docker client dan daemon dapat berjalan pada sistem yang sama, atau Anda dapat menyambungkan Docker client ke remote Docker daemon. Docker client dan daemon berkomunikasi menggunakan REST API, melalui soket UNIX atau *network interface*. Docker client lainnya adalah Docker Compose, yang memungkinkan bekerja dengan aplikasi yang terdiri atas sekumpulan container.

**Docker Daemon**

Docker Daemon (`dockerd`) mendengarkan Docker API *requests* dan mengelola objek Docker seperti image, container, jaringan, dan volume. Sebuah Docker daemon juga dapat berkomunikasi dengan daemon lain untuk mengelola layanan docker.

**Docker Client**

Docker Client (`docker`) adalah interface pengguna untuk berinteraksi dengan Docker. Saat menggunakan perintah seperti `docker run`, klien mengirim perintah ini ke `dockerd`, yang menjalankannya. Perintah Docker menggunakan Docker API. Docker Client dapat berkomunikasi dengan lebih dari satu daemon.

**Docker Desktop**

Docker Desktop adalah aplikasi Docker yang dipasang pada Mac, Windows, atau Linux *environment* yang memungkinkan untuk membangun dan berbagi aplikasi dan layanan mikro yang terkontainerisasi. Docker desktop mencakup Docker daemon (`dockerd`), Docker client (`docker`), Docker compose, Docker content trust, kubernetes, dan credential helper.

**Docker Registry**

Docker Registry adalah tempat untuk menyimpan Docker Image. Dengan menggunakan Docker Registry, kita bisa menyimpan Image yang kita buat, dan bisa digunakan di Docker Daemon dimanapun selama bisa terkoneksi ke Docker Registry. 

Saat menggunakan perintah `docker pull` atau `docker run`, Docker melakukan pull image yang dibutuhkan dari registry yang dikonfigurasikan. Saat menggunakan perintah `docker push`, Docker melakukan push image ke registry yang telah dikonfigurasi. Berikut contoh-contoh Docker Registry:
- [Docker Hub](https://hub.docker.com/) (default)
- [Digital Ocean Container Registry](https://www.digitalocean.com/products/container-registry/)
- [Google Cloud Container Registry](https://cloud.google.com/container-registry)
- [Amazon Elastic Container Registry](https://aws.amazon.com/id/ecr/)
- [Azure Container Registry](https://azure.microsoft.com/en-us/services/container-registry/)

<br>

**Docker Objects**

Dcoker Object merupakan komponen-komponen yang terdapat pada Docker. Docker Object dapat meliputi image, container, network, volume, dan objek lainnya.

### B.3 Instalasi Docker

**Docker Desktop (Windows, Mac, Linux)**
1. Download [docker desktop](https://www.docker.com/products/docker-desktop/).
2. Buka file installer yang telah diunduh, kemudian ikuti panduan instalasi yang muncul. Ini akan menginstal Docker Desktop ke komputer Anda.
3. Jalankan Docker Desktop.
4. Cek versi docke dengan perintah 
    ```docker
    docker --version
    ```
5. Selanjutnya, jalankan perintah berikut untuk memeriksa apakah Docker dapat menjalankan kontainer Hello World:
    ```docker
    docker run hello-world
    ```
6. Jika semuanya berjalan dengan baik, Anda akan melihat pesan yang mengkonfirmasi bahwa Docker telah diinstal dengan sukses.

**Linux**
1. Lakukan instalasi [Docker Engine](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) 

    Lakukan instalasi sampai [post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/).
    
2. Setelah itu, install [Docker Compose](https://docs.docker.com/compose/install/#linux)

