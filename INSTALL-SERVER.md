# Panduan pasang: build di laptop, kirim lewat SFTP/SCP, jalankan dengan systemd

Panduan ini untuk kasus: kode ada di **MacBook**, server target hanya bisa dijangkau lewat **SSH/SFTP**. **Semua server target berarsitektur `x86_64`** (hasil `uname -m`), jadi hanya binary `x86_64` yang dibuat dan dikirim. Tidak memakai CI/CD dan tidak butuh GitHub. Server target tidak perlu Rust, Zig, Docker, `git`, maupun internet.

## 1. Istilah dan komponen

| Istilah | Arti |
|---|---|
| **laptop** | MacBook tempat Anda membangun (build) binary dan mengirim file |
| **node** | program `api-trafik-server`; dipasang di **setiap VPS yang ingin diukur**; hanya mengukur VPS tempat ia berjalan |
| **hub** | program `trafik-hub`; dipasang di **satu mesin** (VPS atau laptop); mengambil data dari semua node dan menampilkannya di satu dashboard |
| **token node** | kata sandi pada node. Hub mengirimnya di header `x-trafik-token` |
| **token hub** | kata sandi pada hub. Dipakai browser/Prometheus untuk mengakses hub |

Token node dan token hub adalah dua nilai yang berbeda. Token bersifat opsional, tetapi wajib dipakai bila port bisa dijangkau dari jaringan yang tidak Anda percaya.

Contoh dalam panduan ini memakai alamat `10.20.128.11` dan `10.20.128.12` (dua node) serta user SSH `indra`. **Ganti dengan nilai Anda sendiri.**

Alur kerja:

1. Build binary di laptop (langkah 3).
2. Buat token (langkah 4).
3. Untuk tiap VPS: kirim file, lalu jalankan skrip pasang node (langkah 5).
4. Untuk mesin hub: kirim file, lalu jalankan skrip pasang hub (langkah 6).
5. Daftarkan node di dashboard hub (langkah 7).

## 2. Prasyarat

**Laptop (MacBook, Apple Silicon maupun Intel):**

- Xcode Command Line Tools (`xcode-select --install`), dibutuhkan untuk build Rust di macOS.
- Rust (`rustup`) versi **1.85 atau lebih baru** (proyek memakai `edition = "2024"`). Cek: `rustc --version`.
- Target Rust untuk Linux statis `x86_64`:
  ```bash
  rustup target add x86_64-unknown-linux-musl
  ```
- Zig **0.15.x** (dipakai sebagai compiler C dan linker, karena crate `ring` mengompilasi kode C). Unduh dan ekstrak tanpa installer:
  ```bash
  uname -m                       # arm64 = Apple Silicon, x86_64 = Mac Intel
  mkdir -p ~/tools/zig
  # Apple Silicon (arm64):
  curl -L https://ziglang.org/download/0.15.2/zig-aarch64-macos-0.15.2.tar.xz | tar -xJ -C ~/tools/zig --strip-components=1
  # Mac Intel (x86_64): pakai zig-x86_64-macos-0.15.2.tar.xz pada URL yang sama
  ~/tools/zig/zig version        # harus mencetak 0.15.2
  ```
  Bila unduhan gagal, cek nama berkas yang benar di <https://ziglang.org/download/>. Zig hanya dipakai di MacBook saat build; tidak dipasang di server.
- Alat transfer: `scp` atau `sftp` (sudah ada di macOS).

**Server target (VPS):**

- Linux dengan **systemd** (misalnya Debian atau Ubuntu), `sudo`, dan `curl` (dipakai skrip pasang untuk mengecek `/health`).
- Arsitektur `x86_64`. Cek di VPS: `uname -m` (harus mencetak `x86_64`).
- Binary berjenis statis (musl), jadi tidak bergantung pada versi glibc.

## 3. Build di laptop

```bash
cd /Users/indra/Projects/Rust/api-trafik-server
ZIG=$HOME/tools/zig/zig ./scripts/build-linux.sh x86_64 x86_64
```

Argumen `x86_64` membuat skrip hanya membangun untuk `x86_64`. Hasilnya (di folder `dist/`):

| File | Dipakai untuk |
|---|---|
| `api-trafik-server-linux-x86_64` | **node**, dipasang di setiap VPS yang dipantau |
| `trafik-hub-linux-x86_64` | **hub**, dipasang di satu mesin pemantau |
| `SHA256SUMS` | checksum kedua binary di atas |

