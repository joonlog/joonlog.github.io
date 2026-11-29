---
title: "Istio Telemetry: Jaeger"
slug: "istio-telemetry-jaeger"
date: 2026-11-29T09:00:00+09:00
categories: ["Kubernetes", "Istio"]
tags: ["Kubernetes", "Istio", "Jaeger", "Self-Managed Kubernetes"]
---

## Jaeger

- 분산 추적 프레임워크

- 시스템에 전송하는 단일 요청을 추적

- 요청이 유발한 일련의 이벤트로 된 그래프

Jaeger 서비스 타입 LoadBalancer로 변경해서 외부 포트 오픈(31060)

![IstioTelemetryJaeger01.png](IstioTelemetryJaeger01.png)

```
kubectl patch svc tracing -n istio-system -p '{"spec": {"type": "LoadBalancer"}}'
```

![IstioTelemetryJaeger02.png](IstioTelemetryJaeger02.png)

- Jaeger에 서비스가 안 보이면 확인할 것

    - 샘플링 비율: 기본 1%라 트래픽이 적으면 거의 잡히지 않음. 설치할 때 `values.pilot.traceSampling=100`으로 올림

    - 앱 파드에 istio-proxy 사이드카가 주입됐는지(네임스페이스 `istio-injection=enabled` 라벨)

    - 프록시 로그: `kubectl logs <pod> -c istio-proxy`
