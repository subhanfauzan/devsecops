# PRD: Axon — Business Intelligence Dashboard untuk Tim Penjualan

**Status:** Draft
**Versi:** 1.0
**Skema Basis Data:** `classicmodels` (MySQL 8.0)

---

## 1. Ringkasan

Axon adalah aplikasi web _business intelligence_ untuk tim penjualan dan manajemen. Aplikasi ini membaca data operasional dari skema basis data `classicmodels` dan menyajikannya sebagai dashboard, analisis pelanggan, serta pelacakan produk.

Yang membedakan proyek ini dari aplikasi pelaporan biasa adalah cara membangunnya. Karena aplikasi memproses data finansial pelanggan, batas kredit, dan catatan karyawan, kontrol keamanan tidak ditambahkan di akhir melainkan dirancang bersamaan dengan fiturnya, lalu diverifikasi otomatis di setiap kali kode dikirim.

## 2. Masalah yang Diselesaikan

Data penjualan saat ini tersebar dan hanya bisa diakses lewat kueri manual ke basis data. Konsekuensinya:

- Manajemen tidak punya gambaran performa penjualan yang bisa dilihat kapan saja.
- Setiap permintaan laporan harus dikerjakan manual, sehingga lambat dan rawan salah.
- Akses langsung ke basis data berarti tidak ada pembatasan siapa boleh melihat data apa. Staf penjualan bisa melihat batas kredit dan data karyawan yang seharusnya tidak mereka akses.

## 3. Tujuan

### 3.1 Yang Ingin Dicapai

- Menyediakan dashboard penjualan yang bisa diakses mandiri tanpa perlu meminta laporan ke tim teknis.
- Membatasi akses data berdasarkan peran pengguna, bukan memberi akses penuh ke seluruh basis data.
- Menjalankan pemeriksaan keamanan otomatis di setiap tahap, dari editor kode sampai aplikasi yang sudah berjalan.
- Merilis ke produksi tanpa temuan kerentanan berkategori Critical atau High.

### 3.2 Yang Tidak Termasuk (Out of Scope)

- Fitur menulis atau mengubah data transaksi — Axon hanya membaca (_read-only_).
- Integrasi ke sistem ERP atau CRM eksternal.
- Aplikasi mobile native.
- Peramalan penjualan berbasis _machine learning_.

## 4. Pengguna & Peran

| Peran             | Kebutuhan Utama                                         | Data yang Boleh Diakses                     |
| ----------------- | ------------------------------------------------------- | ------------------------------------------- |
| Eksekutif         | Ringkasan performa penjualan lintas wilayah dan periode | Seluruh data agregat, termasuk finansial    |
| Manajer Penjualan | Performa tim dan pelanggan di wilayahnya                | Data wilayahnya, termasuk batas kredit      |
| Staf Penjualan    | Riwayat pesanan pelanggan yang ditanganinya             | Pelanggan miliknya saja, tanpa batas kredit |
| Administrator     | Kelola akun dan pemetaan peran                          | Metadata pengguna, bukan data penjualan     |

## 5. Kebutuhan Fungsional

### 5.1 Autentikasi dan Otorisasi

| ID    | Nama                               | Prioritas | Deskripsi                                                                                                                                                                         |
| ----- | ---------------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-01 | Login dengan sesi berbasis token   | Wajib     | Pengguna masuk dengan email dan kata sandi, lalu menerima JWT yang dipakai untuk seluruh permintaan berikutnya. Token memiliki masa berlaku dan tidak disimpan di `localStorage`. |
| FR-02 | Pembatasan akses berdasarkan peran | Wajib     | Setiap endpoint API memeriksa peran pengguna sebelum mengembalikan data. Pemeriksaan dilakukan di sisi server, bukan hanya menyembunyikan menu di antarmuka.                      |
| FR-03 | Penyaringan data per wilayah       | Wajib     | Manajer dan staf hanya menerima baris data yang menjadi tanggung jawabnya. Penyaringan diterapkan pada kueri, bukan pada hasil yang sudah diambil.                                |

### 5.2 Dashboard dan Pelaporan