Catatan: tanpa argumen, skrip juga membangun versi `aarch64` (tidak dipakai di panduan ini). `SHA256SUMS` selalu berisi binary dari build **terakhir** saja. Build lama di `dist/` (misalnya `*-aarch64`) tetap ada sebagai berkas, tetapi tidak tercantum di `SHA256SUMS` yang baru.

Cek hasil build (di macOS gunakan `shasum`, bukan `sha256sum`):

```bash
cd dist && shasum -a 256 -c SHA256SUMS && cd ..     # harus menampilkan 2 baris "OK"
file dist/*-linux-x86_64                             # harus memuat "statically linked"
```

## 4. Buat token (di laptop)

```bash
openssl rand -hex 24      # jalankan dua kali: satu untuk token node, satu untuk token hub
```

**Simpan kedua nilai di tempat aman.** Token node akan diminta lagi saat mendaftarkan node di dashboard hub (langkah 7). Token tidak bisa dilihat kembali dari dashboard.

Di langkah-langkah berikut, `<TOKEN_NODE>` dan `<TOKEN_HUB>` berarti nilai yang Anda buat di sini.

## 5. Pasang node di tiap VPS

Ulangi langkah 5 untuk **setiap** VPS. Contoh di bawah untuk VPS `10.20.128.11`.

**5.1 Kirim 3 file dari laptop** (transfer lewat `scp`/`sftp` otomatis biner; jika memakai klien FTP grafis, pilih mode **Binary**, bukan ASCII):

```bash
scp dist/api-trafik-server-linux-x86_64 deploy/trafik-node.service deploy/install-node.sh \
    indra@10.20.128.11:/tmp/
```

**5.2 Masuk ke VPS dan cek berkas:**

```bash
ssh indra@10.20.128.11
cd /tmp
uname -m                                       # harus x86_64
sha256sum api-trafik-server-linux-x86_64       # bandingkan dengan baris yang sama di dist/SHA256SUMS di laptop
```

**5.3 Jalankan skrip pasang** (masih di folder `/tmp` di VPS; `trafik-node.service` harus berada di folder yang sama dengan `install-node.sh`):

```bash
sudo bash install-node.sh api-trafik-server-linux-x86_64 <TOKEN_NODE>
```

Argumen token boleh dihilangkan (node tanpa token), tetapi hanya lakukan itu jika port 8080 tidak terjangkau dari luar jaringan privat.

Skrip melakukan:

1. Menyalin binary ke `/opt/trafik/api-trafik-server` (mode 0755).
2. **Menimpa** `/etc/trafik/node.env` (mode 0600) berisi `PORT=8080`, `HOST=0.0.0.0`, dan `TOKEN=...` bila diberikan. Menjalankan skrip lagi tanpa token menghapus token lama.
3. Menyalin `trafik-node.service` ke `/etc/systemd/system/`.
4. Menjalankan `systemctl daemon-reload` dan `systemctl enable --now trafik-node`.
5. Mencetak status service dan hasil `curl http://127.0.0.1:8080/health`.

**5.4 Verifikasi di VPS:**

```bash
systemctl is-active trafik-node                 # harus: active
curl -s localhost:8080/health                   # /health tidak butuh token
curl -s -H "x-trafik-token: <TOKEN_NODE>" localhost:8080/api/v1/snapshot | head -c 300
```

Bila node dipasang tanpa token, header `x-trafik-token` tidak perlu. Bila node memakai token dan header dihilangkan, jawabannya `401 token tidak valid`. Halaman dashboard node `http://<ip-vps>:8080/` selalu terbuka (hanya HTML); datanya tetap butuh token.

**5.5 Batasi akses port 8080** (disarankan). Pilih salah satu:

```bash
# (a) hanya hub yang boleh mengakses node (jalankan di VPS node; 10.20.128.20 = IP hub)
sudo ufw allow from 10.20.128.20 to any port 8080 proto tcp

# (b) tanpa membuka port: SSH tunnel dari mesin hub
ssh -N -L 8081:127.0.0.1:8080 indra@10.20.128.11
# lalu daftarkan 127.0.0.1:8081 di hub (butuh IZIN_LOOPBACK=1, lihat langkah 6)
```

Perintah `ufw allow` hanya menambah aturan izin; jika `ufw` belum aktif, aturan itu tidak berefek. Mengaktifkan `ufw` (`ufw enable`) tanpa mengizinkan SSH lebih dulu bisa memutus koneksi Anda sendiri.

