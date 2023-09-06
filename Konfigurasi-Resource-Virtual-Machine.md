Layaknya komputer fisik, virtual machine terdapat memory dan core cpu. Pada Vagrant, resource core dan memory virtual machine diatur pada Vagrantfile. Untuk mengatur resource virtual machine dapat dilakukan dengan langkah berikut:
1. Uncomment konfigurasi:
   ```sh
   config.vm.provider "virtualbox" do |vb|
      # Display the VirtualBox GUI when booting the machine
      # vb.gui = true
 
      # Customize the amount of memory on the VM:
 	  vb.memory = "1024"
   end
   ```
2. Untuk menentukan resource memory yang diperlukan ganti value dari `vb.memory`.
3. Untuk mengatur core cpu, tambahkan baris sebelum end.
   ```sh
   config.vm.provider "virtualbox" do |vb|
      # Display the VirtualBox GUI when booting the machine
      # vb.gui = true
 
      # Customize the amount of memory on the VM:
 	  vb.memory = "1024"
          vb.cpus = 2 
   end
   ```
4. Untuk storage tidak dapat diatur oleh vagrant. Mungkin bisa diatur melalui Hypervisor yang digunakan.