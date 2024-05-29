Ada empat komponen simulasi penting yang diperlukan untuk mengimplementasikan dan menggambarkan lingkungan cloud. Dalam lingkungan cloud pada umumnya, ada empat entitas penting yang harus dibuat untuk menggambarkan infrastruktur virtual konsep komputasi awan yaitu Cloudlets, Virtual Machine, Data Center, dan broker. Gambar di bawah mengilustrasikan bagaimana komponen-komponen ini dapat berinteraksi satu sama lain dalam lingkungan cloud pada umumnya.

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/9bcc6c66-a964-4b75-8a2d-0b6c9fcf4063)

Pengguna cloud mengirimkan permintaan (cloudlets) melalui manajemen cloud ke Data Center (DC). Tujuan dari manajemen cloud adalah untuk mendistribusikan permintaan ini dan menetapkan sumber daya kepada pengguna secara efisien. Di DC, bisa ada lebih dari 1 host, dan, di setiap host, bisa ada lebih dari satu Virtual Machine. Semua komponen diperlukan untuk melakukan simulasi.

Dalam lingkungan simulasi tipikal seperti pada alat CloudSim, ada empat komponen utama seperti yang tercantum 
di bawah: 
1. Data Center (DC): mewakili lingkungan komputasi awan. Di sinilah daftar Host 
akan dibuat dengan konfigurasi yang berbeda untuk setiap host seperti bandwidth, memori, 
penyimpanan, dan MIPS. Ini adalah fasilitas untuk menampung mesin fisik yang diubah menjadi virtual 
mesin di lingkungan cloud. DC dapat memiliki banyak host.
2. Host: 1 host dapat memiliki 1 hingga banyak Virtual Machine seperti terlihat pada gambar di atas. Itu 
jumlah host perlu ditingkatkan beberapa kali melalui pengujian kinerja.
3. Virtual Machine (VM): digunakan untuk menyimpan tugas yang dialokasikan padanya. Distribusi tugas yang adil ke VM 
harus dilakukan untuk memberikan beban yang seimbang di antara tuan rumah. Diperlukan lebih dari 1 VM 
untuk pengujian kinerja.
4. Cloudlets: ini bertindak sebagai permintaan aplikasi (tugas pengguna yang masuk). Tergantung pada 
algoritma yang diusulkan, parameter yang berbeda akan dipertimbangkan untuk ini seperti tenggat waktu, durasi 
(ukuran), dan waktu kedatangan. cloudlet digunakan untuk mewakili permintaan pengguna.

Berikut langkah-langkah yang diperlukan untuk membuat komponen tersebut beserta cuplikan kodenya dalam bahasa Java:

