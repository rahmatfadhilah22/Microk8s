# 🚀 Panduan Setup Cluster Kubernetes HA 5-Node (3 Master, 2 Worker) dengan MicroK8s

Dokumentasi ini merangkum proses instalasi cluster Kubernetes 5-node dalam mode **High Availability (HA)** menggunakan MicroK8s di Ubuntu. Ini mencakup 3 node *control-plane* (master) dan 2 node *worker*, serta konfigurasi add-on `MetalLB` dan `Ingress`.

---

### 1. Persiapan Awal (Prasyarat)

Sebelum memulai, pastikan Anda memiliki:
* **5 VM Ubuntu** (22.04+ atau 24.04+).
* Koneksi internet yang stabil di semua VM.
* Akses `sudo` di semua VM.
* IP statis (atau *reserved*) untuk setiap VM. Kita akan menamakannya:
    * `master-1`
    * `master-2`
    * `master-3`
    * `worker-1`
    * `worker-2`

---

### 2. Langkah 1: Instalasi MicroK8s (di Semua 5 VM)

Langkah ini **harus** dilakukan di **semua lima VM** (`master-1`, `master-2`, `master-3`, `worker-1`, `worker-2`).

1.  **Instal Snap MicroK8s**
    Gunakan *channel* yang sama (misal, `1.29`) untuk memastikan semua node memiliki versi yang seragam.
    ```bash
    sudo snap install microk8s --classic --channel=1.29/stable
    ```

2.  **Atur Izin (Permissions)**
    Ini agar Anda tidak perlu mengetik `sudo` untuk setiap perintah.
    ```bash
    sudo usermod -a -G microk8s $USER
    sudo chown -f -R $USER ~/.kube
    newgrp microk8s
    ```

---

### 3. Langkah 2: Membentuk Cluster HA (Join Node)

Proses ini sangat penting dan memiliki urutan.

1.  **Di Node `master-1` (Aktifkan Mode HA):**
    Jadikan `master-1` sebagai node HA pertama.
    ```bash
    microk8s enable ha-cluster
    ```

2.  **Di Node `master-1` (Membuat Token Join Master):**
    Buat token untuk *master* lainnya.
    ```bash
    microk8s add-node
    ```
    Outputnya akan memberi Anda perintah `join`. Copy perintah yang **TANPA** flag `--worker`.
    Contoh: `microk8s join 192.168.X.X:25000/token_ha_anda...`

3.  **Di Node `master-2` dan `master-3` (Join sebagai Master):**
    * Login ke `master-2` dan `master-3`.
    * Jalankan perintah `join` yang Anda copy dari `master-1` (yang **tanpa** `--worker`).
    ```bash
    # Jalankan ini di master-2 dan master-3
    microk8s join 192.168.X.X:25000/token_ha_anda...
    ```
    Ini akan membuat mereka bergabung sebagai *control-plane* dan menyinkronkan database.

4.  **Di Node `master-1` (Membuat Token Join Worker):**
    *Token yang sama* dari `add-node` sebelumnya bisa digunakan. Kali ini, Anda perlu perintah yang **DENGAN** flag `--worker`.
    Contoh: `microk8s join 192.168.X.X:25000/token_ha_anda... --worker`

5.  **Di Node `worker-1` dan `worker-2` (Join sebagai Worker):**
    * Login ke `worker-1` dan `worker-2`.
    * Jalankan perintah `join` yang **menggunakan** flag `--worker`.
    ```bash
    # Jalankan ini di worker-1 dan worker-2
    microk8s join 192.168.X.X:25000/token_ha_anda... --worker
    ```

---

### 4. Langkah 3: Verifikasi Cluster & Labeling Role

1.  **Verifikasi Status HA (di Master Mana Saja):**
    Cara terbaik untuk memastikan HA aktif adalah dengan `microk8s status`.
    ```bash
    microk8s status
    ```
    Output yang diharapkan harus menunjukkan `high-availability: yes` dan 3 IP master Anda terdaftar.
    ```
    high-availability: yes
      datastore master nodes: [IP-master-1], [IP-master-2], [IP-master-3]
      datastore standby nodes: none
    ```

2.  **Verifikasi Node (`kubectl`):**
    ```bash
    microk8s kubectl get nodes
    ```
    Awalnya, semua node mungkin menunjukkan `ROLES <none>`.

