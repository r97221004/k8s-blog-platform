# K8s Blog Platform

> 目前狀態：**規劃階段，架構已定案**（尚未實作 manifests）
>
> 分兩階段進行：先在**本機 K8s**（kubeadm）實現，下一階段部署到 **GKE Autopilot**。做法參考 k8s-tutorial 的 gke-project（Kustomize `_base` + overlay）。

使用 Kubernetes 部署一套部落格服務，由以下四種容器組成：

| 容器 | 角色 |
|------|------|
| **Nginx** | 反向代理，對外提供 HTTP 入口並轉發請求至 WordPress |
| **WordPress** | 部落格應用程式 |
| **MySQL** | WordPress 的資料庫 |
| **Fluentd** | 收集 Nginx access log 並保存於節點上 |

## 架構

### 邏輯架構（流量）

```mermaid
---
config:
  look: handDrawn
  theme: default
  themeVariables:
    fontFamily: '"Comic Sans MS", "Comic Sans", "Segoe Print", "Bradley Hand", "Noto Sans TC", "Microsoft JhengHei", "PingFang TC", sans-serif'
    lineColor: '#94A3B8'
    edgeLabelBackground: '#475569'
  themeCSS: |
    .edgeLabel, .edgeLabel p, .edgeLabel span { color: #FFFFFF !important; }
    .edgeLabel text, .edgeLabel tspan { fill: #FFFFFF !important; }
    .cluster-label text, .cluster-label tspan { fill: #F1F5F9 !important; }
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
    users["👥 Users"]
    subgraph cluster["K8s 叢集"]
        subgraph blog["blog namespace"]
            nSvc["🔀 nginx-svc<br/>NodePort<br/>30080 → 80"]
            nginx["📦 nginx<br/>Deployment"]
            cfg["📝 ConfigMap<br/>nginx.conf"]
            wSvc["🔀 wordpress-svc<br/>ClusterIP<br/>80 → 80"]
            wp["📦 wordpress (apache)<br/>Deployment"]
            wPvc["💾 PVC wp-content<br/>RWX · nfs-csi"]
            sec["🔐 Secrets<br/>root / wordpress 帳密"]
            mSvc["🔀 mysql-svc<br/>headless<br/>3306"]
            db["🗂️ mysql<br/>StatefulSet"]
            mPvc["💾 PVC<br/>mysql-data"]
            nSvc --> nginx
            cfg -.-> nginx
            nginx -- proxy_pass --> wSvc --> wp
            wp --> wPvc
            sec -.-> wp
            wp -. "DNS lookup" .-> mSvc
            wp -- "mysql-0.mysql-svc:3306&nbsp;&nbsp;" --> db
            sec -.-> db
            db --> mPvc
        end
        ctrLog["📄 /var/log/containers（每個節點）<br/>kubelet 自動寫入，暫存"]
        subgraph logging["logging namespace"]
            fcfg["📝 ConfigMap<br/>fluent.conf"]
            fluentd["📦 fluentd<br/>DaemonSet"]
            fcfg -.-> fluentd
        end
        hostLog["📁 hostPath（每個節點）<br/>/var/log/nginx-blog<br/>保存位置"]
    end
    users -. "NodeIP:30080" .-> nSvc
    nginx -- stdout --> ctrLog
    ctrLog -- 讀取 --> fluentd
    fluentd -- 寫入保存 --> hostLog

    classDef ctrl fill:#0F172A,stroke:#2563EB,stroke-width:2px,color:#FFFFFF
    classDef eng fill:#D97706,stroke:#92400E,stroke-width:3px,color:#FFFFFF
    classDef tgt fill:#0F172A,stroke:#16A34A,stroke-width:2px,color:#FFFFFF
    class users,nSvc,wSvc,mSvc ctrl
    class nginx,wp,db,fluentd eng
    class cfg,sec,wPvc,mPvc,ctrLog,fcfg,hostLog tgt

    style cluster fill:#0B1220,stroke:#334155,color:#F1F5F9,fillStyle:solid
    style blog fill:#1E293B,stroke:#334155,stroke-dasharray:5 5,color:#F1F5F9,fillStyle:solid
    style logging fill:#1E293B,stroke:#334155,stroke-dasharray:5 5,color:#F1F5F9,fillStyle:solid
```