> Contoh di bawah menggunakan file [CloudSimExample4.java](https://github.com/Cloudslab/cloudsim/blob/master/modules/cloudsim-examples/src/main/java/org/cloudbus/cloudsim/examples/CloudSimExample4.java) yang terdapat di folder org.cloudbus.cloudsim.examples

Sebelum menjalankan programnya, pastikan telah mengubah JDK Compliancenya menggunakan **versi 1.7** dengan cara klik kanan folder cloudsim kalian > Properties > Java Compiler.
![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/c3ecb3d6-781c-43c3-8959-bd9f1dc323c0)


## Langkah 1: Menginisialisasi Paket & Library CloudSim
Langkah ini dibuat dalam metode `main()` yang menunjukkan di mana eksekusi 
simulasi dimulai. Pertama, jumlah pengguna ditetapkan. Angka ini menunjukkan pengguna saat ini 
percobaan, 1 user berarti ada 1 broker. Makanya, hitungan ini berbanding lurus dengan jumlahnya 
broker yang diimplementasikan. Metode `getInstance()` digunakan dengan objek Kalender untuk diinisialisasi 
zona waktu saat ini yang ditetapkan oleh lingkungan runtime java. Oleh karena itu, ini menunjukkan waktu mulainya 
simulasi. Jika null, maka waktu akan otomatis diambil dari `Calendar.getInstance();`
Terakhir, kita perlu menentukan apakah diperlukan untuk melacak kejadian simulasi atau tidak. Jika 
trace_flag diatur ke jejak CloudSim yang perlu ditulis.
```
// First step: Initialize the CloudSim package. It should be called
// before creating any entities.
int num_user = 1;   // number of cloud users
Calendar calendar = Calendar.getInstance();
boolean trace_flag = false;  // mean trace events

// Initialize the GridSim library
CloudSim.init(num_user, calendar, trace_flag);
```

## Langkah 2: Membuat Data Center
Diperlukan metode terpisah untuk membuat Data Center. Pertama, dua daftar dibuat untuk menyimpan host 
dan inti (CPU). Lebih dari 1 CPU dapat dibuat untuk satu mesin dengan bantuan 
Konsep `ArrayList<>`. MIPS yang tersedia untuk host ini diinisialisasi dan karakteristik host dan 
Data Center dibuat berdasarkan preferensi pengembang. Setiap PE host harus memiliki instancenya sendiri 
dari PeProvisioner, jika kelas ini diperluas, pengembang harus menjamin tersedianya MIPS 
dalam hal alokasi di masa depan.
```
private static Datacenter createDatacenter(String name){

// Here are the steps needed to create a PowerDatacenter:
// 1. We need to create a list to store
//    our machine
List<Host> hostList = new ArrayList<Host>();

// 2. A Machine contains one or more PEs or CPUs/Cores.
// In this example, it will have only one core.
List<Pe> peList = new ArrayList<Pe>();

int mips = 1000;

// 3. Create PEs and add these into a list.
peList.add(new Pe(0, new PeProvisionerSimple(mips))); // need to store Pe id and MIPS Rating

//4. Create Host with its id and list of PEs and add them to the list of machines
int hostId=0;
int ram = 2048; //host memory (MB)
long storage = 1000000; //host storage
int bw = 10000;


//in this example, the VMAllocatonPolicy in use is SpaceShared. It means that only one VM
//is allowed to run on each Pe. As each Host has only one Pe, only one VM can run on each Host.
hostList.add(
    	new Host(
    		hostId,
    		new RamProvisionerSimple(ram),
    		new BwProvisionerSimple(bw),
    		storage,
    		peList,
    		new VmSchedulerSpaceShared(peList)
    		)
    	); // This is our first machine

// 5. Create a DatacenterCharacteristics object that stores the
//    properties of a data center: architecture, OS, list of
//    Machines, allocation policy: time- or space-shared, time zone
//    and its price (G$/Pe time unit).
String arch = "x86";      // system architecture
String os = "Linux";          // operating system
String vmm = "Xen";
double time_zone = 10.0;         // time zone this resource located
double cost = 3.0;              // the cost of using processing in this resource
double costPerMem = 0.05;		// the cost of using memory in this resource
double costPerStorage = 0.001;	// the cost of using storage in this resource
double costPerBw = 0.0;			// the cost of using bw in this resource
LinkedList<Storage> storageList = new LinkedList<Storage>();	//we are not adding SAN devices by now

	DatacenterCharacteristics characteristics = new DatacenterCharacteristics(
	          arch, os, vmm, hostList, time_zone, cost, costPerMem, costPerStorage, costPerBw);


// 6. Finally, we need to create a PowerDatacenter object.
Datacenter datacenter = null;
try {
    datacenter = new Datacenter(name, characteristics, new VmAllocationPolicySimple(hostList), storageList, 0);
} catch (Exception e) {
   e.printStackTrace();
}

return datacenter;
}
```

## Langkah 3: Membuat Data Center Broker 
Broker bertindak sebagai broker perantara antara pengguna cloud dan Cloud Service Provider (CSP). Bertanggung jawab untuk mengarahkan permintaan pengguna ke Data Center yang paling tepat.
```
private static DatacenterBroker createBroker(){

	DatacenterBroker broker = null;
	try {
	     broker = new DatacenterBroker("Broker");
	} catch (Exception e) {
		e.printStackTrace();
		return null;
	}
	return broker;
	}
```
Output di bawah ini menunjukkan bahwa percobaan simulasi telah dimulai dengan versi CloudSim, Data Center telah dimulai bersama dengan brokernya dan akhirnya entitas yang diperlukan seperti VM dan cloudlet telah dimulai dan siap untuk dibuat.

### Output langkah 1-3
![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/e148a4b9-8298-4c33-bf7a-6ee47be8d945)

## Langkah 4: Membuat Virtual Machine 
Virtual Machine bertindak sebagai sumber daya yang harus digunakan secara efisien dalam simulasi. Pertama, daftar untuk menyimpan Virtual Machine dibuat, kemudian karakteristik dimulai dan akhirnya daftar tersebut diserahkan ke broker.
```
//Fourth step: Create one virtual machine
vmlist = new ArrayList<Vm>();

//VM description
int vmid = 0;
int mips = 250;
long size = 10000; //image size (MB)
int ram = 512; //vm memory (MB)
long bw = 1000;
int pesNumber = 1; //number of cpus
String vmm = "Xen"; //VMM name

//create two VMs
Vm vm1 = new Vm(vmid, brokerId, mips, pesNumber, ram, bw, size, vmm, new CloudletSchedulerTimeShared());

vmid++;
Vm vm2 = new Vm(vmid, brokerId, mips, pesNumber, ram, bw, size, vmm, new CloudletSchedulerTimeShared());

//add the VMs to the vmList
vmlist.add(vm1);
vmlist.add(vm2);

//submit vm list to the broker
broker.submitVmList(vmlist);
```
Output di bawah ini menggambarkan bahwa program telah berhasil membuat dua virtual machine (VM) dan menjelaskan VM mana dengan menyertakan ID-nya yang dikirimkan ke Data Center mana pada host tertentu dengan bantuan broker Data Center.

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/bf1c0e44-5314-466b-aab1-bdb026cdddd0)

