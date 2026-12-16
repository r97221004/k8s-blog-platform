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

## 功能驗證

| 需求 | 實作 | 驗證 |
|---|---|---|
| 能獨立管理帳密 | Secret（root 帳密、wordpress 帳密、WordPress 金鑰） | `kubectl get secret -n blog` → 3 個 Secret |
| 能偵測服務異常 | liveness / readiness probe | `kubectl describe pod mysql-0 -n blog` → Liveness / Readiness |
| 重啟時資料庫資料保留 | StatefulSet + PVC | `kubectl delete pod mysql-0 -n blog` → 文章仍在 |
| 外部使用者可存取 | NodePort 30080 | 瀏覽器開啟 `http://localhost:30080` |
| 避免超量使用資源 | requests / limits | `kubectl describe pod mysql-0 -n blog` → Limits / Requests |
| access log node-level 保存 | Fluentd DaemonSet → hostPath | `kubectl delete pod -n blog -l app=nginx` → `/var/log/nginx-blog/` 行數不減 |

## 維護性

| 面向 | 做法 |
|---|---|
| 設定與映像分離 | nginx、Fluentd 設定放 ConfigMap；帳密放 Secret |
| 固定映像版本 | 明確 tag（如 `wordpress:7.2.0-apache`、`mysql:8.4`），不用 `latest` |
| 統一命名與標籤 | 專屬 namespace（blog、logging），統一 `app` label |
| Kustomize 管理環境 | `_base` + `local` / `gke` overlay，環境差異只寫在 patch |
| 滾動更新 | RollingUpdate + readinessProbe，可 `kubectl rollout undo` 回滾 |
| 資料備份 | 規劃以 CronJob 執行 `mysqldump`（PVC 不等於備份） |

## 可擴展性

| 元件 | 目前 | 擴展方式 | 注意事項 |
|---|---|---|---|
| Nginx | 2 副本 | 水平擴展（增加 replicas），可搭配 **HPA** | 無狀態，最容易擴展 |
| WordPress | 2 副本 | 水平擴展，可搭配 **HPA** | `wp-content` 使用 **NFS（ReadWriteMany）** 共享，多副本看到同一份檔案 |
| MySQL | 1 副本 | 初期單一副本，先垂直擴展（調高 resources） | 需要時再考慮主從複製（讀寫分離）或改用外部託管資料庫 |
| Fluentd | 每節點 1 個 | 隨節點數自動擴展（DaemonSet） | 節點增加時自動部署，不需手動調整 |
