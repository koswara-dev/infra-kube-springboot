# Detail Konfigurasi 7: Integrasi DevSecOps & Audit

Dokumen ini berisi panduan teknis untuk mengimplementasikan lapisan keamanan (*Security*) mulai dari proses pengembangan (*Shift-Left*), keamanan kontainer di dalam infrastruktur, perlindungan gateway terluar, hingga memusatkan semua pencatatan (*Centralized Audit Logging*) dari kelima server.

## 7.1. Shift-Left Security di Pipeline CI/CD

Mengamankan kode sejak fase pengembangan sebelum *image* di-*build* dan di-*push* ke *registry*. Anda bisa menambahkan langkah berikut pada GitLab CI atau GitHub Actions.

### A. SAST (Static Application Security Testing)
Gunakan SonarQube untuk menganalisis kode sumber Spring Boot (Java) dan ReactJS (JS/TS) terhadap potensi *bugs* dan *vulnerability* (CVE).
```yaml
# Contoh untuk Gitlab CI (job sonar-scan)
sast_scan:
  stage: test
  image: sonarsource/sonar-scanner-cli
  script:
    - sonar-scanner -Dsonar.projectKey=ms-transaksi -Dsonar.host.url=http://sonarqube.internal
```

### B. Dependency Check (SCA)
Memastikan pustaka eksternal (pihak ketiga) aman dari kerentanan publik.
- **Java (Spring Boot):** Gunakan plugin *OWASP Dependency-Check* pada file `pom.xml` (Maven) atau `build.gradle`.
- **JS (ReactJS):** Tambahkan eksekusi `npm audit --audit-level=high` di dalam *pipeline* CI. Jika ada hasil yang kritis, maka status CI akan menjadi *Failed*.

## 7.2. Keamanan Image Container & Kube Cluster

### A. Pemindaian Image Menggunakan Trivy
Sebelum *image* Docker dari *microservices* di-*deploy* ke Server 1/5, pindai dahulu menggunakan Trivy.
```bash
# Menjalankan trivy di pipeline
trivy image --severity HIGH,CRITICAL registry.internal/ms-transaksi:v1.0.0
```
*(Wajibkan pipeline gagal jika ditemukan kerentanan level HIGH atau CRITICAL).*

### B. Network Policies di Kubernetes (Server 1 & 5)
Implementasikan *Zero Trust Network* menggunakan CNI seperti Calico. Batasi interaksi komunikasi antarpod agar sebuah celah di satu *microservice* tidak menjalar ke *microservice* lain.

```yaml
# Contoh network-policy.yaml: Hanya izinkan Pod API Gateway (APISix Ingress/NodePort) 
# mengakses ms-transaksi di port 8080.
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-gateway-only
  namespace: microservices
spec:
  podSelector:
    matchLabels:
      app: ms-transaksi
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: apisix-namespace
    ports:
    - protocol: TCP
      port: 8080
```

## 7.3. Perlindungan Edge Gateway di APISix (Server 2)

APISix memiliki beragam *plugin* krusial yang bisa diaktifkan secara dinamis (tanpa perlu *restart* server) untuk mengamankan perimeter depan.

### A. Rate Limiting (Mencegah DDoS & Brute Force)
Batasi jumlah *request* yang masuk ke API agar *database* dan *microservice* tidak terbebani secara massal.
```json
// Eksekusi curl untuk patch plugin "limit-req" ke route yang ada
"plugins": {
    "limit-req": {
        "rate": 10,        // Maksimal 10 request per detik per client IP
        "burst": 5,        // Toleransi lonjakan sesaat: 5 request
        "rejected_code": 429
    }
}
```

### B. Web Application Firewall (WAF) via Coraza
APISix dapat diintegrasikan dengan *Coraza WAF* yang mematuhi OWASP Core Rule Set (menangkal SQL Injection, XSS, dll).
```json
"plugins": {
    "coraza-filter": {
        "conf": {
            "directives_map": {
                "default": ["SecRuleEngine On", "Include @owasp_crs/*.conf"]
            },
            "default_directives": "default"
        }
    }
}
```

## 7.4. Centralized Logging & Audit (ELK / Grafana Loki)

Log audit sistem tersebar di kelima server. Kita wajib menarik seluruh data ini ke dalam satu *platform* (misal Elasticsearch atau Loki).

### A. Mengirim Access Log APISix (Server 2)
Aktifkan plugin `kafka-logger` di APISix untuk langsung membuang log HTTP ke broker Kafka (Server 3 & 4) untuk kemudian diserap oleh Logstash.
```json
"plugins": {
    "kafka-logger": {
        "broker_list": {
            "10.0.3.103:9092": 1,
            "10.0.3.104:9092": 1
        },
        "kafka_topic": "apisix_access_logs",
        "name": "kafka-logger"
    }
}
```

### B. Pengumpulan Log Kube Microservices (Server 1 & 5)
Di cluster Kubernetes, *deploy* **Fluent Bit** atau **Filebeat** sebagai *DaemonSet*. Ini menjamin Fluent Bit otomatis terinstal di Server 1 maupun saat terjadi penambahan pod di Server 5. Fluent Bit akan membaca `/var/log/containers/*.log` dan mengirimkannya ke sentral log secara *real-time*.

### C. Pemantauan Audit Keycloak dan PostgreSQL (Server 2, 3, 4)
- **Keycloak:** Di bagian *Admin Console -> Realm Settings -> Events*, aktifkan *Login Event* dan *Admin Event* untuk mencatat jejak akses user (gagal login, password reset).
- **PostgreSQL:** Pada file `postgresql.conf`, atur nilai `log_min_duration_statement` untuk mencatat kueri yang lambat (*slow queries*). Pasang *agent* pembaca log (seperti Promtail) di Server 3 dan 4 untuk menelan *syslog* tersebut.

Dengan eksekusi langkah ketujuh ini, arsitektur Anda akan dilengkapi tameng pertahanan yang berlapis (*defense-in-depth*) dan memiliki visibilitas total (*observability*) melalui sebuah *dashboard* audit tunggal.
