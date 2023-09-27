## Overview

Kita dapat menggunakan Ansible untuk melakukan provision terhadap multiple server yang kita buat. Pada contoh di modul ini, kami menggunakan Ubuntu 20.04.6 LTS sebagai mesin utama dan nantinya pada Ubuntu tersebut akan dibuat virtualisasi dengan KVM (Kernel-based Virtual Machine) yang merupakan virtualisasi native di Linux. Dengan KVM, kita akan membuat dua virtual machine dengan OS Ubuntu.

Di sini kita akan menggunakan 3 mesin, yaitu mesin Ubuntu utama dan 2 virtual machine Ubuntu. Mesin Ubuntu utama akan menjadi host Ansible sedangkan 2 VM akan digunakan sebagai server yang akan diprovisioning.

## Langkah-Langkah Provision

1. Pertama, kita buat dua virtual machine dengan bantuan dari Virtual Machine Manager.

NOTE: Untuk installasi KVM dan Virtual Machine Manager dapat dicari di internet ya.