### 部署架構（節點擺放）

```mermaid
---
config:
  look: handDrawn
  theme: default
  themeVariables:
    fontFamily: '"Comic Sans MS", "Comic Sans", "Segoe Print", "Bradley Hand", "Noto Sans TC", "Microsoft JhengHei", "PingFang TC", sans-serif'
    lineColor: '#94A3B8'
    edgeLabelBackground: '#475569'
  themeCSS: |
    .edgeLabel, .edgeLabel p, .edgeLabel span { color: #FFFFFF !important; }
    .edgeLabel text, .edgeLabel tspan { fill: #FFFFFF !important; }
    .cluster-label text, .cluster-label tspan { fill: #F1F5F9 !important; }
  htmlLabels: false
  flowchart:
    htmlLabels: false
    wrappingWidth: 400
---
flowchart TB
    subgraph cluster["K8s 叢集"]
        subgraph cp["🧠 control-plane"]
            api["⚙️ kube-apiserver / etcd<br/>scheduler / controller-manager"]
        end
        subgraph w2["🖥️ worker-2"]
            wp2["📦 wordpress<br/>(Deploy)"]
            n2["📦 nginx<br/>(Deploy)"]
            f2["📦 fluentd<br/>(DS)"]
            c2["📄 /var/log/containers"]
            log2["📁 hostPath<br/>/var/log/nginx-blog"]
            n2 -- stdout --> c2
            c2 -- 讀取 --> f2
            f2 -- 寫入保存 --> log2
        end
        subgraph w1["🖥️ worker-1"]
            wp1["📦 wordpress<br/>(Deploy)"]
            n1["📦 nginx<br/>(Deploy)"]
            f1["📦 fluentd<br/>(DS)"]
            c1["📄 /var/log/containers"]
            log1["📁 hostPath<br/>/var/log/nginx-blog"]
            db["🗂️ mysql-0<br/>(STS, replicas: 1)<br/>nodeAffinity → worker-1"]
            pv1["💽 PV mysql-data<br/>本機目錄 (local-path)"]
            n1 -- stdout --> c1
            c1 -- 讀取 --> f1
            f1 -- 寫入保存 --> log1
            db --> pv1
        end
        csi["🔌 csi-driver-nfs<br/>StorageClass nfs-csi"]
    end
    nfs["💽 NFS server（叢集外）<br/>本機：nfs-kernel-server /srv/nfs/blog<br/>GKE：Filestore"]
    api -. 排程 .-> w2
    api -. 排程 .-> w1
    wp2 -- "wp-content (RWX)" --> nfs
    wp1 -- "wp-content (RWX)" --> nfs
    csi -. 動態建立 PV .-> nfs

    classDef ctrl fill:#0F172A,stroke:#2563EB,stroke-width:2px,color:#FFFFFF
    classDef eng fill:#D97706,stroke:#92400E,stroke-width:3px,color:#FFFFFF
    classDef tgt fill:#0F172A,stroke:#16A34A,stroke-width:2px,color:#FFFFFF
    class api ctrl
    class n1,n2,wp1,wp2,db,f1,f2 eng
    class csi ctrl
    class c1,c2,log1,log2,pv1,nfs tgt

    style cluster fill:#0B1220,stroke:#334155,color:#F1F5F9,fillStyle:solid
    style cp fill:#1E293B,stroke:#334155,stroke-dasharray:5 5,color:#F1F5F9,fillStyle:solid
    style w1 fill:#1E293B,stroke:#334155,stroke-dasharray:5 5,color:#F1F5F9,fillStyle:solid
    style w2 fill:#1E293B,stroke:#334155,stroke-dasharray:5 5,color:#F1F5F9,fillStyle:solid
```

> 此圖只呈現 Pod 擺放位置，Service 之間的流量請見上方「邏輯架構」圖。
> Deploy = Deployment、STS = StatefulSet、DS = DaemonSet。

## 架構定案

