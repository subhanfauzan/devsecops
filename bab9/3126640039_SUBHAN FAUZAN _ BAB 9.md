# LAPORAN PRAKTIKUM DEVSECOPS - BAB 9

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 9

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

### BAB 9

### IDENTITY AND ACCESS MANAGEMENT (IAM) DENGAN KEYCLOAK, OIDC, PKCE S256, DAN RBAC

**9.1. Latar Belakang** Pengelolaan identitas dan hak akses (*Identity and Access Management* / IAM) merupakan lapisan pertahanan fundamental pada arsitektur aplikasi modern. Praktik penyimpanan password lokal pada masing-masing aplikasi maupun ketergantungan pada protokol warisan yang rentan seperti *Resource Owner Password Credentials* (ROPC / Direct Access Grants) dan *Implicit Flow* membuka celah pencurian kredensial serta menyulitkan pencabutan sesi secara terpusat.

Praktikum Bab 9 menerapkan arsitektur federasi identitas terpusat menggunakan **Keycloak 26.7.2** yang didukung basis data **PostgreSQL 17.11** pada jaringan Docker Compose terisolasi (`iam-net`). Protokol standar **OpenID Connect (OIDC) Authorization Code Flow** diperkuat dengan ekstensi kriptografis **Proof Key for Code Exchange (PKCE S256)** sesuai rekomendasi OAuth 2.1. Aplikasi *Relying Party* berbasis **Flask** (berjalan sebagai kontainer hardened non-root UID 10001 dengan *read-only rootfs* dan `cap_drop: ALL`) menegakkan **Role-Based Access Control (RBAC)** secara deterministik pada rute `/viewer` dan `/admin`, serta mendukung siklus **Single Sign-On (SSO)** dan **RP-Initiated Single Logout (SLO)**.

**9.2. Tujuan** 1. Memahami perbedaan konseptual dan arsitektural antara autentikasi (*AuthN*), otorisasi (*AuthZ*), OAuth 2.0, dan OpenID Connect (OIDC). 2. Mengoperasikan arsitektur IAM terisolasi berbasis Keycloak 26.7.2 dan PostgreSQL 17.11 menggunakan Docker Compose dengan deklarasi *Realm-as-Code*. 3. Mengintegrasikan aplikasi *Relying Party* Flask dengan Keycloak melalui *Authorization Code Flow* yang diamankan ekstensi kriptografis PKCE S256. 4. Mengimplementasikan dan memvalidasi penegakan *Role-Based Access Control* (RBAC) pada endpoint terproteksi melalui *negative testing* dan pengujian *end-to-end*. 5. Mengonfigurasi dan menguji siklus *Single Sign-On* (SSO) dan *Single Logout* (SLO) yang menghancurkan sesi lokal dan sesi terpusat IdP.

**9.3. Dasar Teori** Dalam tata kelola akses modern, **Autentikasi (AuthN)** membuktikan identitas entitas ("Siapakah Anda?"), sedangkan **Otorisasi (AuthZ)** menentukan hak akses entitas yang sudah terautentikasi ("Apa yang boleh Anda lakukan?"). **OAuth 2.0** (RFC 6749) adalah framework delegasi otorisasi berbasis *Access Token*, sedangkan **OpenID Connect (OIDC)** menambahkan lapisan identitas di atas OAuth 2.0 melalui **ID Token** (JWT bertanda tangan digital IdP), endpoint *discovery* (`/.well-known/openid-configuration`), dan `/userinfo`.

Pada *Authorization Code Flow* dengan **PKCE S256** (RFC 7636), kredensial pengguna hanya dimasukkan di portal login resmi Keycloak. Klien membuat `code_verifier` acak, menghitung `code_challenge = Base64URL(SHA-256(code_verifier))`, dan mengirimkannya pada permintaan otorisasi awal. Saat menukarkan `code` di Token Endpoint, klien wajib menyertakan `code_verifier` asli untuk mencegah *authorization code interception*. Token JWT (RFC 7519) yang diterbitkan divalidasi secara ketat pada tanda tangan `RS256` (melalui JWKS), `iss`, `aud`, `exp`/`nbf`, serta daftar peran pada `realm_access.roles`.

![image](images/image2.png)

