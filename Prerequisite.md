## 1. Instalasi
Untuk praktikum kali ini, sebagian besar akan membutuhkan Linux. Kamu bisa menggunakan aplikasi virtualisasi apa pun, namun sangat disarankan untuk menggunakan VMware. Kamu bisa mengunduhnya di [tautan berikut](https://www.vmware.com/products/workstation-player.html). Pastikan untuk mengunduh file .iso dari distribusi Linux yang kamu inginkan agar bisa dijalankan dalam virtualisasi VMware. Berikut adalah [tautan jika ingin menggunakan Ubuntu](https://ubuntu.com/download/desktop).
Setelah mengunduh, buat mesin virtual di VMware dengan menggunakan file .iso dan instalasikan Linux di mesin tersebut.  
## 2. Intel VT-x/EPT atau AMD-V/RVI
Diwajibkan untuk menyalakan fitur ini. Pada VMware, kamu bisa melakukan langkah-langkah berikut:  
1. Klik kanan pada mesin virtual, lalu pilih "Settings".  
![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113784446/b71f4b66-b723-495f-a2cc-51c923f94582)  
2. Pilih "Processors" dan pastikan opsi "Virtualize Intel VT-x/EPT atau AMD-V/RVI" sudah dicentang, kemudian klik "OK".
![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113784446/e0b8db1a-b363-4ece-88ac-e90d3962f8e1)
3. Jalankan mesin virtual. Namun, jika kamu mengalami pesan kesalahan seperti berikut:
![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113784446/89d4f5ce-c2fe-49ac-b573-d52c959bee53)
4. Buka cmd (Command Prompt), lalu masukkan perintah berikut:   ```Disable-WindowsOptionalFeature -Online -FeatureName HypervisorPlatform```  
Dengan mengikuti langkah-langkah di atas, mesin virtualmu seharusnya dapat dijalankan dengan fitur Intel VT-x/EPT atau AMD-V/RVI. Jika kamu masih mengalami pesan kesalahan yang sama, kamu bisa melihat [tautan video di YouTube ini](https://youtube.com/watch?v=6f1Qckg2Zx0) atau menghubungi asisten praktikum.