兩個環境使用**相同的架構**，差異只在入口、儲存與少數平台設定，以 Kustomize overlay 切換。

| 面向 | 決定 | 本機（`local`） | GKE（`gke`） |
|---|---|---|---|
| 節點 | 設計以 1 control-plane + 2 worker 為準 | kubeadm 單節點 | Autopilot（regional） |
| 對外入口 | 入口層位於 Nginx 前方 | NodePort `30080` | Ingress + 靜態 IP + ManagedCertificate |
| 反向代理 | Nginx Deployment → WordPress（Apache） | ✅ | ✅ |
| 應用 | WordPress Deployment，多副本 | ✅ | ✅ |
| wp-content | NFS，`ReadWriteMany` | nfs-kernel-server + csi-driver-nfs（`nfs-csi`） | Filestore（`standard-rwx`） |
| 資料庫 | MySQL StatefulSet，`replicas: 1`，headless Service | `local-path` | `standard-rwo` |
| 帳密 | Secret 分 root / wordpress 兩組 | secretGenerator | secretGenerator |
| Log | stdout → `/var/log/containers` → Fluentd DS → `/var/log/nginx-blog` | ✅ | 需建立 **WorkloadAllowlist**（見下方） |
| 異常偵測 / 資源 | probes + requests / limits | ✅ | ✅（Autopilot 依 requests 計費） |
| 網路隔離 | NetworkPolicy | 不套用（flannel 不支援） | 套用 |

### 實作時再決定（不影響架構）

- 是否安裝 **metrics-server** 並在本機 demo HPA。
- Nginx / WordPress 的副本數。

## 系統需求與對應實作

| 需求 | 實作方式 |
|------|----------|
| 能獨立管理帳密 | 使用 **Secret** 存放 MySQL root / WordPress DB 帳號密碼，與部署設定分離 |
| 能偵測服務異常 | 為 Nginx、WordPress、MySQL 設定 **livenessProbe** 與 **readinessProbe** |
| 重啟時資料庫資料仍會保留 | MySQL 使用 **PersistentVolumeClaim** 掛載資料目錄 `/var/lib/mysql` |
| 外部使用者可以存取部落格服務 | 本機：Nginx 以 **NodePort** Service 對外開放；GKE：**Ingress** 指向同一個 Service |
| 避免三種服務超量使用硬體資源 | 為 Nginx、WordPress、MySQL 設定 **resources.requests / limits**（亦可搭配 LimitRange / ResourceQuota） |
| Nginx access log 以 node-level 方式保存 | Nginx 將 access log 輸出到 **stdout**，由 kubelet 寫入節點的 `/var/log/containers/`；Fluentd 以 **DaemonSet** 部署於每個節點，讀取後寫入節點上的 `/var/log/nginx-blog/`（**hostPath**）保存 |

## 容器擺放位置

### Pod 拆分

四種容器**各自獨立成不同的 Pod**，不放在同一個 Pod 內：

| 元件 | 工作負載類型 | 理由 |
|------|-------------|------|
| Nginx | Deployment | 無狀態，可獨立擴展與更新 |
| WordPress | Deployment | 與 Nginx 生命週期、擴展需求不同，分開較好管理 |
| MySQL | StatefulSet | 有狀態服務，需要穩定的網路識別與持久儲存 |
| Fluentd | DaemonSet | 每個節點一份，負責收集該節點上的 log |

> 不採用 Nginx + Fluentd sidecar 的原因：需求是 **node-level** 保存 log，DaemonSet 每節點只跑一個 Fluentd，比每個 Nginx Pod 各帶一個 sidecar 更省資源。

### 節點排程

- **Fluentd**：DaemonSet 確保每個節點都有一個，Nginx 不論被排到哪個節點，log 都能被收集。
- **Nginx / WordPress**：多副本時使用 **podAntiAffinity**，盡量分散到不同節點，避免單一節點故障導致服務中斷。
- **MySQL**：本機的 `local-path` PV 本身帶有節點的 nodeAffinity，K8s 會自動把 mysql-0 排到資料所在的節點，manifest 不需另外設定；GKE 的 Persistent Disk 不綁節點，不受此限。
- **WordPress 與 MySQL**：可視情況使用 podAffinity 讓兩者靠近以降低延遲（非必要）。