| ID    | Nama                          | Prioritas | Deskripsi                                                                                                                                                       |
| ----- | ----------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-04 | Dashboard ringkasan penjualan | Wajib     | Menampilkan total pendapatan, jumlah pesanan, dan tren penjualan per periode dalam bentuk grafik.                                                               |
| FR-05 | Analisis pelanggan            | Wajib     | Daftar pelanggan dengan riwayat pesanan, nilai transaksi, dan status pembayaran. Batas kredit hanya tampil bagi peran yang berwenang.                           |
| FR-06 | Pelacakan produk              | Wajib     | Menampilkan produk terlaris, sisa stok, dan pergerakan penjualan per lini produk.                                                                               |
| FR-07 | Filter interaktif             | Sebaiknya | Pengguna dapat menyaring tampilan berdasarkan rentang tanggal, wilayah, dan lini produk. Seluruh nilai filter divalidasi di sisi server sebelum masuk ke kueri. |
| FR-08 | Ekspor laporan                | Opsional  | Data yang sedang ditampilkan dapat diunduh sebagai CSV, mengikuti batasan akses peran yang sama.                                                                |

## 6. Kebutuhan Keamanan

Kebutuhan berikut diturunkan dari analisis ancaman STRIDE terhadap alur data aplikasi, dan diperlakukan setara dengan kebutuhan fungsional — bukan sebagai tambahan.

| ID     | Nama                                | Deskripsi                                                                                                                                             | Mitigasi STRIDE                   |
| ------ | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| SEC-01 | Pencegahan SQL injection            | Seluruh akses basis data memakai _parameterized query_ atau ORM. Penyusunan kueri dengan penggabungan string dilarang dan diperiksa saat code review. | Tampering, Information Disclosure |
| SEC-02 | Tidak ada kredensial di dalam kode  | Kredensial basis data dan kunci JWT dibaca dari variabel lingkungan. File `.env` dipakai lokal dan tidak pernah masuk ke repositori.                  | Information Disclosure            |
| SEC-03 | Pemindaian rahasia sebelum commit   | Pre-commit hook menjalankan pemeriksaan rahasia dan menolak commit yang mengandung kredensial.                                                        | Information Disclosure            |
| SEC-04 | Gerbang keamanan di pipeline        | Pipeline menjalankan SAST, SCA, dan pemindaian image secara berurutan. Temuan Critical atau High menghentikan pipeline dan memblokir merge.           | Seluruh kategori                  |
| SEC-05 | Container berjalan sebagai non-root | Seluruh container aplikasi dijalankan dengan pengguna tanpa hak istimewa.                                                                             | Elevation of Privilege            |
| SEC-06 | Header keamanan pada reverse proxy  | Reverse proxy mengirim `Content-Security-Policy` dan HTTP Strict-Transport-Security. Seluruh lalu lintas memakai HTTPS.                               | Tampering, Spoofing               |
| SEC-07 | Pencatatan audit terpusat           | Login gagal, panggilan API tanpa otorisasi, dan akses ke data finansial dicatat dengan identitas pengguna dan waktu.                                  | Repudiation                       |
| SEC-08 | Pengujian keamanan dinamis          | Aplikasi di staging dipindai dengan OWASP ZAP, mencakup _fuzzing_ dan _forced browsing_, sebelum rilis ke produksi.                                   | Verifikasi seluruh mitigasi       |
| SEC-09 | Pembatasan laju permintaan          | Endpoint autentikasi dan endpoint kueri berat dibatasi jumlah permintaannya per pengguna.                                                             | Denial of Service                 |

## 7. Kebutuhan Non-Fungsional

| Aspek                   | Target                                                           |
| ----------------------- | ---------------------------------------------------------------- |
| Waktu muat dashboard    | Di bawah 3 detik untuk rentang data satu tahun                   |
| Waktu respons API       | Di bawah 500 ms pada persentil ke-95                             |
| Ketersediaan            | 99% pada jam kerja                                               |
| Kompatibilitas peramban | Dua versi terakhir Chrome, Firefox, Edge, dan Safari             |
| Tampilan                | Responsif hingga lebar layar 768 px                              |
| Portabilitas            | Seluruh layanan berjalan lewat Docker Compose pada satu perintah |

## 8. Arsitektur dan Teknologi

