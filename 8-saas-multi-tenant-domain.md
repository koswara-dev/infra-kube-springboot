# Detail Konfigurasi: Multi-Tenant SaaS — Penambahan Domain Kedua

Dokumen ini menjelaskan konfigurasi tambahan yang diperlukan ketika infrastruktur yang sama (5 server) harus melayani **klien/tenant kedua** dengan domain berbeda (`domain2.id` dan `api.domain2.id`) serta **IP Publik yang berbeda**.

Arsitektur fisiknya tetap sama — hanya lapisan *Edge* (FortiGate dan APISix di Server 2) yang dikonfigurasi ulang untuk mengenal dan memproses trafik dari domain baru.

---

## Gambaran Arsitektur SaaS Multi-Domain

```text
[ Tenant 1 Browser ]           [ Tenant 2 Browser ]
        │                               │
        │ domain.id                     │ domain2.id
        │ (IP Publik 1)                 │ (IP Publik 2)
        ▼                               ▼
┌───────────────────────────────────────────────────────┐
│              FORTIGATE (Firewall)                     │
│                                                       │
│  VIP 1: IP_Publik_1 → 10.0.3.102 (port 80/443)       │
│  VIP 2: IP_Publik_2 → 10.0.3.102 (port 80/443)       │
└─────────────────────────┬─────────────────────────────┘
                          │ (Kedua VIP di-forward ke Server 2 yang sama)
                          ▼
┌───────────────────────────────────────────────────────┐
│         SERVER 2 (10.0.3.102) — APISix Edge           │
│                                                       │
│  Route: domain.id       →  Nginx Tenant 1 (:8081)    │
│  Route: api.domain.id   →  K8s Spring Boot (:32081)  │
│  Route: domain2.id      →  Nginx Tenant 2 (:8082)    │
│  Route: api.domain2.id  →  K8s Spring Boot (:32081)  │
│                            (Namespace / Header Tenant)│
└─────────────────────────┬─────────────────────────────┘
                          │
                          ▼
         SERVER 1 (10.0.3.101) — Kubernetes
         (Pod Spring Boot melayani semua tenant
          via header X-Tenant-ID)
```

---

## A. Konfigurasi FortiGate — VIP Kedua

Karena IP Publik 2 berbeda, tambahkan satu set **Virtual IP** baru di FortiGate yang memetakan IP Publik 2 ke *Server 2 internal yang sama* (`10.0.3.102`).

1. **Buat VIP HTTP untuk IP Publik 2:**
   Masuk ke **Policy & Objects → Virtual IPs → Create New**:
   - **Name:** `VIP_APISix_HTTP_Tenant2`
   - **External IP:** `IP_Publik_2` (misalnya `203.0.113.20`)
   - **Mapped IP:** `10.0.3.102`
   - **Port Forwarding:** Enable, Protocol `TCP`, External Port `80`, Map Port `80`

2. **Buat VIP HTTPS untuk IP Publik 2:**
   - **Name:** `VIP_APISix_HTTPS_Tenant2`
   - **External IP:** `IP_Publik_2`
   - **Mapped IP:** `10.0.3.102`
   - **Port Forwarding:** Enable, Protocol `TCP`, External Port `443`, Map Port `443`

3. **Tambahkan kedua VIP baru ke Firewall Policy yang sudah ada** (`Allow_Inbound_Web`):
   Edit policy tersebut, lalu tambahkan `VIP_APISix_HTTP_Tenant2` dan `VIP_APISix_HTTPS_Tenant2` ke dalam kolom **Destination**.

---

## B. Konfigurasi APISix — Route & SSL Domain Kedua

### B.1. Tambahkan Sertifikat SSL untuk Domain Kedua

