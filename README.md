# Trafik — pemantau CPU / RAM / Storage untuk server Linux

Satu workspace Rust (axum) dengan dua program:

| Program | Peran | Tugas |
|---|---|---|
| `api-trafik-server` | **node** (sensor) | Mengukur **host tempat ia berjalan** (CPU, RAM, swap, disk, proses) dan menyediakan API JSON, endpoint Prometheus, serta dashboard satu halaman. Tidak tahu ada server lain. |
| `trafik-hub` | **hub** (pemantau) | Mengambil `/api/v1/snapshot` dari semua node tiap N detik, menyimpan **daftar server**, menyediakan dashboard multi-server, dan endpoint Prometheus gabungan. Daftar dikelola lewat dashboard atau API. |

"Node" berarti **satu VPS yang diukur**; tidak ada kaitannya dengan Node.js. Kedua program adalah satu binary mandiri: tanpa runtime tambahan dan tanpa database.

Pemasangan tipikal: `api-trafik-server` di setiap VPS yang diukur, `trafik-hub` di satu mesin.

```
 vps-1 ─┐  api-trafik-server  (GET /api/v1/snapshot)
 vps-2 ─┤
 vps-3 ─┼──► trafik-hub ──► browser      /        dashboard + kelola daftar
 vps-4 ─┘        │          Prometheus   /metrics
                 └── daftar server: servers.json (ditulis oleh hub)
```

**Cara memasang di server: lihat [INSTALL-SERVER.md](INSTALL-SERVER.md).** Dokumen ini berisi referensi (build, konfigurasi, API, metrik).

## Persyaratan

- Server target: Linux. Yang diuji di repo ini: binary statis (musl) `x86_64` dan `aarch64`; unit systemd disediakan di `deploy/`. Pengukuran memakai crate `sysinfo` (membaca `/proc`, dan disk lewat sistem operasi).
- Build: Rust **1.85 atau lebih baru** (`edition = "2024"`).

## Build

### A. Binary Linux statis dari macOS/Linux (disarankan untuk rilis)

