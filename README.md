# Panduan Infrastruktur Kube & Spring Boot

Repositori ini menyimpan rancangan arsitektur dan konfigurasi untuk ekosistem 5 server yang mencakup Kubernetes, Spring Boot Microservices, APISix, Keycloak, Kafka, dan database.

> **Catatan:** File README ini hanya berisi **urutan dan garis besar implementasi konfigurasi**. Detail spesifik (seperti perintah bash, file YAML, script, dsb.) tersedia pada file terpisah yang ditautkan di setiap langkah.

## Urutan Konfigurasi

Berikut adalah urutan langkah yang direkomendasikan untuk membangun infrastruktur ini dari nol:

### 1. Persiapan Jaringan & Server
> 📄 Detail: [1-network-fortigate-setup.md](./1-network-fortigate-setup.md)

* Atur IP internal untuk Server 1 hingga Server 5 (`10.0.3.101` - `10.0.3.105`).
* Konfigurasi NAT dan *Port Forwarding* di **FortiGate** untuk meneruskan trafik publik (Port `80` dan `443`) ke IP Server 2 (`10.0.3.102`).

### 2. Setup Data Layer & Messaging (Server 3 & 4)
> 📄 Detail: [2-database-kafka-setup.md](./2-database-kafka-setup.md)

* Instalasi **PostgreSQL** Primary (Server 3) dan Replica (Server 4) beserta konfigurasinya.
* Instalasi **Redis** Cache (Server 3).
* Instalasi dan *clustering* **Kafka** (KRaft Mode) pada Server 3 dan 4.

### 3. Inisialisasi Kubernetes (Server 1 & 5)
> 📄 Detail: [3-kubernetes-setup.md](./3-kubernetes-setup.md)

* Instalasi *control-plane* dan *worker node* utama Kubernetes pada Server 1 (`10.0.3.101`).
* Gabungkan Server 5 (`10.0.3.105`) sebagai *Secondary Worker* khusus *autoscale*.
* Berikan label dan *taint* (`role=autoscale`) pada Server 5 agar terisolasi khusus untuk lonjakan trafik.

### 4. Setup API Gateway & Keamanan (Server 2)
> 📄 Detail: [4-apisix-keycloak-setup.md](./4-apisix-keycloak-setup.md)

* Instalasi dan setup *realm* pada **Keycloak** untuk autentikasi terpusat.
* Instalasi **APISix** dan konfigurasikan *routing* untuk `domain.id` (Frontend) dan `api.domain.id` (Backend).
* Aktifkan SSL tersentralisasi dan *plugin CORS* di APISix.

### 5. Deployment Frontend (ReactJS)
> 📄 Detail: [5-reactjs-deployment.md](./5-reactjs-deployment.md)

* Konfigurasikan file `.env` ReactJS agar *base URL* mengarah ke API Gateway.
* *Build production* kode ReactJS.
* Siapkan web server statis (Nginx *container*) di Server 2 untuk menyajikan *build* aplikasi.

### 6. Deployment Microservices & Autoscaling
> 📄 Detail: [6-springboot-autoscaling.md](./6-springboot-autoscaling.md)

* Sesuaikan `application.yml` pada Spring Boot untuk mengenali IP *proxy* dan integrasi token Keycloak.
* Konfigurasi `requests` dan `limits` Kubernetes untuk 5 microservices Spring Boot.
* Setup **HPA (Horizontal Pod Autoscaler)** untuk utilisasi CPU/RAM dan **KEDA** untuk antrean *event* Kafka.
* Terapkan *tolerations* dan *nodeAffinity* agar *scale-up* berjalan secara otomatis ke Server 5 tanpa *cold-start*.

### 7. Integrasi DevSecOps & Audit
> 📄 Detail: [7-devsecops-monitoring.md](./7-devsecops-monitoring.md)

* Gabungkan pemindaian keamanan (SAST, Dependency Check) ke dalam *pipeline* CI/CD.
* Terapkan *Network Policies* dan pemindaian *image container* (*Trivy/Clair*) sebelum *deploy*.
* Aktifkan perlindungan WAF dan *Rate Limiting* di APISix.
* Konfigurasi pengumpulan log terpusat (*Centralized Audit Logging*) dari APISix, Keycloak, Spring Boot, dan PostgreSQL.

---

## Struktur File

| File | Deskripsi |
| --- | --- |
| [infra-kube-springboot.md](./infra-kube-springboot.md) | Rancangan konsep, arsitektur, dan diagram lengkap |
| [1-network-fortigate-setup.md](./1-network-fortigate-setup.md) | IP Statis (Netplan) & NAT/VIP FortiGate |
| [2-database-kafka-setup.md](./2-database-kafka-setup.md) | PostgreSQL Replikasi, Redis, Kafka KRaft |
| [3-kubernetes-setup.md](./3-kubernetes-setup.md) | Kubernetes Master (Server 1) & Worker Autoscale (Server 5) |
| [4-apisix-keycloak-setup.md](./4-apisix-keycloak-setup.md) | APISix Routing, SSL, CORS & Keycloak IAM |
| [5-reactjs-deployment.md](./5-reactjs-deployment.md) | Build ReactJS & Deploy via Nginx di Server 2 |
| [6-springboot-autoscaling.md](./6-springboot-autoscaling.md) | Spring Boot YAML, HPA, KEDA & Node Affinity |
| [7-devsecops-monitoring.md](./7-devsecops-monitoring.md) | SAST, WAF, Network Policies & Centralized Logging |
| [8-saas-multi-tenant-domain.md](./8-saas-multi-tenant-domain.md) | SaaS Multi-Tenant: domain2.id + IP Publik kedua (FortiGate, APISix, Keycloak, Spring Boot) |