Daftarkan sertifikat TLS domain kedua (didapat dari Let's Encrypt) ke APISix:

```bash
curl -X POST http://127.0.0.1:9180/apisix/admin/ssl/2 \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "cert": "<isi_dari_cert_domain2.pem>",
    "key": "<isi_dari_privkey_domain2.pem>",
    "snis": ["domain2.id", "www.domain2.id", "api.domain2.id"]
}'
```

### B.2. Route Frontend Tenant 2 (`domain2.id`)

Mengarahkan ke Nginx *container* khusus Tenant 2 yang melayani build ReactJS-nya di port `8082`:

```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-frontend-tenant2 \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/*",
    "host": "domain2.id",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "127.0.0.1:8082": 1
        }
    }
}'
```

### B.3. Route Backend Tenant 2 (`api.domain2.id`)

Meneruskan ke *endpoint* Spring Boot yang sama (`10.0.3.101:32081`), namun menyuntikkan **header identifikasi tenant** `X-Tenant-ID` agar Spring Boot tahu request ini berasal dari Tenant 2:

```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-backend-tenant2 \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/*",
    "host": "api.domain2.id",
    "plugins": {
        "cors": {
            "allow_origins": "https://domain2.id",
            "allow_methods": "**",
            "allow_headers": "**",
            "expose_headers": "**",
            "max_age": 3600,
            "allow_credential": true
        },
        "proxy-rewrite": {
            "headers": {
                "set": {
                    "X-Tenant-ID": "tenant2"
                }
            }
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

> **Catatan:** Header `X-Tenant-ID: tenant2` disisipkan oleh APISix di level Gateway. Dengan demikian, kode Spring Boot tidak perlu mengetahui asal domain — cukup membaca header `X-Tenant-ID` untuk menentukan konteks data (*schema*, *namespace*, dll).

---

## C. Keycloak — Realm Terpisah per Tenant

Untuk memisahkan autentikasi antar tenant secara bersih (pengguna Tenant 1 tidak bisa login ke Tenant 2), buat **Realm terpisah** di Keycloak yang sama.

1. **Login ke Keycloak Admin Console** (`https://api.domain.id/auth/`).
2. Buat **Realm baru** bernama `realm_tenant2`.
3. Buat **Client** baru bernama `react-frontend-tenant2`:
   - **Valid Redirect URIs:** `https://domain2.id/*`
   - **Web Origins:** `https://domain2.id`
4. Route auth Keycloak untuk Tenant 2 di APISix (jika diekspos):

```bash
curl -X PUT http://127.0.0.1:9180/apisix/admin/routes/route-keycloak-tenant2 \
-H 'X-API-KEY: edd1c9f034335f136f87ad84b625c8f1' -d '
{
    "uri": "/auth/realms/realm_tenant2/*",
    "host": "api.domain2.id",
    "upstream": {
        "type": "roundrobin",
        "nodes": {
            "127.0.0.1:8080": 1
        }
    }
}'
```

---

## D. Nginx — Container ReactJS Tenant 2 (Server 2)

*Build* dan jalankan Nginx *container* terpisah untuk aset statis Tenant 2 di Server 2. Ini memastikan tampilan dan versi UI dapat berbeda per tenant.

```bash
docker run -d \
  --name react-frontend-tenant2-nginx \
  -p 8082:80 \
  -v /var/www/react-tenant2:/usr/share/nginx/html \
  -v /opt/nginx/default.conf:/etc/nginx/conf.d/default.conf \
  --restart always \
  nginx:alpine
```

File `.env.production` untuk proyek ReactJS Tenant 2:
```env
VITE_API_BASE_URL=https://api.domain2.id
VITE_KEYCLOAK_URL=https://api.domain2.id/auth
VITE_KEYCLOAK_REALM=realm_tenant2
VITE_KEYCLOAK_CLIENT_ID=react-frontend-tenant2
```

---

## E. Spring Boot — Penanganan Multi-Tenant

Spring Boot membaca header `X-Tenant-ID` (yang disuntikkan oleh APISix) untuk menentukan konteks tenant. Implementasikan *interceptor* atau *filter* berikut:

```java
// TenantInterceptor.java
@Component
public class TenantInterceptor implements HandlerInterceptor {
    @Override
    public boolean preHandle(HttpServletRequest request, 
                             HttpServletResponse response, Object handler) {
        String tenantId = request.getHeader("X-Tenant-ID");
        if (tenantId == null || tenantId.isBlank()) {
            tenantId = "tenant1"; // default tenant
        }
        TenantContext.setCurrentTenant(tenantId);
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response,
                                Object handler, Exception ex) {
        TenantContext.clear(); // Bersihkan context setelah selesai
    }
}
```

```java
// TenantContext.java
public class TenantContext {
    private static final ThreadLocal<String> CONTEXT = new ThreadLocal<>();

    public static void setCurrentTenant(String tenant) { CONTEXT.set(tenant); }
    public static String getCurrentTenant() { return CONTEXT.get(); }
    public static void clear() { CONTEXT.remove(); }
}
```

Gunakan `TenantContext.getCurrentTenant()` di *repository* atau *service layer* untuk menentukan *schema* database, *namespace* cache Redis, atau topik Kafka yang tepat per tenant.

---

## F. Ringkasan Komponen yang Berubah

| Komponen | Perubahan untuk Tenant 2 |
| --- | --- |
| **FortiGate** | Tambah VIP baru untuk IP Publik 2 → `10.0.3.102` |
| **APISix** | Tambah SSL, Route Frontend & Backend baru untuk `domain2.id` |
| **Keycloak** | Buat Realm baru `realm_tenant2` + Client baru |
| **Nginx (Server 2)** | Jalankan container baru di port `8082` |
| **ReactJS** | Build ulang dengan `.env` berbeda per tenant |
| **Spring Boot** | Baca header `X-Tenant-ID`, pisahkan konteks data per tenant |
| **Server 1-5** | Tidak ada perubahan fisik, semua berbagi infrastruktur yang sama |
