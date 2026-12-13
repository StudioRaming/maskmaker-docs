---
id: intro
title: Mask Maker 소개
sidebar_label: 소개
slug: /
---

# Mask Maker

**아바타 헤어·의상용 텍스처 마스크를 Unity 에디터 안에서 바로 만드는 올인원 툴**입니다. 2.1.1에서는 왼쪽 7개 제작 탭과 오른쪽 **2D 스튜디오 캔버스**가 한 창에 통합되어, 대상을 불러오고(`Load`), 씬뷰와 UV 위에서 편집한 뒤(`편집 모드 ON`), `저장하기` 와 `머티리얼 적용` 으로 셰이더 슬롯에 바로 연결할 수 있습니다.

:::info[1.x·2.0 구매자는 무료로 업데이트할 수 있습니다]
BOOTH에서 1.x 또는 2.0을 구매하신 분은 아틀리에 **마이페이지 → 내 라이센스 → 다른 사이트에서 산 라이선스 받기**로 추가 비용 없이 2.1.1 라이선스를 받아 **Atelier Manager** 로 설치할 수 있습니다. → [설치 및 업데이트](/getting-started/installation#update-from-1x)
:::

![Mask Maker 2.1.1 작업 화면 · 씬뷰 실시간 편집과 오른쪽 2D 스튜디오 캔버스](/img/screenshots/mm-211-01-hero.png)

## 7개 제작 탭 구성

왼쪽 레일의 **5개 마스크 제작 탭**과 **2개 메쉬·패킹 도구**, 그리고 아래쪽 유틸리티(`UV 캔버스` · `프리셋` · `가이드`)로 구성됩니다.

| 탭 | 만드는 결과 | 대표 용도 |
|---|---|---|
| [MatCap 광택](/tabs/matcap-gloss) | 5종 스튜디오 프리셋 또는 MatCap 기반 하이라이트 마스크 | 헤어 엔젤링, 림 광택, 광택 영역 지정 |
| [그라데이션](/tabs/gradient) | 씬뷰 핸들과 3점 스톱 바로 조절하는 방향별 마스크 | 머리 끝·밑단 그라데이션 페이드 |
| [브릿지 마스크](/tabs/bridge-mask) | 가닥 비율·두께·시드 또는 직접 클릭으로 뽑는 가닥 마스크 | 머리카락 포인트 브릿지, 부분 하이라이트 |
| [자유 마스크](/tabs/paint) | 가닥 격리 + 2D/3D 페인트 브러시 마스크 | 자유로운 영역 칠하기·지우기, 부분 격리 |
| [AO 맵](/tabs/ao-map) | 3D 표면 기반 앰비언트 오클루전·캐비티 마스크 | 메쉬 틈새 음영, 노멀맵 요철 반영 |
| [슬롯 분리](/tabs/slot-split) | 선택한 가닥을 새 서브메쉬 슬롯으로 분리한 메쉬 | 머티리얼 구분 분리, 일부 가닥만 다른 효과 적용 |
| [컴바이너](/tabs/combiner) | 여러 마스크를 RGBA 한 장으로 묶고 슬롯 자동 재배정 | 텍스처 메모리 절약, NiloToon·Poiyomi·lilToon 최적화 |

## 2.1.1 작업 방식

- **한 화면 + 자동 2D 분할**: 창 너비를 `720px` 이상으로 넓히면 오른쪽에 **2D 스튜디오 캔버스**가 자동 분할되어 `결과` · `마스크` · `선택` · `와이어` 보기와 `씬뷰 연동` 을 동시에 씁니다.
- **비파괴 편집 모드**: `편집 모드 ON` 동안 원본 머티리얼과 텍스처 파일을 건드리지 않고 씬뷰에 실시간 미리보기를 띄웁니다. `편집 모드 OFF` 를 누르면 평소 Unity 조작으로 돌아갑니다.
- **원클릭 머티리얼 적용 & 비교**: `저장하기` 후 `마스크로 넣기` / `바로 넣기` 와 `슬롯:` 을 골라 `머티리얼 적용` 한 번으로 연결하고, `원본 비교` 와 `Ctrl+Z` 로 즉시 되돌릴 수 있습니다.

## 지원 환경

| 항목 | 값 |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| 렌더 파이프라인 | Built-in RP · URP |
| 언어 | 한국어 · English · 日本語 (창 오른쪽 위에서 전환) |
| 설치 위치 | `Assets/StudioRaming/MaskMaker` 한 폴더 (Atelier Manager 관리) |

자동 슬롯 연결은 lilToon · Poiyomi · MingToon · NiloToon을 지원하며, 그 밖의 셰이더에서도 `저장하기` 로 만든 PNG를 슬롯에 직접 꽂을 수 있습니다.

## 여기서 시작하세요

- 설치 및 BOOTH 라이선스 연동 → [설치](/getting-started/installation) · [첫 마스크 만들기](/getting-started/first-mask)
- 마스크 기초 개념과 임포트 → [마스크 텍스처란](/concepts/what-is-a-mask) · [작업 화면과 마스크 출력](/concepts/layer-stack)
- 셰이더별 슬롯 연결 → [lilToon](/shaders/liltoon) · [Poiyomi](/shaders/poiyomi) · [MingToon](/shaders/mingtoon) · [NiloToon](/shaders/nilotoon)
- 문제가 생겼을 때 → [문제 해결](/troubleshooting)
