# Pengujian Beban dengan Locust

Locust adalah alat pengujian beban (load testing) sumber terbuka yang memungkinkan Anda untuk mendefinisikan perilaku pengguna dalam kode Python dan mensimulasikan banyak pengguna yang berinteraksi dengan sistem Anda secara bersamaan. Alat ini sangat skalabel dan dapat didistribusikan ke beberapa mesin untuk menangani beban yang sangat tinggi.

## Komponen Utama

1. **Locustfile**: Ini adalah skrip Python di mana Anda mendefinisikan perilaku pengguna. Biasanya mencakup:
   - **Tasks (Tugas)**: Tindakan yang akan dilakukan pengguna, seperti mengirim permintaan HTTP.
   - **TaskSet (Set Tugas)**: Sekumpulan tugas yang akan dijalankan pengguna.
   - **User Class (Kelas Pengguna)**: Mendefinisikan karakteristik pengguna, seperti waktu tunggu antar tugas.

2. **Master dan Worker Nodes**: Locust dapat dijalankan dalam mode terdistribusi dengan node master yang mengkoordinasikan pengujian dan beberapa node pekerja yang menghasilkan beban.

## Langkah-langkah untuk Pengujian Beban dengan Locust

1. **Instal Locust**: Pastikan Anda telah menginstal Python, kemudian Anda dapat menginstal Locust menggunakan pip:
```
#bash

pip install locust
```

2. **Setup locustfile.py**: Setelah menginstal locust buat sebuah file bernama locustfile.py yang akan berfungsi sebagai titik awal bagi Locust untuk mensimulasikan pengguna yang mengakses aplikasi web atau API Anda selama pengujian beban.

Contoh locustfile.py:

```
#bash

from locust import HttpUser, task, between

class WebsiteUser(HttpUser):
    wait_time = between(1, 5)

    @task
    def about(self):
        self.client.get("/get/")

```

3. **Contoh Server Flask Sederhana** : Buat file bernama app.py seperti berikut (jangan lupa install flask terlebih dahulu)

```bash

from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/get/', methods=['GET'])
def get_data():
    response = {
        "message": "ini adalah endpoint /get/"
    }
    return jsonify(response)

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)

```

Setelah itu run dengan cara ''python app.py''. Server akan ada di http://localhost:5000

4. **Jalankan Locust** : untuk tes server tersebut jalankan command berikut di direktori 'locustfile.py'

```bash

locust -f locustfile.py
```

setelah itu akses web locust nya dengan masuk ke http://localhost:8089/. inputkan jumlah user, spawn rate, host, dan lama testnya

![image](https://github.com/lab-kcks/Modul_Komputasi_Awan/assets/113072294/9c575739-3a01-49b8-b8b7-92603fc192f3)

setelah itu bisa di tes dan di cek apakah server kuat untuk menerima request tersebut

## Contoh Kasus Penggunaan
- **Pengujian Aplikasi Web**: Mensimulasikan ribuan pengguna yang menjelajahi situs web Anda, mengisi formulir, dll.
- **Pengujian API**: Mensimulasikan beberapa klien yang membuat permintaan API ke backend Anda.
- **Identifikasi Bottleneck Kinerja**: Mengidentifikasi di mana sistem Anda mulai gagal atau melambat di bawah beban.

## Manfaat Menggunakan Locust
- **Skalabilitas**: Mudah mensimulasikan jutaan pengguna dengan mendistribusikan beban ke beberapa mesin.
- **Fleksibilitas**: Menulis skenario pengujian dalam Python, membuatnya mudah untuk mendefinisikan perilaku pengguna yang kompleks.
- **Pemantauan Real-time**: Menyediakan antarmuka web untuk pemantauan hasil pengujian dan kinerja sistem secara real-time.

## Kesimpulan
Locust adalah alat yang kuat untuk pengujian beban dan sangat berguna untuk menguji kinerja dan skalabilitas aplikasi web serta API. Dengan mensimulasikan perilaku pengguna yang realistis dan mendistribusikan beban ke beberapa mesin, Locust membantu mengidentifikasi masalah kinerja dan bottleneck, memastikan bahwa sistem Anda dapat menangani beban yang diharapkan.
