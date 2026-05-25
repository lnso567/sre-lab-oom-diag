# Lab 3：OOM 自癒架構圖

## 打通鏈

```
[k6 / stress 壓力測試]
    │
    ▼
[Pod memory 使用率持續上升]
    │
    ├── 超過 limits (256Mi)
    │       │
    │       ▼
    │   [cgroup v2 memory.max 被觸發]
    │       │
    │       ▼
    │   [memory.events: max +1, oom +1]
    │       │
    │       ▼
    │   [Kernel OOM Killer 發送 SIGKILL]
    │       │
    │       ▼
    │   [Pod Exit Code 137: OOMKilled]
    │       │
    │       ▼
    │   [K8s Deployment Controller 自動重啟 Pod]
    │
    └── 低於 80% 閾值但 80% < x < 100%
            │
            ▼
        [HPA 偵測到 memory 使用率 > 80%]
            │
            ▼
        [自動擴容: 1 → 3 → 5 replicas]
            │
            ▼
        [壓力分散 → 系統穩定]
```

## cgroup v2 事件記錄

```
/sys/fs/cgroup/.../memory.events
    │
    ├── low: 0          ← 未觸發記憶體低水位
    ├── high: 0         ← 未觸發記憶體高水位
    ├── max: N          ← 觸及 memory.max 次數
    ├── oom: N          ← OOM 觸發次數
    └── oom_kill: N     ← 實際被殺的 process 數量
```

## 自癒層級對照

| 層級 | 機制 | 反應時間 | 防禦範圍 |
|:----|:-----|:--------|:---------|
| L1 | K8s Deployment Controller 重啟 | 即時 | 被動：已死才救 |
| L2 | HPA 自動擴容 | 30-60s | 主動：快爆前分散壓力 |
| L3 | (未來) Vertical Pod Autoscaler | 動態調整 | 主動：精準調整 resource limits |
