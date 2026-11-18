# LAPORAN PRAKTIKUM DEVSECOPS - BAB 4

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 1

Disusun untuk Memenuhi Matakuliah Workshop DevOps

Oleh :

![image](images/image1.png)

![image](images/image2.png)

![image](images/image3.png)

Nama : Subhan Fauzan

![image](images/image4.png)

![image](images/image5.png)

Kelas : LJ – IT B

---

BAB 1 Pendahuluan

### 1.1 Latar Belakang

Penerapan arsitektur web modern menuntut integrasi antara kinerja penyajian konten, keamanan komunikasi data, dan efisiensi pengelolaan sumber daya komputasi. Dalam praktiknya, satu jenis web server sering kali tidak cukup untuk menangani semua kebutuhan aplikasi secara optimal. Apache HTTP Server dan Nginx merupakan dua teknologi web server terkemuka yang memiliki karakteristik arsitektur berbeda.Untuk membangun infrastruktur web yang tangguh dan aman, pendekatan reverse proxy dipadukan dengan enkripsi Transport Layer Security (TLS) menjadi standar industri. Pendekatan ini memungkinkan Nginx bertindak sebagai gerbang tunggal yang menangani terminasi TLS, memvalidasi dan memfilter permintaan client, menerapkan header keamanan, serta mendistribusikan trafik ke service backend seperti Apache untuk konten statis dan Flask Python untuk REST API. Dengan kontainerisasi Docker Compose, seluruh komponen dapat diisolasi dalam jaringan privat sehingga backend tidak terekspos langsung ke jaringan publik.

### 1.2 Tujuan

1. Menjalankan Apache dan Nginx sebagai web server container dengan konfigurasi custom. 2. Mengonfigurasi Nginx sebagai reverse proxy ke backend service Apache dan Flask. 3. Menerapkan sertifikat TLS self-signed untuk simulasi HTTPS dan TLS offloading. 4. Mengamankan berkas kunci privat di storage host dan menerapkannya secara read-only. 5. Membaca access log dan error log web service secara persisten dari bind mount host. 6. Memvalidasi mekanisme redirect HTTP ke HTTPS, normalisasi path, dan isolasi port jaringan privat.

---

BAB 2 Dasar Teori

### 2.1 Analisis Arsitektur: Nginx vs Apache HTTP Server

Perbedaan utama antara Apache HTTP Server dan Nginx terletak pada arsitektur dan mekanisme yang digunakan dalam menangani koneksi konkuren dari client. Perbedaan tersebut berpengaruh terhadap penggunaan sumber daya, kemampuan menangani koneksi dalam jumlah besar, serta efisiensi server ketika menerima banyak request secara bersamaan.

### Apache HTTP Server: Model Process dan Thread (MPM)

Apache HTTP Server secara tradisional menggunakan Multi-Processing Modules (MPM), seperti prefork dan worker, untuk menangani koneksi dari client. Pada model prefork, setiap koneksi ditangani oleh proses tersendiri, sedangkan pada model worker, proses dapat menangani beberapa koneksi melalui thread. Secara sederhana, mekanisme tersebut dapat dianalogikan seperti kantor pelayanan bank konvensional yang memiliki beberapa teller. Setiap nasabah dilayani oleh teller tertentu selama proses transaksi berlangsung. Apabila seorang nasabah membutuhkan waktu pelayanan yang lama, misalnya 45 menit hingga 1 jam, sumber daya teller tersebut akan tetap digunakan sampai proses pelayanan selesai. Akibatnya, nasabah lain harus menunggu apabila jumlah teller yang tersedia terbatas. Kondisi tersebut dapat menjadi kurang efisien ketika jumlah koneksi meningkat secara signifikan. Semakin banyak proses atau thread yang harus dipertahankan secara bersamaan, semakin besar pula penggunaan sumber daya seperti memori dan CPU. Oleh karena itu, performa Apache dapat dipengaruhi oleh jumlah koneksi konkuren, terutama pada kondisi server dengan keterbatasan sumber daya.

### Nginx: Model Asynchronous, Non-Blocking, dan Event-Driven

Berbeda dengan Apache, Nginx dirancang menggunakan arsitektur asynchronous, non-blocking, dan event-driven. Struktur Nginx terdiri atas satu master process dan sejumlah worker process yang bekerja secara independen. Master process bertugas membaca konfigurasi, mengelola socket jaringan, serta mengatur siklus hidup worker process. Jumlah worker process pada umumnya dapat disesuaikan dengan jumlah core CPU, misalnya melalui konfigurasi worker_processes auto;. Setiap worker menjalankan event loop yang memungkinkan penanganan banyak koneksi tanpa harus membuat satu thread khusus untuk setiap koneksi. Pada sistem operasi Linux, Nginx dapat memanfaatkan mekanisme epoll untuk menerima notifikasi mengenai event pada koneksi jaringan secara efisien. Mekanisme tersebut dapat dianalogikan seperti pelayan restoran yang bekerja secara fleksibel. Pelayan tidak perlu berdiri dan menunggu selama kok

![image](images/image6.png)

---

### 2.2 Peta Konsep: Manajemen TLS, Penyimpanan Private Key, dan TLS Offloading

Penerapan Transport Layer Security (TLS) pada arsitektur multi-container bertujuan untuk memisahkan zona komunikasi publik yang terenkripsi dari zona komunikasi internal backend. Dengan pendekatan ini, proses enkripsi dan dekripsi dapat dipusatkan pada reverse proxy, sedangkan service backend beroperasi pada jaringan internal.

Pemetaan konsep tersebut disajikan pada Mind Map berikut.

Berdasarkan Mind Map tersebut, arsitektur keamanan TLS diterapkan melalui empat mekanisme utama sebagai berikut.

