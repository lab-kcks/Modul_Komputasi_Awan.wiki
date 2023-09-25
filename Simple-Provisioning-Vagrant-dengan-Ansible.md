## Overview

Kita dapat menggunakan Ansible untuk melakukan provision terhadap server kita. Pada modul ini kita akan menggunakan Vagrant yang sudah dijelaskan pada modul 1. Pada contoh di sini kita akan coba untuk install Apache2 melalui Ansible pada Vagrant VM.

## Langkah-Langkah Provision

### 1. Cek Vagrant

Pertama, cek terlebih dahulu apakah kamu sudah menginstall Vagrant.

```bash
vagrant -v
```

### 2. Buat folder baru, dapat dinamakan `testprov`.

```bash
mkdir testprov
```

### 3. Membuat Vagrantfile

Selanjutnya, kita akan menginisiasi vagrant sehingga Vagrantfile dapat dibuat.

```bash
vagrant init ubuntu/focal64
```

Setelah command di atas dijalankan, maka akan terbuat Vagrantfile secara otomatis.

### 4. Buka Vagrantfile dan edit seperti di bawah ini.

```bash
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = "2048"
    vb.cpus = "2"
  end

  config.vm.network "forwarded_port" , guest: 80, host: 8080

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbook.yaml"
    ansible.inventory_path = "hosts.ini"
  end

end
```

### 5. Kemudian, kita buat playbook.

Setelah selesai konfigurasi Vagrantfile, kita akan membuat ansible playbook dengan perintah berikut.

```bash
nano playbook.yaml
```

Kemudian, kita edit file tersebut sehingga menjadi seperti ini.

```bash
---
- hosts: vb
  remote_user: vagrant
  tasks:
    - name: install apache
      become: true
      apt: 
        name: apache2
        state: present
```

### 6. Kemudian, buat file inventory `hosts.ini`

File inventory ini akan berisi host yang akan dikonfigurasikan.

```bash
[vb]
default ansible_user='vagrant' ansible_host=127.0.0.1 ansible_port=2222 ansible_ssh_private_key_files='/home/.../.vagrant/machines/default/virtualbox/private_key'
```

### 7. Kemudian jalankan vagrant

```bash
vagrant up
```

### 8. Untuk memverifikasi bahwa konfigurasi sudah berhasil, buka browser dan masuk ke `localhost:8080`.
