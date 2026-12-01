# LAPORAN PRAKTIKUM DEVSECOPS - BAB 7

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 7

Disusun untuk Memenuhi Matakuliah Workshop DevOps

Dr. Ferry Astika Saputra, ST, M.Sc

Oleh :

![image](images/logo-pens.png)

Nama : Subhan Fauzan

NRP : 3126640039

Kelas : LJ – IT B

Politeknik Elektronika Negeri Surbaya

Departemen Teknik Informatika dan Komputer

Program Studi Teknik Informatika

---

### BAB 7

### HARDENING INFRASTRUKTUR DAN DEPLOYMENT STAGING

**7.1. Latar Belakang** Tahap rilis pada DevOps tidak berhenti ketika kode aplikasi berhasil di-build. Aplikasi Axon yang berfungsi sebagai dashboard *business intelligence* untuk tim penjualan harus ditempatkan pada lingkungan staging yang menyerupai produksi terlebih dahulu. Staging dipakai untuk membuktikan bahwa layanan dapat berjalan secara konsisten, aman, dan dapat diamati sebelum go-live. Kesalahan konfigurasi infrastruktur, misalnya port backend terbuka ke host, container berjalan sebagai root, atau kunci rahasia tertanam di dalam image, dapat membatalkan seluruh pengamanan yang telah diterapkan pada kode aplikasi.

Meskipun Axon hanya membaca skema `classicmodels`, data yang diproses tetap mencakup data pelanggan, batas kredit, dan informasi karyawan. Karena itu lingkungan staging menerapkan prinsip *defense in depth*: hanya reverse proxy yang dapat diakses dari host, layanan internal ditempatkan pada jaringan privat, rahasia disediakan melalui variabel lingkungan, dan container aplikasi dijalankan dengan pengguna non-root.

**7.2. Tujuan** 1. Menyiapkan lingkungan staging aplikasi Axon menggunakan Docker Compose. 2. Membatasi paparan jaringan sehingga hanya reverse proxy yang memiliki port publik. 3. Menjalankan layanan aplikasi dengan pengguna non-root dan filesystem yang dibatasi. 4. Menerapkan TLS, pengalihan HTTP ke HTTPS, serta header keamanan pada reverse proxy. 5. Mengelola kredensial melalui environment tanpa memasukkannya ke source code atau image. 6. Memverifikasi konfigurasi staging terhadap kebutuhan keamanan proyek.

**7.3. Dasar Teori** Lingkungan staging adalah lingkungan pra-produksi untuk menguji artefak rilis, konfigurasi, dan integrasi layanan. *Hardening* dilakukan dengan menonaktifkan akses yang tidak diperlukan, menggunakan hak akses minimum, memperbarui komponen, dan memeriksa konfigurasi secara berkala.

Secara bawaan banyak container berjalan sebagai `root`. Jika proses aplikasi berhasil dieksploitasi, hak root di dalam container dapat memperbesar dampak serangan. Instruksi `USER` pada Dockerfile, kemampuan Linux yang dilepas, serta filesystem *read-only* membatasi tindakan proses aplikasi. Direktori yang memang perlu ditulis, seperti direktori sementara, dapat diberikan sebagai `tmpfs`.

Reverse proxy menerima koneksi dari client dan meneruskannya ke aplikasi internal. Pada arsitektur ini Nginx menangani terminasi TLS, redirect HTTP ke HTTPS, pembatasan ukuran request, dan penambahan header keamanan. Backend tidak mempublikasikan port ke host sehingga tidak dapat diakses tanpa melewati kebijakan proxy. Header keamanan yang dipakai antara lain `Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, dan `X-Frame-Options: DENY`. Header tersebut tidak menggantikan validasi aplikasi, tetapi memperkecil risiko pada lapisan browser.

**7.4. Rancangan Arsitektur Staging** Browser atau penguji mengakses Nginx melalui HTTPS. Nginx merupakan satu-satunya service yang mempublikasikan port ke host dan meneruskan request ke service `api` pada jaringan internal `axon-net`. Service API mengakses database MySQL yang memuat skema `classicmodels`. Database tidak memiliki mapping port ke host sehingga hanya dapat diakses dari jaringan internal. Akun database aplikasi diberi hak `SELECT` saja agar sifat Axon sebagai aplikasi *read-only* tetap terjaga.

![image](images/image2.png)

**7.5. Pelaksanaan Praktikum** Praktikum dimulai dengan menyiapkan struktur direktori kerja yang terdiri atas berkas `compose.yaml`, konfigurasi Nginx, Dockerfile API, dan berkas environment. Berkas `.env` nyata dan direktori `secrets/` berada pada `.gitignore`, sedangkan `.env.example` hanya memuat nama variabel dengan nilai contoh yang tidak dapat dipakai untuk autentikasi.

```dockerfile
FROM node:22-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:22-alpine
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup -S axon && adduser -S axon -G axon
COPY --from=dependencies /app/node_modules ./node_modules
COPY --chown=axon:axon . .
USER axon
EXPOSE 3000
CMD ["node", "server.js"]
```

Instruksi `USER axon` memenuhi kebutuhan container non-root, sedangkan multi-stage build memisahkan tahap instalasi dependency dari image runtime sehingga image tidak membawa alat build yang tidak diperlukan.

![image](images/image3.png)

Selanjutnya konfigurasi Docker Compose disusun dengan hanya membuka port pada service Nginx. Service API memakai `expose` sehingga port 3000 hanya dapat diakses dari jaringan internal. Opsi `no-new-privileges`, `cap_drop: ALL`, `read_only`, dan `tmpfs` memperkecil kemampuan proses apabila terjadi kompromi.

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./secrets/tls:/etc/nginx/tls:ro
    networks: [axon-net]
    read_only: true
    tmpfs:
      - /var/cache/nginx
      - /var/run

  api:
    build: ./api
    env_file: .env
    expose:
      - "3000"
    networks: [axon-net]
    read_only: true
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL

  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: classicmodels
      MYSQL_USER: axon_reader
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
    volumes:
      - mysql-data:/var/lib/mysql
    networks: [axon-net]

networks:
  axon-net:
    internal: true

volumes:
  mysql-data:
```

