## 前置作業

**環境**：Kubernetes v1.30.14（kubeadm 單節點，WSL2 Ubuntu 26.04）、containerd 2.2.2、flannel；工具：kubectl、Helm v4.3.2

| # | 項目 | 為什麼需要 | 服務哪個需求 |
|---|---|---|---|
| 1 | local-path-provisioner | 為 MySQL 動態建立 PV | 重啟時資料保留 |
| 2 | 機密檔（`.env`） | 產生 Secret，帳密不寫進 manifests、不進 git | 獨立管理帳密 |
| 3 | NFS server | 提供可跨節點共享的目錄 | WordPress 多副本共用 wp-content |
| 4 | csi-driver-nfs | 依 PVC 自動在 NFS 上建立子目錄與 PV | 同上 |

安裝步驟見 [local-prerequisites.md](local-prerequisites.md)。

## 快速啟動

前提：已完成前置作業（見上方表格）。

**1. 部署整個環境**

```bash
kubectl apply -k manifests/envs/local
```

**2. 等待所有 Pod 就緒**（約 1～2 分鐘）

```bash
kubectl wait --for=condition=Ready pod --all -n blog --timeout=180s
kubectl wait --for=condition=Ready pod --all -n logging --timeout=180s
kubectl get pods -n blog
kubectl get pods -n logging
```

預期：mysql-0、wordpress ×2、nginx ×2、fluentd 全部 `1/1 Running`。

**3. 開啟網站**

```bash
kubectl port-forward -n blog svc/nginx-svc 30080:80
```

保持開著，瀏覽器開啟 `http://localhost:30080`（全新環境為安裝頁，已安裝則為首頁）。

**4. 確認 access log 已保存到節點**（另開終端機，瀏覽後約 10 秒）

```bash
tail -3 /var/log/nginx-blog/access.*.log
```
