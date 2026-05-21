# Detail Konfigurasi 4: Setup API Gateway & Keamanan (Server 2)

Dokumen ini menjelaskan detail cara melakukan *setup* **Apache APISix** (sebagai API Gateway dan *Reverse Proxy*) serta **Keycloak** (sebagai *Identity and Access Management*) pada **Server 2** (`10.0.3.102`).

Server 2 bertugas menampung IP publik dari FortiGate, menangani TLS/SSL, dan mengurus validasi pengguna serta aturan CORS sebelum *request* diteruskan masuk ke Kubernetes di Server 1.

## 4.1. Instalasi dan Setup Keycloak

Kita menggunakan Keycloak berbasis Docker. Pastikan Docker dan Docker Compose sudah terinstal di Server 2.

1. **Jalankan Keycloak via Docker Compose:**
   Buat file `docker-compose.yml`:
   ```yaml
   version: '3'
   services:
     keycloak:
       image: quay.io/keycloak/keycloak:23.0
       environment:
         KC_DB: postgres # Menyambung ke DB Server 3
         KC_DB_URL: jdbc:postgresql://10.0.3.103:5432/keycloak
         KC_DB_USERNAME: keycloak
         KC_DB_PASSWORD: password_db_keycloak
         KEYCLOAK_ADMIN: admin
         KEYCLOAK_ADMIN_PASSWORD: admin_password_kuat
         KC_HOSTNAME: api.domain.id # Domain Publik
         KC_PROXY: edge
       ports:
         - "8080:8080"
       command: start --optimized
   ```
   *(Jalankan `docker-compose up -d`. Catatan: Anda perlu menjalankan build keycloak di production, atau ganti `start --optimized` dengan `start-dev` untuk development awal).*

2. **Setup Realm dan Client:**
   - Login ke Keycloak Admin Console.
   - Buat **Realm** baru (misal: `realm_anda`).
   - Buat **Client** untuk frontend ReactJS (misal: `react-frontend`) dengan `Public` *access type* dan konfigurasikan *Valid Redirect URIs* ke `https://domain.id/*` atau `https://*.domain.id/*`.
   - Buat satu user test di bagian *Users*.

## 4.2. Instalasi Apache APISix

Gunakan etcd sebagai *datastore* untuk APISix. Instalasi disarankan menggunakan Docker Compose dari repositori resmi APISix. 

1. **Konfigurasi Listen Ports APISix:**
   Pastikan APISix listen di port `80` (HTTP) dan `443` (HTTPS) karena ia adalah *Edge Gateway* yang berhubungan dengan NAT dari FortiGate.
   ```yaml
   # Contoh cuplikan service apisix di docker-compose
   apisix:
     image: apache/apisix:3.7.0-debian
     restart: always
     ports:
       - "80:9080"      # Mapping HTTP
       - "443:9443"     # Mapping HTTPS
   ```

2. **Integrasi Sertifikat SSL Sentral:**
   Gunakan APISix Admin API untuk mendaftarkan sertifikat TLS (contoh dari Let's Encrypt).
   ```bash
   curl -X POST http://127.0.0.1:9180/apisix/admin/ssl/1 \
   -H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
   {
       "cert": "<isi_dari_cert.pem>",
       "key": "<isi_dari_privkey.pem>",
       "snis": ["domain.id", "www.domain.id", "api.domain.id"]
   }'
   ```
   *(Penting: Isi `cert` dan `key` dengan string konten file sertifikat Anda).*

## 4.3. Konfigurasi Routing (Virtual Hosts) di APISix

Kita perlu membuat *Route* di APISix untuk mengarahkan trafik Frontend dan Backend.

### 4.3.1. Route Frontend (`domain.id`)
Mengarahkan *request* Frontend ke web server lokal (misal Nginx di Server 2 yang melayani statis ReactJS pada port `8081`).
```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-frontend \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/*",
    "host": "domain.id",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "127.0.0.1:8081": 1
        }
    }
}'
```

### 4.3.2. Route Backend (`api.domain.id`)
Meneruskan trafik API ke layanan Kubernetes (Spring Boot) di Server 1 (`10.0.3.101`). Di *route* ini kita akan mengaktifkan **plugin CORS**.

```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-backend \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/*",
    "host": "api.domain.id",
    "plugins": {
        "cors": {
            "allow_origins": "https://domain.id",
            "allow_methods": "**",
            "allow_headers": "**",
            "expose_headers": "**",
            "max_age": 3600,
            "allow_credential": true
        }
    },
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "10.0.3.101:32081": 1 
        }
    }
}'
```
*(Asumsi 32081 adalah NodePort dari service Spring Boot Anda)*

### 4.3.3. Route Keycloak Auth (`api.domain.id/auth/*`)
Mengekspos *endpoint* auth Keycloak di belakang domain API yang sama (untuk registrasi/login):
```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-keycloak \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/auth/*",
    "host": "api.domain.id",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "127.0.0.1:8080": 1
        }
    }
}'
```

## 4.4. Ekstra: Integrasi Validasi Keycloak di Level APISix

Alih-alih melakukan validasi token JWT di setiap *microservice* Spring Boot secara mandiri, Anda dapat menggunakan *plugin* `openid-connect` pada APISix. APISix akan memblokir request tanpa JWT (atau JWT kedaluwarsa) di level gerbang/gateway.

Untuk mengaktifkannya, *patch* konfigurasi `route-backend`:
```json
"plugins": {
    "openid-connect": {
        "client_id": "react-frontend",
        "client_secret": "<rahasia_client_anda>",
        "discovery": "https://api.domain.id/auth/realms/realm_anda/.well-known/openid-configuration",
        "bearer_only": true,
        "realm": "realm_anda"
    },
    "cors": {
        ...
    }
}
```
*(Pengaturan ini akan menyederhanakan konfigurasi Spring Security pada Spring Boot nantinya karena Gateway telah mengambil alih peran sekuritas awal).*
