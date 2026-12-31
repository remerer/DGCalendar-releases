# DGCalendar

[English](README.md) · **한국어** · [홈페이지](https://dgcalendar.remerer.chatgpt.site/) · [릴리스 노트](https://github.com/remerer/DGCalendar-releases/releases/tag/v0.1.7) · [문의·제안](https://github.com/remerer/DGCalendar-releases/issues/new/choose)

Windows 바탕화면에 월간 달력을 띄워 일정과 할 일을 함께 관리하세요. 날짜 칸에 일정을 추가하고 끝낸 할 일은 바로 체크할 수 있습니다. 로그인 없이 오프라인으로 사용하거나 Google Calendar와 Google Tasks를 연결할 수 있습니다.

## v0.1.7 다운로드

**Windows 10 버전 1809 이상 또는 Windows 11을 사용하는 x64 PC**에서 실행할 수 있습니다. 두 버전은 기능이 같으며 압축을 풀면 바로 실행할 수 있습니다.

| 다운로드 | 선택 기준 |
| --- | --- |
| **[기본 버전 ZIP](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/DGCalendar-0.1.7-win-x64.zip)** | 대부분의 PC에 권장합니다. 실행할 때 Visual C++ 런타임이 필요하다는 안내가 나오면 [Microsoft Visual C++ 재배포 가능 패키지의 x64 버전](https://learn.microsoft.com/ko-kr/cpp/windows/latest-supported-vc-redist)을 설치하세요. |
| [추가 설치를 줄인 버전 ZIP](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/DGCalendar-0.1.7-win-x64-static-crt.zip) | Microsoft 구성요소를 추가로 설치하기 어려울 때 선택하세요. |

**ZIP 안의 모든 파일**을 새 폴더에 풀고 `DGCalendar` 폴더 안의 `DGCalendar.exe`를 실행하세요. 함께 풀린 파일은 같은 폴더에 두세요. 앱에 코드 서명이 없어 Windows에서 게시자 확인 경고가 표시될 수 있습니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/calendar-ko-dark.png">
  <img src="docs/images/calendar-ko-light.png" alt="일정, 여러 날에 걸친 여행, 할 일이 한 달력에 표시된 DGCalendar 한국어 화면">
</picture>

*예시 일정과 할 일을 넣은 DGCalendar v0.1.7 화면입니다. Windows 표시 언어가 한국어이면 앱도 한국어로, 그 외에는 영어로 표시됩니다.*

## 저장 위치 선택

달력 오른쪽 위 톱니바퀴를 눌러 **설정**을 여세요. Windows 알림 영역의 DGCalendar 아이콘 메뉴에서도 열 수 있습니다.

- **이 기기에 저장** — 로그인 없이 시작하세요. 나중에 Google을 연결해도 로컬 일정과 할 일은 자동으로 업로드되지 않습니다.
- **Google에 저장** — **설정 → 캘린더 → Google 연결**을 누르세요. 브라우저에서 로그인해 Calendar와 Tasks 접근을 허용한 뒤 표시할 캘린더를 선택하세요. 별도의 API 키를 만들 필요가 없습니다.

새 항목을 추가할 때 **저장 위치**에서 이 기기, Google 캘린더 또는 Google 할 일 목록을 선택할 수 있습니다. Google에 연결하면 15분마다 동기화합니다. 바로 동기화하려면 새로고침 아이콘을 누르세요.

## 기본 사용법

| 하고 싶은 일 | 조작 방법 |
| --- | --- |
| 다른 달로 이동 | 상단 연·월 옆의 화살표를 누르세요. 연도를 바꾸려면 연도를 먼저 누르고 월을 선택하세요. **오늘**을 누르면 이번 달로 돌아옵니다. |
| 일정·할 일 추가 | 날짜를 선택하고 `+`를 누르거나 날짜 칸의 빈 공간을 더블클릭하세요. **Ctrl+Enter**로 저장할 수 있습니다. |
| 시각·기간 지정 | **종일**을 해제해 시각을 지정하세요. 여러 날에 걸친 일정은 **기간 늘리기**에서 일정에 포함할 마지막 날을 고르세요. |
| 편집·삭제 | 항목을 눌러 상세 창을 열고 연필 또는 휴지통 아이콘을 누르세요. |
| 할 일 완료·해제 | 제목 왼쪽의 동그라미를 누르면 완료됩니다. 체크 표시를 다시 누르면 완료가 해제됩니다. |
| 이동·크기 조절 | **설정 → 동작 → 위치·크기 고정**을 끄세요. 상단 바를 끌면 다른 모니터로 옮길 수 있고, 테두리나 모서리를 끌면 크기가 바뀝니다. |

### 빠른 입력

달력에서 바로 입력하려면 **설정 → 동작 → 클릭 동작**을 여세요. **빈 공간** 행의 **두 번**을 **빠른 일정 추가** 또는 **빠른 할 일 추가**로 설정하세요. 입력 후 **Enter**를 누르거나 바깥을 클릭하면 저장되고, **Esc**를 누르면 취소됩니다.

## v0.1.7 변경 사항

**설정 → 모양**에서 **라이트**, **다크**, **시스템** 중 하나를 선택하고 **글자 크기**를 조절하세요. 달력과 팝업에 같은 테마가 적용됩니다. 블러를 켜면 달력을 옮기거나 크기를 조절할 때도 유지됩니다. 배경이 불투명해질수록 글자와 아이콘의 테두리는 옅어집니다.

**설정 → 모양 → 배경 → 효과 강도**에서 슬라이더 하나로 배경을 조절할 수 있습니다.

| 효과 강도 | 변화 |
| --- | --- |
| **0** | 배경이 완전히 투명해집니다. |
| **1–50** | 강조색이 선명해집니다. **고급 시각 효과**를 켜면 블러도 강해지며 **50**에서 최대가 됩니다. |
| **51–100** | 배경이 점점 불투명해지고 **100**에서 단색이 됩니다. |

**설정 → 캘린더**에서 캘린더마다 **일정**, **날짜 옆**, **숨김** 중 하나를 선택하세요. 기념일은 **날짜 옆**으로 설정하면 날짜와 나란히 표시됩니다. 공휴일 캘린더는 **날짜 옆**을 선택한 뒤 **공휴일로 지정**을 체크하세요.

토요일은 파란색, 일요일과 공휴일은 빨간색으로 표시됩니다. 날짜 칸 전체를 강조하려면 **설정 → 모양**에서 **주말·공휴일 칸 색칠**을 켜세요.

## 업데이트 방법

**설정 → 정보**에서 **업데이트 확인**을 누르세요. **새 버전 알림**을 켜면 하루에 한 번 새 버전을 확인합니다. v0.1.7에서는 새 버전을 직접 내려받아 교체합니다.

1. [최신 릴리스](https://github.com/remerer/DGCalendar-releases/releases/latest)에서 ZIP을 내려받습니다.
2. Windows 알림 영역의 DGCalendar 아이콘 메뉴에서 앱을 종료합니다.
3. **새 폴더**에 전체 압축을 풀고 그 안의 `DGCalendar.exe`를 실행합니다. 저장된 일정과 할 일, 설정은 유지됩니다.
4. **Windows 시작 시 실행**을 사용했다면 새로 실행한 앱의 **설정 → 동작**에서 해당 옵션을 다시 켭니다.

## 문의와 개인정보

한국어와 영어로 문제를 신고하거나 기능을 제안할 수 있습니다. 앱에서 개발을 후원하려면 **설정 → 정보**의 커피잔 아이콘을 누르세요.

[문제 신고·기능 제안](https://github.com/remerer/DGCalendar-releases/issues/new/choose) · [개인정보처리방침](https://dgcalendar.remerer.chatgpt.site/privacy) · [개발 후원](https://buymeacoffee.com/remerer)

<details>
<summary>개발 및 배포 정보</summary>

- DGCalendar는 Desktop with Google Calendar의 약자입니다. 이 저장소는 배포 파일과 사용 안내를 제공합니다. 두 ZIP 모두 .NET과 Windows App SDK 런타임을 포함합니다.
- 기본 버전은 동적 CRT를 사용합니다. 추가 설치를 줄인 버전(`-static-crt.zip`)은 Rust 코어에 CRT를 정적으로 연결합니다. 두 버전 모두 함께 제공되는 `calendar_core.dll`이 필요합니다.
- 로컬 데이터와 설정은 `%LOCALAPPDATA%\CalendarDesktop`에 저장됩니다. Google 로그인 토큰과 일정 데이터는 현재 Windows 사용자 계정에 연결해 암호화합니다.
- 앱 실행 파일과 `calendar_core.dll`은 미서명 상태입니다. 내려받은 ZIP의 SHA-256 해시를 [SHA256SUMS.txt](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/SHA256SUMS.txt)와 비교할 수 있습니다. 버전별 파일 목록은 [배포 명세](https://github.com/remerer/DGCalendar-releases/releases/download/v0.1.7/release-manifest.json)에서 확인하세요.

</details>

DGCalendar는 Google 및 Microsoft와 제휴 관계가 없는 독립 앱입니다.
