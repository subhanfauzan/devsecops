# LAPORAN PRAKTIKUM DEVSECOPS - BAB 8

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 8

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

### BAB 8

### DAST, AUDIT LOGGING, VERIFIKASI RILIS, DAN GO-LIVE

**8.1. Latar Belakang** Tahap rilis tidak berakhir ketika aplikasi berhasil di-build dan dijalankan. Keamanan perlu diverifikasi pada aplikasi yang sudah aktif karena sebagian kelemahan hanya terlihat ketika komponen, autentikasi, jaringan, dan konfigurasi reverse proxy bekerja bersama. *Dynamic Application Security Testing* (DAST) menguji aplikasi dari sisi luar melalui HTTP dan HTTPS serta melengkapi SAST, SCA, dan pemindaian image yang telah dilakukan sebelumnya.

Pengujian pada bab ini memeriksa jalur autentikasi, otorisasi berbasis peran, filter data, header keamanan, serta input API pada aplikasi Axon di lingkungan staging. Selain itu, peristiwa penting dicatat pada audit log sehingga akses terhadap data sensitif dapat ditelusuri. Keputusan go-live hanya dapat diberikan setelah seluruh gerbang rilis terpenuhi dan tidak ada temuan kategori Critical atau High yang terbuka.

**8.2. Tujuan** 1. Menjalankan rancangan DAST yang aman dan terkontrol terhadap lingkungan staging. 2. Memverifikasi autentikasi, RBAC, dan pembatasan data per wilayah pada aplikasi Axon. 3. Memeriksa keamanan konfigurasi HTTP dan HTTPS, header, serta input API. 4. Merancang audit log untuk peristiwa keamanan tanpa membocorkan rahasia atau data finansial. 5. Menyusun checklist release gate, rencana rollback, dan kriteria go-live.

**8.3. Dasar Teori** DAST adalah pengujian keamanan terhadap aplikasi yang sedang berjalan. Pemindai mengirim request dan menganalisis respons untuk menemukan masalah seperti *security misconfiguration*, header yang hilang, endpoint yang tidak terlindungi, injeksi, atau informasi sensitif pada respons. DAST tidak mengetahui struktur internal kode sehingga efektif untuk memvalidasi konfigurasi runtime, tetapi hasilnya harus ditinjau untuk membedakan kerentanan nyata dengan *false positive*.

OWASP ZAP adalah alat pengujian keamanan aplikasi web yang mendukung crawling, passive scan, active scan, dan pelaporan. Pada aplikasi yang memiliki login, pemindaian sebaiknya memakai akun uji dengan hak akses minimum dan dilakukan hanya pada staging. *Audit log* adalah catatan peristiwa yang mendukung investigasi, akuntabilitas, dan kepatuhan. Untuk Axon, peristiwa minimal yang dicatat adalah login gagal, request tanpa otorisasi, kegagalan autentikasi, dan akses ke data finansial. Log harus terstruktur, memuat waktu serta identitas terverifikasi, dan tidak menyimpan password, JWT lengkap, cookie, atau nilai batas kredit secara mentah.

**8.4. Cakupan dan Aturan Pengujian** Pengujian hanya dilakukan terhadap URL staging yang telah disetujui. Data yang dipakai adalah data sintetis atau data yang telah dianonimkan, akun uji mencakup peran Executive, Sales Manager, Sales Staff, dan Administrator, dan pemindaian dilakukan di luar jam uji yang dapat mengganggu pengguna staging. Bukti yang disimpan berupa laporan hasil scan, versi artefak, dan waktu eksekusi.

| Elemen | Ketentuan |
|---|---|
| Target | Hanya host staging yang telah disetujui |
| Data | Data sintetis atau data yang telah dianonimkan |
| Akun | Akun uji Executive, Sales Manager, Sales Staff, Administrator |
| Bukti | Laporan scan, versi artefak, dan waktu eksekusi |
| Larangan | Tidak mengirim password, JWT, atau data finansial nyata ke laporan |

![image](images/image2.png)

**8.5. Pelaksanaan Pemindaian OWASP ZAP** Baseline scan melakukan spider dan passive scan tanpa serangan aktif. Tahap ini dipakai sebagai pemeriksaan awal terhadap header, cookie, dan konfigurasi respons.

```bash
docker run --rm -t \
  -v "${PWD}/zap-reports:/zap/wrk:rw" \
  zaproxy/zap-stable zap-baseline.py \
  -t https://staging.axon.local \
  -r zap-baseline.html \
  -J zap-baseline.json
```

![image](images/image3.png)

