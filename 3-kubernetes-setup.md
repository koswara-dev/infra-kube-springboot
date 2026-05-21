# Detail Konfigurasi 3: Inisialisasi Kubernetes (Server 1 & 5)

Dokumen ini berisi panduan teknis langkah demi langkah untuk melakukan instalasi dan inisialisasi Kubernetes di **Server 1** (`10.0.3.101`) sebagai node utama (Control-Plane), serta menggabungkan **Server 5** (`10.0.3.105`) sebagai *secondary worker* khusus *autoscaling*.

## 3.1. Prasyarat (Dijalankan di Server 1 & Server 5)

Sebelum menginstal Kubernetes, pastikan dependensi berikut sudah disiapkan di kedua server:

```bash
# Nonaktifkan swap (wajib untuk Kubernetes)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Load kernel modules untuk containerd
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Set parameter sysctl yang diperlukan Kubernetes
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# Install containerd
sudo apt-get update
sudo apt-get install -y containerd

# Konfigurasi containerd menggunakan systemd cgroup
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml
sudo systemctl restart containerd

# Install kubeadm, kubelet, dan kubectl (Contoh untuk K8s v1.29)
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## 3.2. Inisialisasi Master Node (Dijalankan di Server 1)

**Server 1** (`10.0.3.101`) akan menjadi Control-Plane (Master) dan dapat menjalankan *workload* (sebagai *worker primary*).

1. **Inisialisasi Cluster:**
   ```bash
   sudo kubeadm init --apiserver-advertise-address=10.0.3.101 --pod-network-cidr=192.168.0.0/16
   ```

2. **Konfigurasi Kubeconfig:**
   ```bash
   mkdir -p $HOME/.kube
   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
   sudo chown $(id -u):$(id -g) $HOME/.kube/config
   ```

3. **Install Pod Network (Contoh: Calico):**
   ```bash
   kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml
   kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/custom-resources.yaml
   ```

4. **(Opsional) Izinkan Master Menjalankan Pod:**
   Karena ini bukan *setup multi-master* berskala sangat besar, kita izinkan pod *workload* (seperti Spring Boot) berjalan di master.
   ```bash
   kubectl taint nodes --all node-role.kubernetes.io/control-plane-
   ```

5. **Dapatkan Token Join:**
   Ambil *join command* yang akan dieksekusi di Server 5.
   ```bash
   kubeadm token create --print-join-command
   ```

## 3.3. Menggabungkan Worker Khusus Autoscale (Dijalankan di Server 5)

**Server 5** (`10.0.3.105`) akan bergabung sebagai *secondary worker* node yang dipersiapkan khusus untuk *scale-out* (HPA/KEDA).

1. Jalankan perintah hasil *output* dari `kubeadm token create` pada langkah sebelumnya, di Server 5:
   ```bash
   sudo kubeadm join 10.0.3.101:6443 --token <token_anda> \
       --discovery-token-ca-cert-hash sha256:<hash_anda>
   ```

## 3.4. Memberikan Label dan Taint pada Server 5 (Dijalankan di Server 1)

Agar Server 5 terisolasi dari *workload* statis dan hanya menerima Pod saat terjadi *autoscaling*, kita akan men-setup *Label* dan *Taint* dari Master Node (Server 1).

1. Cek nama node untuk Server 5:
   ```bash
   kubectl get nodes
   ```
   *(Misalnya nama nodenya adalah `server5-worker`)*

2. **Tambahkan Label `role=autoscale`:**
   Label ini akan digunakan oleh *Node Selector* / *Node Affinity* di dalam *Deployment* Spring Boot.
   ```bash
   kubectl label node server5-worker role=autoscale
   ```

3. **Tambahkan Taint `dedicated=autoscale:NoSchedule`:**
   *Taint* ini menolak semua Pod reguler agar tidak masuk ke Server 5, kecuali Pod yang secara spesifik memiliki *Toleration* terhadap *taint* ini (yaitu Pod hasil *scale-out*).
   ```bash
   kubectl taint nodes server5-worker dedicated=autoscale:NoSchedule
   ```

## 3.5. Verifikasi Akhir

Jalankan perintah ini di Server 1 untuk memastikan status cluster:
```bash
kubectl get nodes --show-labels
```
Pastikan `server5-worker` (atau nama node Server 5) memiliki status `Ready` dan terdapat label `role=autoscale`.
