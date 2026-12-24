# Order Processing Engine

| Identitas | |
|---|---|
| Nama | Obi Pranata |
| NIM | [42430003] |
| Universitas | Undiknas |
| Mata Kuliah | DevOps, Pertemuan 14 (Praktikum Individu) |
| GitHub | [obipranata2006](https://github.com/obipranata2006) |

Praktikum DevOps Pertemuan 14: integrasi pipeline CI, DevSecOps, Docker Compose, dan monitoring pada aplikasi pemrosesan pesanan (Express, PostgreSQL, Redis/BullMQ).

## Struktur Proyek

| Folder | Isi |
|---|---|
| `backend/` | API Express, worker, dan unit/integration test |
| `frontend/` | Dashboard SPA (Vite) |
| `deployments/` | `docker-compose.yml` |
| `monitoring/` | Konfigurasi Prometheus, Alertmanager, Grafana |
| `.github/workflows/` | CI Gate dan DevSecOps Gate |
| `docs/evidence/` | Bukti pengujian |

## Menjalankan

```bash
docker compose -f deployments/docker-compose.yml up -d --build
curl -i http://localhost:3000/healthz/ready
```

| Layanan | Alamat |
|---|---|
| API | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (lokal: `admin`/`admin`) | http://localhost:3001 |

## Pipeline

- **CI Gate**: menjalankan `npm run test:coverage` pada PR dan push ke `main`.
- **DevSecOps Gate**: pemindaian rahasia dengan Gitleaks dan `npm audit` pada PR (hasil audit belum memblokir merge).
- **Rilis**: tag `v1.0.0` (awal) dan `v1.1.0`.

## Bukti Pengujian

### 1. Pipeline Hijau

![Pipeline hijau](docs/evidence/01-pipeline-green.png)

Pull Request #1, *ci(workflows): add CI and DevSecOps gates for flash sale PR*, menggabungkan cabang `feat/flash-sale-readiness` ke `main`. Kedua pemeriksaan lulus dan tidak ada konflik:

- `CI Gate / backend-ci` selesai dalam 13 detik. Job ini memasang dependensi lalu menjalankan test beserta coverage.
- `DevSecOps Gate / secrets-and-deps` selesai dalam 10 detik. Job ini memindai kebocoran rahasia dan mengaudit dependensi.

Pemeriksaan otomatis ini membantu mencegah kode bermasalah masuk ke `main`.

### 2. Target Prometheus UP

![Prometheus targets](docs/evidence/02-prometheus-up.png)

Halaman *Target health* menunjukkan dua target aktif (1/1 up):

- `order-api` di `http://order-api:3000/metrics`, yaitu metrik aplikasi.
- `prometheus` di `http://localhost:9090/metrics`, yaitu metrik Prometheus sendiri.

Status UP berarti Prometheus berhasil mengambil metrik dari target, dengan interval 5 detik.

### 3. Grafik Lonjakan di Grafana

![Grafana spike](docs/evidence/03-grafana-spike.png)

Grafana Explore dengan sumber data Prometheus menampilkan metrik `order-api`. Nilai dasarnya sekitar 0,005, lalu naik ke sekitar 0,033 (sekitar pukul 09.44) dan memuncak di sekitar 0,08 (sekitar pukul 09.46), kemudian kembali ke nilai dasar. Lonjakan ini menunjukkan perubahan beban pada API dapat terpantau.

### 4. Alert FIRING

![Alert firing](docs/evidence/04-alert-firing.png)

Halaman *Alerts* Prometheus menunjukkan alert `OrderApiDown` pada grup `order-engine-alerts` berstatus FIRING. Aturannya `up{job="order-api"} == 0` selama 10 detik dengan tingkat `critical`, artinya Prometheus tidak dapat menjangkau `order-api`. Langkah pemeriksaan awal:

```bash
docker compose -f deployments/docker-compose.yml ps
docker compose -f deployments/docker-compose.yml logs order-api
```

## Belum Tersedia

- Workflow CD (`cd.yml`), Terraform, dan Ansible
- `RUNBOOK.md` beserta data MTTD/MTTR
- Service worker dan frontend di Docker Compose
- Target `cadvisor` dan `node-exporter`
- Notifikasi alert ke Discord/Telegram