### Log 收集與保存

採用 K8s 官方文件中的 **node logging agent** 模式：

1. **Nginx 輸出到 stdout**：官方 nginx 映像預設即將 access log 導向 stdout，Nginx 不需掛載任何節點目錄。
2. **kubelet 寫入節點**：container runtime 將容器的 stdout 存到節點的 `/var/log/containers/`。此處僅為暫存，Pod 刪除或檔案輪替後會被清除。
3. **Fluentd 收集並保存**：Fluentd（DaemonSet）唯讀掛載 `/var/log/containers/`，只篩選 `blog` namespace 中 nginx 容器的 log，加上 Pod、節點等資訊後，寫入節點上的 `/var/log/nginx-blog/`（hostPath），按日期分檔保存。

- 每筆 log 都帶有 Pod 名稱，同一節點上有多個 Nginx Pod 也不會互相覆寫。
- Nginx Pod 重啟、刪除或移到其他節點，已保存的 log 不受影響。
- 需規劃 `/var/log/nginx-blog/` 的保留期限（Fluentd 輸出設定或 logrotate），避免撐爆節點磁碟。
- Fluentd 設定放在 **ConfigMap**（`fluent.conf`），未來可用 `@type copy` 同時轉送到 **Loki**、Elasticsearch 等集中式系統，架構不需變動。

> 保存在節點本機是依需求設計；實務上通常會再轉送到集中式 log 系統，列為未來擴充項目。

- **Fluentd 篩選方式**：`/var/log/containers/` 的檔名格式為 `<Pod>_<namespace>_<容器>-<ID>.log`，以 `*_blog_nginx-*.log` 篩選即可，不需向 API 查詢 Pod 資訊，因此不需要額外的 RBAC。
- **GKE Autopilot 限制**：Autopilot 預設只允許**唯讀**掛載 `/var/log`，Fluentd 讀取沒有問題；但寫入 `/var/log/nginx-blog/` 需要建立 **WorkloadAllowlist**，豁免 `autogke-no-write-mode-hostpath` 限制（叢集版本需 1.35 以上）。替代方案是改用 Standard 叢集。參考：[Autopilot security measures](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-security)、[Create allowlists for privileged workloads](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autopilot-privileged-allowlists)。

### wp-content 共享儲存

WordPress 的文章、使用者、設定存在 MySQL，但**上傳的媒體、外掛、佈景主題存在檔案系統** `wp-content/`。WordPress 多副本時若各自使用自己的磁碟，檔案會不一致（例如圖片上傳到 A 副本，請求轉到 B 副本時出現 404），因此 `wp-content` 使用 NFS 共享。

| | 本機 | GKE |
|---|---|---|
| NFS 來源 | 節點主機安裝 `nfs-kernel-server`，匯出 `/srv/nfs/blog` | **Filestore**（Google 代管的 NFS） |
| StorageClass | `nfs-csi`（csi-driver-nfs） | `standard-rwx`（Filestore CSI driver） |
| PVC | `ReadWriteMany` | `ReadWriteMany` |

兩個環境只有 StorageClass 不同，之後以 Kustomize overlay 切換。

- **本機（WSL2）**：實作前需先驗證 nfsd 能啟動；StorageClass 的 server 使用 `127.0.0.1`，避免 WSL2 重開機後 IP 變動。
- **權限**：NFS 目錄需讓 WordPress（`www-data`，uid 33）可寫入，否則上傳會失敗。
- **GKE 清除順序**：Filestore 依使用時間計費，demo 結束時須**先刪 PVC、再刪叢集**，並到 Console 確認沒有殘留的 Filestore instance 與磁碟。

## 維護性

