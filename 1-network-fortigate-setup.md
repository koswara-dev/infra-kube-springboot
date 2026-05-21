# Detail Konfigurasi 1: Persiapan Jaringan dan Server Dasar

Dokumen ini menjelaskan langkah-langkah pengaturan awal IP lokal (statis) pada kelima server (Ubuntu/Linux) dan konfigurasi *Port Forwarding (Virtual IP)* pada perangkat Firewall FortiGate.

## 1.1. Konfigurasi IP Statis (Server 1 - Server 5)

Pastikan kelima mesin server Anda berjalan dengan sistem operasi Linux yang kompatibel (misal: Ubuntu 22.04 LTS).

Gunakan `Netplan` untuk mengatur IP statis pada masing-masing mesin. Edit file YAML pada direktori `/etc/netplan/` (contoh: `00-installer-config.yaml`).

**Contoh Konfigurasi untuk Server 1 (`10.0.3.101`):**
```yaml
network:
  ethernets:
    eth0:
      dhcp4: no
      addresses:
        - 10.0.3.101/24
      routes:
        - to: default
          via: 10.0.3.1 # Ganti dengan IP Gateway jaringan / FortiGate Anda
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
  version: 2
```

Terapkan pengaturan pada masing-masing server dengan menjalankan:
```bash
sudo netplan apply
```
*(Ulangi pola konfigurasi di atas untuk Server 2 `10.0.3.102`, Server 3 `10.0.3.103`, Server 4 `10.0.3.104`, dan Server 5 `10.0.3.105`).*

## 1.2. Konfigurasi NAT / Port Forwarding di FortiGate

Karena arsitektur kita mengharuskan seluruh *traffic* web dari internet (HTTP/HTTPS) masuk secara terpusat ke **Server 2 (APISix Gateway)**, kita harus membuat **Virtual IP (VIP)** di FortiGate.

1. **Login ke Web GUI FortiGate Admin.**
2. **Buat Virtual IP (VIP):**
   Arahkan menu ke **Policy & Objects** -> **Virtual IPs** -> **Create New** -> **Virtual IP**.
   - **Name:** `VIP_APISix_HTTP`
   - **Interface:** `wan1` *(Pilih antarmuka internet publik Anda)*
   - **External IP Address/Range:** `IP_Publik_Anda` (contoh: `203.0.113.10`)
   - **Mapped IP Address/Range:** `10.0.3.102` (IP Internal Server 2)
   - **Port Forwarding:** `Enable`
   - **Protocol:** `TCP`
   - **External Service Port:** `80`
   - **Map to IPv4 Port:** `80`

   *(Ulangi proses ini untuk membuat satu VIP lagi bernama `VIP_APISix_HTTPS` dengan external/mapped port `443`).*

3. **Satukan VIP ke dalam VIP Group (Opsional untuk kerapian rule):**
   - Masuk ke **Virtual IPs**, pilih tab **Virtual IP Group**, buat grup baru misalnya `VIP_Group_WebGateway`.
   - Masukkan kedua VIP (HTTP dan HTTPS) yang baru saja dibuat ke dalam *Members* grup ini.

4. **Buat Firewall Policy untuk Mengizinkan Trafik Masuk:**
   Arahkan menu ke **Policy & Objects** -> **Firewall Policy** -> **Create New**.
   - **Name:** `Allow_Inbound_Web`
   - **Incoming Interface:** `wan1` (Antarmuka publik)
   - **Outgoing Interface:** `internal` / `lan` (Zona letak Server 2)
   - **Source:** `all`
   - **Destination:** Pilih VIP Group yang dibuat (`VIP_Group_WebGateway`)
   - **Schedule:** `always`
   - **Service:** `HTTP`, `HTTPS`
   - **Action:** `ACCEPT`
   - **NAT:** `Disable` *(NAT masquerade tidak diperlukan untuk ingress bila destinasi sudah menggunakan VIP)*
   - **Log Allowed Traffic:** `All Sessions` (Dianjurkan dihidupkan untuk analisis trafik WAF/Auditing)

5. **Simpan (*Save*)** untuk menerapkan *policy*.

Setelah menyelesaikan langkah ini, maka FortiGate akan merutekan trafik dari `http://domain.id` dan `https://domain.id` langsung menuju ke pintu gerbang APISix (`10.0.3.102`).
