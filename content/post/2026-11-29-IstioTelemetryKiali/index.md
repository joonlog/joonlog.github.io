---
title: "Istio Telemetry: Kiali"
slug: "istio-telemetry-kiali"
date: 2026-11-29T09:00:00+09:00
categories: ["Kubernetes", "Istio"]
tags: ["Kubernetes", "Istio", "Kiali", "Self-Managed Kubernetes"]
---

## Kiali

- 클러스터의 트래픽을 시각화

kiali 서비스 타입 LoadBalancer로 변경해서 외부 포트 오픈(31407)

![IstioTelemetryKiali01.png](IstioTelemetryKiali01.png)

```
kubectl patch svc kiali -n istio-system -p '{"spec": {"type": "LoadBalancer"}}'
```

### Kiali Traffic Graph

![IstioTelemetryKiali02.png](IstioTelemetryKiali02.png)

- 시스템 내의 현재 상태를 그래프로 표현

- 우상단에서 트래픽 측정 기간과 재측정 간격 설정

- 재측정 시에 트래픽의 변경이 있으면 레이아웃이 변경됨

- 좌상단에서 네임스페이스, 트래픽 측정 조건 설정

- 트래픽 애니메이션 설정으로 더욱 시각적으로 표시 가능

- Graph type

    - App Graph

    - Service Graph

    - Versioned App Graph

    - Workload Graph

        - 포드의 로그 확인 가능

        - Throughput Response를 확인하려면 Workload Graph로 설정

![IstioTelemetryKiali03.png](IstioTelemetryKiali03.png)

### 항목 우클릭 상세정보

**Service - Overview**

![IstioTelemetryKiali04.png](IstioTelemetryKiali04.png)

**Service - Traffic**

![IstioTelemetryKiali05.png](IstioTelemetryKiali05.png)

**Service - Inbound Metrics**

![IstioTelemetryKiali06.png](IstioTelemetryKiali06.png)

**Workloads - Logs**

![IstioTelemetryKiali07.png](IstioTelemetryKiali07.png)

## Kiali 동적 트래픽 라우팅

**Service - Actions**

- Kiali 웹 콘솔에서 istio 기능(VirtualService, DestinationRule 등) 적용 가능

- 적용 시에 VS, DR 등이 Kubernetes에 올라와 있음

- 여기서 적용한 설정들을 Actions 하단의 Delete Traffic Routing으로 한번에 삭제 가능

![IstioTelemetryKiali08.png](IstioTelemetryKiali08.png)