3.  **Perbaiki Tampilan `ROLES` (Kosmetik):**
    Tambahkan label *control-plane* secara manual ke master Anda. Jalankan ini dari `master-1`:
    ```bash
    microk8s kubectl label node master-1 node-role.kubernetes.io/control-plane=true
    microk8s kubectl label node master-2 node-role.kubernetes.io/control-plane=true
    microk8s kubectl label node master-3 node-role.kubernetes.io/control-plane=true
    ```

4.  **Verifikasi Final:**
    Jalankan lagi `get nodes` untuk melihat `ROLES` yang sudah benar.
    ```bash
    microk8s kubectl get nodes -o wide
    ```
    Output yang diharapkan:
    ```
    NAME       STATUS   ROLES           AGE   VERSION    ...
    master-1   Ready    control-plane   ...   v1.29.15   ...
    master-2   Ready    control-plane   ...   v1.29.15   ...
    master-3   Ready    control-plane   ...   v1.29.15   ...
    worker-1   Ready    <none>          ...   v1.29.15   ...
    worker-2   Ready    <none>          ...   v1.29.15   ...
    ```

---

### 5. Langkah 4: Konfigurasi Add-on (di Master)

Jalankan ini dari `master-1`.

1.  **(Opsional) Buat Alias `kube`:**
    ```bash
    echo "alias kube='microk8s kubectl'" >> ~/.bashrc
    source ~/.bashrc
    ```

2.  **Aktifkan MetalLB (Load Balancer):**
    ```bash
    microk8s enable metallb
    ```
    * Saat diminta, masukkan *range* IP yang valid (0-255) dan tidak terpakai.
    * Contoh: `192.168.203.240-192.168.203.250`

3.  **Aktifkan Ingress (NGINX):**
    ```bash
    microk8s enable ingress
    ```

4.  **Verifikasi Add-on:**
    Tunggu semua add-on siap.
    ```bash
    microk8s status --wait-ready
    ```
    Anda juga bisa memantau Pod-nya: `kube get pods -A`

---

### 6. Langkah 5: Deploy Aplikasi Uji Coba (Nginx)

1.  **Buat File YAML (di `master-1`):**
    Buat file `hello-test.yaml`:
    ```bash
    nano hello-test.yaml
    ```
    Isi dengan konfigurasi berikut:
    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: hello-world
    spec:
      replicas: 2
      selector:
        matchLabels:
          app: hello
      template:
        metadata:
          labels:
            app: hello
        spec:
          containers:
          - name: echoserver
            image: nginx:latest
            ports:
            - containerPort: 80
    
    ---
    apiVersion: v1
    kind: Service
    metadata:
      name: hello-world-svc
    spec:
      type: ClusterIP
      selector:
        app: hello
      ports:
      - port: 80
        targetPort: 80
    
    ---
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: hello-world-ingress
    spec:
      ingressClassName: nginx
      rules:
      - host: "hello.test"
        http:
          paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hello-world-svc
                port:
                  number: 80
    ```

2.  **Terapkan Konfigurasi:**
    ```bash
    kube apply -f hello-test.yaml
    ```

3.  **Pantau Pod Aplikasi:**
    Tunggu sampai Pod `hello-world` berstatus `Running`.
    ```bash
    kube get pods
    ```

---

### 8. Catatan & Troubleshooting

* **Error: `Invalid token (500)` saat `join` node.**
    * **Solusi:** Jalankan `microk8s add-node` lagi di `master-1` untuk membuat token baru.

* **Status: `ImagePullBackOff` atau `ContainerCreating`.**
    * **Solusi:** Koneksi internet VM lambat. Sabar. Jika gagal, *debug* koneksi internet VM (`ping google.com`).

* **Error: `503 Service Temporarily Unavailable`.**
    * **Penyebab:** Ingress bekerja, tetapi Pod aplikasi *backend* (`hello-world`) belum `Ready`.
    * **Solusi:** Cek `kub get pods`, kemungkinan Pod masih `ImagePullBackOff`.

* **`ROLES` Menampilkan `<none>` untuk Master.**
    * **Penyebab:** Ini hanya tampilan. Cluster Anda sudah HA (cek `microk8s status`).
    * **Solusi:** Tambahkan label `node-role.kubernetes.io/control-plane=true` secara manual ke node master Anda (Langkah 4.3).