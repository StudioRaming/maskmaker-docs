---
id: installation
title: 설치
sidebar_position: 1
---

# 설치

**이 문서를 읽으면** Mask Maker 2.1.1을 프로젝트에 설치하고 창을 열어 정상 동작을 확인하는 방법을 알 수 있습니다.

## 절차

1. Unity 프로젝트에 **Atelier Manager** 를 설치하고 구매 계정으로 로그인합니다.
2. **Atelier Manager** 목록에서 **Mask Maker** (`2.1.1`)의 **Install / Update** 를 누릅니다. 파일은 `Assets/StudioRaming/MaskMaker` 한 폴더에만 설치됩니다.
3. `.unitypackage` 를 직접 받아 수동 임포트(`Assets → Import Package → Custom Package…`)할 수도 있습니다.
4. 컴파일이 끝나면 상단 메뉴 **StudioRaming → Mask Maker** 로 창을 엽니다.

:::tip[임포트 목록에서 항목을 빼지 마세요]
수동 임포트 시 일부 파일을 빼면 Editor 리소스 참조 오류가 날 수 있습니다. 전체 항목을 임포트하고, 필요 없어지면 `Assets/StudioRaming/MaskMaker` 폴더째로 삭제하세요.
:::

## 설치 확인

| 확인할 것 | 정상 상태 |
|---|---|
| 폴더 | `Assets/StudioRaming/MaskMaker` 가 존재 |
| 메뉴 | **StudioRaming → Mask Maker** 항목이 보임 |
| 콘솔 | Mask Maker 관련 컴파일 오류 없음 |
| 창 헤더 | 오른쪽 위에 `문서` · `패치노트` · 언어 선택(`한국어` / `English` / `日本語`)이 보임 |

## 지원 환경

| 항목 | 값 |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| 렌더 파이프라인 | Built-in RP · URP |
| 플랫폼 | 에디터 전용 (빌드에 포함되지 않습니다) |

Mask Maker는 **Editor 전용 도구**입니다. 구워서 저장한 텍스처와 메쉬 에셋만 프로젝트에 남고, 툴 자체는 빌드에 들어가지 않습니다.

## 언어 바꾸기

창 오른쪽 위 드롭다운에서 **한국어 / English / 日本語** 를 고릅니다. 선택한 언어는 EditorPrefs에 저장되어 다른 StudioRaming 툴과 함께 유지됩니다.

## 1.x · 2.0에서 업데이트 {#update-from-1x}

1. 작업 중인 프로젝트를 백업합니다.
2. BOOTH 1.x·2.0 구매자는 아틀리에 **마이페이지 → 내 라이센스 → 다른 사이트에서 산 라이선스 받기**로 추가 비용 없이 아틀리에 라이선스를 연동합니다.
3. 예전에 소스(`.cs`) 판 Mask Maker를 설치했던 프로젝트라면 기존 소스 폴더를 **먼저 삭제**하세요. DLL 판과 함께 두면 클래스 중복 오류가 납니다.
4. **Atelier Manager** 에서 Mask Maker 2.1.1을 설치하면 기존 1.x·2.0에서 저장한 마스크 PNG와 머티리얼 연결은 그대로 유지됩니다.

## 데이터가 저장되는 위치

| 데이터 | 위치 | 업데이트하면 |
|---|---|---|
| 사용자 셰이더 프로파일 (컴바이너) | `<프로젝트>/MaskMakerProfiles/*.json` | 유지 |
| 복구 데이터 및 임시 캐시 | `<프로젝트>/Library/StudioRaming/MaskMaker/` | 유지 (캐시 폴더입니다) |

→ [설정과 프리셋](/reference/settings-and-presets)

## 삭제

`Assets/StudioRaming/MaskMaker` 폴더를 지우면 됩니다. 저장해 둔 마스크 텍스처와 분리된 메쉬 파일은 프로젝트 내 다른 경로에 있으므로 함께 삭제되지 않습니다.

## 다음

→ [첫 마스크 만들기](/getting-started/first-mask)