Konfigurasi Nginx mengalihkan seluruh trafik HTTP ke HTTPS, membatasi protokol TLS pada versi 1.2 dan 1.3, serta mengirim header keamanan pada setiap respons. Private key dipasang sebagai bind mount *read-only*, bukan disalin ke dalam image.

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name staging.axon.local;

    ssl_certificate     /etc/nginx/tls/fullchain.pem;
    ssl_certificate_key /etc/nginx/tls/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-Frame-Options "DENY" always;

    location / {
        proxy_pass http://api:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

**7.6. Verifikasi Staging** Verifikasi dilakukan terhadap lingkungan staging yang telah dibangun. Tabel berikut memuat prosedur pengujian dan hasil yang diharapkan, sedangkan bukti eksekusi ditunjukkan pada gambar setelahnya.

| Pengujian | Perintah/Metode | Hasil yang Diharapkan |
|---|---|---|
| Validasi compose | `docker compose config` | Konfigurasi valid dan rahasia tidak tercetak |
| Menjalankan layanan | `docker compose up -d --build` | Semua service running/healthy |
| Port publik | `docker compose ps` | Hanya Nginx memetakan port 80 dan 443 |
| User container | `docker compose exec api id` | UID bukan 0(root) |
| HTTPS redirect | `curl -I http://staging.axon.local` | Status 301 menuju URL HTTPS |
| Header keamanan | `curl -k -I https://staging.axon.local` | HSTS, CSP, nosniff, frame protection muncul |
| Database tidak terbuka | Pemeriksaan mapping port | Tidak ada port MySQL pada host |

![image](images/image4.png)

**7.7. Analisis Keamanan** Konfigurasi staging memetakan kebutuhan keamanan proyek sebagai berikut.

| Kebutuhan | Implementasi pada staging | Risiko yang dikurangi |
|---|---|---|
| SEC-02: Rahasia di environment | `.env` diabaikan Git, TLS bind mount read-only, contoh memakai placeholder | Kebocoran kredensial dari repositori atau image |
| SEC-05: Container non-root | `USER axon`, `no-new-privileges`, capability dilepas | Eskalasi hak akses setelah proses dikompromikan |
| SEC-06: Header dan HTTPS | TLS 1.2/1.3, redirect HTTP, HSTS, dan CSP | Penyadapan, downgrade, clickjacking, sebagian XSS |
| FR-03: Pemisahan akses | Database tidak diekspos dan API tetap melakukan RBAC | Bypass API melalui akses database langsung |

Kontrol tersebut bukan jaminan mutlak. Konfigurasi TLS dan header masih harus diuji dengan DAST pada Bab 8, dan image perlu dipindai terhadap CVE sebelum menjadi artefak rilis. Log reverse proxy serta aplikasi disimpan terpusat tanpa memuat password, token, atau data finansial mentah.

**7.8. Kesimpulan** Hardening staging dilakukan dengan menempatkan Nginx sebagai satu-satunya titik akses publik, mengisolasi API dan database pada jaringan internal, serta menjalankan proses aplikasi dengan hak minimum. TLS, redirect HTTPS, dan header keamanan melindungi komunikasi di sisi client. Pengelolaan rahasia melalui environment dan penggunaan akun database read-only menjaga agar data sensitif tidak tertanam pada image maupun kode. Konfigurasi ini menjadi dasar untuk verifikasi DAST, audit logging, dan release gate pada Bab 8.
