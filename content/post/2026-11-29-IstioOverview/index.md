---
title: "Istio 개요"
slug: "istio-overview"
date: 2026-11-29T09:00:00+09:00
categories: ["Kubernetes", "Istio"]
tags: ["Kubernetes", "Istio"]
---

- 서비스 메시의 일종

- telemetry collecting, traffic management등 컨테이너의 네트워크 작업

- 서비스 메시는 컨테이너에 영향을 주어선 안됨

- `istio-system`라는 control plane과 각 포드에 배치된 `proxy`라는 data plane으로 구성

- 1.5버전 이전에는 control plane안에 pilot, citadel, galley, 등의 포드들이 telemetry, traffic routing 등의 역할을 각각 맡았지만 현재는 리펙토링되어 간단해짐

- `istio-system` 네임스페이스 내의 포드

    - `istiod`: istio 구버전 여러 기능들의 통합 포드

        - citadel: istio의 보안 관리

        - galley: 구성 및 정책 정보를 수집, 확인 및 배포

        - pilot: 데이터 플레인 관리. 서비스 디스커버리, 로드 밸런싱, 트래픽 관리 등

        - sidecar injector: 각 포드에 envoy 프록시를 주입하는 역할

            - 네임스페이스에 `istio-injection=enabled`라고 라벨링하면 envoy 프록시를 포드에 자동으로 주입

    - `egressgateway`, `ingressgateway`: in/out 트래픽 관리를 위한 포드

    - 아래는 istio에 포함된 것이 아니라 `samples/addons`로 따로 설치하는 애드온

        - `prometheus`, `grafana`: 모니터링하는 포드

        - `jaeger`: tracing하는 포드

        - `kiali`: 클러스터 시각화하는 포드

- 1.24부터는 사이드카 없이 노드 단위 프록시(ztunnel)를 쓰는 ambient 모드도 정식(GA). 이 글과 이어지는 실습은 사이드카 모드 기준

- 카나리아 릴리즈

- A/B 테스트

- 다크 릴리즈: 테스트 마이크로서비스를 프로덕션 클러스터에 배포하고 엔지니어 외에 접근 못하게 설정 ⇒ 단계별 배포나 테스트 환경이 필요하지 않게 됨
