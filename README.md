# K8s Blog Platform

> 目前狀態：**本機環境已完成**（6 項需求皆已實作並驗證），下一階段為 GKE；進度見下方「[實作進度](#實作進度本機)」。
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
    fontFamily: '"Comic Sans MS", "Comic Sans", "Segoe Print", "Bradley Hand", cursive'
    lineColor: '#94A3B8'
    edgeLabelBackground: '#475569'
  themeCSS: |
    .edgeLabel, .edgeLabel p, .edgeLabel span { color: #FFFFFF !important; }
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    users["👥 Users"]
    subgraph cluster["K8s 叢集"]
        subgraph blog["blog namespace"]
            nSvc["🔀 nginx-svc<br/>NodePort<br/>30080 → 80"]
            nginx["📦 nginx<br/>Deployment"]
            cfg["📝 ConfigMap nginx-conf<br/>default.conf"]
            wSvc["🔀 wordpress-svc<br/>ClusterIP<br/>80 → 80"]
            wp["📦 wordpress (apache)<br/>Deployment"]
            wPvc["💾 PVC wp-content<br/>RWX · nfs-csi"]
            sec["🔐 Secrets<br/>root / wordpress 帳密<br/>WordPress 金鑰"]
            mSvc["🔀 mysql-svc<br/>headless（只做 DNS）<br/>3306"]
            db["🗂️ mysql<br/>StatefulSet"]
            mPvc["💾 PVC mysql-data<br/>RWO · local-path"]
            nSvc --> nginx
            cfg -.-> nginx
            nginx -->|"proxy_pass"| wSvc --> wp
            wp --> wPvc
            sec -.-> wp
            wp -->|"mysql-0.mysql-svc:3306"| mSvc --> db
            sec -.-> db
            db --> mPvc
        end
        ctrLog["📄 /var/log/containers（每個節點）<br/>container runtime 寫入，暫存"]
        subgraph logging["logging namespace"]
            fcfg["📝 ConfigMap<br/>fluent.conf"]
            fluentd["📦 fluentd<br/>DaemonSet"]
            fcfg -.-> fluentd
        end
        hostLog["📁 hostPath（每個節點）<br/>/var/log/nginx-blog<br/>保存位置"]
    end
    users -.->|"NodeIP:30080"| nSvc
    nginx -->|"stdout"| ctrLog
    ctrLog -->|"hostPath 唯讀掛載"| fluentd
    fluentd -->|"寫入保存"| hostLog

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

> 入口以本機為例（NodePort `30080`）；GKE 改由 Ingress 指向同一個 nginx-svc，其餘流量路徑相同。

### 部署架構（節點擺放）

```mermaid
---
config:
  look: handDrawn
  theme: default
  themeVariables:
    fontFamily: '"Comic Sans MS", "Comic Sans", "Segoe Print", "Bradley Hand", cursive'
    lineColor: '#94A3B8'
    edgeLabelBackground: '#475569'
  themeCSS: |
    .edgeLabel, .edgeLabel p, .edgeLabel span { color: #FFFFFF !important; }
  flowchart:
    wrappingWidth: 400
---
flowchart TB
    subgraph cluster["K8s 叢集"]
        subgraph cp["🧠 control-plane"]
            api["⚙️ kube-apiserver / etcd<br/>scheduler / controller-manager"]
        end
        subgraph w2["🖥️ worker-2"]
            wp2["📦 wordpress Pod<br/>(Deployment)"]
            n2["📦 nginx Pod<br/>(Deployment)"]
            f2["📦 fluentd Pod<br/>(DaemonSet)"]
            c2["📄 /var/log/containers"]
            log2["📁 hostPath<br/>/var/log/nginx-blog"]
            n2 -->|"stdout"| c2
            c2 -->|"hostPath 唯讀掛載"| f2
            f2 -->|"寫入保存"| log2
        end
        subgraph w1["🖥️ worker-1"]
            wp1["📦 wordpress Pod<br/>(Deployment)"]
            n1["📦 nginx Pod<br/>(Deployment)"]
            f1["📦 fluentd Pod<br/>(DaemonSet)"]
            c1["📄 /var/log/containers"]
            log1["📁 hostPath<br/>/var/log/nginx-blog"]
            db["🗂️ mysql-0 Pod<br/>(StatefulSet, replicas: 1)<br/>local-path PV 綁定 worker-1"]
            pv1["💽 PVC → PV mysql-data<br/>本機目錄 (local-path)"]
            n1 -->|"stdout"| c1
            c1 -->|"hostPath 唯讀掛載"| f1
            f1 -->|"寫入保存"| log1
            db --> pv1
        end
        csi["🔌 csi-driver-nfs<br/>StorageClass nfs-csi"]
        wPvc["💾 PVC wp-content<br/>RWX（兩個副本共用）"]
        wPv["💽 PV<br/>nfs-csi 動態建立"]
    end
    nfs["💽 NFS server（叢集外）<br/>本機：nfs-kernel-server /srv/nfs/blog<br/>GKE：Filestore"]
    api -.->|"排程"| w2
    api -.->|"排程"| w1
    wp2 --> wPvc
    wp1 --> wPvc
    wPvc -->|"bound"| wPv
    wPv -->|"NFS 掛載"| nfs
    csi -.->|"動態建立"| wPv

    classDef ctrl fill:#0F172A,stroke:#2563EB,stroke-width:2px,color:#FFFFFF
    classDef eng fill:#D97706,stroke:#92400E,stroke-width:3px,color:#FFFFFF
    classDef tgt fill:#0F172A,stroke:#16A34A,stroke-width:2px,color:#FFFFFF
    class api,csi ctrl
    class n1,n2,wp1,wp2,db,f1,f2 eng
    class c1,c2,log1,log2,pv1,wPvc,wPv,nfs tgt

    style cluster fill:#1E293B,stroke:#334155,color:#F1F5F9,fillStyle:solid
    style cp fill:#000000,stroke:#94A3B8,color:#FFFFFF,fillStyle:solid
    style w1 fill:#000000,stroke:#94A3B8,color:#FFFFFF,fillStyle:solid
    style w2 fill:#000000,stroke:#94A3B8,color:#FFFFFF,fillStyle:solid
```

> 此圖只呈現 Pod 擺放位置，Service 之間的流量請見上方「邏輯架構」圖。
> 節點配置為設計目標（1 control-plane + 2 worker）；本機 kubeadm 單節點時所有 Pod 都在同一節點，GKE Autopilot 則由平台管理節點。
> Nginx / WordPress 的分布為示意：以 podAntiAffinity（preferred）盡量分散到不同節點，實際位置以排程結果為準。

## 架構定案

兩個環境使用**相同的架構**，差異只在入口、儲存與少數平台設定，以 Kustomize overlay 切換。

| 面向 | 決定 | 本機（`local`） | GKE（`gke`） |
|---|---|---|---|
| 節點 | 設計以 1 control-plane + 2 worker 為準 | kubeadm 單節點 | Autopilot（regional） |
| 對外入口 | 入口層位於 Nginx 前方；base 的 nginx-svc 為 ClusterIP | patch 成 NodePort `30080` | Ingress + 靜態 IP + ManagedCertificate |
| 反向代理 | Nginx Deployment → WordPress（Apache） | ✅ | ✅ |
| 應用 | WordPress Deployment，多副本 | ✅ | ✅ |
| wp-content | NFS，`ReadWriteMany` | nfs-kernel-server + csi-driver-nfs（`nfs-csi`） | Filestore（`standard-rwx`） |
| 資料庫 | MySQL StatefulSet，`replicas: 1`，headless Service | `local-path` | `standard-rwo` |
| 帳密 | Secret 分三個：root 帳密、wordpress 帳密、WordPress 金鑰（salts）；`.env` 不進 git，只 commit `.example` | secretGenerator | secretGenerator |
| Log | stdout → `/var/log/containers` → Fluentd DS → `/var/log/nginx-blog` | ✅ | 需建立 **WorkloadAllowlist**（見下方） |
| 異常偵測 / 資源 | probes + requests / limits | ✅ | ✅（Autopilot 依 requests 計費） |
| 網路隔離 | NetworkPolicy | 不套用（flannel 不支援） | 套用 |

### 實作時決定的事項

- **副本數**：Nginx、WordPress 各 2 個（MySQL 固定 1 個）。
- **metrics-server / HPA**：本機未實作，列為擴充項目（見「可擴展性」）。

## 系統需求與對應實作

| 需求 | 實作方式 |
|------|----------|
| 能獨立管理帳密 | 使用 **Secret** 存放 MySQL root / WordPress DB 帳號密碼，與部署設定分離 |
| 能偵測服務異常 | 為 Nginx、WordPress、MySQL 設定 **livenessProbe** 與 **readinessProbe** |
| 重啟時資料庫資料仍會保留 | MySQL 使用 **PersistentVolumeClaim** 掛載資料目錄 `/var/lib/mysql` |
| 外部使用者可以存取部落格服務 | 本機：Nginx 以 **NodePort** Service 對外開放；GKE：**Ingress** 指向同一個 Service |
| 避免三種服務超量使用硬體資源 | 為 Nginx、WordPress、MySQL 設定 **resources.requests / limits**（亦可搭配 LimitRange / ResourceQuota） |
| Nginx access log 以 node-level 方式保存 | Nginx 將 access log 輸出到 **stdout**，由 container runtime 寫入節點的 `/var/log/containers/`；Fluentd 以 **DaemonSet** 部署於每個節點，讀取後寫入節點上的 `/var/log/nginx-blog/`（**hostPath**）保存 |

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
2. **container runtime 寫入節點**：container runtime（containerd）將容器的 stdout 存到節點的 `/var/log/pods/`，並在 `/var/log/containers/` 建立指向它的 symlink；kubelet 負責檔案輪替。此處僅為暫存，Pod 刪除或檔案輪替後會被清除。
3. **Fluentd 收集並保存**：Fluentd（DaemonSet）**唯讀掛載整個 `/var/log`**（`/var/log/containers/` 內只是 symlink，實際檔案在 `/var/log/pods/`，只掛前者會讀不到內容），只篩選 `blog` namespace 中 nginx 容器的 log，加上 Pod、節點等資訊後，寫入節點上的 `/var/log/nginx-blog/`（hostPath），按日期分檔保存。

```
/var/log/nginx-blog/
├── access.2026-12-15.log    # 一天一檔（UTC 日期），該節點所有 nginx Pod 寫在一起，一行一筆 JSON
└── .fluentd/
    ├── nginx.pos            # 每個來源檔讀到的位置：Fluentd 重啟後接著讀，不重複、不遺漏
    └── buffer/              # 尚未寫出的暫存（每 10 秒寫出一次）
```

- **只保留 access log**：條件為 `stdout` 且內容以 `{` 開頭。stderr 是 nginx 的 error log；nginx 映像的啟動腳本（`/docker-entrypoint.sh: ...`）也會印到 stdout，以 JSON 條件排除。
- **以 root 執行**：節點上的容器 log（`/var/log/pods/`）只有 root 可讀，Fluentd 映像預設的 `fluent` 使用者讀不到。
- 每筆 log 都帶有 Pod 名稱，同一節點上有多個 Nginx Pod 也不會互相覆寫。
- Nginx Pod 重啟、刪除或移到其他節點，已保存的 log 不受影響。
- **尚未實作**：`/var/log/nginx-blog/` 的保留期限（logrotate 或 CronJob 清理），目前檔案會持續累積，需避免撐爆節點磁碟。
- Fluentd 設定放在 **ConfigMap**（`fluent.conf`），未來可用 `@type copy` 同時轉送到 **Loki**、Elasticsearch 等集中式系統，架構不需變動。

> 保存在節點本機是依需求設計；實務上通常會再轉送到集中式 log 系統，列為未來擴充項目。

- **Fluentd 篩選方式**：`/var/log/containers/` 的檔名格式為 `<Pod>_<namespace>_<容器>-<ID>.log`，以 `*_blog_nginx-*.log` 篩選即可，不需向 API 查詢 Pod 資訊，因此不需要額外的 RBAC。
- **GKE Autopilot 限制**：Autopilot 預設只允許**唯讀**掛載 `/var/log`，Fluentd 讀取沒有問題；但寫入 `/var/log/nginx-blog/` 需要建立 **WorkloadAllowlist**，豁免 `autogke-no-write-mode-hostpath` 限制（叢集版本需 1.35 以上）。替代方案是改用 Standard 叢集。參考：[Autopilot security measures](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/autopilot-security)、[Create allowlists for privileged workloads](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/autopilot-privileged-allowlists)。

### wp-content 共享儲存

WordPress 的文章、使用者、設定存在 MySQL，但**上傳的媒體、外掛、佈景主題存在檔案系統** `wp-content/`。WordPress 多副本時若各自使用自己的磁碟，檔案會不一致（例如圖片上傳到 A 副本，請求轉到 B 副本時出現 404），因此 `wp-content` 使用 NFS 共享。

之所以需要 NFS：`ReadWriteOnce`（RWO）限制的是**節點**，同一節點上的 Pod 可共用，但副本分散到不同節點時，第二個節點掛不上（`Multi-Attach error`）；local-path 的資料也只存在單一節點上。跨節點共用需 `ReadWriteMany`（RWX），而 RWX 需由共享檔案系統（NFS、Filestore 等）提供。單節點環境看不出差別，但架構以多節點為前提。

| | 本機 | GKE |
|---|---|---|
| NFS 來源 | 節點主機安裝 `nfs-kernel-server`，匯出 `/srv/nfs/blog` | **Filestore**（Google 代管的 NFS） |
| StorageClass | `nfs-csi`（csi-driver-nfs） | `standard-rwx`（Filestore CSI driver） |
| PVC | `ReadWriteMany` | `ReadWriteMany` |

兩個環境只有 StorageClass 不同，之後以 Kustomize overlay 切換。

- **本機（WSL2）**：實作前需先驗證 nfsd 能啟動（見 [docs/local-prerequisites.md](docs/local-prerequisites.md)）；StorageClass 的 server 使用 `127.0.0.1`，避免 WSL2 重開機後 IP 變動。
- **權限**：NFS 目錄需讓 WordPress（`www-data`，uid 33）可寫入，否則上傳會失敗。
- **GKE 清除順序**：Filestore 依使用時間計費，demo 結束時須**先刪 PVC、再刪叢集**，並到 Console 確認沒有殘留的 Filestore instance 與磁碟。

## 維護性

- **設定與映像分離**：`nginx.conf`、Fluentd 設定放在 **ConfigMap**；帳密放在 **Secret**；修改設定不需重建映像。
- **固定映像版本**：使用明確的 tag（如 `wordpress:7.2.0-apache`、`mysql:8.4`），不使用 `latest`，確保部署可重現。
- **統一命名與標籤**：所有資源放在專屬 **Namespace**（如 `blog`），並以一致的 `app` label（`mysql`、`wordpress`、`nginx`、`fluentd`）標示所屬元件，方便查詢與篩選（Kustomize `labels` 統一加上）。
- **Kustomize 管理環境**：每個元件一個資料夾，分為 `_base` 與 `local` / `gke` overlay；`_base` 只放共通設定，環境差異只寫在 overlay 的 patch 中，不維護兩份 manifests（同 k8s-tutorial 的 gke-project，詳見「目錄結構」）。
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

## 目錄結構

```
.
├── README.md
├── .gitignore                         # 排除 shared-config 的 .env.*（保留 *.example）
├── docs/
│   ├── local-prerequisites.md         # 本機前置作業（NFS server、csi-driver-nfs 等）
│   ├── logic-architecture.excalidraw       # 邏輯架構圖（Excalidraw 原始檔）
│   └── deployment-architecture.excalidraw  # 部署架構圖（Excalidraw 原始檔）
└── manifests/
    ├── namespaces/                    # blog、logging
    ├── shared-config/
    │   ├── local/                     # secretGenerator：root / wordpress 帳密、WordPress 金鑰（.env 不進 git，附 .example）
    │   └── gke/                       # 同上 + NetworkPolicy
    ├── mysql/      _base / local / gke    # StatefulSet + headless Service；overlay 指定 StorageClass
    ├── wordpress/  _base / local / gke    # Deployment + ClusterIP Service + wp-content PVC；overlay 指定 StorageClass
    ├── nginx/      _base / local / gke    # base 為 ClusterIP；local → NodePort 30080、gke → Ingress + ManagedCertificate
    ├── fluentd/    _base / local / gke    # DaemonSet + fluent.conf；gke 加 WorkloadAllowlist
    ├── storage/local/                 # nfs-csi StorageClass
    └── envs/local、envs/gke           # 一次引入該環境所有 overlay
```

> 目前只建立了 `_base` 與 `local`（含 `envs/local`）；所有 `gke` 相關目錄在 GKE 階段建立。

命名沿用 k8s-tutorial 的 gke-project：檔名為「元件-資源縮寫」（如 `mysql-ss.yaml`、`nginx-svc.yaml`），patch 以動詞命名（如 `use-nodeport.yaml`），機密檔為 `.env.<名稱>.<環境>`（帳密用 `-creds`，WordPress 金鑰用 `-salts`）。詳細檔案以程式碼為準。

**規則**

- **`_base` 只放兩個環境都一樣的設定**：Service 一律 ClusterIP、PVC 不指定 StorageClass；入口類型與 StorageClass 等平台差異一律寫在 overlay 的 patch。
- **保留沒有 patch 的 overlay**（如 `fluentd/local`）：每個元件都有 `local` / `gke`，結構一致，之後要加 patch 時位置已經在。
- **先做 `local`，驗證完再建 `gke`**：本機階段只建立 `local` overlay，以 `kubectl apply -k` 驗證通過後，進入 GKE 階段時再補上各元件的 `gke` overlay。
- **Secret 名稱固定**：`shared-config` 設定 `disableNameSuffixHash: true`（同 k8s-tutorial），其他資料夾以固定名稱引用，因此各元件的 overlay 也能單獨 apply。代價是改密碼後不會自動重新部署 Pod，需手動 `kubectl rollout restart`；MySQL 的 root 密碼本來就只在首次初始化時使用，影響不大。
- **帳密不進 git**：`.env.*` 由 `.gitignore` 排除，只 commit 對應的 `.example` 範本；clone 後複製 `.example` 並填入密碼。
- **機密集中在 shared-config**：依使用者分成三個 Secret（`mysql-root-creds` 只給 MySQL、`mysql-wordpress-creds` 給 MySQL 與 WordPress、`wordpress-salts` 只給 WordPress），每個元件只引用自己需要的；即使只有單一元件使用（如 `wordpress-salts`），也放在 shared-config 集中管理。
- **GKE 入口**：Ingress 直接指向 ClusterIP 的 nginx-svc（Autopilot 為 VPC-native，預設以 NEG 連到 Pod），不需要 NodePort。

## 實作進度（本機）

每完成一步即以 `kubectl apply -k` 驗證並勾選。

- [x] namespaces：`blog`、`logging`
- [x] shared-config：root / wordpress 帳密（含 `.gitignore`、`.example`）
- [x] mysql：StatefulSet + headless Service
- [x] 前置作業：NFS server、csi-driver-nfs（見 [docs/local-prerequisites.md](docs/local-prerequisites.md)）
- [x] storage + wordpress：nfs-csi StorageClass、Deployment + Service + wp-content PVC
- [x] nginx：Deployment + Service + nginx.conf（已完成 WordPress 安裝與上述 7 步驗證）
- [x] fluentd：DaemonSet + fluent.conf（已驗證：刪除 nginx Pod 後 log 仍保留、Fluentd 重啟不重複）
- [x] envs/local：整合，一次套用整個環境（`kubectl diff` 與逐一套用的結果無差異）
- [x] 從零部署：`delete -k` 刪除整個環境後重新 `apply -k`，約 1.5 分鐘全部 Ready，重新安裝 WordPress 並通過 7 步驗證；可重複執行（nfs-csi 子目錄加上 PV 名稱後，封存不再衝突）

## 部署方式（本機）

**前置作業**（不在 Kustomize 中，首次部署前完成一次）：local-path-provisioner、帳密檔、NFS server、csi-driver-nfs，步驟見 [docs/local-prerequisites.md](docs/local-prerequisites.md)。

部署與確認（一次套用整個環境）：

```bash
kubectl kustomize manifests/envs/local     # 預覽組合後的完整 YAML
kubectl diff -k manifests/envs/local       # 與叢集現況比較，沒有輸出表示沒有差異
kubectl apply -k manifests/envs/local

kubectl get pods,svc,pvc -n blog
kubectl get pods -n logging
```

瀏覽器開啟 `http://<NodeIP>:30080` 即可進入 WordPress 安裝頁面（WSL2 的連線方式見下方「檢查 Nginx」）。

- `envs/local` 只負責組合各元件的 `local` overlay，namespace、patch 都由各元件自己的 overlay 指定。`resources` 的順序不影響結果：Kustomize 依資源種類排序輸出（Namespace、StorageClass 等排在前面）。
- 重複 apply 時，`secret/wordpress-salts` 與 `statefulset.apps/mysql` 固定顯示 `configured`，實際上沒有變更（`kubectl diff` 無差異、StatefulSet 的 generation 不變）。原因是 client-side apply 算出的 patch 不為空：前者是 kustomize 產生的長 base64 字串帶有換行，後者是 API server 會在 `volumeClaimTemplates` 補上預設欄位。是否真的有變更以 `kubectl diff` 為準。

> 開發時也可以只套用單一元件（例如 `kubectl apply -k manifests/mysql/local`），前提是 `namespaces` 與 `shared-config/local` 已先套用。

```bash
# 清除
kubectl delete -k manifests/envs/local
```

> ⚠️ `delete -k` 會刪除整個環境，**包含 namespace 與 PVC**：`wp-content` PVC 寫在 manifests 中會被直接刪除；`mysql-data-mysql-0` 由 StatefulSet 自動建立，但刪除 namespace 時會一併刪除。結果：
> - **MySQL 資料消失**：local-path 的回收策略為 `Delete`，節點上的資料目錄被清除，重新部署後需重新安裝 WordPress。
> - **wp-content 被封存**：nfs-csi 設定 `onDelete: archive`，目錄改名為 `/srv/nfs/blog/archived-blog-wp-content-<PV 名稱>`，重新部署會建立新的空目錄，不會自動接回。封存目錄每次 delete 都會累積，不需要時以 `sudo rm -rf /srv/nfs/blog/archived-*` 清除（勿刪除沒有 `archived-` 開頭的使用中目錄）。
> - **nginx access log 保留**：`/var/log/nginx-blog/` 是 hostPath，不受影響。
>
> 已驗證：刪除後 namespace、PV、StorageClass 皆清除，`/opt/local-path-provisioner/` 清空，wp-content 封存為 `archived-blog-wp-content-<PV 名稱>`，`/var/log/nginx-blog/` 保留；重新 `apply -k` 後建立新的 PV 與空目錄，WordPress 回到安裝頁。連續多次 delete / apply，每次的封存目錄名稱不同，PV 皆正常刪除。
>
> 為什麼子目錄要加上 PV 名稱：原本 `subDir` 只用 `<namespace>-<PVC 名稱>`（`blog-wp-content`），第二次 delete 時封存名稱與上次的 `archived-blog-wp-content` 相同，改名失敗（`file exists`），PV 卡在 `Released` 並持續重試；新的 PVC 還會沿用未被封存的舊目錄。加上 PV 名稱後每次都是新目錄，不會衝突。
>
> 只想重新部署某個元件時，改用該元件的 overlay（例如 `kubectl delete -k manifests/nginx/local`），不會動到 namespace 與 PVC（例外：`wordpress/local` 包含 `wp-content` PVC，刪除時同樣會封存 wp-content）。

**保留資料、只重建工作負載**：Pod 以 `claimName` 依名稱找同 namespace 的 PVC，PVC 沒有 Pod 使用時仍維持 `Bound`。只要 PVC 不刪，重新 apply 後新的 Pod 會接回原本的 PV 與資料（MySQL、wp-content 皆同）：

```bash
kubectl delete deploy wordpress nginx -n blog
kubectl delete sts mysql -n blog
kubectl apply -k manifests/envs/local     # 重建工作負載，PVC 沿用（顯示 unchanged）
```

> 封存的 wp-content 不會自動接回；若要還原，需在 apply 後停止 WordPress，將封存目錄的內容複製到新的 `blog-wp-content-<PV 名稱>` 目錄。但文章、媒體庫紀錄等存在 MySQL，只還原 wp-content 無法恢復網站，需搭配 MySQL 備份（見「維護性」）。

### 檢查 MySQL

帳密已在容器的環境變數中，進入 Pod 後直接使用：

```bash
# 進入 Pod 的 shell，再登入 MySQL（wordpress 帳號；root 改用 -u root -p"$MYSQL_ROOT_PASSWORD"）
kubectl exec -it -n blog mysql-0 -- bash
mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"

# 或不進 shell，直接執行一條查詢（以 sh -c 包起來，變數才會在容器內展開）
kubectl exec -n blog mysql-0 -- sh -c 'mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SHOW GRANTS; SHOW TABLES;"'
```

### 驗證資料保留

已驗證：**刪除 Pod**、**刪除 StatefulSet 後重新套用**，資料都會保留（新的 `mysql-0` 會接回同一個 PVC `mysql-data-mysql-0`）。

```bash
# 1. 寫入測試資料
kubectl exec -n blog mysql-0 -- sh -c 'mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "CREATE TABLE t (v INT); INSERT INTO t VALUES (1);"'

# 2a. 刪除 Pod，等 StatefulSet 重建
kubectl delete pod mysql-0 -n blog
kubectl wait --for=condition=Ready pod/mysql-0 -n blog --timeout=180s

# 2b. 或刪除整個 StatefulSet 再重新套用（PVC 預設不會被刪除）
kubectl delete -k manifests/mysql/local
kubectl apply -k manifests/mysql/local
kubectl wait --for=condition=Ready pod/mysql-0 -n blog --timeout=180s

# 3. 確認資料還在（看到 1 即成功），並刪除測試資料表
kubectl exec -n blog mysql-0 -- sh -c 'mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SELECT * FROM t; DROP TABLE t;"'
```

> ⚠️ 刪除 PVC（`kubectl delete pvc mysql-data-mysql-0 -n blog`）或 namespace 會讓資料消失：local-path 的回收策略為 `Delete`，PV 與節點上的資料目錄會一併清除。

### 檢查 WordPress

`wordpress-svc` 是 ClusterIP，只在叢集內可連。WSL 本身就是節點，可直接 `curl` ClusterIP；Windows 的瀏覽器則需透過 port-forward：

```bash
# 在 WSL 內直接測試（302 → /wp-admin/install.php 表示 WordPress 已連上 MySQL、等待安裝）
curl -I http://$(kubectl get svc wordpress-svc -n blog -o jsonpath='{.spec.clusterIP}')/

# 讓 Windows 瀏覽器連線：保持這個終端機開著，再開 http://localhost:8080（WSL2 會把 localhost 轉給 Windows）
kubectl port-forward -n blog svc/wordpress-svc 8080:80
# k9s 也可以：在 Service 列表選 wordpress-svc 按 Shift+F 設定轉發，:pf 查看、Ctrl+D 刪除

# 兩個副本共用 wp-content（擁有者應為 www-data）、金鑰已載入（應為 8）
kubectl exec -n blog deploy/wordpress -- ls -ld /var/www/html/wp-content
kubectl exec -n blog deploy/wordpress -- sh -c 'env | grep -c "^WORDPRESS_.*_\(KEY\|SALT\)="'
ls -l /srv/nfs/blog/blog-wp-content-*        # 主機上的 NFS 目錄（名稱含 PV 名稱）
```

> ⚠️ port-forward 只用來確認安裝頁，**先不要完成安裝**：WordPress 會把網站網址記成當下的位址（如 `http://localhost:8080`），之後改從 Nginx（`:30080`）進入時連結與導向會出錯。待 Nginx 完成後再從 `:30080` 安裝；若已裝過，可到後台「設定 → 一般」修改網址。

### 檢查 Nginx

```bash
kubectl rollout status deploy/nginx -n blog
kubectl get svc nginx-svc -n blog             # TYPE 為 NodePort，PORT(S) 為 80:30080/TCP

# 在 WSL 內走 NodePort（WSL 本身就是節點）
curl -I http://localhost:30080/               # 302 → http://localhost:30080/wp-admin/install.php（保留 :30080）
curl http://localhost:30080/healthz           # ok（probe 專用，不經過 WordPress）

# access log 為 JSON、輸出到 stdout（/healthz 不會記錄）
kubectl logs -n blog -l app=nginx --tail=5 --prefix
```

**從 Windows 瀏覽器連線（WSL2 NAT 模式）**

NodePort 只是節點上的 iptables 規則，WSL 內沒有程式在「監聽」30080，因此 Windows 的 `localhost:30080` 不會自動轉進 WSL（VS Code 的 Ports 面板也轉不了）。有兩種方式：

| 方式 | Windows 瀏覽器開 | 說明 |
|---|---|---|
| 直接走 NodePort | `http://<WSL IP>:30080` | WSL IP 以 `hostname -I \| awk '{print $1}'` 查詢；**WSL 重開機後 IP 會變** |
| port-forward | `http://localhost:30080` | 在 WSL 執行 `kubectl port-forward -n blog svc/nginx-svc 30080:80` 並保持開著；網址固定 |

> port-forward 的 `30080:80` 是「本機 port : Service port」，不經過 NodePort；本機 port 選 30080 是為了讓網址與 NodePort 一致。

### 完成 WordPress 安裝並驗證

WordPress 第一次使用時需完成初始設定（建立資料表、管理員帳號），並會把**當下網址列的網址**存成網站網址。為了讓網址固定，以 `localhost:30080` 安裝：

1. **開 port-forward**（保持開著）：`kubectl port-forward -n blog svc/nginx-svc 30080:80`
2. **以 localhost 開啟安裝頁**：Windows 瀏覽器開 `http://localhost:30080`（網址列必須是 `localhost`，不要用 WSL IP 的分頁）。
3. **完成安裝**：選語言 → 填網站標題、管理員帳號、密碼、Email → 安裝 WordPress。
4. **確認資料表與網站網址**（`siteurl`、`home` 應為 `http://localhost:30080`）：
   ```bash
   kubectl exec -n blog mysql-0 -- sh -c 'mysql -u "$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE" -e "SHOW TABLES; SELECT option_name, option_value FROM wp_options WHERE option_name IN (\"siteurl\",\"home\");"'
   ```
5. **跨副本登入**：登入後台後多重新整理幾次，不會被登出 → 兩個 WordPress 副本共用 `wordpress-salts`。
6. **共用 wp-content**：上傳一張圖片，在媒體庫／文章中多重新整理幾次都看得到 → 兩個副本共用 NFS 上的 wp-content。
   ```bash
   find /srv/nfs/blog/blog-wp-content-*/uploads -type f   # 主機（NFS server）上看得到上傳的檔案

   # 兩個 Pod 都看得到同樣的檔案（只有一個 Pod 處理了上傳）
   for p in $(kubectl get pod -n blog -l app=wordpress -o name); do
     echo "== $p"; kubectl exec -n blog $p -- find /var/www/html/wp-content/uploads -type f
   done
   ```
   上傳一張會出現多個檔案：原圖加上 WordPress 自動產生的縮圖（如 `-150x150`、`-300x…`），尺寸可在後台「設定 → 媒體」調整。
7. **access log**：瀏覽的紀錄出現在 Nginx 的 JSON log 中。
   ```bash
   kubectl logs -n blog -l app=nginx --tail=5 --prefix
   ```
   開著後台時會持續看到 `POST /wp-admin/admin-ajax.php`，那是 WordPress 的 Heartbeat（自動儲存、登入檢查），屬正常流量。`kubectl logs` 只看得到現存 Pod 的 log；node-level 保存見下方「檢查 Fluentd」。

> 安裝後若以 WSL IP 開啟首頁，頁面中的連結與登入後的導向都會指向 `localhost:30080`，需開著 port-forward 才能繼續使用。

### 檢查 Fluentd

```bash
kubectl get ds,pods -n logging                     # 每個節點一個 fluentd Pod
kubectl logs -n logging ds/fluentd | grep -E 'following tail|warn|error'   # 正在追蹤哪些 nginx log 檔

# 保存的 log（權限 644，不需 sudo）；瀏覽網站後約 10 秒內出現
ls -lh /var/log/nginx-blog/
tail -f /var/log/nginx-blog/access.*.log
```

**驗證 node-level 保存**：刪除 nginx Pod 後，舊 Pod 的 log 仍在保存檔中（`kubectl logs` 已查不到），新 Pod 的 log 也會自動接著收集。

```bash
wc -l /var/log/nginx-blog/access.*.log             # 記下行數
kubectl delete pod -n blog -l app=nginx            # Deployment 會自動重建
wc -l /var/log/nginx-blog/access.*.log             # 行數不會變少
grep -c '"pod":"<舊 Pod 名稱>"' /var/log/nginx-blog/access.*.log   # 舊 Pod 的 log 還在
```

> 原始來源在節點的 `/var/log/containers/`（symlink，檔名 `<Pod>_<namespace>_<容器>-<ID>.log`）與 `/var/log/pods/`（實際檔案，需 sudo）。每行帶有 containerd 的前綴（`<時間> stdout F <內容>`），Pod 刪除後即被清除。
