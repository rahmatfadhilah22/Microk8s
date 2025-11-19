# 📄 Dokumentasi: Instalasi Penyimpanan HA (Rook Ceph)

Ini adalah panduan untuk men-deploy penyimpanan terdistribusi (distributed storage) di atas cluster MicroK8s HA Anda. Ini memastikan data tetap tersedia (HA) dan dapat diakses dari node mana pun.

Proses ini memiliki dua (2) langkah utama:
1.  **`enable`**: Menginstal "Manajer" (Operator).
2.  **`apply`**: Memberi "Blueprint" (YAML) kepada Manajer untuk membangun cluster.

---

### Langkah 1: Aktifkan Operator (Manajer) Rook Ceph

Langkah pertama **bukan** membuat cluster Ceph. Langkah ini *hanya* menginstal "Operator" (Si Manajer) yang akan membangun dan mengelola cluster untuk kita.

1.  **Jalankan Perintah `enable`**
    Di salah satu node master Anda (misal `master-1`), jalankan:
    ```bash
    microk8s enable rook-ceph
    ```

2.  **Apa yang Terjadi?**
    * Sebuah *namespace* baru bernama `rook-ceph` akan dibuat.
    * Satu Pod "Operator" (misalnya `rook-ceph-operator-...`) akan di-deploy di dalam *namespace* `rook-ceph` tersebut.

3.  **Verifikasi Langkah 1**
    Tunggu beberapa saat (tergantung koneksi internet untuk *image pull*), lalu jalankan:
    ```bash
    kube get pods -n rook-ceph
    ```
    Anda seharusnya melihat **satu** Pod `rook-ceph-operator-...` dalam status `Running`. 
    
    (Saat ini, `kube get sc` masih akan kosong (`No resources found`)).

---

### Langkah 2: Berikan Blueprint (CephCluster YAML) untuk Membangun Cluster

Sekarang "Manajer" (Operator) sudah berjalan, kita perlu memberinya "Blueprint" (file YAML) yang memberitahukan *bagaimana* cara membangun *cluster* Ceph yang sesungguhnya.

1.  **Buat File `ceph-cluster.yaml`**
    Buat file ini di `master-1` (atau di mana saja Anda memiliki akses `kube`):
    ```bash
    nano ceph-cluster.yaml
    ```

2.  **Isi dengan YAML Berikut**
    Ini adalah konfigurasi yang **berhasil** untuk setup VM kita (tanpa disk mentah khusus).

    ```yaml
    # ceph-cluster.yaml
    apiVersion: ceph.rook.io/v1
    kind: CephCluster
    metadata:
      # Nama dan namespace harus cocok dengan operator
      name: rook-ceph
      namespace: rook-ceph
    spec:
      # --- Konfigurasi Inti ---
      # Kita punya 3 master, jadi 3 monitor itu sempurna untuk HA.
      mon:
        count: 3
      # Cukup 1 manajer untuk dashboard.
      mgr:
        count: 1
      dashboard:
        enabled: true
    
      # --- Konfigurasi Penyimpanan (PENTING) ---
      storage:
        # Gunakan semua node (master & worker) untuk menyimpan data.
        useAllNodes: true
    
        # JANGAN gunakan 'useAllDevices: true'
        # Ini penting karena kita tidak punya disk mentah (raw disk) di VM.
        useAllDevices: false
        
        # Dengan membiarkan 'directories' kosong, operator MicroK8s
        # akan otomatis menggunakan path default yang sudah disiapkannya:
        # /var/snap/microk8s/common/rook-ceph
    ```

3.  **Terapkan (Apply) Blueprint**
    Jalankan perintah ini untuk "memberikan" blueprint ke Operator:
    ```bash
    kube apply -f ceph-cluster.yaml
    ```

---

### Langkah 3: Pantau Pembangunan Cluster (Proses Panjang)

Ini adalah bagian yang paling lama (bisa 10-20+ menit). Operator sekarang akan membaca YAML Anda dan mulai mendeploy puluhan Pod "karyawan".

1.  **Gunakan Perintah `watch`**
    Pantau prosesnya secara *live*:
    ```bash
    kube get pods -n rook-ceph -w
    ```

2.  **Apa yang Akan Anda Lihat**
    * Banyak Pod baru akan muncul: `rook-ceph-mon-...`, `rook-ceph-mgr-...`, `rook-ceph-osd-prepare-...`, `rook-ceph-osd-...`, dll.
    * Banyak Pod `csi-rbdplugin-...` dan `csi-cephfsplugin-...` akan muncul.
    * **NORMAL JIKA** Pod `csi-xxx` mengalami `CrashLoopBackOff` atau `Error`. Ini karena mereka (Konektor) mencoba terhubung ke cluster Ceph (OSD/MON) yang belum siap. Biarkan saja, mereka akan "sembuh" sendiri.

---

### Langkah 4: Verifikasi Akhir (Munculnya StorageClass)

Tunggu sampai semua "kebisingan" (`CrashLoopBackOff`) berhenti dan **semua Pod inti** (terutama `mon` dan `osd`) dalam status `Running`.

1.  **Cek StorageClass (Tujuan Utama)**
    Jalankan perintah ini:
    ```bash
    kube get sc
    ```
    Jika berhasil, Anda akan melihat `StorageClass` baru, biasanya bernama `rook-ceph-block`.

2.  **Cek Kesehatan Ceph (Opsional tapi bagus)**
    Tanyakan langsung ke Ceph bagaimana statusnya:
    ```bash
    microk8s ceph-tool status
    ```
    Output yang sehat akan menunjukkan `HEALTH_OK`.

Setelah `kube get sc` menampilkan `rook-ceph-block`, *setup* penyimpanan HA Anda telah selesai.