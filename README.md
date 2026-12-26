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
| `backend/` | API Express, worker BullMQ, dan test |
| `frontend/` | Dashboard SPA (Vite, disajikan Nginx) |
| `deployments/` | `docker-compose.yml` |
| `monitoring/` | Prometheus, Alertmanager, Grafana |
| `.github/workflows/` | CI, DevSecOps, CD |
| `docs/evidence/` | Bukti pengujian |

Panduan operasional ada di [RUNBOOK.md](RUNBOOK.md).

## Menjalankan

Simpan URL webhook Discord di `monitoring/discord_webhook.txt` (tidak ikut Git), lalu:

```bash
docker compose -f deployments/docker-compose.yml up -d --build
curl -i http://localhost:3000/healthz/ready
```

| Layanan | Alamat |
|---|---|
| Frontend | http://localhost:8080 |
| API | http://localhost:3000 |
| Prometheus | http://localhost:9090 |
| Alertmanager | http://localhost:9093 |
| Grafana (lokal: `admin`/`admin`) | http://localhost:3001 |

## Pipeline

- **CI Gate:** test dan coverage pada PR dan push ke `main`.
- **DevSecOps Gate:** Gitleaks dan `npm audit` pada PR (hasil audit belum memblokir merge).
- **CD:** pada tag `v*.*.*` atau manual, menjalankan stack di runner GitHub, healthcheck, dan migrasi.

## Bukti Pengujian

### 1. Pipeline Hijau
![Pipeline hijau](docs/evidence/01-pipeline-green.png)

Pull Request #1 dari `feat/flash-sale-readiness` ke `main` lulus CI Gate (13 detik) dan DevSecOps Gate (10 detik) tanpa konflik.

### 2. Target Prometheus UP
![Prometheus targets](docs/evidence/02-prometheus-up.png)

Prometheus mengambil metrik setiap 5 detik dari `order-api`, `cadvisor` (metrik container), `node-exporter` (metrik host), dan `prometheus`.

### 3. Lonjakan Beban di Grafana
![Grafana spike](docs/evidence/03-grafana-spike.png)

Dashboard **Order Engine** saat uji beban sekitar pukul 10.49: CPU naik dari mendekati 0 ke sekitar 100%, RPS ke sekitar 1.000, dan Memory Heap dari sekitar 20 MB ke puncak sekitar 108 MB. Celah grafik pukul 10.41-10.43 adalah saat `api` dimatikan untuk uji alert.

### 4. Alert FIRING di Discord
![Alert firing](docs/evidence/04-alert-firing.png)

Alertmanager mengirim `[FIRING:1] ApiServiceDown` (severity `critical`) ke server Discord pribadi pukul 10.42.

## Hasil Rollback

Rollback `api`, `worker`, dan `frontend` ke `1.0.0` selesai dalam **2 detik** (batas 3 menit), tanpa menghapus volume PostgreSQL.

## Keterbatasan

- Terraform dan Ansible belum disertakan.
- CD belum melakukan deploy melalui SSH ke server.
- Uji beban memakai GET, belum `POST /api/v1/orders`.
