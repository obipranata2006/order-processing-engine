# OPERATIONAL RUNBOOK - ORDER PROCESSING ENGINE

## 1. Peta Arsitektur & Inventaris Port

| Layanan | Image | Port Internal | Port Eksternal |
|---|---|---|---|
| frontend | order-frontend:`<tag>` (nginx:alpine) | 80 | 8080 |
| api | order-api:`<tag>` | 3000 | 3000 |
| worker | order-api:`<tag>` | - | - |
| postgres | postgres:16-alpine | 5432 | internal |
| redis | redis:7-alpine | 6379 | internal |
| prometheus | prom/prometheus | 9090 | 9090 |
| alertmanager | prom/alertmanager | 9093 | 9093 |
| grafana | grafana/grafana | 3000 | 3001 |
| cadvisor | gcr.io/cadvisor/cadvisor:v0.49.1 | 8080 | internal |
| node-exporter | prom/node-exporter:v1.8.2 | 9100 | internal |

Alur alert: Prometheus → Alertmanager → Discord.

## 2. Prosedur Deployment Standar (SemVer)

1. Buka Pull Request ke `main`, pastikan CI Gate dan DevSecOps Gate hijau.
2. Squash and Merge, lalu `git tag -a vX.Y.Z -m "release"` dan `git push origin vX.Y.Z`.
3. Deploy: `IMAGE_TAG=X.Y.Z docker compose -f deployments/docker-compose.yml up -d --build`
4. Migrasi database berjalan saat `api` start. Pastikan `curl -i http://localhost:3000/healthz/ready` mengembalikan 200.

## 3. Disaster Recovery & Rollback (< 3 Menit)

1. Cek versi stabil: `cat .last_good_release` (1.0.0).
2. Jalankan:

```bash
IMAGE_TAG=1.0.0 docker compose -f deployments/docker-compose.yml up -d --no-deps --no-build api worker frontend
```

3. Verifikasi: `curl -i http://localhost:3000/healthz/ready` (harus 200) dan `docker compose -f deployments/docker-compose.yml ps`.
4. **Dilarang** memakai `down -v` karena menghapus volume database.

Jika image `1.0.0` belum ada:

```bash
git worktree add /tmp/v1 v1.0.0
docker build -f backend/Dockerfile -t order-api:1.0.0 /tmp/v1/backend
docker tag order-frontend:1.1.0 order-frontend:1.0.0   # kode frontend tidak berubah
```

## 4. Panduan Triage Alert

| Alert | Kondisi | Tindakan |
|---|---|---|
| ApiServiceDown | `api` tidak terjangkau 30 detik | `docker compose -f deployments/docker-compose.yml ps`, lalu `logs --tail=100 api`. Jalankan `start api`; jika terjadi setelah rilis, rollback. |
| HighCpuUtilization | CPU > 80% | Cek panel CPU dan RPS di Grafana, periksa `logs api`, hentikan sumber beban yang tidak wajar. |
| HighMemoryHeap | Heap > 850 MB | Cek tren heap (indikasi memory leak), lalu `restart api`. |

Semua perintah `ps`, `logs`, `start`, dan `restart` memakai `docker compose -f deployments/docker-compose.yml`.

## 5. Pencatatan Insiden & Post-Mortem (Blameless)

- **Tanggal pengujian:** 26 Desember 2026 (WITA)
- **MTTD:** sekitar 1-2 menit. Perkiraan dari terputusnya metrik di Grafana (sekitar 10.41) sampai pesan FIRING `ApiServiceDown` di Discord (10.42).
- **MTTR:** 2 detik, dari perintah rollback ke `1.0.0` sampai `/healthz/ready` kembali sukses.
- **Skenario gangguan:** `api` dihentikan secara sengaja untuk menguji alert.
- **Uji beban:** `autocannon` 100 koneksi selama 150 detik (GET `/api/v1/orders`) bersamaan dengan endpoint `cpu-stress`. Total 189 ribu request, latensi rata-rata 79 ms, p99 2023 ms.
- **Hasil uji beban:** CPU sekitar 100%, RPS sekitar 1.000, heap puncak sekitar 108 MB.
- **Akar penyebab lonjakan:** beban buatan dari kedua alat uji. Latensi p99 sekitar 2 detik sejalan dengan `cpu-stress` yang menahan event loop Node.js selama 2 detik.
- **Tindak lanjut:** uji beban pada `POST /api/v1/orders`, dan jangan buka endpoint diagnostik di produksi.
