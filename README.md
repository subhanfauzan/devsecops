# Praktikum & Proyek DevSecOps — Subhan Fauzan (3126640039)

Repositori dokumentasi laporan praktikum dan proyek mata kuliah **Workshop DevOps / DevSecOps** pada Program Studi **D4 Teknik Informatika — Politeknik Elektronika Negeri Surabaya (PENS)**.

## Identitas Mahasiswa

| Butir | Keterangan |
| --- | --- |
| Nama | Subhan Fauzan |
| NRP | 3126640039 |
| Kelas | LJ – IT B |
| Dosen Pengampu | Dr. Ferry Astika Saputra, ST, M.Sc |

---

## Daftar Laporan Praktikum (Bab 1–9)

| Bab | Topik | Laporan Markdown | Dokumen PDF |
| --- | --- | --- | --- |
| 1 | Fondasi Teoretis dan Pendahuluan DevSecOps | [BAB 1 (.md)](bab1/3126640039_SUBHAN%20FAUZAN%20_%20BAB%201.md) | [BAB 1 (.pdf)](bab1/3126640039_SUBHAN%20FAUZAN%20_%20BAB%201.pdf) |
| 2 | Instalasi dan Pengenalan Docker | [BAB 2 (.md)](bab2/3126640039_SUBHAN%20FAUZAN%20_%20BAB%202.md) | [BAB 2 (.pdf)](bab2/3126640039_SUBHAN%20FAUZAN%20_%20BAB%202.pdf) |
| 3 | Jaringan, Volume, Bind Mount, `tmpfs`, dan Dockerfile | [BAB 3 (.md)](bab3/3126640039_SUBHAN%20FAUZAN%20_%20BAB%203.md) | [BAB 3 (.pdf)](bab3/3126640039_SUBHAN%20FAUZAN%20_%20BAB%203.pdf) |
| 4 | Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS | [BAB 4 (.md)](bab4/3126640039_SUBHAN%20FAUZAN%20_%20BAB%204.md) | [BAB 4 (.pdf)](bab4/3126640039_SUBHAN%20FAUZAN%20_%20BAB%204.pdf) |
| 5 | Database Service & Persistent Storage di Docker | [BAB 5 (.md)](bab5/3126640039_SUBHAN%20FAUZAN%20_%20BAB%205.md) | [BAB 5 (.pdf)](bab5/3126640039_SUBHAN%20FAUZAN%20_%20BAB%205.pdf) |
| 6 / PMB | Centralized Logging & Observability (PMB) | [BAB 6 / PMB (.md)](bab6/3126640039_SUBHAN%20FAUZAN%20_%20BAB%206.md) | [BAB 6 / PMB (.pdf)](bab6/3126640039_SUBHAN%20FAUZAN%20_%20BAB%206.pdf) |
| 7 | Hardening Infrastruktur dan Deployment Staging | [BAB 7 (.md)](bab7/3126640039_SUBHAN%20FAUZAN%20_%20BAB%207.md) | [BAB 7 (.pdf)](bab7/3126640039_SUBHAN%20FAUZAN%20_%20BAB%207.pdf) |
| 8 | DAST (OWASP ZAP), Audit Logging, Verifikasi Rilis, dan Go-Live | [BAB 8 (.md)](bab8/3126640039_SUBHAN%20FAUZAN%20_%20BAB%208.md) | [BAB 8 (.pdf)](bab8/3126640039_SUBHAN%20FAUZAN%20_%20BAB%208.pdf) |
| 9 | Identity and Access Management (IAM): Keycloak, OIDC, PKCE `S256`, dan RBAC | [BAB 9 (.md)](bab9/3126640039_SUBHAN%20FAUZAN%20_%20BAB%209.md) | [BAB 9 (.pdf)](bab9/3126640039_SUBHAN%20FAUZAN%20_%20BAB%209.pdf) |

---

## Proyek Terkait: Axon Sales Dashboard

Studi kasus yang digunakan pada rangkaian praktikum adalah **Axon** — aplikasi _Business Intelligence Dashboard_ berbasis skema basis data `classicmodels` (MySQL 8.0) dengan kontrol keamanan _shift-left_ hingga _shift-right_.

- **Spesifikasi Lengkap:** [Product Requirements Document (PRD)](docs/PRD.md)
- **Teknologi & Kontrol Keamanan:** Docker Compose, Nginx Reverse Proxy + TLS, Container Non-Root, OWASP ZAP (DAST), Structured Audit Logging, dan Keycloak (OIDC + PKCE `S256` + RBAC).

---

## Struktur Repositori

```text
.
├── .github/workflows/   # Otomasi pengecekan tautan & kebersihan repositori
├── bab1/                # Laporan Bab 1 (.md, .pdf, images/)
├── bab2/                # Laporan Bab 2 (.md, .pdf)
├── bab3/                # Laporan Bab 3 (.md, .pdf)
├── bab4/                # Laporan Bab 4 (.md, .pdf, images/)
├── bab5/                # Laporan Bab 5 (.md, .pdf, images/)
├── bab6/                # Laporan Bab 6 / PMB (.md, .pdf, images/)
├── bab7/                # Laporan Bab 7 (.md, .pdf, images/)
├── bab8/                # Laporan Bab 8 (.md, .pdf, images/)
├── bab9/                # Laporan Bab 9 (.md, .docx, .pdf, images/)
├── cover/               # Template halaman sampul laporan PENS
├── docs/
│   └── PRD.md           # PRD Proyek Axon Sales Dashboard
├── LICENSE              # Lisensi MIT
└── README.md            # Dokumentasi utama repositori
```

> **Catatan Aset:** Setiap folder `bab*/` menyimpan aset gambar relatif di dalam `images/`. Jangan memindahkan file `.md` keluar dari foldernya tanpa menyesuaikan tautan gambar agar pratinjau di GitHub tetap utuh.
