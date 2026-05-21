Dengan menambahkan **Frontend ReactJS** dan domain khusus (`domain.id` untuk frontend dan `api.domain.id` untuk backend API), arsitektur 4 server kita akan bergeser menjadi lebih profesional dan siap produksi.

**APISix (Server 2)** akan memegang peranan krusial di sini. Ia tidak hanya bertindak sebagai API Gateway, melainkan juga sebagai **Reverse Proxy** utama yang mengatur *routing* domain (Virtual Hosts), mengurus sertifikat SSL (HTTPS), dan menangani masalah **CORS (Cross-Origin Resource Sharing)** antara ReactJS dan Spring Boot.

Berikut adalah pembaruan cetak biru distribusi komponen dan konfigurasinya:

---

## 1. Pembaruan Distribusi Komponen (5 Server dengan Frontend)

| Nama Server | IP Internal | Komponen Terinstal | Peran Terhadap Domain & Frontend |
| --- | --- | --- | --- |
| **Server 1** | `10.0.3.101` | • Kubernetes Master/Worker

• Spring Boot Microservice | **Compute Backend**

Menerima *traffic* internal terenkripsi dari APISix melalui NodePort/Ingress. |
| **Server 2** | `10.0.3.102` | • **APISix API Gateway**

• Keycloak (IAM)

• **Production Build ReactJS** (Nginx/Static) | **Edge & Security Layer (Pintu Gerbang Utama)**

• Di-NAT dari IP Publik **FortiGate** yang diarahkan oleh DNS `domain.id` dan `api.domain.id`. 

• Menampung file statis ReactJS (bisa di-host via Nginx lokal atau langsung di dalam APISix). |
| **Server 3** | `10.0.3.103` | • PostgreSQL (Primary)

• Redis Cache

• Kafka (Broker 1) | **Primary Data & State** (Tidak berubah, aman di private network). |
| **Server 4** | `10.0.3.104` | • PostgreSQL (Replica)

• Kafka (Broker 2) | **Failover & Read-Replica** (Tidak berubah, aman di private network). |
| **Server 5** | `10.0.3.105` | • **Kubernetes Secondary Worker**

• Node Selector: `role=autoscale`

• Metrics Server Agent | **Kube Secondary — Autoscaler Active**

• Dedicated *scale-out* node yang selalu dalam kondisi **aktif & siap** (*prepared*) menerima Pod baru dari HPA/KEDA tanpa *cold-start*.

• Tidak menerima *workload* statis — hanya menerima Pod yang di-*schedule* oleh HPA/KEDA saat terjadi lonjakan beban. |

---

## 2. Arsitektur Routing Domain & Arus Data

Semua *traffic* dari internet (port 80/443) wajib masuk ke **FortiGate** (sebagai pemegang IP Publik) terlebih dahulu, kemudian diteruskan (NAT/Port Forwarding) ke **Server 2** (`10.0.3.102`):

```text
                           [ USER BROWSER ]
                                  │
         ┌────────────────────────┴────────────────────────┐
         ▼ (Request ke domain.id / api.domain.id)          ▼ 
┌───────────────────────────────────────────────────────────────────────────────────────┐
│                                FORTIGATE (Firewall)                                   │
│                        (Memegang IP Publik, NAT/Port Forwarding)                      │
└─────────────────────────────────────────┬─────────────────────────────────────────────┘
                                          │ (Forward port 80/443 ke 10.0.3.102)
┌─────────────────────────────────────────▼─────────────────────────────────────────────┐
│                       SERVER 2 (10.0.3.102) - Edge / APISix                           │
│                                                                                       │
│  ┌───────────────────────────────┐                 ┌───────────────────────────────┐  │
│  │     Virtual Host Frontend     │                 │      Virtual Host Backend     │  │
│  │          (domain.id)          │                 │       (api.domain.id)         │  │
│  ├───────────────────────────────┤                 ├───────────────────────────────┤  │
│  │ Melayani file statis ReactJS  │                 │ APISix Route:                 │  │
│  │ (HTML, CSS, JS bundle)        │                 │ - Cek Validasi JWT Keycloak   │  │
│  └───────────────────────────────┘                 │ - Suntik Header CORS          │  │
│                                                    └───────────────┬───────────────┘  │
└────────────────────────────────────────────────────────────────────┼──────────────────┘
                                                                     │
                                                                     ▼ (Forward ke Server 1 - 10.0.3.101)
                                                     ┌───────────────┴───────────────┐
                                                     │    SERVER 1 (Kube Cluster)    │
                                                     │  ┌─────────────────────────┐  │
                                                     │  │ Pod Spring Boot         │  │
                                                     │  └─────────────────────────┘  │
                                                     └───────────────────────────────┘

```