- **設定與映像分離**：`nginx.conf`、Fluentd 設定放在 **ConfigMap**；帳密放在 **Secret**；修改設定不需重建映像。
- **固定映像版本**：使用明確的 tag（如 `wordpress:6.x-apache`、`mysql:8.0`），不使用 `latest`，確保部署可重現。
- **統一命名與標籤**：所有資源放在專屬 **Namespace**（如 `blog`），並使用一致的 labels（`app`、`component`、`tier`）方便查詢與篩選。
- **Kustomize 管理環境**：每個元件一個資料夾，分為 `_base` 與 `local` / `gke` overlay；環境差異只寫在 overlay 的 patch 中，不維護兩份 manifests（同 k8s-tutorial 的 gke-project）。
- **滾動更新**：Deployment 使用 RollingUpdate 策略，搭配 readinessProbe 達到不中斷更新，出問題時可 `kubectl rollout undo` 回滾。
- **資料備份**：規劃 MySQL 定期備份（例如 CronJob 執行 `mysqldump`），PVC 不等於備份。

## 可擴展性

| 元件 | 擴展方式 | 注意事項 |
|------|---------|---------|
| Nginx | 水平擴展（增加 replicas），可搭配 **HPA** | 無狀態，最容易擴展 |
| WordPress | 水平擴展，可搭配 **HPA** | `wp-content` 使用 **NFS（ReadWriteMany）** 共享，多副本看到同一份檔案，詳見「wp-content 共享儲存」 |
| MySQL | 初期單一副本，先垂直擴展（調高 resources） | 需要時再考慮主從複製（讀寫分離）或改用外部託管資料庫 |
| Fluentd | 隨節點數自動擴展（DaemonSet） | 節點增加時自動部署，不需手動調整 |

- HPA 依賴 `resources.requests` 計算使用率，因此資源設定同時也是擴展的前提。
- 需安裝 **metrics-server** 才能使用 HPA。
- 未來 log 量變大或需要集中查詢時，可在 Fluentd 設定加入輸出目標（如 Loki、Elasticsearch），同時保留節點上的 log。

## 目錄結構（規劃）

```
.
├── README.md
└── manifests/
    ├── namespaces/                 # blog、logging
    ├── shared-config/
    │   ├── local/                  # secretGenerator：root / wordpress 帳密（.env）
    │   └── gke/                    # 同上，不同密碼；NetworkPolicy
    ├── mysql/
    │   ├── _base/                  # StatefulSet + headless Service
    │   ├── local/
    │   └── gke/                    # patch：StorageClass → standard-rwo
    ├── wordpress/
    │   ├── _base/                  # Deployment + ClusterIP Service + wp-content PVC
    │   ├── local/                  # StorageClass → nfs-csi
    │   └── gke/                    # StorageClass → standard-rwx
    ├── nginx/
    │   ├── _base/                  # Deployment + NodePort Service + nginx.conf（configMapGenerator）
    │   ├── local/
    │   └── gke/                    # Ingress + ManagedCertificate
    ├── fluentd/
    │   ├── _base/                  # DaemonSet + fluent.conf（configMapGenerator）
    │   ├── local/
    │   └── gke/                    # WorkloadAllowlist
    ├── storage/
    │   └── local/                  # NFS StorageClass（nfs-csi）
    └── envs/
        ├── local/                  # 一次引入所有 local overlay
        └── gke/                    # 一次引入所有 gke overlay
```

預估約 35～40 個檔案，與 gke-project（33 個）相近，其中約一半是只有幾行的 `kustomization.yaml`。

## 預計部署方式（本機）

前置作業（不在 Kustomize 中）：

```bash
# 1. 節點主機安裝並設定 NFS server（匯出 /srv/nfs/blog）
sudo apt install -y nfs-kernel-server nfs-common

# 2. 以 Helm 安裝 csi-driver-nfs
helm repo add csi-driver-nfs https://raw.githubusercontent.com/kubernetes-csi/csi-driver-nfs/master/charts
helm install csi-driver-nfs csi-driver-nfs/csi-driver-nfs -n kube-system
```

部署與確認：

```bash
kubectl apply -k manifests/envs/local

kubectl get pods,svc,pvc -n blog
kubectl get pods -n logging
```

瀏覽器開啟 `http://<NodeIP>:30080` 即可進入 WordPress 安裝頁面。

```bash
# 清除
kubectl delete -k manifests/envs/local
```