## 6. Pasang hub

Pilih **satu** mesin untuk hub.

> **Penting, bentrok port:** node memakai port 8080. Bila hub dipasang di VPS yang **sudah** menjalankan node, hub harus memakai port lain, misalnya 8090 (lihat `PORT=8090` di bawah). Di mesin tanpa node, hapus bagian `PORT=8090`.

**6.1 Kirim 3 file dari laptop:**

```bash
scp dist/trafik-hub-linux-x86_64 deploy/trafik-hub.service deploy/install-hub.sh \
    indra@10.20.128.20:/tmp/
```

**6.2 Pasang di mesin hub:**

```bash
ssh indra@10.20.128.20
cd /tmp
sudo env TOKEN=<TOKEN_HUB> PORT=8090 bash install-hub.sh trafik-hub-linux-x86_64
```

Skrip melakukan:

1. Menyalin binary ke `/opt/trafik/trafik-hub`.
2. **Hanya bila** `/etc/trafik/hub.env` belum ada: membuatnya (mode 0600) berisi `SCRAPE_INTERVAL=5`, `PORT` (dari variabel `PORT`, default 8080), `HOST=0.0.0.0`, dan `TOKEN` bila diberikan. Jika berkas sudah ada, **tidak diubah**; edit manual bila perlu, lalu `sudo systemctl restart trafik-hub`.
3. Menyalin `trafik-hub.service` ke `/etc/systemd/system/` dan menjalankannya (`systemctl enable --now trafik-hub`).
4. Daftar server disimpan oleh hub di `/var/lib/trafik/servers.json` (dibuat otomatis saat entri pertama disimpan).

**6.3 Verifikasi di mesin hub** (ganti `8090` bila memakai port lain):

```bash
systemctl is-active trafik-hub                  # harus: active
curl -s localhost:8090/health                   # /health tidak butuh token
```

## 7. Daftarkan node di dashboard hub

1. Buka `http://<ip-hub>:8090/` di browser. Jika hub memakai token, dashboard meminta token hub (`<TOKEN_HUB>`).
2. Klik **Kelola**.
3. Isi **Nama** (contoh `vps-1`; hanya huruf, angka, `.`, `_`, `-`, maksimal 40 karakter), **IP / URL** (contoh `10.20.128.11:8080`), dan **Token node** (`<TOKEN_NODE>`; kosongkan bila node tanpa token).
4. Klik **Uji koneksi**. Jika berhasil, tampil nama host, distribusi, dan lama respons. Tidak ada yang disimpan pada tahap ini.
5. Klik **Simpan**. Kartu server muncul maksimal setelah satu interval skrap (default 5 detik).

Ulangi untuk setiap node. Alternatif lewat API (dari mesin yang bisa menjangkau hub):

```bash
curl -s -X POST http://<ip-hub>:8090/api/v1/servers \
  -H 'content-type: application/json' -H 'x-trafik-token: <TOKEN_HUB>' \
  -d '{"nama":"vps-1","url":"10.20.128.11:8080","token":"<TOKEN_NODE>"}'
```

Hub **menolak** alamat loopback (`127.0.0.1`), link-local (`169.254.x.x`), `0.0.0.0`, dan multicast. Untuk menguji lewat SSH tunnel (langkah 5.5b) tambahkan `IZIN_LOOPBACK=1` ke `/etc/trafik/hub.env`, lalu `sudo systemctl restart trafik-hub`.

**Verifikasi akhir** (di mesin hub; hapus bagian `-H ...` bila hub tanpa token):

```bash
curl -s -H "x-trafik-token: <TOKEN_HUB>" localhost:8090/api/v1/servers | jq '.server[] | {nama, daring, galat}'
```

Pemasangan selesai bila semua server menunjukkan `"daring": true`. (`jq` harus terpasang; tanpa `jq`, hapus bagian `| jq ...`.)

## 8. Hub di laptop (opsional, untuk uji coba)

Hub bisa dijalankan di laptop tanpa systemd. Binary macOS dibuat dengan `cargo build --release --workspace` (hasil di `target/release/`, **bukan** di `dist/`):

```bash
cargo build --release --workspace
PORT=18080 SERVERS_FILE=$HOME/.trafik/servers.json ./target/release/trafik-hub
```

Buka `http://127.0.0.1:18080/` lalu daftarkan node seperti pada langkah 7.

## 9. Upgrade dan rollback

Upgrade hanya mengganti binary; `node.env`, `hub.env`, dan `servers.json` tidak berubah.

