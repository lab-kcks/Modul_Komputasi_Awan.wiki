### a. Prerequisite
- 2 CPUs or more
- 2GB of free memory
- 20GB of free disk space
- Internet connection
- Container or virtual machine manager, such as: Docker, QEMU, Hyperkit, Hyper-V, KVM, Parallels, Podman, VirtualBox, or VMware Fusion/Workstation

note : dalam modul praktikum kali ini, kita akan menggunakan Docker / VirtualBox / VMware

### b. Install Minikube

  Windows
  -
  - Buka Windows PowerShell (Run as Administrator)
  - Jalankan command berikut :
  ```
  New-Item -Path 'c:\' -Name 'minikube' -ItemType Directory -Force
  ```

  ```
  Invoke-WebRequest -OutFile 'c:\minikube\minikube.exe' -Uri 'https://github.com/kubernetes/minikube/releases/latest/download/minikube-windows-amd64.exe' -UseBasicParsing
  ```
  
  - Tambahkan minikube.exe binary ke PATH
  ```
  $oldPath = [Environment]::GetEnvironmentVariable('Path', [EnvironmentVariableTarget]::Machine)
if ($oldPath.Split(';') -inotcontains 'C:\minikube'){
  [Environment]::SetEnvironmentVariable('Path', $('{0};C:\minikube' -f $oldPath), [EnvironmentVariableTarget]::Machine)
}
```

  Linux
  -
  - Jalankan command berikut
  ```
  curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
  ```
  ```
  sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

  ```
  

  MacOS
  -
  - Jalankan command berikut
  ```
  curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64
  ```
  ```
  sudo install minikube-darwin-amd64 /usr/local/bin/minikube

  ```

Source : https://minikube.sigs.k8s.io/docs/start/ 

### c. Start Minikube
```
minikube start
```
Jika sudah berhasil dijalankan, cek statusnya menggunakan command
```
minikube status
```
Output yang benar adalah seperti berikut:
```
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```
Minikube has kubectl as depedency, jadi sudah tidak diperlukan instalansi terpisah untuk kubectl

Pastikan bahwa kubectl sudah terinstal dengan menggunakan command
```
kubectl version --client
```
Jika sudah terinstal, maka outputnya adalah: 
```
Client Version: v1.30.0
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
```

Jika kubectl belum terinstal, ikuti instalasi kubectl pada dokumentasi berikut: 
https://kubernetes.io/docs/tasks/tools/#kubectl