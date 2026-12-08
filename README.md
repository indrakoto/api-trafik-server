# Server Trafik — CPU / RAM / Storage (Linux Debian/Ubuntu)

Server HTTP kecil (Rust + axum) yang mengukur **pemakaian CPU, RAM, swap, storage, dan proses** host tempat ia berjalan. Dirancang untuk server **Linux Debian/Ubuntu** (systemd), tetapi berjalan di OS apa pun yang didukung `sysinfo` untuk keperluan uji lokal.

Konsumsi: satu proses, tanpa runtime tambahan; data diambil langsung dari `/proc` dan `statvfs` (tanpa dependency eksternal/agent).

## Menjalankan

```bash
cargo build --release
./target/release/api-trafik-server          # 0.0.0.0:8080
PORT=9090 HOST=127.0.0.1 ./target/release/api-trafik-server
RUST_LOG=info ./target/release/api-trafik-server
```

### systemd (Debian/Ubuntu)

`/etc/systemd/system/trafik.service`:

```ini
[Unit]
Description=Server Trafik (CPU/RAM/Storage)
After=network.target

[Service]
Type=simple
ExecStart=/opt/trafik/api-trafik-server
Environment=HOST=0.0.0.0
Environment=PORT=8080
Restart=on-failure
DynamicUser=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload && sudo systemctl enable --now trafik
curl -s localhost:8080/api/v1/snapshot | jq
```

## Dashboard

`http://<host>:8080/` — HTML satu halaman (dilayani server, tanpa aset eksternal): CPU total + per inti, RAM, swap, storage per mount, proses teratas, info host & load average. Auto-refresh 2 detik, bisa dijeda.

## API

Base `/api/v1`. Semua respons JSON, CORS `*` (bisa dibaca dari dashboard web/mobile).

| Metode | Path | Keterangan |
|---|---|---|
| GET | `/` | Dashboard HTML |
| GET | `/api` | Indeks endpoint (JSON) |
| GET | `/health` | Liveness |
| GET | `/metrics` | Format Prometheus (text exposition) |
| GET | `/api/v1/snapshot?proses=10` | Semua metrik sekaligus |
| GET | `/api/v1/cpu` | CPU total, per inti, load average |
| GET | `/api/v1/memori` | RAM + swap |
| GET | `/api/v1/storage` | Disk per mount point |
| GET | `/api/v1/proses?proses=10` | Proses teratas menurut CPU (1–100) |

### GET /api/v1/snapshot

```json
{
  "waktu": "2026-12-08T03:14:42Z",
  "uptime_detik": 6123,
  "host": {
    "nama": "srv-01", "os": "Debian GNU/Linux 12 (bookworm)",
    "kernel": "6.1.0-13-amd64", "distribusi": "debian",
    "distribusi_like": [], "arsitektur": "x86_64",
    "cpu_fisik": 4, "cpu_logis": 8, "beban_rata": [0.42, 0.31, 0.25]
  },
  "cpu": {
    "penggunaan_persen": 12.4, "nama": "Intel(R) Xeon(R) ...",
    "frekuensi_mhz": 2400,
    "per_inti": [{ "inti": 0, "nama": "cpu0", "frekuensi_mhz": 2400, "penggunaan_persen": 9.1 }]
  },
  "memori": { "total_byte": 8589934592, "terpakai_byte": 3221225472, "tersedia_byte": 5368709120, "persen": 37.5 },
  "swap":   { "total_byte": 2147483648, "terpakai_byte": 0, "persen": 0.0 },
  "disk": [ { "nama": "nvme0n1p2", "mount": "/", "sistem_file": "ext4", "jenis": "SSD",
              "total_byte": 107374182400, "terpakai_byte": 53687091200,
              "tersedia_byte": 53687091200, "persen": 50.0, "bisa_dihapus": false } ],
  "proses": { "jumlah": 142, "teratas": [ { "pid": 2210, "nama": "postgres", "cpu_persen": 4.2,
                                           "memori_byte": 104857600, "pengguna": null } ] }
}
```

Satuan byte; persen 0–100. `?proses=N` mengatur jumlah proses teratas (default 10, maks 100).

### Contoh

