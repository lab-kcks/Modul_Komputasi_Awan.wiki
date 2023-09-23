## Cara Bermain

### Testing 123

1. Buat folder `simple-playbook` untuk testing.

2. Masuk ke folder simple-playbook dan buat file `hosts` sebagai vagrant inventory, dengan isi:

        worker1 ansible_host=[IP VM 1] ansible_ssh_user=cloud ansible_become_pass=raincloud123!
        
        worker2 ansible_host=[IP VM 2] ansible_ssh_user=cloud ansible_become_pass=raincloud123!

3. Kemudian jalankan perintah berikut

        ansible -i ./hosts -m ping all -k

    ![](assets/2.png)

    Keterangan :
    1. parameter -i digunakan untuk digunakan untuk mendeclare ansible inventory.
    2. parameter -m digunakan untuk declare module command
    3. parameter -k digunakan untuk menanyakan password login ssh
    4. parameter all digunakan untuk penanda ansible dijalankan di host mana. Parameter all bisa diganti dengan nama host.

### Shell Command

1. Jalankan perintah berikut.

        ansible -i ./hosts -m shell -a 'uname -a' all -k

### Grouping Host

1. Buka file `hosts` dan tambahkan nama group. Contoh nama groupnya adalah `worker`.

        [worker]
        worker1 ansible_host=192.168.33.11 ansible_ssh_user=cloud ansible_become_pass=raincloud123!
        worker2 ansible_host=192.168.33.12 ansible_ssh_user=cloud ansible_become_pass=raincloud123!

2. Buat file `lynx.yml` dengan isi sebagai berikut.

         - hosts: worker
           tasks:
             - name: Install lynx
               become: yes #untuk menjadi superuser
               apt: name={{ item }} state=latest update_cache=true
               with_items:
                 - lynx

3. Jalankan perintah berikut

        ansible-playbook -i hosts lynx.yml -k
    
### Copy File

1. Buat file copy.yml, dengan isi berikut.

        - hosts: worker
          tasks:
            - name: Buat folder dan copy
              command: mkdir -p inifolder
            - name: copy file
              copy: src=./lynx.yml dest=~/inifolder/lynx.yml

2. Jalankan dengan perintah berikut

        ansible-playbook -i hosts copy.yml -k
