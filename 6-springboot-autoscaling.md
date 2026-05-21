# Detail Konfigurasi 6: Deployment Microservices & Autoscaling

Dokumen ini memandu Anda dalam melakukan penyesuaian pada level aplikasi (Spring Boot) dan manifest Kubernetes untuk kelima *microservice* (di Server 1) guna mengimplementasikan *autoscaling* dinamis ke Server 5.

## 6.1. Pembaruan `application.yml` Spring Boot

Agar Spring Boot dapat beroperasi lancar di belakang APISix (serta mengenali *Client IP* asli) dan memvalidasi JWT dari Keycloak, atur konfigurasi berikut:

```yaml
server:
  port: 8080
  # Penting agar SpringBoot mematuhi header X-Forwarded-For dari APISix Gateway
  forward-headers-strategy: framework 

spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          # Issuer harus persis dengan URL Domain Publik tempat Keycloak berjalan
          issuer-uri: https://api.domain.id/auth/realms/realm_anda
          # Koneksi JWK menembak langsung IP internal Keycloak (Server 2) agar lebih cepat
          jwk-set-uri: http://10.0.3.102:8080/realms/realm_anda/protocol/openid-connect/certs
```

## 6.2. Konfigurasi Resource Management (Requests & Limits)

Sistem *autoscaling* (seperti HPA) **tidak akan beroperasi** tanpa deklarasi batas *resource*. Edit *Deployment YAML* untuk masing-masing *microservice* dan tambahkan blok `resources`:

```yaml
# Contoh deployment-ms-transaksi.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ms-transaksi
spec:
  replicas: 2
  template:
    spec:
      containers:
        - name: ms-transaksi
          image: registry.internal/ms-transaksi:v1.0.0
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m" # Minimal jaminan CPU: 0.25 vCPU
            limits:
              memory: "512Mi"
              cpu: "500m" # Batas atas CPU: 0.5 vCPU
```

## 6.3. Terapkan Tolerations & Node Affinity ke Server 5

Agar Kubernetes mengizinkan penjadwalan Pod tambahan menuju **Server 5** (node *autoscale* yang sudah di-*taint* pada Langkah 3), sisipkan instruksi ini di dalam `template.spec` *Deployment* Anda:

```yaml
      # Mengizinkan pod menembus taint "dedicated=autoscale:NoSchedule" di Server 5
      tolerations:
        - key: "dedicated"
          operator: "Equal"
          value: "autoscale"
          effect: "NoSchedule"
      # Preferensi untuk mendistribusikan beban ke Server 5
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

## 6.4. Setup Horizontal Pod Autoscaler (HPA)

Gunakan HPA bawaan K8s untuk me-*scale* *microservices* berbasis utilisasi *resource* CPU atau RAM.

```yaml
# hpa-ms-transaksi.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-ms-transaksi
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ms-transaksi
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 75 # Scale-up dipicu jika utilisasi CPU rata-rata melebihi 75%
```
Aplikasikan dengan: `kubectl apply -f hpa-ms-transaksi.yaml`

## 6.5. Setup KEDA (Kubernetes Event-driven Autoscaling)

Untuk *microservice* yang bertindak sebagai *consumer* **Kafka** (berada di Server 3 & 4), gunakan **KEDA** yang sanggup me-*scale* Pod berdasarkan panjang antrean *event* secara instan.

1. **Instalasi KEDA di Kube Cluster (Server 1):**
   ```bash
   helm repo add kedacore https://kedacore.github.io/charts
   helm repo update
   helm install keda kedacore/keda --namespace keda --create-namespace
   ```

2. **Buat KEDA ScaledObject:**
   ```yaml
   # keda-kafka-transaksi.yaml
   apiVersion: keda.sh/v1alpha1
   kind: ScaledObject
   metadata:
     name: kafka-scaledobject
     namespace: default
   spec:
     scaleTargetRef:
       name: ms-consumer-transaksi
     minReplicaCount: 1 # KEDA dapat men-scale down hingga 1 (atau 0) jika tidak ada antrean
     maxReplicaCount: 15
     triggers:
       - type: kafka
         metadata:
           bootstrapServers: 10.0.3.103:9092,10.0.3.104:9092 # IP Kafka di Server 3 & Server 4
           consumerGroup: group_transaksi
           topic: transaksi_events
           lagThreshold: "100" # KEDA akan menambah replika jika terdapat antrean pesan >100
           offsetResetPolicy: latest
   ```
Aplikasikan dengan: `kubectl apply -f keda-kafka-transaksi.yaml`

---
**Skenario Keberhasilan:**
Saat lalu lintas API menanjak (terdeteksi HPA) atau *producer* menginjeksi jutaan data ke Kafka (terdeteksi KEDA), Kubernetes secara simultan akan meluncurkan replika Pod baru di Server 1 dan melempar sisa beban Pod ke Server 5 dengan sangat mulus (tanpa delay *cold-start* karena Server 5 selalu berada pada *state* disiagakan).
