# Software Shape Factor

**中文名稱：** 軟體形狀係數  
**建築學來源：** Surface-to-Volume Ratio（表面積與體積比）

## 核心問題

> 系統介面、信任邊界與依賴表面積是否相對於業務能力過度膨脹？

## Problem statement

功能相近的系統可因微服務、API、runtime 與 trust boundary 數量不同，產生完全不同的攻擊與維運成本。

## Inputs

- service catalog
- API specs
- runtime inventory
- network flow
- trust boundaries
- business capabilities


## Outputs

- Software Envelope Ratio
- 暴露熱點
- microservice sprawl 報告
- 簡化候選清單


## Primary metrics

| Metric ID | 初始用途 |
|---|---|
| `interface_to_capability_ratio` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `weighted_attack_surface` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `runtime_entropy` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `dependency_density` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |
| `boundary_crossing_rate` | 建立 baseline、趨勢與 review trigger；正式公式見後續 metric registry。 |


## MVP scope

1. 建立系統圖
2. 標註 capability 與 boundary
3. 計算 shape metrics
4. 比較兩個架構版本


## Out of scope for MVP

- 自動執行高風險變更
- 以單一分數取代專業審查
- 未經授權蒐集個人、員工、病患或客戶敏感資料
- 宣稱已建立普遍適用的因果關係

## Repository contract

- `project.yaml`：machine-readable project manifest
- `api/openapi.yaml`：最小 ingestion / assessment API
- `schemas/event.schema.json`：事件資料契約
- `docs/architecture.md`：邊界、資料流與 implementation slices
- `docs/threat-model.md`：安全、隱私與濫用風險
- `examples/sample-event.json`：合成資料範例

## First implementation milestone

先完成 **single-tenant, synthetic-data, read-only analysis**。在證據追溯、權限、資料保留與人工覆核尚未建立前，不進入真實組織或個人資料環境。