| Lapisan       | Teknologi                          | Tanggung Jawab                             |
| ------------- | ---------------------------------- | ------------------------------------------ |
| Frontend      | Next.js (React), Tailwind CSS      | Dashboard, grafik, filter interaktif       |
| Backend       | Node.js (Express), Go              | Logika bisnis, otorisasi, kueri data       |
| Basis data    | MySQL 8.0 — skema `classicmodels`  | Penyimpanan data penjualan                 |
| Infrastruktur | Docker & Compose, Nginx atau Caddy | Pengemasan, reverse proxy, TLS             |
| Otomasi       | GitHub Actions                     | Build, pengujian, gerbang keamanan, deploy |

### 8.1 Perangkat Keamanan per Tahap

| Tahap               | Perangkat                      | Yang Diperiksa                                       |
| ------------------- | ------------------------------ | ---------------------------------------------------- |
| Editor kode         | SonarLint, ESLint              | Pola kode berisiko saat ditulis                      |
| Sebelum commit      | Husky, git-secrets, TruffleHog | Kredensial yang tidak sengaja ikut ter-commit        |
| Analisis statis     | Semgrep, SonarQube             | Anti-pola keamanan, vektor XSS, input tanpa validasi |
| Analisis dependensi | npm audit, Trivy, Dependabot   | CVE pada pustaka pihak ketiga                        |
| Container           | Trivy, Dockle                  | Kerentanan tingkat sistem operasi pada image         |
| Aplikasi berjalan   | OWASP ZAP                      | Kerentanan yang hanya muncul saat aplikasi aktif     |

## 9. Model Data (Skema `classicmodels`)

Axon bersifat _read-only_ terhadap skema `classicmodels`. Berikut ringkasan tabel yang relevan dan bagaimana masing-masing dipetakan ke kebutuhan akses berbasis peran.

| Tabel          | Kolom Kunci                                                                 | Kolom Sensitif               | Relevansi RBAC                                                                                                                                                        |
| -------------- | --------------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `customers`    | `customerNumber` (PK), `salesRepEmployeeNumber` (FK → `employees`)          | `creditLimit`                | Batas kredit hanya untuk Manajer Penjualan & Eksekutif (FR-05). Staf Penjualan hanya melihat pelanggan yang menjadi tanggung jawabnya (via `salesRepEmployeeNumber`). |
| `employees`    | `employeeNumber` (PK), `officeCode` (FK → `offices`), `reportsTo` (self-FK) | `email`, struktur pelaporan  | Data karyawan (jobTitle, hierarki) dibatasi — bukan untuk Staf Penjualan (FR-02, FR-03).                                                                              |
| `offices`      | `officeCode` (PK)                                                           | —                            | Digunakan sebagai unit wilayah untuk penyaringan data (FR-03), meski penyaringan regional operasional sebenarnya mengikuti `salesRepEmployeeNumber` pada `customers`. |
| `orders`       | `orderNumber` (PK), `customerNumber` (FK)                                   | `comments`, `status`         | Sumber data tren pesanan dan status pengiriman (FR-04, FR-05).                                                                                                        |
| `orderdetails` | `orderNumber` + `productCode` (PK komposit)                                 | —                            | Sumber data nilai transaksi & produk terlaris (FR-04, FR-06).                                                                                                         |
| `payments`     | `customerNumber` + `checkNumber` (PK komposit)                              | `amount`                     | Data finansial pelanggan — akses dibatasi sesuai peran (FR-05, agregat untuk Eksekutif).                                                                              |
| `productlines` | `productLine` (PK)                                                          | —                            | Pengelompokan lini produk untuk filter (FR-07).                                                                                                                       |
| `products`     | `productCode` (PK), `productLine` (FK)                                      | `buyPrice` (margin internal) | Dasar pelacakan stok & produk terlaris (FR-06). `buyPrice` (harga beli) sebaiknya tidak diekspos ke Staf Penjualan karena mengungkap margin.                          |

### 9.1 Relasi Antar Tabel (ERD Ringkas)

```
offices 1---n employees 1---n customers 1---n orders 1---n orderdetails n---1 products n---1 productlines
                                customers 1---n payments
                employees 1---1 employees (self-reference: reportsTo)
```

### 9.2 Catatan Implementasi Terkait Keamanan (selaras dengan SEC-01, SEC-03)