```bash
# di laptop: build ulang, lalu kirim
ZIG=$HOME/tools/zig/zig ./scripts/build-linux.sh x86_64
scp dist/api-trafik-server-linux-x86_64 indra@10.20.128.11:/tmp/

# di VPS node
ssh indra@10.20.128.11
sudo cp -a /opt/trafik/api-trafik-server /opt/trafik/api-trafik-server.prev     # cadangan untuk rollback
sudo install -m 0755 /tmp/api-trafik-server-linux-x86_64 /opt/trafik/api-trafik-server
sudo systemctl restart trafik-node
curl -s localhost:8080/health
```

Hub: sama, dengan `trafik-hub-linux-x86_64`, `/opt/trafik/trafik-hub`, dan `trafik-hub`.

Rollback (node):

```bash
sudo install -m 0755 /opt/trafik/api-trafik-server.prev /opt/trafik/api-trafik-server
sudo systemctl restart trafik-node
```

## 10. Hapus pemasangan

```bash
# node
sudo systemctl disable --now trafik-node
sudo rm /etc/systemd/system/trafik-node.service /opt/trafik/api-trafik-server /etc/trafik/node.env
# hub (servers.json ikut hilang; salin dulu bila perlu)
sudo systemctl disable --now trafik-hub
sudo rm /etc/systemd/system/trafik-hub.service /opt/trafik/trafik-hub /etc/trafik/hub.env
sudo rm -r /var/lib/trafik        # sebelum perintah ini, pastikan trafik-hub sudah berhenti
sudo systemctl daemon-reload
```

## 11. Pemecahan masalah

| Gejala | Penyebab | Solusi |
|---|---|---|
| `Permission denied (publickey,password)` saat `scp`/`ssh` | akun/kunci SSH salah | cek user dan password; atau `ssh-copy-id indra@<ip>` |
| `Exec format error` saat service start | arsitektur VPS bukan `x86_64`, atau berkas rusak | cek `uname -m` di VPS (panduan ini hanya untuk `x86_64`); cek ulang checksum |
| `sha256sum` berbeda dengan `SHA256SUMS` | berkas rusak saat transfer (misalnya mode ASCII di klien FTP) | kirim ulang dengan `scp` atau mode Binary |
| `bash: install-node.sh: No such file` atau unit tidak ditemukan | file tidak ada di folder yang sama | pastikan 3 file ada di `/tmp` dan jalankan dari `cd /tmp` |
| `Address already in use` saat start | port dipakai proses lain (misalnya node dan hub di mesin yang sama, keduanya 8080) | `sudo ss -ltnp '( sport = :8080 )'`; ubah `PORT=` di `/etc/trafik/hub.env`, lalu `sudo systemctl restart trafik-hub` |
| Service gagal start | lihat log | `journalctl -u trafik-node -n 50 --no-pager` (atau `trafik-hub`) |
| `401 token tidak valid` | header `x-trafik-token` tidak ada atau salah | kirim token yang sama dengan `TOKEN=` di `.env` yang bersangkutan |
| Hub: server `daring: false`, galat `tidak bisa terhubung` atau `timeout` | firewall menutup port node, atau alamat salah | dari mesin hub: `curl -s http://<ip-node>:8080/health`; cek `sudo ufw status` di node |
| Hub: galat `HTTP 401` untuk satu server | token node di hub tidak sama dengan token node sebenarnya | klik **Ubah** pada server itu dan isi token yang benar |
| Hub: `url_tidak_valid ... loopback ditolak` | menambah `127.0.0.1` | pakai IP asli node; atau `IZIN_LOOPBACK=1` untuk uji lokal |
| Hub: `url_tidak_valid ... di luar IZIN_CIDR` | `IZIN_CIDR` di-set dan alamat di luar daftar | tambahkan CIDR ke `IZIN_CIDR` atau kosongkan |
| Hub: `trafik-hub: ... servers.json rusak` | `/var/lib/trafik/servers.json` diedit manual dan JSON tidak valid | perbaiki JSON, atau pindahkan berkasnya lalu `sudo systemctl restart trafik-hub` (daftar menjadi kosong) |
| Hub dijalankan manual: `permission denied` saat Simpan | `SERVERS_FILE` default `/etc/trafik/servers.json` tidak bisa ditulis user biasa | set `SERVERS_FILE=$HOME/...` (service systemd sudah memakai `/var/lib/trafik/servers.json`) |
