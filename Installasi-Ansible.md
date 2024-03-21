## Installasi Ansible

Ansible dapat diinstall pada perangkat dengan OS UNIX-based yang mencakup RedHat, Debian, Ubuntu, macOS, BSD, Windows Subsystem for Linux (WSL) dengan requirement sudah terinstall Python versi 3.9 atau yang lebih baru. Ansible tidak dapat diinstall pada Windows secara langsung tanpa WSL. Dengan demikian, disarankan untuk tidak menggunakan Windows sebagai OS perangkat utama yang akan mengontrol seluruh task Ansible.

***

### 1. Cara Installasi dengan `pip`

Untuk melakukan installasi Ansible secara umum untuk semua OS yang disupport, ikuti langkah-langkah berikut.

1. Pastikan versi Python sudah sesuai (Versi yang didukung adalah Python 3.9 atau yang lebih baru)

```bash
python --version
```

2. Pastikan `pip` sudah terinstall

```bash
python3 -m pip -V
```

**NOTE:** Jika `pip` belum terinstall, silakan ikuti langkah installasi pada dokumentasi [berikut.](https://pip.pypa.io/en/stable/installation/)

3. Instal Ansible

```bash
python3 -m pip install --user ansible
```

4. Pastikan Ansible telah terinstall

```bash
ansible --version
```

***

### 2. Cara Installasi Lain untuk Ubuntu or Debian

Untuk melakukan installasi Ansible pada Linux Ubuntu atau Debian-based, ikuti langkah-langkah berikut.

1. Lakukan update

```bash
sudo apt-get update
```

2. Install dependency untuk Ansible

```bash
sudo apt-get install software-properties-common
```

3. Masukan repository Ansible

```bash
sudo add-apt-repository --yes --update ppa:ansible/ansible
```

4. Install Ansible

```bash
sudo apt-get install ansible
```

5. Pastikan Ansible telah terinstall

```bash
ansible --version
```

**NOTE**
* Ansible versi terbaru saat ini mendukung Ubuntu 18.04, 20.04, dan yang lebih baru.
* Apabila menggunakan versi Ubuntu yang lebih lama, ubah `software-properties-common` menjadi `python-software-properties`. 

***

### 3. Cara Installasi untuk WSL

Installasi untuk WSL dapat mengikuti langkah-langkah pada dokumentasi [berikut.](https://docs.ansible.com/ansible/latest/os_guide/windows_faq.html#windows-faq-ansible)

### 3. Cara Installasi untuk MacOS

Instalasi untuk MacOS dapat mengikuti langkah-langkah pada dokumentasi [berikut.](https://docs.ansible.com/ansible/2.9/installation_guide/intro_installation.html#installing-ansible-on-macos)