- Seluruh kueri terhadap tabel di atas **wajib** memakai _parameterized query_ atau ORM — tidak ada penggabungan string SQL (SEC-01).
- Filter regional (FR-03) diterapkan pada level `WHERE` di kueri backend (misalnya `WHERE salesRepEmployeeNumber = :currentUserId` untuk peran Staf Penjualan), bukan disaring setelah data diambil ke aplikasi.
- Kolom sensitif (`creditLimit`, `buyPrice`, `email`, `comments`) tidak boleh dikembalikan oleh endpoint API kecuali peran pengguna berwenang (FR-02, FR-05).
- Skrip inisialisasi basis data (dump SQL `classicmodels`) hanya dipakai untuk _provisioning_ lingkungan lokal/staging via Docker Compose, dan **tidak boleh** memuat kredensial produksi (SEC-02).

## 10. Rencana Pengerjaan

| Minggu | Fase         | Keluaran                                                       |
| ------ | ------------ | -------------------------------------------------------------- |
| 1      | Perencanaan  | Klasifikasi data sensitif, analisis ancaman STRIDE             |
| 2      | Perencanaan  | Desain kontrol autentikasi, RBAC, dan akses basis data         |
| 3      | Pengembangan | Plugin keamanan editor terpasang, pengelolaan rahasia berjalan |
| 4      | Pengembangan | Pre-commit hook aktif, fitur inti mulai dibangun               |
| 5      | Otomasi      | Pipeline build dan pengujian unit berjalan                     |
| 6      | Otomasi      | SAST, SCA, dan pemindaian container terpasang di pipeline      |
| 7      | Rilis        | Infrastruktur dikeraskan, aplikasi berjalan di staging         |
| 8      | Rilis        | Pemindaian DAST, pencatatan audit, verifikasi rilis, go-live   |

> **Catatan:** pembagian minggu adalah estimasi tim berdasarkan empat fase pada dokumen perencanaan, dan menyesuaikan jadwal perkuliahan yang berlaku.

## 11. Kriteria Rilis

Sebuah rilis dianggap selesai hanya jika seluruh kriteria berikut terpenuhi.

| Kriteria                        | Cara Verifikasi                                                                                      |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Nol temuan Critical dan High    | Seluruh pemindaian otomatis — SAST, SCA, container, dan DAST — bersih dari temuan kategori tersebut. |
| Batas otorisasi diverifikasi    | Peer review memastikan setiap endpoint memeriksa peran pengguna di sisi server.                      |
| Kueri bebas risiko injeksi      | Setiap akses basis data terbukti memakai _parameterized query_ atau ORM.                             |
| Tidak ada rahasia di repositori | Pemindaian riwayat commit tidak menemukan kredensial atau kunci API.                                 |

## 12. Ukuran Keberhasilan

- Permintaan laporan manual ke tim teknis berkurang setelah dashboard dipakai.
- Tidak ada kerentanan Critical atau High yang lolos ke produksi selama masa proyek.
- Kerentanan dependensi yang terdeteksi ditangani dalam satu siklus pengembangan.
- Seluruh anggota tim dapat menjalankan pipeline keamanan tanpa bantuan.

## 13. Risiko dan Asumsi

### 13.1 Risiko

| Risiko                                                                   | Dampak                                   | Penanganan                                                                     |
| ------------------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------ |
| Pemindai menghasilkan banyak temuan palsu sehingga pipeline sering gagal | Pengembangan melambat                    | Kalibrasi aturan di minggu ke-6 dan dokumentasikan pengecualian yang disetujui |
| Kerentanan pustaka pihak ketiga tanpa perbaikan yang tersedia            | Rilis tertunda                           | Cari pustaka pengganti atau terapkan mitigasi di lapisan aplikasi              |
| Pengerjaan fitur mendesak pemenuhan kontrol keamanan                     | Kriteria rilis tidak terpenuhi           | Kebutuhan SEC diperlakukan setara dengan FR dalam perencanaan sprint           |
| Data uji tidak mewakili volume sebenarnya                                | Masalah performa baru muncul di produksi | Uji dengan volume data yang menyerupai kondisi nyata sebelum rilis             |

### 13.2 Asumsi

- Skema `classicmodels` tidak berubah selama masa proyek.
- Lingkungan staging tersedia dan terpisah dari produksi.
- Peran pengguna dan pemetaan wilayah ditetapkan sebelum pengembangan minggu ke-4.
