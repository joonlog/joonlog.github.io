---
title: "istioctl로 Istio 설치하기"
slug: "istio-install-istioctl"
date: 2026-11-29T09:00:00+09:00
categories: ["Kubernetes", "Istio"]
tags: ["Kubernetes", "Istio", "Self-Managed Kubernetes"]
---

## istioctl을 사용한 설치

```bash
# istio 파일 다운로드
curl -L https://istio.io/downloadIstio | sh -
# 일회성 export PATH=$PWD/bin:$PATH
cp ~/istio-1.22.0/bin/istioctl /bin/istioctl

# --set components.cni.enabled=true: centos라서 istio-init에서 사용하는 iptable를 사용하지 못하니 istio-init컨테이너 말고 CNI사용
istioctl install --set profile=demo --set components.cni.enabled=true --set values.pilot.traceSampling=100 -y 
# 네임스페이스에 라벨링해야 프록시 주입됨
kubectl label namespace default istio-injection=enabled

# 이 YAML은 jaeger deployment와 jaeger-collector, tracing(jaeger web), zipkin 의 3개의 서비스로 구성됨
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/jaeger.yaml
# kiali: 클러스터 시각화하는 포드
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/kiali.yaml
# prometheus, grafana: 모니터링하는 포드
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.22/samples/addons/grafana.yaml

kubectl get pod -n istio-system
kubectl delete pods --all -n istio-system

cat <<EOF > tracing.yaml
apiVersion: install.istio.io/v1alpha1
kind: IstioOperator
spec:
  meshConfig:
    enableTracing: true
    defaultConfig:
      tracing:
        sampling: 100
EOF
```

![IstioInstallIstioctl01.png](IstioInstallIstioctl01.png)