Memakai Zig sebagai compiler C dan linker. Langkah lengkap ada di [INSTALL-SERVER.md](INSTALL-SERVER.md#3-build-di-laptop). Ringkasnya:

```bash
rustup target add x86_64-unknown-linux-musl aarch64-unknown-linux-musl
ZIG=/path/ke/zig ./scripts/build-linux.sh            # kedua arsitektur
ZIG=/path/ke/zig ./scripts/build-linux.sh x86_64     # satu arsitektur: x86_64 atau aarch64
```

Keluaran di `dist/`: `api-trafik-server-linux-{x86_64,aarch64}`, `trafik-hub-linux-{x86_64,aarch64}`, dan `SHA256SUMS`. Ukuran sekitar 2 MB (node) dan 4 MB (hub).

Catatan teknis `scripts/build-linux.sh`:

| Bagian | Alasan |
|---|---|
| wrapper `cc`/`c++` membuang `--target=<rust-triple>`, lalu memanggil `zig cc -target <arch>-linux-musl` | cc-rs mengirim `--target=x86_64-unknown-linux-musl`; Zig menganggap `unknown` sebagai nama OS dan gagal |
| `CC_<triple>`, `CXX_<triple>`, `CARGO_TARGET_<TRIPLE>_LINKER` | memaksa build script C memakai Zig |
| `RUSTFLAGS='-C target-feature=+crt-static -C link-self-contained=no'` | menghasilkan binary statis; tanpa `link-self-contained=no`, linker gagal dengan `duplicate symbol: _start_c` |
| `sha256sum`, dengan cadangan `shasum -a 256` | `sha256sum` tidak tersedia di semua macOS |

### B. Build langsung di VPS (dinamis, glibc)

```bash
sudo apt update && sudo apt install -y build-essential pkg-config curl
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
. "$HOME/.cargo/env"
cd api-trafik-server            # folder proyek yang sudah dikirim ke VPS
cargo build --release --workspace
```

Hasil: `target/release/api-trafik-server` dan `target/release/trafik-hub`. Binary ini bergantung pada glibc VPS tempat dibuat.

### C. Docker (glibc)

```bash
docker run --rm --platform linux/amd64 -v "$PWD":/src -w /src rust:1-bookworm \
  cargo build --release --workspace
```

Gunakan `--platform linux/arm64` untuk `aarch64`. Binary bergantung pada glibc image (Debian bookworm); untuk VPS yang lebih tua gunakan jalur A. Jalur C belum diuji di repo ini.

### Masalah build yang umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| `version 'GLIBC_2.xx' not found` saat menjalankan | binary dinamis dipakai di distro dengan glibc lebih tua | pakai binary statis dari jalur A |
| `error: duplicate symbol: _start_c` | build musl tanpa `link-self-contained=no` | pakai `scripts/build-linux.sh` |
| `UnknownOperatingSystem` dari Zig | `--target=...unknown...` sampai ke Zig | pakai `scripts/build-linux.sh` (wrapper membuangnya) |
| skrip meminta cmake/nasm (`aws-lc-sys`) | fitur `aws-lc-rs` aktif | proyek ini memakai `ring`; jangan aktifkan `aws-lc-rs` |
| `pkg-config not found` / `cannot find -lssl` saat build di VPS | toolchain minim | `sudo apt install build-essential pkg-config` |
| unduhan crate gagal / EOF | jaringan | ulangi; `cargo build` memakai cache |

## Menjalankan manual (tanpa systemd)

```bash
cargo build --release --workspace

./target/release/api-trafik-server                                   # node di 0.0.0.0:8080
PORT=9090 HOST=127.0.0.1 ./target/release/api-trafik-server          # node, port/host lain
SERVERS_FILE=/tmp/servers.json PORT=8090 ./target/release/trafik-hub # hub (port 8090 agar tidak bentrok dengan node)
RUST_LOG=debug ./target/release/trafik-hub                           # log lebih rinci (default: info)
```

Pada pemasangan resmi, program dijalankan oleh systemd memakai berkas di `deploy/` (`trafik-node.service`, `trafik-hub.service`, `install-node.sh`, `install-hub.sh`); lihat [INSTALL-SERVER.md](INSTALL-SERVER.md).

## Konfigurasi (variabel lingkungan)

### Node (`api-trafik-server`)

| Variabel | Default | Arti |
|---|---|---|
| `HOST` | `0.0.0.0` | alamat bind |
| `PORT` | `8080` | port. Nilai yang bukan angka 0–65535 diabaikan dan dipakai `8080` |
| `TOKEN` | kosong | bila diisi, semua path `/api*` dan `/metrics` wajib header `x-trafik-token: <TOKEN>`; jika tidak, jawabannya `401`. `/` (HTML) dan `/health` tetap terbuka |
| `RUST_LOG` | `info` | level log |
| `SERVERS` | – | **diabaikan** (node hanya mengukur dirinya sendiri; log memberi peringatan) |

Tanpa `TOKEN`, data terbuka untuk siapa pun yang bisa menjangkau port. Jangan buka port node ke internet.

### Hub (`trafik-hub`)

| Variabel | Default | Arti |
|---|---|---|
| `HOST`, `PORT`, `RUST_LOG` | `0.0.0.0`, `8080`, `info` | sama seperti node |
| `TOKEN` | kosong | bila diisi, semua `/api*` dan `/metrics` hub wajib header `x-trafik-token` (termasuk POST/PATCH/DELETE). `/` dan `/health` tetap terbuka. **Berbeda** dari token node |
| `SERVERS_FILE` | `/etc/trafik/servers.json` | berkas daftar server (JSON, mode 0600), dibuat saat entri pertama disimpan. Unit systemd menimpanya menjadi `/var/lib/trafik/servers.json` |
| `SCRAPE_INTERVAL` | `5` | detik antar-skrap; nilai di luar 1–300 dipaskan ke batas itu |
| `SERVERS` | – | **seed saja**, format `nama=url,nama2=url2`; hanya dibaca bila `SERVERS_FILE` belum ada. Setelah itu berkas adalah sumber kebenaran |
| `IZIN_LOOPBACK` | tidak aktif | `1`, `true`, atau `yes` mengizinkan target `127.0.0.1`/`::1` (uji lokal) |
| `IZIN_CIDR` | kosong | whitelist tujuan, contoh `10.0.0.0/8,192.168.0.0/16`; target di luar daftar ditolak |

Bila `TOKEN` hub kosong dan hub di-bind ke alamat non-loopback, hub mencatat peringatan: siapa pun yang menjangkau port dapat menambah/menghapus target skrap.

**Token per server:** setiap entri di hub punya token node sendiri (boleh berbeda antar-node), dikirim sebagai `x-trafik-token` saat skrap. Token hanya tersimpan di berkas hub (teks biasa, mode 0600). API dan dashboard hanya menampilkan `punya_token: true/false`.

**Batasan validasi:** hub memeriksa alamat IP **literal** dan beberapa nama khusus (loopback, link-local, `metadata.google.internal`). Hub tidak me-resolve DNS saat validasi, sehingga nama host yang mengarah ke alamat terlarang tidak terdeteksi. Gunakan `IZIN_CIDR` dengan IP literal bila perlu pembatasan ketat.

Node sebaiknya tidak dipantau lewat jaringan publik: gunakan jaringan privat, WireGuard/Tailscale, atau SSH tunnel. Hub tidak butuh root.

## Berkas yang dipasang oleh skrip `deploy/`

| Path | Isi |
|---|---|
| `/opt/trafik/api-trafik-server`, `/opt/trafik/trafik-hub` | binary (0755) |
| `/etc/trafik/node.env` | `PORT`, `HOST`, `TOKEN` (0600); **ditimpa** tiap `install-node.sh` dijalankan |
| `/etc/trafik/hub.env` | `SCRAPE_INTERVAL`, `PORT`, `HOST`, `TOKEN` (0600); **tidak ditimpa** bila sudah ada |
| `/var/lib/trafik/servers.json` | daftar server hub (0600) |
| `/etc/systemd/system/trafik-node.service`, `trafik-hub.service` | unit systemd: `DynamicUser=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, `NoNewPrivileges=yes`, `MemoryMax=256M` |

Backup daftar server hub: salin `/var/lib/trafik/servers.json`.

## Dashboard

**Node:** `http://<host-node>:8080/`. Halaman HTML satu berkas (tanpa aset eksternal): CPU total dan per inti, RAM, swap, disk per mount, proses teratas, info host dan load average. Refresh otomatis 2 detik, bisa dijeda.

**Hub:** `http://<host-hub>:<port>/`. Kartu per server (CPU/RAM/disk, status, load, sparkline CPU), ringkasan agregat, detail per inti/disk/proses saat kartu diklik. Refresh otomatis 5 detik.

Bila `TOKEN` diaktifkan, dashboard meminta token sekali (tombol **Token** untuk menggantinya) dan menyimpannya di `localStorage` browser. Token **node** yang tersimpan di hub tidak pernah dikirim ke browser.

Tema: mengikuti `prefers-color-scheme` sistem. Tombol **Tema** memutar *auto → gelap → terang*; pilihan manual disimpan di `localStorage` (`trafik-tema`).

Tombol **Kelola** di hub membuka panel:

1. Isi **Nama**, **IP / URL** (`10.0.0.15:8080` atau `http://...`), **Token node** (kosongkan bila node tanpa `TOKEN`).
2. **Uji koneksi**: memakai `/api/v1/servers/uji`; menampilkan host, distribusi, dan lama respons. Tidak ada yang disimpan.
3. **Simpan**: `POST` (atau `PATCH` saat mengubah).
4. Tabel **Terdaftar**: status, **Ubah** (alamat dan token; nama terkunci), **Hapus** (dengan konfirmasi).

## API node

Semua respons JSON, kecuali `/`, `/metrics`, dan galat autentikasi. CORS mengizinkan semua origin (`*`) untuk metode GET dan OPTIONS.

| Metode | Path | Keterangan |
|---|---|---|
| GET | `/` | dashboard HTML |
| GET | `/api` | indeks endpoint |
| GET | `/health` | `{status, waktu, snapshot_tersedia}` |
| GET | `/metrics` | format Prometheus |
| GET | `/api/v1/snapshot?proses=N` | semua metrik sekaligus |
| GET | `/api/v1/cpu` | CPU total, per inti, load average |
| GET | `/api/v1/memori` | RAM dan swap |
| GET | `/api/v1/storage` | disk per mount |
| GET | `/api/v1/proses?proses=N` | proses teratas menurut CPU |

`?proses=N`: jumlah proses teratas, default 10, dipaskan ke 1–100.

### Contoh `GET /api/v1/snapshot`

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

Satuan byte; persen 0–100. Contoh di atas hanya ilustrasi nilai.

```bash
# tambahkan -H "x-trafik-token: <TOKEN>" bila node memakai token
curl -s localhost:8080/api/v1/cpu | jq '{cpu: .cpu.penggunaan_persen, inti: (.cpu.per_inti|length)}'
curl -s localhost:8080/api/v1/memori | jq
curl -s localhost:8080/api/v1/storage | jq '.disk[] | {mount, persen}'
```

### Cara kerja pengukuran

- Pemakaian CPU dihitung dari **selisih dua sampel**. Task latar me-refresh tiap 2 detik; endpoint `/cpu`, `/snapshot`, `/storage`, `/proses`, dan `/metrics` me-refresh saat diminta. Refresh CPU dan proses dilewati bila sampel sebelumnya lebih baru dari `sysinfo::MINIMUM_CPU_UPDATE_INTERVAL`, agar angka tidak menyimpang akibat permintaan beruntun. Endpoint `/memori` memakai sampel terakhir yang tersimpan.
- Nilai host (nama, distro, kernel, arsitektur) dibaca saat permintaan dibuat melalui `sysinfo`.
- Nama pemilik proses (`pengguna`) bernilai `null` bila tidak bisa dipetakan; pada unit systemd dengan `DynamicUser=yes`, proses milik user lain mungkin tidak terbaca namanya.

## API hub

| Metode | Path | Keterangan |
|---|---|---|
| GET | `/` | dashboard |
| GET | `/api` | indeks endpoint |
| GET | `/health` | `{status, waktu, servers, daring}` |
| GET | `/api/v1/servers` | `{jumlah, daring, server:[{nama,url,punya_token,daring,galat,detik_sejak_sukses,durasi_skrap_ms,snapshot}]}` |
| GET | `/api/v1/servers/{nama}` | satu server; `404` dengan `error: server_tidak_terdaftar` |
| POST | `/api/v1/servers` | tambah `{nama,url,token?}` → `201 {ok,server}`; `400` nama/URL tidak valid; `409` nama atau alamat sudah ada |
| PATCH | `/api/v1/servers/{nama}` | ubah `{url,token?}` → `200`; `url` **wajib** dikirim; `token` tidak dikirim atau `null` = token lama dipertahankan, `""` = token dihapus; `404 tidak_terdaftar`; `409` alamat dipakai server lain |
| DELETE | `/api/v1/servers/{nama}` | hapus → `{ok,dihapus}`; `404 tidak_terdaftar` |
| POST | `/api/v1/servers/uji` | uji `{url,token?}` tanpa menyimpan: cek `/health` lalu snapshot → `{ok,host,distribusi,cpu_logis,uptime_detik,durasi_ms}`; `502 gagal_diuji` bila gagal |
| GET | `/metrics` | metrik semua node berlabel `server="..."` ditambah status hub |

Galat selalu berbentuk JSON `{"error":"kode","pesan":"..."}`.

### Aturan validasi nama dan alamat

| Aturan | Yang ditolak |
|---|---|
| skema | selain `http`/`https` |
| kredensial di URL | `http://user:pass@host` |
| port | kosong → `8080`; `0` atau di luar 1–65535 ditolak |
| alamat | loopback (kecuali `IZIN_LOOPBACK`), link-local `169.254.0.0/16` dan `fe80::/10`, `0.0.0.0`, multicast, `metadata.google.internal`; di luar `IZIN_CIDR` bila di-set |
| nama | selain huruf, angka, `.`, `_`, `-`; kosong; lebih dari 40 karakter |
| duplikat | nama yang sama, atau alamat (`skema://host:port`) yang sama dengan entri lain |

Nama adalah identitas: alamat dan token bisa diubah tanpa mengganti nama. Mengganti nama = hapus lalu tambah.

```bash
# tambahkan -H "x-trafik-token: <TOKEN_HUB>" bila hub memakai token
curl -s localhost:8090/api/v1/servers | jq '.server[] | {nama, daring, cpu: .snapshot.cpu.penggunaan_persen}'
curl -s -X POST localhost:8090/api/v1/servers/uji -H 'content-type: application/json' \
     -d '{"url":"10.0.0.11:8080","token":"<TOKEN_NODE>"}' | jq
curl -s -X POST localhost:8090/api/v1/servers -H 'content-type: application/json' \
     -d '{"nama":"vps-5","url":"10.0.0.15:8080","token":"<TOKEN_NODE>"}'
curl -s -X PATCH localhost:8090/api/v1/servers/vps-5 -H 'content-type: application/json' -d '{"url":"10.0.0.16:8080"}'
curl -s -X DELETE localhost:8090/api/v1/servers/vps-5
```

(Contoh memakai port hub `8090`; ganti sesuai `PORT` hub Anda.)

## Prometheus

`GET /metrics` mengikuti format text exposition 0.0.4 (`Content-Type: text/plain; version=0.0.4`), gzip bila diminta klien. Tersedia di node dan hub; bila `TOKEN` aktif, butuh header `x-trafik-token`.

```yaml
# prometheus.yml: scrape satu node
scrape_configs:
  - job_name: trafik-node
    scrape_interval: 15s
    static_configs:
      - targets: ["srv-01:8080"]
```

> Bila `TOKEN` aktif, Prometheus tidak bisa mengirim header `x-trafik-token` lewat `scrape_config` (fitur `authorization` Prometheus mengirim header `Authorization`, bukan header ini). Pilihannya: scrape dari jaringan privat dengan `TOKEN` kosong, atau pasang reverse proxy yang menambahkan header `x-trafik-token`.

Metrik node (semuanya `gauge`):

| Metrik | Label | Arti |
|---|---|---|
| `trafik_info` | host, os, kernel, distribusi, arsitektur, cpu_fisik, cpu_logis | info host, nilai 1 |
| `trafik_uptime_seconds`, `trafik_load1`, `trafik_load5`, `trafik_load15` | – | uptime dan load average |
| `trafik_cpu_usage_percent` | – | CPU total 0–100 |
| `trafik_cpu_frequency_mhz` | – | frekuensi inti pertama |
| `trafik_cpu_core_usage_percent`, `trafik_cpu_core_frequency_mhz` | `core` | per inti |
| `trafik_memory_{total,used,available}_bytes`, `trafik_memory_usage_percent` | – | RAM |
| `trafik_swap_{total,used}_bytes`, `trafik_swap_usage_percent` | – | swap |
| `trafik_disk_{total,used,free}_bytes`, `trafik_disk_usage_percent` | mount, sistem_file, nama, jenis, bisa_dihapus | disk per mount |
| `trafik_process_count` | – | jumlah proses |
| `trafik_process_top_cpu_percent`, `trafik_process_top_memory_bytes` | pid, nama | 10 proses teratas |
| `trafik_snapshot_timestamp_seconds` | – | waktu snapshot (epoch) |

Metrik tambahan di `/metrics` hub. Semua metrik node di atas muncul juga di hub dengan tambahan label `server`.

| Metrik | Label | Arti |
|---|---|---|
| `trafik_hub_up` | server, url | 1 bila skrap terakhir sukses dan snapshot valid, 0 bila tidak |
| `trafik_hub_scrape_duration_seconds` | server, url | durasi skrap terakhir |
| `trafik_hub_last_success_timestamp_seconds` | server, url | epoch skrap sukses terakhir |

Node yang mati tidak menghasilkan angka metrik node; gunakan `trafik_hub_up == 0` untuk alert.

```promql
trafik_cpu_usage_percent
trafik_memory_usage_percent > 80
max by (mount) (trafik_disk_usage_percent)
topk(5, trafik_process_top_cpu_percent)
trafik_hub_up == 0
```

Metrik jaringan dan I/O disk tidak diekspos oleh program ini; gunakan `node_exporter` bila memerlukannya.
