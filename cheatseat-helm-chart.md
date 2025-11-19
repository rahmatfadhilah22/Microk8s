# 🚀 Helm 3 Cheat Sheet (Perintah Paling Sering Digunakan)

> **PENTING:** Ganti `helm` di contoh-contoh umum dengan alias untuk MicroK8s: `microk8s helm3`
>
> **Contoh:** `helm list` menjadi `microk8s helm3 list`

---

## 📦 Mengelola Repositori (Repo)

Anda harus menambahkan "toko" (repositori) sebelum bisa menginstal *chart*.

* **Menambahkan Repo Populer (Bitnami):**
    ```bash
    microk8s helm3 repo add bitnami [https://charts.bitnami.com/bitnami](https://charts.bitnami.com/bitnami)
    ```

* **Memperbarui Daftar Chart dari Semua Repo:**
    (Lakukan ini secara berkala untuk mendapatkan versi terbaru)
    ```bash
    microk8s helm3 repo update
    ```

* **Melihat Daftar Repo Anda:**
    ```bash
    microk8s helm3 repo list
    ```

---

## 🔍 Mencari & Menginstal Chart

* **Mencari Chart di Repo Anda:**
    ```bash
    microk8s helm3 search repo [nama_chart]
    # Contoh:
    microk8s helm3 search repo postgresql
    ```

* **Menginstal Chart:**
    (Ini membuat "Rilis" baru dari *chart* tersebut)
    ```bash
    microk8s helm3 install [nama-rilis-anda] [nama-chart]
    # Contoh: (menginstal postgresql dari repo bitnami)
    microk8s helm3 install db-saya bitnami/postgresql
    ```

* **Menginstal di Namespace Tertentu:**
    (Sangat direkomendasikan!)
    ```bash
    microk8s helm3 install db-saya bitnami/postgresql -n "proyek-abc"
    ```

* **Menginstal & Membuat Namespace Sekaligus:**
    ```bash
    microk8s helm3 install db-saya bitnami/postgresql -n "proyek-abc" --create-namespace
    ```

---

## 📋 Melihat & Menghapus Rilis (Aplikasi Terinstal)

"Rilis" adalah *chart* yang sudah Anda instal di *cluster* Anda.

* **Melihat Semua Rilis di Namespace Saat Ini:**
    ```bash
    microk8s helm3 list
    ```

* **Melihat Semua Rilis di SEMUA Namespace:**
    (Ini yang paling sering saya gunakan)
    ```bash
    microk8s helm3 list -A
    ```

* **Menghapus (Uninstall) Rilis:**
    ```bash
    microk8s helm3 uninstall [nama-rilis-anda] -n [namespace-nya]
    # Contoh:
    microk8s helm3 uninstall db-saya -n "proyek-abc"
    ```

* **Melihat Status Rilis:**
    (Berguna untuk melihat *notes* pasca-instalasi, misal cara mendapatkan password)
    ```bash
    microk8s helm3 status [nama-rilis-anda] -n [namespace-nya]
    ```

---

## 📈 Upgrade & Rollback Rilis

* **Melihat Nilai Default (Values) dari Sebuah Chart:**
    (Wajib dilakukan sebelum menginstal, untuk tahu apa yang bisa diubah)
    ```bash
    microk8s helm3 show values [nama-chart]
    # Contoh:
    microk8s helm3 show values bitnami/postgresql
    ```

* **Menginstal/Upgrade dengan File Konfigurasi (Cara Terbaik):**
    Simpan konfigurasi Anda (misal `values-db.yaml`), lalu:
    ```bash
    microk8s helm3 upgrade --install db-saya bitnami/postgresql -n "proyek-abc" -f values-db.yaml
    ```
    (*Catatan: `--install` adalah trik bagus. Ini akan meng-upgrade jika ada, atau meng-install jika tidak ada.*)

* **Meng-override Satu Nilai Saja (Cepat & Mudah):**
    ```bash
    # Contoh: menonaktifkan persistensi data
    microk8s helm3 install db-saya bitnami/postgresql --set persistence.enabled=false
    ```

* **Melihat Riwayat Revisi Rilis:**
    ```bash
    microk8s helm3 history db-saya -n "proyek-abc"
    ```

* **Rollback ke Versi Sebelumnya (Misal, Revisi ke-1):**
    ```bash
    microk8s helm3 rollback db-saya 1 -n "proyek-abc"
    ```

---

## 💡 Tips Pro (Sangat Penting)

* **"Dry Run" (Simulasi Instalasi):**
    Ingin tahu YAML apa yang akan dibuat Helm tanpa menginstalnya? Gunakan `--dry-run`.
    ```bash
    microk8s helm3 install db-test bitnami/postgresql --dry-run
    ```

* **Mendapatkan Manifest Lengkap dari Rilis yang Terinstal:**
    ```bash
    microk8s helm3 get manifest db-saya -n "proyek-abc"
    ```