```bash
curl -s localhost:8080/api/v1/cpu | jq '{cpu: .cpu.penggunaan_persen, cores: (.cpu.per_inti|length)}'
curl -s localhost:8080/api/v1/memori | jq
curl -s localhost:8080/api/v1/storage | jq '.disk[] | {mount, persen}'
watch -n2 'curl -s localhost:8080/api/v1/snapshot | jq ".cpu.penggunaan_persen, .memori.persen"'
```

## Cara kerja

- `sysinfo` membaca `/proc/stat`, `/proc/meminfo`, `/proc/<pid>`, `statvfs`, load average, dan info distro (`/etc/os-release`).
- Pemakaian CPU dihitung dari **selisih dua sampel**, jadi ada task latar yang me-refresh tiap 2 detik; endpoint `/cpu`, `/snapshot`, `/storage`, `/proses` me-refresh sendiri agar angkanya akurat saat diminta.
- Nilai host (nama, distro, kernel, arsitektur, jumlah core) diambil sekali saat start.

## Catatan Debian/Ubuntu

- Tidak butuh root untuk CPU/RAM/disk. Nama pengguna pemilik proses hanya terbaca bila server berjalan sebagai root (kolom `pengguna` bernilai `null` bila tidak).
- Tmpfs dan mount jaringan tidak dihitung `sysinfo` secara default; disk yang dilaporkan adalah mount point nyata (`/`, `/var`, `/home`, …).
- `DynamicUser=yes` pada unit di atas sudah cukup; bila ingin nama proses per pengguna, jalankan dengan `User=root` atau tetap `null`.
- Binary statis-glibc; untuk image minimal (musl) gunakan `-C target-feature=+crt-static`.

## Memantau beberapa VPS (mode hub)

Satu binary, dua peran. Di setiap VPS jalankan **mode node** (default). Di satu mesin (boleh VPS kelima, atau laptop kantor) jalankan **mode hub**: hub menembak `/api/v1/snapshot` tiap N detik ke semua node dan menyajikan **satu dashboard** untuk semuanya.

```
        ┌──────────────┐  GET /api/v1/snapshot   ┌────────────────────────┐
        │ node: vps-1  │ ◄────────────────────── │                        │
        ├──────────────┤                         │   hub (metrik + UI)    │
        │ node: vps-2  │ ◄────────────────────── │   PORT=8080            │
        ├──────────────┤                         │   SERVERS=...          │
        │ node: vps-3  │ ◄────────────────────── │                        │
        ├──────────────┤                         │  /            dashboard│
        │ node: vps-4  │ ◄────────────────────── │  /api/v1/servers       │
        └──────────────┘                         │  /metrics    Prometheus│
            port 8080                            └────────────────────────┘
```

### Node (di tiap VPS)

```bash
HOST=0.0.0.0 PORT=8080 TOKEN=$(openssl rand -hex 24) ./api-trafik-server
```

Bila `TOKEN` di-set, semua path `/api*` dan `/metrics` wajib header `x-trafik-token`; dashboard `/` tetap terbuka. Tanpa `TOKEN`, terbuka untuk siapa pun — jangan ekspos port 8080 ke internet.

### Hub

```bash
SERVERS="vps-1=http://10.0.0.11:8080,vps-2=http://10.0.0.12:8080,vps-3=http://10.0.0.13:8080,vps-4=http://10.0.0.14:8080" \
TOKEN=token-yang-sama \
SCRAPE_INTERVAL=5 \
PORT=8080 ./api-trafik-server
```

| Variabel | Arti |
|---|---|
| `SERVERS` | `nama=url` dipisah koma. Bila di-set, binary jalan sebagai hub. |
| `SCRAPE_INTERVAL` | Detik antar skrap, default 5 (1–300). |
| `TOKEN` | Dikirim sebagai `x-trafik-token` ke node; bila di-set di hub, endpoint hub juga meminta token itu. |

Node tidak dipantau lewat jaringan publik: pakai WireGuard/Tailscale, atau SSH tunnel (`ssh -L 8080:10.0.0.11:8080 vps`). Hub tidak butuh akses root dan tidak butuh DB.

### Endpoint hub

| Metode | Path | Keterangan |
|---|---|---|
| GET | `/` | Dashboard semua server + sparkline CPU 60 titik |
| GET | `/api/v1/servers` | `{jumlah, daring, server:[{nama,url,daring,galat,detik_sejak_sukses,durasi_skrap_ms,snapshot}]}` |
| GET | `/api/v1/servers/{nama}` | Satu server (404 bila nama tak terdaftar) |
| GET | `/metrics` | Semua metrik node dengan label `server="…"`, plus status hub |

