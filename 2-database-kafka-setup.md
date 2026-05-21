# Detail Konfigurasi 2: Setup Data Layer & Messaging (Server 3 & 4)

Dokumen ini memandu Anda melakukan instalasi komponen penyimpan data dan pesan (*stateful*) yang aman berada di balik *private network* (`10.0.3.103` dan `10.0.3.104`). Komponen yang ditugaskan meliputi PostgreSQL (Master & Replica), Redis Cache, dan Kafka (Clustered 2 Broker).

## 2.1. Instalasi PostgreSQL (Primary/Master di Server 3)

Server 3 (`10.0.3.103`) adalah jantung database utama tempat *microservice* Spring Boot melakukan proses Write dan Read utama.

1. **Instalasi:**
   ```bash
   sudo apt-get update
   sudo apt-get install postgresql postgresql-contrib -y
   ```

2. **Konfigurasi `postgresql.conf`:**
   Edit file utama (misal `/etc/postgresql/14/main/postgresql.conf`):
   ```conf
   listen_addresses = '*'          # Mendengarkan koneksi dari seluruh jaringan internal
   wal_level = replica             # Krusial untuk mengaktifkan log replikasi ke Server 4
   max_wal_senders = 10
   wal_keep_size = 64
   ```

3. **Konfigurasi Hak Akses Jaringan (`pg_hba.conf`):**
   Edit `/etc/postgresql/14/main/pg_hba.conf`:
   ```conf
   # Izinkan koneksi microservice dari blok subnet (misal 10.0.3.0/24)
   host    all             all             10.0.3.0/24             md5
   # Khusus izinkan jalur replikasi dari IP Server 4 (10.0.3.104)
   host    replication     replicator      10.0.3.104/32           md5
   ```

4. **Buat User Replikasi Khusus:**
   ```sql
   sudo -u postgres psql
   CREATE ROLE replicator WITH REPLICATION LOGIN PASSWORD 'password_replikasi_anda';
   ```
   *Restart service*: `sudo systemctl restart postgresql`.

## 2.2. Konfigurasi PostgreSQL Replica (di Server 4)

Server 4 (`10.0.3.104`) difungsikan sebagai cadangan panas (*Hot Standby*) dan server beban-bacaan (*Read-Replica*).

1. **Instalasi:**
   ```bash
   sudo apt-get update
   sudo apt-get install postgresql postgresql-contrib -y
   sudo systemctl stop postgresql
   ```

2. **Bersihkan data kosong lalu sinkronisasi basis data dari Primary:**
   ```bash
   # Hapus seluruh isi direktori data bawaan instalasi baru
   sudo rm -rf /var/lib/postgresql/14/main/*
   
   # Lakukan duplikasi awal menggunakan tool pg_basebackup
   sudo -u postgres pg_basebackup -h 10.0.3.103 -D /var/lib/postgresql/14/main -U replicator -P -v -R
   ```

3. Jalankan kembali PostgreSQL: `sudo systemctl start postgresql`. Sekarang Server 4 otomatis mengikuti semua penulisan dari Server 3 secara *real-time*.

## 2.3. Instalasi Redis Cache (di Server 3)

Redis Cache difungsikan untuk mendongkrak performa pencarian yang repetitif dan menahan *Session Management*. Ditempatkan di Server 3.

1. **Instalasi:**
   ```bash
   sudo apt-get install redis-server -y
   ```

2. **Konfigurasi `redis.conf`:**
   Edit `/etc/redis/redis.conf`:
   ```conf
   bind 127.0.0.1 10.0.3.103  # Mengizinkan akses lokal dan IP network
   protected-mode no
   requirepass "password_redis_rahasia"
   ```
   *Restart*: `sudo systemctl restart redis-server`.

## 2.4. Instalasi dan Clustering Kafka (Server 3 & 4)

Arsitektur kita menggunakan dua *broker* Kafka (yang saling berklaster di `10.0.3.103` dan `10.0.3.104`) beroperasi dengan format baru yaitu **KRaft Mode** (meniadakan kebutuhan ZooKeeper terpisah).

1. **Unduh Binary Kafka (lakukan di kedua server):**
   ```bash
   wget https://downloads.apache.org/kafka/3.6.0/kafka_2.13-3.6.0.tgz
   tar -xzf kafka_2.13-3.6.0.tgz
   cd kafka_2.13-3.6.0
   ```

2. **Buat UUID Cluster (Hanya *generate* sekali di salah satu server):**
   ```bash
   ./bin/kafka-storage.sh random-uuid
   # Simpan string UUID tersebut, misalnya: "MkU3OEVZOWRTY21P"
   ```

3. **Konfigurasi KRaft di Server 3 (`config/kraft/server.properties`):**
   ```properties
   node.id=1
   process.roles=broker,controller
   controller.quorum.voters=1@10.0.3.103:9093,2@10.0.3.104:9093
   listeners=PLAINTEXT://10.0.3.103:9092,CONTROLLER://10.0.3.103:9093
   advertised.listeners=PLAINTEXT://10.0.3.103:9092
   ```

4. **Konfigurasi KRaft di Server 4 (`config/kraft/server.properties`):**
   ```properties
   node.id=2
   process.roles=broker,controller
   controller.quorum.voters=1@10.0.3.103:9093,2@10.0.3.104:9093
   listeners=PLAINTEXT://10.0.3.104:9092,CONTROLLER://10.0.3.104:9093
   advertised.listeners=PLAINTEXT://10.0.3.104:9092
   ```

5. **Format Direktori Log & Eksekusi Kafka (Di kedua server):**
   ```bash
   # Eksekusi format storage MENGGUNAKAN UUID seragam dari langkah 2
   ./bin/kafka-storage.sh format -t MkU3OEVZOWRTY21P -c config/kraft/server.properties
   
   # Memulai service Kafka mode daemon
   ./bin/kafka-server-start.sh -daemon config/kraft/server.properties
   ```
   
Kini, blok fondasi data (*Database*, *Cache*, dan *Message Broker*) telah aktif dengan skema reliabilitas dan performa yang tinggi.
