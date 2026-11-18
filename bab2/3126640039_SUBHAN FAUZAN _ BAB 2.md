# LAPORAN PRAKTIKUM DEVSECOPS - BAB 2

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 2

Disusun untuk Memenuhi Matakuliah Workshop DevOps

Dr. Ferry Astika Saputra, ST, M.Sc

Oleh :

Nama : Subhan Fauzan

NRP : 3126640039

Kelas : LJ – IT B

Politeknik Elektronika Negeri Surabaya

Departemen Teknik Informatika dan Komputer

Program Studi Teknik Informatika

---

### BAB 2

### INSTALASI DAN PENGENALAN DOCKER

**1. Update dan Upgrade Paket Sistem**

```bash
sudo apt update
sudo apt upgrade -y
```

**2. Instalasi Prasyarat Docker**

```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

**3. Menambahkan GPG Key Repository Docker**

```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

**4. Menambahkan Repository Docker**

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

**5. Instalasi Docker Engine**

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**6. Menjalankan Docker Tanpa sudo**

```bash
sudo usermod -aG docker $USER
newgrp docker
sudo systemctl enable --now docker
sudo service docker start
```

**7. Menarik dan Menjalankan Image Nginx**

```bash
docker pull nginx:1.26
docker run -d --name web-public -p 8080:80 nginx:1.26
docker ps
```

**8. Menjalankan Container Ubuntu Interaktif**

```bash
docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
```

**9. Membuat Image Kustom dengan Dockerfile**

```bash
cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan</p>
EOF

cat > Dockerfile << 'EOF'
FROM nginx:1.26-alpine
LABEL ac.id="pens"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
```
