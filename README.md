# mysql-ha

Contoh konfigurasi **MySQL dan Zabbix high availability di dua data center**. Kedua server MySQL saling mereplikasi lewat WireGuard, dan Keepalived memindahkan satu Virtual IP (VIP) ke data center yang masih hidup.

> Repo ini contoh untuk lab dan bahan belajar. IP, nama host, dan password di dalamnya harus diganti sebelum dipakai di tempat lain.

## Cara kerjanya

| Komponen | DC1 | DC2 |
|---|---|---|
| IP WireGuard | `10.7.0.4` | `10.7.0.5` |
| Container MySQL | `mysql1` | `mysql2` |
| Prioritas Keepalived | 200 | 150 |

- **VIP `10.7.0.10`** dipakai aplikasi untuk mengakses MySQL (`3306`), Zabbix server (`10051`), dan Zabbix web (`8080`).
- **Replikasi** memakai GTID master–master asinkron. Nilai `auto_increment` dibuat ganjil/genap supaya ID dari kedua sisi tidak bentrok.
- **Hub WireGuard `10.7.0.1`** mengarahkan rute VIP ke data center yang aktif.

Karena replikasinya asinkron, transaksi terakhir bisa hilang saat failover mendadak. Tulis data hanya lewat VIP supaya tidak terjadi konflik.

## Yang dibutuhkan

- Dua server Ubuntu/Debian dengan Docker dan Docker Compose v2
- WireGuard yang sudah terhubung di kedua host (interface `wg0`)
- Akses SSH root dari kedua DC ke hub, dengan skrip `switch-db-route.sh` di hub. **Skrip ini belum ada di repo**, jadi perlu dibuat sesuai routing Anda.

## Sebelum menjalankan

Ganti nilai contoh berikut:

| Yang diganti | Lokasi |
|---|---|
| Password root MySQL | `dc1/docker-compose.yml`, `dc2/docker-compose.yml` |
| Password user replikasi | `mysql/dc1.sql`, `mysql/dc2.sql` |
| Password Zabbix | `zabbix/docker-compose-dc1.yml`, `zabbix/docker-compose-dc2.yml` |
| `auth_pass` Keepalived | `dc1/keepalived/keepalived.conf`, `dc2/keepalived/keepalived.conf` |
| IP WireGuard dan VIP | Berkas di atas, serta `dc1/keepalived/scripts/` dan `dc2/keepalived/scripts/` |

## Urutan instalasi

Jalankan di masing-masing server, dengan `dc1` diganti `dc2` di server kedua.

1. Buat network Docker dan jalankan MySQL:

   ```bash
   docker network create zbxnet
   bash rebuild.sh dc1
   ```

2. Setelah MySQL hidup di **kedua** DC, aktifkan replikasi:

   ```bash
   MYSQL_ROOT_PASSWORD='password-anda' bash db_master_master.sh dc1
   ```

   Hasilnya benar kalau `Replica_IO_Running` dan `Replica_SQL_Running` bernilai `Yes`.

3. Pasang Keepalived:

   ```bash
   sudo bash install-keepalived.sh dc1
   ```

4. Jalankan Zabbix:

   ```bash
   docker compose -f zabbix/docker-compose-dc1.yml up -d
   ```

## Menguji failover

```bash
ip addr show wg0                     # lihat DC mana yang memegang VIP
sudo systemctl stop keepalived       # jalankan di DC yang aktif
tail -f /var/log/keepalived-notify.log
```

VIP seharusnya pindah ke DC lain.

## Skrip yang perlu diwaspadai

- **`reset.sh` menghapus seluruh container, image, volume, dan network Docker di server itu, serta isi `/opt/mysql/`.** Bukan hanya milik proyek ini.
- **`git-pull.sh` membuang semua perubahan lokal** dan menyamakan folder dengan branch `main`.

## Struktur

```
dc1/, dc2/    compose MySQL dan konfigurasi Keepalived per data center
mysql/        Dockerfile, my.cnf, dan SQL replikasi
zabbix/       compose Zabbix server dan frontend
docs/         catatan tambahan
```

## Lisensi

[MIT](LICENSE)
