---
title: "KT Cloud One Backup 신청과 연동 절차"
slug: "kt-cloud-one-backup-setup"
date: 2026-11-29T09:00:00+09:00
categories: ["KT Cloud", "Storage"]
tags: ["KT Cloud", "NetBackup"]
---

> KT Cloud One Backup(NetBackup 기반)을 새로 쓸 때의 신청·연동 절차. 실제 고객 작업 기록에서 고객 정보와 IP를 지우고 절차만 남겼다.

## 1. 구조

- 백업 마스터 서버와 백업 대상 서버가 통신하려면 Connect Hub(가상 라우터)가 필요하다.
- Connect Hub는 C Class 대역으로 할당되고, 대상 서버마다 이 대역의 IP를 1:1 NAT로 매핑한다.
- 플랫폼에 따라 다르다.
  - D1 플랫폼(vdom 사용 존): 1:1 NAT 처리가 필요하다.
  - G1 플랫폼: 콘솔의 가상 라우터 방화벽 라우팅 설정은 필요 없고, 서버 안에 백업 마스터 대역으로 가는 라우팅을 추가한다.
  - KT 공공: NAT IP 할당이 필요 없고 기본 CIP 대역으로 연동된다.

## 2. 절차

1. 콘솔에서 가상 라우터(Connect Hub)를 만든다. 연동 세부 유형(예: G-PRIV), 연동 네트워크, QoS(예: Shared 50Mbps)를 정한다.
2. KT에 Connect Hub 연동을 문의한다(제목 예: "One Backup 이용을 위한 Connect Hub 요청 건").
3. 1:1 NAT를 신청한다. 메일 양식: 기업명, 신청자, 이용 플랫폼, 신청 유형(백업정책 변경), Connect Hub IP 대역, `VM 사설 IP ↔ NAT IP` 목록.
4. 연동이 끝나면 KT가 NAT IP 대역을 알려 준다. 콘솔의 `Network - Connect Hub - 가상 라우터 - Routing 설정`에서 Destination Network로 백업 마스터 대역을 추가한다.
5. 보안관제 쪽에 방화벽 정책을 요청한다: 백업 마스터 IP, 포트 `1556`, `13724` 양방향, 대상 서버별 NAT IP.
6. KT가 메일로 보내 주는 Agent(NetBackup 클라이언트, Windows zip / Linux tar.gz)를 대상 서버에 설치한다.
7. 콘솔에서 백업을 신청한다: 대상 Host, 백업 디렉토리, 백업 시간, 보관 주기, Full 백업 요일, 소산 백업 여부, 일일 리포트 수신 메일.

## 3. 겪은 문제

- 설치가 인증 단계에서 30분 넘게 멈춤: 네트워크 연결이 안 된 상태였다(라우팅·방화벽 확인). 인증 단계는 Ctrl+C로 건너뛰고 설치를 끝낸 뒤 수동으로 인증한다.

```bash
# Linux
/usr/openv/netbackup/bin/nbcertcmd -getCACertificate -server <백업 마스터>
/usr/openv/netbackup/bin/nbcertcmd -getCertificate -server <백업 마스터> -token <KT가 준 토큰> -force
# Windows (관리자 cmd): <설치 위치>\Veritas\NetBackup\bin\nbcertcmd 같은 인자
```
