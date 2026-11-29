---
title: "KT Cloud VPN 대역 통신이 CIP로 새는 Windows 라우팅 TroubleShooting"
slug: "kt-cloud-vpn-windows-route-troubleshooting"
date: 2026-11-29T09:00:00+09:00
categories: ["KT Cloud", "Network"]
tags: ["KT Cloud", "Windows"]
---

> KT Cloud에서 CIP(Connect Hub) 게이트웨이가 있는 Windows 서버가 VPN 너머 대역으로 통신하지 못할 때의 라우팅. 실제 고객 IP는 예시 값으로 바꿨다.

- 경로: 서버(기본 IP `172.27.0.x`) → KT Cloud Private VPN → 상대 IP(`10.x.x.10`)
- 서버에 CIP 인터페이스가 있으면 CIP 게이트웨이 쪽 기본 경로가 메트릭이 낮아 우선한다. 그래서 VPN 너머로 가는 트래픽도 CIP로 나가 버린다.
- 해결: 상대 IP만 기본 IP 게이트웨이로 가도록 영구 경로를 추가한다.

```bash
route -p add <상대 IP> mask 255.255.255.255 <기본 IP 게이트웨이(172.27.0.1)> metric 1
route print   # 활성 경로와 영구 경로에 추가됐는지 확인
```

관련: Active Directory
