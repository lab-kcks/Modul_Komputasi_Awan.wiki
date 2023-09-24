## Modules

### Definisi

Module adalah sebuah kode yang dapat mengeksekusi command. Ansible menyediakan library module yang dapat dieksekusi secara langsung pada host remote atau melalui playbook.

### Contoh Modules

```bash
ansible localhost -m command -a "/bin/echo 'Hello Ansible'"
```

Keterangan:
- `ansible localhost`: menjalankan module ini pada komputer kita.
- `-m command`: menjalankan module "command", module paling simple di Ansible yang berfungsi untuk menjalankan command pada server.
- `-a "/bin/echo 'Hello Ansible'"`: memasukan argument ke module.

## Inventory

### Definisi 

Ansible mengotomasi task pada _managed hosts_ menggunakan sebuah list atau kumpulan/grup dari list yang dinamakan dengan inventory. Inventory yang paling simple adalah inventory yang berisi list dari host atau grup. File inventory host umumnya berada pada path `/etc/ansible/hosts`. Kita bisa membuat inventory dalam dua format yang umum yaitu `.ini` dan `.yaml`. Berikut contoh inventory basic.

```yaml
ungrouped:
  hosts:
    mail.example.com:
webservers:
  hosts:
    foo.example.com:
    bar.example.com:
dbservers:
  hosts:
    one.example.com:
    two.example.com:
    three.example.com:
```

### Default Groups

Meskipun kita tidak membuat grup apa pun di file inventory, Ansible akan membuat dua grup default: `all` dan `ungrouped`. Grup `all` berisi setiap host. Grup `ungrouped` berisi semua host yang tidak memiliki grup lain selain `all`. Setiap host akan selalu tergabung dalam setidaknya 2 grup (`all` dan `ungrouped` atau `all` dan beberapa grup lainnya). Misalnya, dalam inventory dasar di atas, host `mail.example.com` termasuk dalam grup `all` dan grup `ungrouped`; host `two.example.com` termasuk dalam grup `all` dan grup `dbservers`. Meskipun `all` dan `ungrouped` selalu ada, keduanya bisa tidak muncul dalam daftar grup.

### Host di Multiple Groups

Seperti yang sebelumnya dijelaskan, kita dapat memasukkan host ke dalam lebih dari satu grup. Kita bisa saja membuat grup yang membagi host menjadi beberapa hal berikut.

- What: Aplikasi, stack, atau layanan (ex: dbserver, webserver, dll)
- Where: Region, wilayah, storage (ex: surabaya, jakarta, medan, dll)
- When: Tahapan development, untuk menghindari testing pada server production misalnya (ex: prod, test, dll)

Berikut contohnya dalam file `.yaml`.

```yaml
ungrouped:
  hosts:
    mail.example.com:
webservers:
  hosts:
    foo.example.com:
    bar.example.com:
dbservers:
  hosts:
    one.example.com:
    two.example.com:
    three.example.com:
east:
  hosts:
    foo.example.com:
    one.example.com:
    two.example.com:
west:
  hosts:
    bar.example.com:
    three.example.com:
prod:
  hosts:
    foo.example.com:
    one.example.com:
    two.example.com:
test:
  hosts:
    bar.example.com:
    three.example.com:
```

## Playbooks

### Definisi

Playbooks adalah file yang digunakan oleh Ansible untuk mendeploy dan mengkonfigurasi node pada sebuah inventory. Jika kita ingin mengeksekusi perintah lebih dari satu kali, kita dapat membuat playbook. Playbook dapat digunakan untuk:

- Membuat konfigurasi
- Mengorkestrasi langkah-langkah pada proses manual di banyak machine dengan urutan yang ditentukan.
- Mengeksekusi task secara syncronus atau asyncronus.

