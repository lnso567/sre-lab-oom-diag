# SRE Lab：高併發 OOM 自癒

A hands-on lab that triggers OOMKilled by stress-testing a memory-bound Pod, traces the kill through cgroup v2 and kernel OOM Killer, then implements HPA-based auto-scaling as self-healing.

## 技術棧

- **Kubernetes** (kind) — 本地叢集
- **cgroup v2** — Linux 核心記憶體限制機制
- **OOM Killer** — Kernel 層級的 process 終止機制
- **HorizontalPodAutoscaler (HPA)** — 基於資源指標的自動擴容
- **polinux/stress** — 壓力測試工具
- **metrics-server** — HPA 所需的資源指標收集

## 打通鏈

```
k6 / stress 壓力測試
    │
    ├── Pod memory 使用率上升
    │       │
    │       ├── 超過 resources.limits.memory (256Mi)
    │       │       │
    │       │       ├── cgroup v2 memory.events → oom +1
    │       │       ├── Kernel OOM Killer → SIGKILL
    │       │       └── Pod 狀態 → OOMKilled (Exit Code 137)
    │       │
    │       └── HPA 自動擴容（低於 80% 閾值時防禦）
    │               │
    │               ├── 1 → 3 → 5 replicas
    │               └── 壓力分散 → 系統穩定
```

## 故障場景

### 場景 1：OOM 觸發與核心層級驗證
- **觸發方式**：stress 工具申請超過 limit 的記憶體
- **K8s 層觀察**：Pod 狀態變為 OOMKilled
- **核心層驗證**：
  - `kubectl describe pod` → Exit Code 137
  - `dmesg -T | grep oom` → Kernel OOM Killer 日誌
  - `cat memory.events` → oom / oom_kill 計數器歸零檢查

### 場景 2：HPA 自動擴容
- **擴容條件**：Pod memory 使用率 > 80%
- **擴容行為**：Deployment replicas 從 1 自動擴到 5
- **自癒結果**：壓力分散，服務保持可用

## 快速啟動

```bash
# 1. 部署 memory-hog Deployment + Service
kubectl apply -f manifests/deployment.yaml
kubectl apply -f manifests/service.yaml

# 2. 安裝 metrics-server（kind 需要）
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'

# 3. 建立 HPA
kubectl apply -f manifests/hpa.yaml

# 4. 觀察自動擴容
kubectl get hpa -w
kubectl get pods -w
```

## 我學到的東西

1. Pod OOMKilled 不是 K8s 殺的，是 **Linux Kernel 的 OOM Killer** 基於 cgroup 限制執行的
2. cgroup v2 的 `memory.events` 檔案記錄了每一次 OOM 事件——`oom` 和 `oom_kill` 計數器
3. HPA 是主動自癒：不等 OOM 發生，在資源使用率超過閾值時就提前擴容
4. 被動自癒（OOM → K8s 重啟）和主動自癒（HPA 預警擴容）要搭配使用
5. `dmesg -T` 可以看到 Kernel 發出 SIGKILL 的完整記錄

## 目錄結構

```
sre-lab-oom-diag/
├── README.md
├── manifests/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
└── architecture.md
```

## 環境需求

- Docker Desktop (WSL2 integration)
- kind v0.24+
- kubectl