**9.4. Arsitektur Laboratorium dan Realm-as-Code** Laboratorium Bab 9 mengorkestrasi tiga layanan pada bridge network terisolasi `iam-net`. Basis data PostgreSQL 17.11 tidak mempublikasikan port `5432` ke interface host, sedangkan Keycloak 26.7.2 memuat konfigurasi realm `devsecops-lab` secara deklaratif (*Realm-as-Code*) dari `./realm/devsecops-lab-realm.json:ro`.

| Komponen | Image / Versi | Konfigurasi Keamanan Utama | Port Host |
|---|---|---|---|
| `db` | `postgres:17.11-alpine3.24` | `no-new-privileges: true`, `cap_drop: ALL` + minimal `cap_add`, healthcheck `pg_isready`, `mem_limit: 512m` | Internal `iam-net` |
| `keycloak` | `quay.io/keycloak/keycloak:26.7.2` | `start-dev --import-realm`, `KC_HOSTNAME=http://keycloak.localhost:8080`, `bruteForceProtected: true`, PKCE `S256` | `127.0.0.1:8080`, `127.0.0.1:9000` |
| `app` | `devsecops-bab09-flask:1.0` | Non-root UID/GID `10001`, `read_only: true`, `tmpfs /tmp:32m,noexec,nosuid`, `cap_drop: ALL`, cookie `HttpOnly` + `SameSite=Lax` | `127.0.0.1:5000` |

![image](images/image3.png)

**9.5. Orkestrasi Container dan Validasi Statis** Sebelum menjalankan container, script `scripts/generate-env.sh` membuat berkas `.env` berisi secret berentropi tinggi (`openssl rand -hex`) dengan izin `600`, dan `scripts/validate-lab.sh` memvalidasi sintaks JSON realm, keberadaan role `viewer` dan `admin`, penegakan PKCE `S256`, serta penonaktifan `directAccessGrantsEnabled` dan `implicitFlowEnabled`.

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.7.2
    command: ["start-dev", "--import-realm"]
    environment:
      KC_DB: postgres
      KC_HOSTNAME: http://keycloak.localhost:8080
      KC_HEALTH_ENABLED: "true"
    volumes:
      - ./realm/devsecops-lab-realm.json:/opt/keycloak/data/import/devsecops-lab-realm.json:ro
```

Setelah validasi statis lulus, seluruh stack dijalankan dengan `docker compose up -d --build` dan seluruh container tercatat aktif serta sehat.

![image](images/image4.png)

**9.6. Kesiapan Service dan Metadata OpenID Discovery** Kesiapan server IAM diverifikasi melalui endpoint manajemen `http://localhost:9000/health/ready` yang mengembalikan status `UP` pada seluruh subsistem (`Graceful Shutdown`, `Keycloak database connections async health check`, dan `Keycloak Initialized`). Endpoint `/.well-known/openid-configuration` juga mengonfirmasi issuer resmi `http://keycloak.localhost:8080/realms/devsecops-lab` dan dukungan `code_challenge_methods_supported` berstandar `S256`.

![image](images/image5.png)

**9.7. Pengujian Keamanan Negatif OIDC** Pengujian perimeter keamanan identitas dijalankan menggunakan `scripts/negative-tests.sh` untuk memverifikasi ketahanan terhadap empat skenario serangan umum:

```bash
bash scripts/negative-tests.sh
```

| Skenario Pengujian Negatif | Target & Parameter | Hasil yang Diharapkan |
|---|---|---|
| Akses anonim | `/viewer` dan `/admin` tanpa sesi | `HTTP 302` dialihkan ke halaman login |
| Redirect URI ilegal | `redirect_uri=http://attacker.invalid/callback` | `HTTP 400 Bad Request` |
| Tanpa parameter PKCE | Otorisasi tanpa `code_challenge` | Ditolak (`error=invalid_request`) |
| Direct Access Grants | `grant_type=password` (ROPC) | `HTTP 400` (`unauthorized_client`) |

![image](images/image6.png)

**9.8. Pengujian End-to-End PKCE, RBAC, dan Single Logout (SLO)** Aplikasi Flask *Relying Party* (`app/app.py`) menerapkan decorator `@require_role` untuk membatasi hak akses berdasarkan klaim `realm_access.roles` dan endpoint `/logout-sso` untuk menjalankan *RP-Initiated Single Logout*.