Pemindaian API memakai definisi OpenAPI yang tidak memuat rahasia sehingga cakupan endpoint lebih konsisten dibanding crawling halaman saja. Pemindaian ini memastikan endpoint yang seharusnya hanya membaca data menolak metode `POST`, `PUT`, `PATCH`, dan `DELETE`.

```bash
docker run --rm -t \
  -v "${PWD}/zap-reports:/zap/wrk:rw" \
  zaproxy/zap-stable zap-api-scan.py \
  -t https://staging.axon.local/openapi.json \
  -f openapi \
  -r zap-api.html \
  -J zap-api.json
```

![image](images/image4.png)

Active scan dapat mengirim payload yang agresif sehingga hanya dijalankan setelah baseline dan API scan, pada lingkungan staging, dan pada endpoint yang telah disetujui. Sebelum scan penuh dilakukan backup database staging dan konfigurasi *alert filter* untuk temuan yang tidak relevan.

```bash
docker run --rm -t \
  -v "${PWD}/zap-reports:/zap/wrk:rw" \
  zaproxy/zap-stable zap-full-scan.py \
  -t https://staging.axon.local \
  -r zap-full.html \
  -J zap-full.json
```

![image](images/image5.png)

Hasil pemindaian ditinjau untuk memisahkan temuan yang perlu perbaikan dari temuan yang sudah tertangani oleh konfigurasi staging. Temuan berkategori Critical atau High wajib diperbaiki sebelum artefak dipromosikan ke produksi.

![image](images/image6.png)

**8.6. Pengujian Autentikasi dan Otorisasi** DAST otomatis tidak cukup untuk membuktikan aturan RBAC. Pengujian berikut dilakukan dengan akun uji dan bukti request atau response yang telah disanitasi.

| Skenario | Langkah | Hasil yang Diharapkan |
|---|---|---|
| Akses tanpa token | Panggil endpoint dashboard tanpa kredensial | `401 Unauthorized` dan peristiwa tercatat pada audit log |
| Token tidak valid | Gunakan token uji rusak atau kedaluwarsa | `401` tanpa detail internal pada respons |
| Staff mengakses pelanggan lain | Ubah ID pelanggan milik sales rep lain | `403` atau respons kosong tanpa kebocoran data |
| Staff melihat `creditLimit` | Panggil endpoint pelanggan sebagai Sales Staff | Kolom `creditLimit` tidak ada pada respons |
| Manager lintas wilayah | Akses data di luar wilayah manager | Ditolak atau tidak mengembalikan data |
| Administrator | Akses endpoint data penjualan | Ditolak karena hanya mengelola metadata pengguna |
| Input filter | Kirim tanggal, wilayah, product line tidak valid | `400 Bad Request` dengan validasi query parameter |

![image](images/image7.png)

**8.7. Audit Logging Terstruktur** Setiap event dicatat dalam JSON satu baris agar mudah dikirim ke sistem pengelolaan log terpusat. Field `actorId` menggunakan identifier internal, bukan password atau token. Contoh event berikut mencatat penolakan otorisasi tanpa memuat isi data pelanggan.

```json
{
  "timestamp": "2026-12-01T09:15:30.123Z",
  "level": "warn",
  "event": "authorization_denied",
  "requestId": "a91d80b5-9b6e-4ff4-b216-d7f4dff2cfb0",
  "actorId": "user-1042",
  "role": "sales_staff",
  "resource": "/api/customers/103",
  "action": "read",
  "outcome": "denied",
  "statusCode": 403,
  "sourceIp": "192.0.2.20"
}
```

| Event | Level | Data aman yang dicatat | Data yang tidak boleh dicatat |
|---|---|---|---|
| `login_failed` | warn | waktu, request ID, identifier akun disamarkan, IP, alasan umum | password, JWT, cookie |
| `authentication_failed` | warn | waktu, endpoint, status code, alasan umum | token lengkap, header Authorization |
| `authorization_denied` | warn | user ID, role, resource, aksi, status | isi data pelanggan, `creditLimit` |
| `financial_data_accessed` | info | user ID, role, customer ID, tujuan akses, status | nominal pembayaran, batas kredit mentah |
| `rate_limit_exceeded` | warn | user ID atau IP, endpoint, status | request body penuh |

![image](images/image8.png)

Pencatatan audit diimplementasikan melalui middleware yang memeriksa peran pengguna sebelum request diproses. Akses ke sistem log dibatasi bagi operator berwenang, dengan retensi, backup, sinkronisasi waktu, dan proteksi integritas log.

