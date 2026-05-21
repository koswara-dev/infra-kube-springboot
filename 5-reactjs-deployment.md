# Detail Konfigurasi 5: Deployment Frontend (ReactJS)

Dokumen ini berisi panduan untuk menyiapkan dan men-*deploy* aplikasi Frontend ReactJS Anda ke **Server 2**. Pada arsitektur ini, hasil *build* dari ReactJS akan dilayani oleh Nginx lokal di Server 2 (port `8081`), yang kemudian di-eskpos secara aman ke publik oleh APISix melalui *Virtual Host* `domain.id`.

## 5.1. Konfigurasi Environment Variable

Sebelum melakukan *build*, pastikan aplikasi ReactJS merujuk ke URL API dan Keycloak publik yang tepat (yaitu via domain yang di-manage oleh APISix).

Buat atau edit file `.env.production` di *root* direktori proyek ReactJS Anda:

```env
# Arahkan request API ke domain backend yang dilindungi APISix
VITE_API_BASE_URL=https://api.domain.id

# Arahkan ke endpoint auth Keycloak
VITE_KEYCLOAK_URL=https://api.domain.id/auth
VITE_KEYCLOAK_REALM=realm_anda
VITE_KEYCLOAK_CLIENT_ID=react-frontend
```
*(Catatan: Awalan `VITE_` digunakan jika Anda menggunakan Vite. Sesuaikan menjadi `REACT_APP_` jika Anda menggunakan Create React App).*

## 5.2. Proses Build Production

Jalankan perintah *build* di mesin *development* Anda atau secara otomatis melalui *pipeline* CI/CD:

```bash
npm install
npm run build
```

Perintah ini akan menghasilkan direktori `dist/` (untuk Vite) atau `build/` (untuk CRA) yang berisi seluruh aset statik (HTML, CSS, JS, dan gambar) yang siap tayang.

## 5.3. Deployment ke Server 2 dengan Nginx

File statik tersebut harus disalin ke **Server 2** (`10.0.3.102`). Kita akan menggunakan *container* Nginx yang ringan untuk melayani file SPA ini di port lokal `8081`.

1. **Pindahkan folder hasil build:**
   Salin folder hasil *build* (misalnya `dist`) ke Server 2 di lokasi absolut, misalnya `/var/www/react-frontend`.

2. **Buat Konfigurasi Nginx kustom (Opsional tapi disarankan):**
   Buat file `nginx.conf` di Server 2 (misal di `/opt/nginx/default.conf`) untuk menangani *routing* React JS (SPA routing):
   ```nginx
   server {
       listen 80;
       server_name localhost;

       location / {
           root /usr/share/nginx/html;
           index index.html index.htm;
           try_files $uri $uri/ /index.html; # Aturan krusial untuk SPA React Router
       }
   }
   ```

3. **Jalankan Nginx via Docker:**
   Eksekusi perintah berikut di Server 2 untuk memutar Nginx *container*:
   ```bash
   docker run -d \
     --name react-frontend-nginx \
     -p 8081:80 \
     -v /var/www/react-frontend:/usr/share/nginx/html \
     -v /opt/nginx/default.conf:/etc/nginx/conf.d/default.conf \
     --restart always \
     nginx:alpine
   ```

## 5.4. Verifikasi

1. Pastikan container Nginx sudah berjalan di Server 2: 
   `docker ps | grep react-frontend-nginx`
2. Uji ketersediaan secara lokal di Server 2: 
   `curl -I http://localhost:8081` *(Seharusnya mengembalikan respons HTTP 200 OK).*
3. Akses dari luar (internet) dengan mengunjungi `https://domain.id` melalui *browser*. Permintaan (*request*) dari publik akan di-NAT oleh FortiGate ke APISix, kemudian APISix akan meneruskannya ke kontainer Nginx ini secara otomatis.
