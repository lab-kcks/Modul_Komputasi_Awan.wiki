| Virtual Machine | Container |
|-----------------|-----------|
| ![virtual machine architecture](https://raw.githubusercontent.com/lab-kcks/Modul_Komputasi_Awan/main/docker/images/docker-vm%20arsitektur.png) | ![container architecture](https://raw.githubusercontent.com/lab-kcks/Modul_Komputasi_Awan/main/docker/images/docker-container%20arsitektur.png) |

### A.1 Virtual Machine

Virtual Machine (VM) merupakan abstraksi perangkat keras fisik yang mengubah satu server menjadi banyak server. Hypervisor atau virtual machine manager memungkinkan beberapa VM dapat berjalan pada satu mesin. Setiap membuat sebuah VM, diharuskan menginstall sistem operasinya juga sehingga ukuran aplikasi menjadi besar karena tidak hanya aplikasi tetapi juga sistem operasinya. Kerugian lain VM adalah apabila membuat aplikasi yang membutuhkan banyak VM, maka akan memakan banyak *resource* (VM dapat berukuran lebih dari 1 GB).

### A.2 Container

Container adalah abstraksi pada lapisan aplikasi yang mengemas kode dan *dependencies* secara bersamaan. Beberapa container dapat berjalan di mesin yang sama dan berbagi kernel OS dengan container lain, masing-masing berjalan sebagai proses yang terisolasi di ruang pengguna dengan menggunakan container manager. Container menggunakan lebih sedikit ruang daripada VM (*container images* biasanya berukuran puluhan MB).