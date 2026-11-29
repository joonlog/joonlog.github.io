---
title: "Istio 데모 앱으로 장애 전파 막기(timeout)"
slug: "istio-demo-app-timeout"
date: 2026-11-29T09:00:00+09:00
categories: ["Kubernetes", "Istio"]
tags: ["Kubernetes", "Istio", "Self-Managed Kubernetes"]
---

### Demo 앱 배포

- 차량 GPC 추적 앱

- 추적이 즉각적으로 보여야 하지만 병목 현상 발생 중

```bash
kubectl apply -f https://raw.githubusercontent.com/DickChesterwood/istio-fleetman/master/_course_files/x86_amd64/warmup-exercise/4-application-full-stack.yaml
```

![IstioDemoAppTimeout01.png](IstioDemoAppTimeout01.png)

![IstioDemoAppTimeout02.png](IstioDemoAppTimeout02.png)

### kiali 웹

- kiali는 기본 설정이 clusterip. LoadBalancer로 변경해서 외부 포트 열기

```bash
kubectl patch svc kiali -n istio-system -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc -n istio-system
```

![IstioDemoAppTimeout03.png](IstioDemoAppTimeout03.png)

## 오류 발생 확인

![IstioDemoAppTimeout04.png](IstioDemoAppTimeout04.png)

### Jaeger 웹

```bash
# jaeger는 기본 설정이 clusterip. LoadBalancer로 변경해서 외부 포트 열기
kubectl patch svc tracing -n istio-system -p '{"spec": {"type": "LoadBalancer"}}'
kubectl get svc -n istio-system
```

![IstioDemoAppTimeout05.png](IstioDemoAppTimeout05.png)

jaeger 웹 콘솔에서 서비스의 응답시간 파악해야 되지만 연결 못함

- fleetman-driver-monitoring 이란 service endpoint(Virtual Service)에서 오류가 발생

- 이 오류가 시스템 전체에 지연을 가져오는 것으로 추정

## 오류 임시 조치

- msa이기 때문에 하나의 서비스가 안되더라도 다른 서비스에 영향을 주면 안됨

- fleetman-driver-monitoring에 timeout 추가(엄밀한 서킷 브레이커는 DestinationRule의 `outlierDetection`·`connectionPool`로 설정)

- # kubectl edit vs fleetman-driver-monitoring

```yaml
...
spec:
  hosts:
  - 2oujlno5e4.execute-api.us-east-1.amazonaws.com
  http:
  - match:
    - port: 80
    timeout: 1s
    route:
    - destination:
        host: 2oujlno5e4.execute-api.us-east-1.amazonaws.com
        port:
          number: 443
```

![IstioDemoAppTimeout06.png](IstioDemoAppTimeout06.png)

- timeout 설정 전에는 응답시간이 30초 정도

- timeout 설정 후에는 응답시간 2초 내

![IstioDemoAppTimeout07.png](IstioDemoAppTimeout07.png)

- timeout 설정 전에는 fleetman-driver-monitoring으로 트래픽이 일부 가는중이어서 트래픽 이동 중 전체 시스템이 지연됨

- timeout 설정 후에는 fleetman-driver-monitoring으로 트래픽이 아예 안가게 됨

- 시스템 지연 문제 해결(timeout으로 느린 호출을 끊음)

- 후에 fleetman-driver-monitoring 문제만 해결하면 됨
