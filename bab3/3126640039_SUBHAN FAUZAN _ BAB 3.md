# LAPORAN PRAKTIKUM DEVSECOPS - BAB 3

**Subhan Fauzan — 3126640039 — LJ IT B**

---

### Bab 3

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

### BAB 3

### JARINGAN, VOLUME, BIND MOUNT, TMPFS, DAN DOCKERFILE

**1. Menyiapkan Direktori Kerja**

```bash
mkdir -p app html
pwd
ls -la
```

**2. Membuat Docker Network Bridge Kustom**

```bash
docker network create \
  --driver bridge \
  --subnet 172.20.0.0/16 \
  lab-net

docker run -d --network lab-net --name server-a nginx:alpine
docker run -d --network lab-net --name server-b nginx:alpine
```

**3. Menghapus Network dan Container Uji**

```bash
docker rm -f server-a server-b
docker network rm lab-net
```

**4. Membuat dan Menggunakan Docker Volume**

```bash
docker volume create data-vol

docker run -d \
  --name writer \
  -v data-vol:/app/data \
  alpine sh -c 'while true; do date >> /app/data/log.txt; sleep 5; done'
```

**5. Memeriksa Isi Volume**

```bash
docker run --rm -v data-vol:/data alpine cat /data/log.txt
docker rm -f writer
```

**6. Backup dan Restore Volume**

```bash
docker run --rm \
  -v data-vol:/source:ro \
  -v "$PWD":/backup \
  alpine tar czf /backup/data-vol.tar.gz -C /source .

ls -lh data-vol.tar.gz

docker volume create data-vol-restore
docker run --rm \
  -v data-vol-restore:/target \
  -v "$PWD":/backup \
  alpine tar xzf /backup/data-vol.tar.gz -C /target
```

**7. Bind Mount Direktori Host**

```bash
echo "<h1>Docker Bind Mount</h1>" > html/index.html

docker run -d \
  --name bind-test \
  -v "$PWD/html:/usr/share/nginx/html:ro" \
  nginx:alpine

curl http://localhost:8081
echo "<h1>HTML Berhasil Diubah dari Host</h1>" > html/index.html
curl http://localhost:8081
docker rm -f bind-test
```

**8. Tmpfs Mount**

```bash
docker run -d \
  --name tmpfs-test \
  --tmpfs /app/temp:rw \
  alpine sleep 3600

docker exec tmpfs-test sh -c 'echo "Data sementara" > /app/temp/test.txt'
docker exec tmpfs-test cat /app/temp/test.txt
docker restart tmpfs-test
docker exec tmpfs-test ls -la /app/temp
docker rm -f tmpfs-test
```

**9. Membuat Dockerfile Aplikasi Python**

```bash
mkdir -p app
nano app/Dockerfile
```

```
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

```bash
nano app/requirements.txt
cat app/requirements.txt
```

```
psycopg2-binary==2.9.10
```
