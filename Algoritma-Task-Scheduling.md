## Task Scheduling Algorithm

Beberapa algorithm yang bisa diterapkan dalam load balancing di cloud adalah:
1. Round Robin
    Task diberi secara 'melingkar'. Bisa menangani banyak pekerjaan, tetapi throughput bisa kecil dan waktu tunggu yang lama pada beberapa task.
2. Shortest Job First (SJF)
    Melihat jumlah waktu proses terkecil. Waktu turnaround cepat, tetapi memrlukan estamis wktu proses yang akurat agar menjadi efektif.
3. First Come First Serve (FCFS)
Memproses task sesuai dengan urutan kedatangan. Sederhana dan mudah diimplementasikan, tetapi bisa menyebabkan waktu tunggu yang lama jika ada task yang besar di depan antrian.
4. Particle Swarm Optimization (PSO) 
Algoritma berbasis kecerdasan swarm yang mengoptimalkan distribusi beban kerja berdasarkan posisi dan kecepatan partikel dalam ruang pencarian. Efektif dalam menemukan solusi yang mendekati optimal dalam waktu yang relatif singkat, terutama dalam lingkungan yang dinamis.

## Tes di dalam cloudsim

Untuk mencontohkan algoritma tersebut di dalam cloudsim, teman-teman bisa mendownload repository ini : https://github.com/michaelfahmy/cloudsim-task-scheduling/tree/master

Setelah itu isi dari folder src dari repo yang di download tadi (FCFS, PSO, RoundRobin, SJF, dan utils) dimasukkan ke folder example di dalam eclipse

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/dbc26883-b87f-4bbe-9c1d-f44b15a0d2ea)

Untuk contoh ini akan saya jelaskan untuk yang round robin. Buka folder RoundRobin lalu klik RoundRobinScheduler.java

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/65b9f34c-a4c1-4d1f-a20c-87359f876c58)

Disini kita bisa lihat kode untuk membuat vm, mengatur cloudlet (tugas yang dijalankan), membuat datacenter, dan menjalankan simulasi. Tapi ada kode yang membuat hasil round robin tidak konsisten.

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/726a0838-22e0-4d04-81fb-c20937873e35)

Di saat pembuatan cloudlet, ID cloudlet yang akan dijalankan oleh vm ada perintah randomnya ``` int dcId = (int) (Math.random() * Constants.NO_OF_DATA_CENTERS); ``` karena ada random itu maka hasilnya tidak akan konsisten untuk itu kita perlu menggantinya menjadi ``` int dcId = i % Constants.NO_OF_DATA_CENTERS; ```

Setelah itu untuk mengatur jumlah dari data center dan jumlah tugas yang dilakukan bisa ke folder utils -> constants.java

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/209efa30-a096-4101-bd84-8f4d2f3288b9)

Untuk melihat bagaimana cara algoritma RoundRobinnya bekerja bisa dilihat di RoundRobinDataCenterBroker.java

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/a3c64323-1904-4d7e-ab29-d2a9e136e6ee)

Setelah itu kita tinggal menjalankan kodenya dengan kembali lagi ke file RoundRobinScheduler.java dan pencet ctrl + F11. Hasilnya akan ada di console seperti ini:

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/4bb8f20b-fcbb-42f0-bc19-807b712f3b95)

Sekilas itu dari RoundRobin, selanjutnya bisa dipelajari sendiri untuk yang algoritma FCFS, SJF, dan PSO.

Cloudsim ini akan sangat berguna untuk menyimulasikan Final Project kalian nanti karena bisa mengatur spek vm dengan cepat tanpa perlu menghapus dan membuat VM lagi di cloud provider dan juga mudah untuk setting load balancing nya.