---

## 3. Langkah Konfigurasi Integrasi

### A. Konfigurasi di APISix (Server 2)

Anda perlu membuat 2 Route/Service utama di APISix untuk memisahkan traffic:

#### 1. Route Frontend (`domain.id`)

* **Host:** `domain.id` dan `www.domain.id`
* **Upstream:** Arahkan ke web server lokal (misal Nginx di Server 2 pada port `8080`) yang bertugas melayani folder `dist/` atau `build/` dari hasil `npm run build` ReactJS Anda.

#### 2. Route Backend (`api.domain.id`)

* **Host:** `api.domain.id`
* **Upstream:** Arahkan ke IP Server 1 beserta NodePort Spring Boot Anda (misal `10.0.3.101:32081`).
* **Plugins yang Wajib Diaktifkan:**
* **`cors`:** Aktifkan plugin CORS di APISix agar ReactJS dari `domain.id` diizinkan mengambil data dari `api.domain.id`. Anda tidak perlu lagi melakukan konfigurasi `@CrossOrigin` di level kode Spring Boot.
* **`openid-connect` (Optional):** Jika Anda ingin APISix memvalidasi token Keycloak secara langsung di pintu gerbang sebelum request menyentuh Spring Boot.



### B. Konfigurasi di Sisi Frontend ReactJS

Saat Anda melakukan *development* atau proses *build* pada ReactJS, pastikan Base URL API diarahkan ke domain API baru Anda.

Buat file `.env.production` di proyek ReactJS Anda:

```env
VITE_API_BASE_URL=https://api.domain.id
VITE_KEYCLOAK_URL=https://api.domain.id/auth

```

*(Catatan: Jika Keycloak diekspos melalui APISix, Anda bisa menggunakan sub-path seperti `/auth` agar Keycloak juga berada di bawah domain aman yang sama).*

### C. Pembaruan `application.yml` Spring Boot (Server 1)

Karena Spring Boot sekarang berada di balik reverse proxy APISix dengan domain asli, tambahkan konfigurasi agar Spring Boot mengenali header asli (seperti IP asli user dan protokol HTTPS asli) yang diteruskan oleh APISix:

```yaml
server:
  port: 8081
  forward-headers-strategy: framework # Mengenali X-Forwarded-For dan X-Forwarded-Proto

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          # Pastikan issuer match dengan domain publik tempat client login
          issuer-uri: https://api.domain.id/realms/realm_anda
          jwk-set-uri: http://10.0.3.102:8080/realms/realm_anda/protocol/openid-connect/certs 
          # ^ Jwk-set tetap menembak IP internal Server 2 agar komunikasi antar server cepat

```

---

## 4. Keuntungan Tambahan Arsitektur Ini