```javascript
function audit(event, fields = {}) {
  logger.info({
    timestamp: new Date().toISOString(),
    event,
    requestId: fields.requestId,
    actorId: fields.actorId,
    role: fields.role,
    resource: fields.resource,
    action: fields.action,
    outcome: fields.outcome,
    statusCode: fields.statusCode
  });
}

function requireRole(...roles) {
  return (req, res, next) => {
    if (!req.user) {
      audit('authentication_failed', {
        requestId: req.id, resource: req.path,
        action: req.method, outcome: 'denied', statusCode: 401
      });
      return res.status(401).json({ error: 'Unauthorized' });
    }
    if (!roles.includes(req.user.role)) {
      audit('authorization_denied', {
        requestId: req.id, actorId: req.user.id, role: req.user.role,
        resource: req.path, action: req.method,
        outcome: 'denied', statusCode: 403
      });
      return res.status(403).json({ error: 'Forbidden' });
    }
    next();
  };
}
```

**8.8. Release Gate dan Keputusan Go-Live** Keputusan rilis menggunakan tiga kategori. GO diberikan apabila seluruh gate lulus, tidak ada temuan Critical dan High terbuka, artefak telah ditandai versinya, dan rencana rollback tersedia. GO dengan risiko terdokumentasi hanya untuk temuan Medium dan Low yang telah dinilai serta memiliki mitigasi, pemilik risiko, dan tenggat perbaikan tertulis. NO-GO diberikan apabila terdapat temuan Critical atau High, kegagalan RBAC, rahasia terekspos, atau bukti verifikasi tidak lengkap.

| Gate | Bukti Verifikasi | Kriteria Lulus | Keputusan bila Gagal |
|---|---|---|---|
| Secrets scan | Laporan pre-commit dan CI | Tidak ada kredensial pada kode dan riwayat | Blokir rilis dan rotasi rahasia |
| SAST | Laporan Semgrep atau SonarQube | Tidak ada Critical dan High terbuka | Perbaiki atau dokumentasikan mitigasi |
| SCA | `npm audit` atau Dependabot | Tidak ada CVE Critical dan High tanpa mitigasi | Upgrade atau ganti dependency |
| Container scan | Trivy atau Dockle | Tidak ada Critical dan High pada image | Patch base image atau dependency |
| Konfigurasi staging | Checklist Bab 7 | TLS, non-root, port minimal, secret handling valid | Perbaiki lalu uji ulang |
| DAST | Laporan ZAP yang ditinjau | Tidak ada Critical dan High tervalidasi | Perbaiki, deploy ulang, scan ulang |
| RBAC dan data filter | Bukti skenario bagian 8.6 | Setiap peran hanya menerima data berwenang | Perbaiki middleware atau kueri |

![image](images/image9.png)

**8.9. Rencana Deployment dan Rollback** Sebelum deployment dibuat tag image yang tidak berubah, misalnya `axon-api:1.0.0`, backup database sesuai prosedur, dan konfigurasi deployment yang terversi. Tag mutable seperti `latest` tidak digunakan untuk artefak produksi. Rollback dipicu apabila health check gagal, error rate meningkat, audit menemukan akses tidak sah, atau ditemukan temuan rilis kritis. Langkah rollback adalah menghentikan promosi trafik, mengembalikan image dan konfigurasi ke versi rilis terakhir yang disetujui, memverifikasi health check serta log, lalu membuka insiden untuk analisis akar masalah.

**8.10. Ringkasan Hasil Verifikasi** Tabel berikut menjadi format pencatatan hasil berdasarkan bukti pengujian yang telah dilakukan.

| Aktivitas | Artefak Bukti | Catatan |
|---|---|---|
| ZAP baseline scan | `zap-baseline.html/json` | Dijalankan pada URL staging |
| ZAP API scan | `zap-api.html/json` | Memakai OpenAPI dan akun uji |
| Active scan terkontrol | `zap-full.html/json` | Dijalankan setelah cakupan dan backup disetujui |
| Uji RBAC | Bukti request dan response tersanitasi | Empat peran Axon diuji |
| Verifikasi audit log | Query atau event log tersanitasi | Tanpa token atau data finansial mentah |

![image](images/image10.png)

**8.11. Kesimpulan** DAST memverifikasi keamanan aplikasi Axon pada kondisi runtime dan melengkapi pemeriksaan pada source code, dependency, serta image container. Pemindaian dibatasi pada lingkungan staging, menggunakan data dan akun uji, serta ditinjau untuk menghindari *false positive*. Pengujian RBAC memastikan data pelanggan dan finansial hanya tersedia bagi peran yang berwenang. Audit log terstruktur memberikan jejak peristiwa keamanan tanpa menyimpan rahasia. Rilis produksi hanya dapat dilakukan apabila seluruh release gate terpenuhi, tidak terdapat temuan Critical dan High, dan rollback telah disiapkan.
