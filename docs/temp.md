## 前置作業

**環境**：Kubernetes v1.30.14（kubeadm 單節點，WSL2 Ubuntu 26.04）、containerd 2.2.2、flannel；工具：kubectl、Helm v4.3.2

| # | 項目 | 為什麼需要 | 服務哪個需求 |
|---|---|---|---|
| 1 | local-path-provisioner | 為 MySQL 動態建立 PV | 重啟時資料保留 |
| 2 | 機密檔（`.env`） | 產生 Secret，帳密不寫進 manifests、不進 git | 獨立管理帳密 |
| 3 | NFS server | 提供可跨節點共享的目錄 | WordPress 多副本共用 wp-content |
| 4 | csi-driver-nfs | 依 PVC 自動在 NFS 上建立子目錄與 PV | 同上 |

安裝步驟見 [local-prerequisites.md](local-prerequisites.md)。