1. Proteksi Private Key Proteksi private key dilakukan dengan menyimpan berkas kunci privat lab.key pada direktori host dengan hak akses yang ketat melalui konfigurasi chmod 600. Pengaturan tersebut membatasi akses baca dan tulis terhadap kunci privat hanya kepada pengguna yang memiliki hak yang sesuai pada host. Selanjutnya, private key dipasang ke container Nginx menggunakan mekanisme bind mount dengan atribut read-only (:ro). Kunci privat juga diisolasi dari Docker image dan repository Git untuk mengurangi risiko kebocoran kredensial. 2. Standar Sertifikat TLS Sertifikat TLS yang digunakan pada lingkungan laboratorium menggunakan algoritma RSA 2048-bit serta ekstensi Subject Alternative Name (SAN) yang mencakup domain localhost dan alamat IP 127.0.0.1. Pada sisi Nginx, negosiasi TLS dibatasi hanya pada protokol TLSv1.2 dan TLSv1.3. Protokol TLS versi lama dinonaktifkan untuk mengurangi risiko penggunaan mekanisme keamanan yang sudah tidak direkomendasikan. 3. Terminasi Reverse Proxy Proses terminasi TLS dipusatkan pada Nginx yang bertindak sebagai reverse proxy pada port 8443. Nginx menerima koneksi HTTPS dari client, melakukan proses dekripsi, serta menerapkan header keamanan yang diperlukan oleh browser. Selain itu, seluruh trafik HTTP yang masuk melalui port 8080 dialihkan ke HTTPS pada port 8443 menggunakan kode status 301 Moved Permanently. 4. TLS Offloading ke Backend Setelah proses dekripsi dilakukan pada Nginx, request diteruskan ke service backend, yaitu Apache HTTP Server pada port 80 dan Flask pada port 5000. Komunikasi antara Nginx dan backend berlangsung menggunakan protokol HTTP pada jaringan privat Docker web-net. Pendekatan ini disebut sebagai TLS offloading, karena proses enkripsi dan dekripsi TLS dibebankan pada reverse proxy sehingga service backend tidak perlu melakukan proses kriptografi secara langsung.

![image](images/image7.png)

---

### 2.3 Peta Konsep: Cara Kerja Reverse Proxy, Routing, dan Filter Keamanan

Reverse proxy berperan sebagai gerbang utama yang menerima, memeriksa, dan meneruskan lalu lintas dari client menuju service backend. Dengan menempatkan Nginx sebagai lapisan perantara, request dapat difilter dan diarahkan terlebih dahulu sebelum mencapai service internal.

Pemetaan konsep tersebut disajikan pada Mind Map berikut.

Berdasarkan Mind Map tersebut, alur kerja reverse proxy mencakup empat aspek operasional utama sebagai berikut.

1. Gerbang Akses Client Reverse proxy Nginx ditempatkan sebagai Single Point of Ingress, yaitu satu-satunya titik masuk bagi client menuju aplikasi. Pada konfigurasi ini, hanya Nginx yang mempublikasikan port ke host, yaitu 127.0.0.1:8080 untuk HTTP dan 127.0.0.1:8443 untuk HTTPS. Sementara itu, container backend seperti Apache dan Flask tidak mempublikasikan port secara langsung ke host. Dengan demikian, akses terhadap backend harus melalui Nginx sehingga jalur komunikasi dapat dikendalikan pada satu titik. 2. Filter Keamanan dan Header Nginx berfungsi sebagai lapisan awal dalam melakukan pemeriksaan request. URI yang masuk dinormalisasi dengan menangani pola karakter tertentu, termasuk pola traversal seperti /../ dan penggunaan //, sehingga request yang berpotensi mengakses direktori secara tidak semestinya dapat ditangani pada lapisan proxy. Nginx juga menambahkan sejumlah header untuk meneruskan informasi request asli kepada backend, seperti Host, X-Real-IP, X- Forwarded-For, dan X-Forwarded-Proto: https. Selain itu, seluruh aktivitas request dicatat melalui access log yang disimpan secara persisten untuk mendukung proses monitoring dan analisis. 3. Location Routing dan Upstream Nginx melakukan pemetaan request berdasarkan URI path untuk menentukan service backend yang akan menerima request. Resolusi nama service dilakukan melalui DNS internal Docker. Request dengan path root (/) diarahkan menuju apache_backend yang menjalankan Apache HTTP Server pada port 80. Sementara itu, request dengan path API (/api/) diarahkan menuju flask_backend yang menjalankan aplikasi Flask melalui Gunicorn pada port 5000. Service backend dapat diperiksa melalui status kesehatan (health status) untuk memastikan layanan siap menerima request.

![image](images/image8.png)

---

4. Penanganan Status HTTP Reverse proxy juga bertanggung jawab dalam menangani dan meneruskan status HTTP secara terstandarisasi. Status 200 OK diberikan ketika request berhasil diproses dan menghasilkan respons yang valid. Status 301 Moved Permanently digunakan ketika trafik HTTP dari port 8080 dialihkan menuju HTTPS pada port 8443. Status 400 Bad Request atau 404 Not Found dapat diberikan ketika request tidak valid atau akses terhadap path tertentu ditolak pada lapisan proxy. Sementara itu, status 502 Bad Gateway digunakan ketika Nginx tidak dapat memperoleh respons yang valid dari service backend. Dalam kondisi tersebut, informasi internal seperti stack trace tidak ditampilkan kepada client untuk mengurangi potensi kebocoran informasi sistem.

---

BAB 3

Pelaksaan Praktikum

![image](images/image9.png)

![image](images/image10.png)

![image](images/image11.png)

![image](images/image12.png)