1. **Sentralisasi SSL/TLS:** Anda hanya perlu memasang sertifikat SSL (misal Let's Encrypt) di **Server 2**. Komunikasi dari user ke Server 2 terenkripsi HTTPS (`[https://domain.id](https://domain.id)` & `[https://api.domain.id](https://api.domain.id)`), sementara komunikasi internal dari Server 2 ke Server 1 & 3 bisa menggunakan HTTP biasa demi efisiensi performa jaringan lokal.
2. **Keamanan Kode Frontend:** Karena ReactJS dibuild menjadi static file di Server 2, tidak ada *source code* mentah yang terekspos. Server 1 (Kubernetes) benar-benar murni menjadi *black box* yang tidak memiliki IP publik.

---

## 5. Spesifikasi Minimal per Server

Berikut adalah rekomendasi spesifikasi minimal perangkat keras (VM / VPS) untuk menjalankan arsitektur ini pada skala produksi awal:

| Nama Server | IP Internal | vCPU | RAM | Storage (SSD) | Keterangan |
| --- | --- | --- | --- | --- | --- |
| **Server 1** (Kube + Spring Boot) | `10.0.3.101` | 4 Core | 8 GB | 50 GB | Kubernetes membutuhkan *resource* yang memadai untuk menjalankan Master komponen dan pod aplikasi dengan stabil. |
| **Server 2** (APISix + Keycloak + Frontend) | `10.0.3.102` | 2 Core | 4 GB | 30 GB | Keycloak (berbasis Java) membutuhkan alokasi RAM yang cukup signifikan (minimal 1-2GB *heap*), selebihnya untuk APISix. |
| **Server 3** (DB Primary + Redis + Kafka) | `10.0.3.103` | 4 Core | 8 GB | 100 GB | PostgreSQL dan Kafka membutuhkan I/O disk yang cepat dan kapasitas memori yang cukup agar *caching* optimal. |
| **Server 4** (DB Replica + Kafka) | `10.0.3.104` | 4 Core | 8 GB | 100 GB | Spesifikasi idealnya disamakan dengan Server 3 agar performa tidak jomplang ketika terjadi *failover* atau *read-heavy load*. |
| **Server 5** (Kube Secondary — Autoscaler Active) | `10.0.3.105` | 4 Core | 8 GB | 50 GB | Dedicated *scale-out* worker node. Selalu aktif (*pre-warmed*) agar Kubernetes Scheduler dapat langsung menempatkan Pod baru saat HPA/KEDA men-trigger *scale-up* tanpa *cold-start* delay. |

---

## 6. Rencana Autoscaling 5 Microservice Spring Boot

Untuk memastikan kelancaran performa saat beban tinggi dan efisiensi *resource* saat beban rendah, kita akan menerapkan strategi *autoscaling* pada 5 microservice Spring Boot di Kubernetes (**Server 1 sebagai Primary Worker** dan **Server 5 sebagai Secondary Worker — Autoscaler Active**).

### A. Komponen Autoscaling

1. **Horizontal Pod Autoscaler (HPA):**
   - **Metrik Dasar:** HPA akan diatur berdasarkan utilisasi CPU dan Memory. Contoh: Jika penggunaan CPU rata-rata melebihi 70%, HPA akan otomatis menambah replika Pod.
   - **Metrik Kustom (Prometheus Adapter):** Dapat dikonfigurasi untuk melakukan *scaling* berdasarkan jumlah request HTTP per detik (RPS) yang masuk ke masing-masing microservice.

2. **KEDA (Kubernetes Event-driven Autoscaling):**
   - Sangat krusial karena arsitektur kita menggunakan Kafka (di Server 3 & 4).
   - KEDA akan memantau *Consumer Lag* pada topik Kafka. Jika antrean pesan menumpuk, KEDA akan secara dinamis menambah Pod microservice (konsumer) untuk mempercepat pemrosesan, bahkan mendukung *scale-to-zero* saat tidak ada antrean pesan.

3. **Server 5 — Kube Secondary (Autoscaler Active):**
   - Server 5 di-*join* ke cluster Kubernetes sebagai **Worker Node** tambahan dengan label `role=autoscale` dan selalu dalam kondisi **aktif** (*pre-warmed*, tidak di-drain).
   - HPA dan KEDA secara otomatis akan men-*schedule* Pod baru ke Server 5 saat Server 1 mencapai kapasitas, berkat Kubernetes Scheduler yang mendeteksi ketersediaan node.
   - **Node Affinity / Taint Strategy:** Server 5 diberi *taint* khusus agar hanya Pod *autoscale-eligible* (yang memiliki `tolerations` sesuai) yang dijadwalkan di sini, menjaga Server 1 tidak kelebihan beban.

   ```yaml
   # Label & Taint pada Server 5 (kubectl apply)
   # kubectl label node server5 role=autoscale
   # kubectl taint nodes server5 dedicated=autoscale:NoSchedule
   ```

   ```yaml
   # Tolerations pada Deployment Microservice (agar bisa scale ke Server 5)
   tolerations:
     - key: "dedicated"
       operator: "Equal"
       value: "autoscale"
       effect: "NoSchedule"
   affinity:
     nodeAffinity:
       preferredDuringSchedulingIgnoredDuringExecution:
         - weight: 100
           preference:
             matchExpressions:
               - key: role
                 operator: In
                 values:
                   - autoscale
   ```

### B. Konfigurasi Resource Management

Syarat mutlak agar HPA berfungsi dengan baik adalah pendefinisian `requests` dan `limits` pada setiap *Deployment* kelima microservice tersebut:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m" # 0.25 vCPU
  limits:
    memory: "512Mi"
    cpu: "500m" # 0.5 vCPU
```

### C. Simulasi Alur Kerja Autoscaling (Dengan Server 5)

1. **Peningkatan Beban API:** User melakukan banyak aktivitas dari Frontend (ReactJS) via APISix. Traffic diteruskan ke Kubernetes.
2. **Trigger HPA:** Kubernetes Metrics Server mendeteksi Pod Spring Boot mencapai batas 70% CPU di Server 1. HPA menambah jumlah Pod. Kubernetes Scheduler melihat Server 5 (Kube Secondary) tersedia dan langsung menempatkan Pod baru di sana — **tanpa *cold-start*** karena Server 5 sudah aktif (*prepared*).
3. **Peningkatan Beban Background/Event:** Microservice A mengirim ribuan event ke Kafka. Microservice B bertugas memprosesnya. KEDA mendeteksi panjangnya antrean Kafka dan langsung men-*scale-up* Pod Microservice B, distribusinya menyebar ke Server 1 dan Server 5 sesuai ketersediaan kapasitas.
4. **Scale Down (Cooldown):** Setelah lonjakan berlalu dan metrik turun ke batas normal selama periode waktu tertentu (misal 5 menit), HPA dan KEDA akan perlahan mengurangi jumlah Pod. Pod di Server 5 dikosongkan terlebih dahulu (*evicted*), namun Node tetap aktif (*prepared*) untuk lonjakan berikutnya.

---

## 7. Rencana DevSecOps (Keamanan & Otomatisasi)

Sebagai DevSecOps, keamanan (Security) harus disisipkan di setiap fase mulai dari pengembangan, *deployment*, hingga operasional di keempat server.

### A. Keamanan Pipeline (Shift-Left Security)
- **SAST (Static Application Security Testing):** Mengintegrasikan alat seperti SonarQube di pipeline CI/CD (misal: GitLab CI atau GitHub Actions) untuk memindai kerentanan kode sumber pada Spring Boot dan ReactJS sebelum proses *build*.
- **Dependency/SCA Scanning:** Memastikan seluruh dependensi dan *library* pihak ketiga yang ditarik oleh Maven/Gradle (Spring Boot) dan NPM/Yarn (ReactJS) bebas dari kerentanan umum (CVE).

### B. Keamanan Kontainer & Kubernetes (Server 1)
- **Container Image Scanning:** Menggunakan *tools* seperti **Trivy** atau **Clair** untuk memindai *image* Docker dari microservice terhadap kelemahan OS atau pustaka sebelum *image* di-deploy ke Kubernetes.
- **Kubernetes Security Posture (CSPM):** Menjalankan **kube-bench** secara berkala untuk mengevaluasi apakah konfigurasi cluster Kubernetes sudah mematuhi standar keamanan *CIS Benchmarks*.
- **Network Policies:** Menerapkan regulasi jaringan internal Kubernetes (NetworkPolicy) untuk membatasi komunikasi antar Pod dengan prinsip *least privilege* (hanya Pod yang diizinkan yang bisa saling berkomunikasi).

### C. Keamanan Jaringan & API Gateway (Server 2)
- **Web Application Firewall (WAF):** Mengaktifkan *plugin* keamanan WAF (contoh: mengintegrasikan Coraza) di APISix untuk menangkal serangan-serangan web standar seperti OWASP Top 10 (SQL Injection, Cross-Site Scripting, dsb).
- **Rate Limiting & DDoS Protection:** Menerapkan pembatasan *request* (Rate Limit) dan *Circuit Breaker* di APISix untuk mencegah serangan DDoS (Distributed Denial of Service) serta mencegah matinya sistem akibat *overload*.
- **Hardening Keycloak:** Keycloak dikonfigurasi untuk mewajibkan **MFA (Multi-Factor Authentication)** atau *password policy* yang ketat, terutama untuk akun-akun dengan level administrator.

### D. Keamanan Data & Monitoring Audit (Server 3 & 4)
- **Data at Rest & Transit:** Memastikan data penting di PostgreSQL dienkripsi, baik di tingkat penyimpanan disk maupun transmisi antar server (mengaktifkan TLS untuk koneksi Database dan Kafka).
- **Centralized Audit Logging:** Mengumpulkan seluruh log akses dan log error dari APISix, Keycloak, Spring Boot, dan PostgreSQL ke dalam satu platform log terpusat (seperti ELK Stack, Splunk, atau Grafana Loki) untuk mempermudah audit keamanan dan pendeteksian anomali secara *real-time*.