```python
def require_role(required_role):
    def decorator(view):
        @wraps(view)
        def wrapped(*args, **kwargs):
            user = current_user()
            if not user:
                return redirect(url_for("login"))
            if required_role not in user.get("roles", []):
                return jsonify(error="forbidden", required_role=required_role), 403
            return view(*args, **kwargs)
        return wrapped
    return decorator
```

Pengujian otomatis melalui `python scripts/test-e2e-auth.py` membuktikan bahwa `mahasiswa1` (role `viewer`) berhasil mengakses `/viewer` (`HTTP 200`) namun ditolak di `/admin` (`HTTP 403`), sedangkan `adminlab` (role `viewer` + `admin`) berhasil mengakses keduanya (`HTTP 200`). Setelah `/logout-sso`, sesi lokal dan sesi IdP berakhir sehingga akses ulang ke `/viewer` dikembalikan ke halaman login (`HTTP 302`). Seluruh bukti dan checksum SHA-256 dikumpulkan oleh `scripts/collect-evidence.sh`.

![image](images/image7.png)

**9.9. Evaluasi dan Checklist Verifikasi Bab 9** Seluruh kontrol keamanan Bab 9 diverifikasi dan lulus 100%:

| No | Komponen Pengujian | Metode Verifikasi | Hasil Aktual | Status |
|---|---|---|---|---|
| 1 | Validasi Realm-as-Code | `bash scripts/validate-lab.sh` | JSON valid, PKCE `S256` aktif, ROPC nonaktif | **PASS** |
| 2 | Kesiapan Service IdP | `GET http://localhost:9000/health/ready` | HTTP 200 `{"status":"UP"}` | **PASS** |
| 3 | Metadata Discovery OIDC | `GET /.well-known/openid-configuration` | Issuer & `S256` terkonfirmasi | **PASS** |
| 4 | Proteksi Akses Anonim | `negative-tests.sh` (`/viewer`, `/admin`) | HTTP 302 redirect ke login | **PASS** |
| 5 | Validasi Redirect URI | `negative-tests.sh` (`attacker.invalid`) | HTTP 400 Bad Request | **PASS** |
| 6 | Penolakan Tanpa PKCE | `negative-tests.sh` (tanpa `code_challenge`) | `error=invalid_request` | **PASS** |
| 7 | Penonaktifan Direct Grant | `negative-tests.sh` (`grant_type=password`) | HTTP 400 (`unauthorized_client`) | **PASS** |
| 8 | Penegakan RBAC Viewer | `test-e2e-auth.py` (`mahasiswa1`) | `/viewer`: 200; `/admin`: 403 | **PASS** |
| 9 | Penegakan RBAC Admin | `test-e2e-auth.py` (`adminlab`) | `/viewer`: 200; `/admin`: 200 | **PASS** |
| 10 | Single Logout (SLO) | `test-e2e-auth.py` (`/logout-sso`) | Sesi lokal & IdP berakhir (`302`) | **PASS** |
| 11 | Isolasi Network Database | `docker compose ps` | Port `5432` hanya internal `iam-net` | **PASS** |
| 12 | Integritas Bukti Audit | `bash scripts/collect-evidence.sh` | `reports/source-sha256.txt` terbentuk | **PASS** |

**9.10. Kesimpulan dan Rekomendasi** Arsitektur IAM terpusat berbasis Keycloak 26.7.2 dan PostgreSQL 17.11 berhasil diorkestrasi pada jaringan terisolasi `iam-net` dengan deklarasi *Realm-as-Code*. Integrasi OIDC *Authorization Code Flow* + PKCE `S256`, penegakan RBAC melalui `@require_role`, dan *RP-Initiated Single Logout* pada aplikasi Flask hardened lulus seluruh pengujian negatif dan *end-to-end* dengan status 100% PASS. Untuk lingkungan produksi, disarankan beralih dari mode `start-dev` ke mode produksi di balik *reverse proxy* HTTPS dengan `SESSION_COOKIE_SECURE=True` serta mengaktifkan MFA untuk akun administratif.