## Langkah 5: Membuat Cloudlet 
Cloudlet menggambarkan permintaan/pekerjaan pengguna yang dikirimkan dalam simulasi. Pertama, daftar cloudlet dibuat, lalu properti dimulai dan terakhir daftar tersebut diserahkan ke broker.
```
//Fifth step: Create two Cloudlets
cloudletList = new ArrayList<Cloudlet>();

//Cloudlet properties
int id = 0;
long length = 40000;
long fileSize = 300;
long outputSize = 300;
UtilizationModel utilizationModel = new UtilizationModelFull();

Cloudlet cloudlet1 = new Cloudlet(id, length, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel);
cloudlet1.setUserId(brokerId);

id++;
Cloudlet cloudlet2 = new Cloudlet(id, length, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel);
cloudlet2.setUserId(brokerId);

//add the cloudlets to the list
cloudletList.add(cloudlet1);
cloudletList.add(cloudlet2);

//submit cloudlet list to the broker
broker.submitCloudletList(cloudletList);
```

## Langkah 6: Bind cloudlet ke Virtual Machine.
Penting untuk diingat untuk mengikat (bind) cloudlet ke VM untuk memastikan cloudlet dikirimkan ke VM tertentu seperti yang terlihat di bawah.
```
//bind the cloudlets to the vms. This way, the broker
// will submit the bound cloudlets only to the specific VM
broker.bindCloudletToVm(cloudlet1.getCloudletId(),vm1.getId());
broker.bindCloudletToVm(cloudlet2.getCloudletId(),vm2.getId());
```
Output di bawah ini menunjukkan cloudlet dikirim ke VM untuk dieksekusi dan menjelaskan cloudlet mana dengan menyertakan ID-nya yang dikirimkan ke virtual machine mana.

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/35c708bc-da49-433d-802a-24822adcbdc9)

## Langkah 7: Menjalankan/menghentikan simulasi & membuat daftar baru cloudlet yang dikirimkan ke VM 
Setelah pembuatan komponen di atas, simulasi dimulai. Setelah pelaksanaan tugas selesai, daftar baru harus dibuat untuk menyimpan cloudlet yang diterima oleh broker.
```
// Sixth step: Starts the simulation
CloudSim.startSimulation();

// Final step: Print results when simulation is over
List<Cloudlet> newList = broker.getCloudletReceivedList();

CloudSim.stopSimulation();

printCloudletList(newList);
```
Output di bawah ini menunjukkan VM dimusnahkan setelah eksekusi tugas selesai dan broker dimatikan yang menunjukkan akhir simulasi.

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/88020005/fb06891c-dcb4-4f11-a0a1-386ddb6c999e)