Contoh:

```bash
curl -s localhost:8080/api/v1/servers | jq '.server[] | {nama, daring, cpu: .snapshot.cpu.penggunaan_persen}'
curl -s localhost:8080/api/v1/servers/vps-1 | jq '.snapshot.memori'
```

Metrik tambahan di `/metrics` hub:

| Metrik | Label | Arti |
|---|---|---|
| `trafik_hub_up` | server, url | 1 bila node terjangkau dan snapshot valid |
| `trafik_hub_scrape_duration_seconds` | server, url | Durasi HTTP skrap terakhir |
| `trafik_hub_last_success_timestamp_seconds` | server, url | Epoch skrap sukses terakhir |

Semua metrik node (`trafik_cpu_usage_percent`, `trafik_memory_usage_percent`, `trafik_disk_usage_percent{mount=…}`, …) muncul dengan label `server`. Node yang mati tidak mengirim angka — gunakan `trafik_hub_up` untuk alert-nya, supaya deret lama tidak dianggap nilai saat ini:

```promql
max by (server) (trafik_cpu_usage_percent)
avg by (server) (trafik_memory_usage_percent)
topk(3, trafik_disk_usage_percent)
trafik_hub_up == 0
```

### Dashboard hub

`http://<hub>:8080/` — kartu per server (CPU/RAM/disk, status, load, sparkline CPU dalam memori 5 menit terakhir), ringkasan agregat (server daring, CPU rata-rata, RAM/disk terpakai, beban tertinggi), dan panel detail per inti/disk/proses saat kartu diklik. Auto-refresh 5 detik.

Bila hub/node memakai `TOKEN`, dashboard meminta token sekali (tombol **Token** untuk mengganti); token disimpan di `localStorage` browser dan dikirim sebagai header `x-trafik-token`. Halaman `/` sendiri tetap terbuka (hanya berisi HTML, tanpa data).

### Unit systemd hub

Sama seperti node, hanya `Environment=` ditambah:

```ini
Environment=SERVERS=vps-1=http://10.0.0.11:8080,vps-2=http://10.0.0.12:8080,vps-3=http://10.0.0.13:8080,vps-4=http://10.0.0.14:8080
Environment=SCRAPE_INTERVAL=5
Environment=TOKEN=token-yang-sama
```

## Prometheus

`GET /metrics` — format text exposition v0.0.4, `Content-Type: text/plain; version=0.0.4`, gzip bila diminta.

```yaml
# prometheus.yml
scrape_configs:
  - job_name: trafik
    scrape_interval: 15s
    static_configs:
      - targets: ["srv-01:8080"]
```

Metrik yang diekspos (semua `gauge`):

| Metrik | Label | Arti |
|---|---|---|
| `trafik_info` | host, os, kernel, distribusi, arsitektur, cpu_fisik, cpu_logis | Info host, nilai 1 |
| `trafik_uptime_seconds` / `trafik_load1` / `load5` / `load15` | – | Uptime & load average |
| `trafik_cpu_usage_percent` | – | CPU total 0–100 |
| `trafik_cpu_frequency_mhz` | – | Frekuensi inti pertama |
| `trafik_cpu_core_usage_percent` / `trafik_cpu_core_frequency_mhz` | `core` | Per inti |
| `trafik_memory_{total,used,available}_bytes`, `trafik_memory_usage_percent` | – | RAM |
| `trafik_swap_{total,used}_bytes`, `trafik_swap_usage_percent` | – | Swap |
| `trafik_disk_{total,used,free}_bytes`, `trafik_disk_usage_percent` | mount, sistem_file, nama, jenis, bisa_dihapus | Disk per mount |
| `trafik_process_count` | – | Jumlah proses |
| `trafik_process_top_cpu_percent`, `trafik_process_top_memory_bytes` | pid, nama | 10 proses teratas |
| `trafik_snapshot_timestamp_seconds` | – | Waktu snapshot (epoch) |

Contoh query Grafana:

```promql
trafik_cpu_usage_percent
100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)  # pembanding node_exporter
trafik_memory_usage_percent > 80
max by (mount) (trafik_disk_usage_percent)
topk(5, trafik_process_top_cpu_percent)
```

Tidak perlu exporter terpisah; `node_exporter` tetap berguna untuk metrik jaringan/IO yang belum diekspos di sini.
