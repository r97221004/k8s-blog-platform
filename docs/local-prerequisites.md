# 本機前置作業

> 適用：本機 kubeadm 單節點（WSL2）。以下項目**不在 Kustomize 中**，需在 `kubectl apply -k` 之前完成一次。

| # | 項目 | 用途 | 需要 sudo | 狀態 |
|---|---|---|---|---|
| 1 | local-path-provisioner | MySQL 的 PVC（`local-path`，RWO） | — | ✅ 已安裝 |
| 2 | 機密檔（`.env`） | shared-config 的 secretGenerator：MySQL 帳密、WordPress 金鑰 | — | ✅ 已建立 |
| 3 | NFS server | WordPress 的 wp-content（RWX）來源 | ✅ | ✅ 已驗證（NFS 4.1 掛載讀寫成功） |
| 4 | csi-driver-nfs | 依 StorageClass `nfs-csi` 動態建立 PV | — | ✅ 已安裝（v4.13.6） |

## 1. local-path-provisioner

MySQL 使用（版本同 k8s-tutorial）：

```bash
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.30/deploy/local-path-storage.yaml

# 確認
kubectl get storageclass local-path
```

## 2. 機密檔

由範本建立並填入值（`.env` 由 `.gitignore` 排除，不進 git）：

```bash
for f in manifests/shared-config/local/.env.*.example; do cp "$f" "${f%.example}"; done
```

| 檔案 | Secret | 內容 | 產生方式 |
|---|---|---|---|
| `.env.root-creds.local` | `mysql-root-creds` | MySQL root 密碼 | `openssl rand -hex 16` |
| `.env.wordpress-creds.local` | `mysql-wordpress-creds` | WordPress 資料庫帳號（`wordpress`）與密碼 | `openssl rand -hex 16` |
| `.env.wordpress-salts.local` | `wordpress-salts` | 8 個 WordPress 金鑰（`WORDPRESS_AUTH_KEY` 等） | 每個 `openssl rand -hex 32` |

把每個 `change-me` 換成產生的值。WordPress 金鑰可一次產生：

```bash
{ for k in AUTH_KEY SECURE_AUTH_KEY LOGGED_IN_KEY NONCE_KEY AUTH_SALT SECURE_AUTH_SALT LOGGED_IN_SALT NONCE_SALT; do
    echo "WORDPRESS_$k=$(openssl rand -hex 32)"; done; } > manifests/shared-config/local/.env.wordpress-salts.local
```

> WordPress 金鑰用來簽署登入 cookie。所有副本必須共用同一組，否則登入只在其中一個副本有效；更換金鑰會讓所有人重新登入。

## 3. NFS server

wp-content 需要多個 WordPress Pod 同時讀寫（RWX），本機以節點主機當 NFS server。WSL2 的 kernel 內建 `nfsd` 模組，但**需實際啟動確認**；若無法運作，wp-content 改為 WordPress 單副本 + `local-path`（RWO）。

```bash
# 3-1. 安裝並載入模組
sudo apt-get install -y nfs-kernel-server nfs-common
sudo modprobe nfsd

# 3-2. 建立匯出目錄並設定 /etc/exports
sudo mkdir -p /srv/nfs/blog
echo '/srv/nfs/blog 127.0.0.1(rw,sync,no_subtree_check,no_root_squash)' | sudo tee -a /etc/exports
sudo exportfs -ra
sudo exportfs -v

# 3-3. 啟動並設定開機自動啟動
sudo systemctl enable --now nfs-server
```

**驗證**：在本機掛載並讀寫一次，成功即代表 WSL2 可當 NFS server。

```bash
sudo mkdir -p /mnt/nfs-verify
sudo mount -t nfs -o nfsvers=4.1 127.0.0.1:/srv/nfs/blog /mnt/nfs-verify
echo hello | sudo tee /mnt/nfs-verify/verify.txt
cat /srv/nfs/blog/verify.txt        # 看到 hello 即成功
sudo rm /mnt/nfs-verify/verify.txt
sudo umount /mnt/nfs-verify && sudo rmdir /mnt/nfs-verify
```

**匯出選項說明**

- **只允許 `127.0.0.1`**：單節點時，負責掛載的 kubelet 與 csi-driver-nfs 都在主機網路上，只開放本機連線最安全；StorageClass 的 server 也用 `127.0.0.1`，避免 WSL2 重開機後 IP 變動。
- **`no_root_squash`**：csi-driver-nfs 以 root 在 `/srv/nfs/blog` 下替每個 PVC 建立子目錄，需要此選項。
- **`sync`**：寫入確實落地後才回應，避免主機異常時遺失資料。

## 4. csi-driver-nfs

```bash
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm repo update
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs -n kube-system --version 4.13.6

# 確認
kubectl get csidrivers nfs.csi.k8s.io
kubectl get pods -n kube-system -l app.kubernetes.io/instance=csi-driver-nfs
```

應看到 `csi-nfs-controller`（5/5）與每個節點一個 `csi-nfs-node`（3/3）皆為 Running。兩者都使用主機網路，連線來源為 `127.0.0.1`，符合 `/etc/exports` 的設定。

> 剛安裝時 `csi-nfs-controller` 的 `csi-provisioner`、`csi-resizer` 可能各重啟一次（log 顯示 `/csi/csi.sock: no such file or directory`）：sidecar 比主容器先啟動，等不到 socket 而退出，重啟後即正常，不需處理。

## 完成檢查

```bash
kubectl get storageclass local-path                 # 1
ls manifests/shared-config/local/.env.*.local       # 2（應有 3 個）
sudo exportfs -v | grep /srv/nfs/blog               # 3
kubectl get csidrivers nfs.csi.k8s.io               # 4
```

全部有輸出即可回到 [README](../README.md#預計部署方式本機) 進行部署。
