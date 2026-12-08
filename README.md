<p align="center">
  <img src="docs/logo.png" width="96" alt="Onbyeol 로고">
</p>

<h1 align="center">Onbyeol · 온별</h1>

<p align="center">
  <b>할 일, 목표, 생각 메모, 구글 캘린더를 바탕화면 위에.</b><br>
  macOS · Windows 무료 앱 · <a href="https://onbyeol.app">onbyeol.app</a>
</p>

<p align="center">
  <a href="https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-mac.dmg"><b>⬇ Mac용 다운로드</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-windows-x64.exe"><b>⬇ Windows용 다운로드</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/jaykang-dev/onbyeol/releases">모든 버전</a>
</p>

<p align="center">
  <a href="PRIVACY.md">개인정보 처리방침</a> · <a href="TERMS.md">이용약관</a> · <a href="LICENSE.txt">사용 조건 (라이선스)</a> · <a href="CHANGELOG.md">바뀐 점</a> · <a href="#english">English</a>
</p>

![바탕화면 위의 Onbyeol](docs/dashboard.jpg)

---

## 무엇을 하나요

Onbyeol은 바탕화면에 깔려서, 다른 창들 아래에 늘 떠 있는 개인 대시보드예요.
바탕화면을 볼 때마다 오늘 할 일과 내가 가는 방향이 함께 보여요.

- **오늘 할 일 · 하지 못한 것 · 일주일 할 일** – 매일의 계획과 놓친 일을 한눈에.
- **이달 목표 · N개월 후 목표** – 목표는 완료할 때까지 다음 달로 이어져요.
- **생각 메모** – 체크박스 · 목록 · 굵게를 그대로 쓰는 메모. 할 일 · 목표와 서로 연결돼요.
- **캘린더** – 구글 캘린더 일정, 내 일정, 나라별 공휴일(66개 나라).
- **내 온별** – 목표는 행성, 할 일은 위성. 내 우주에서 목표와 할 일이 어떻게 이어지는지 보여요.
- **관제실** – 주 · 월 · 연 단위로 얼마나 해냈는지, 목표마다 지나온 길과 별자리.
- **북극성** – 한두 달에 한 번 도착하는 질문에 답하며 방향을 돌아봐요.
- **이웃은하** – 같은 길을 가는 사람들과 정보를 나누는 게시판.
- **로그인하면 동기화** – Google 계정 또는 이메일 코드로 로그인하면 여러 컴퓨터에서 같은 데이터를 써요.
  로그인하지 않아도 모든 개인 기능을 쓸 수 있고, 그때 데이터는 내 컴퓨터에만 있어요.
- 한국어 · English, Mac(Apple Silicon · Intel)과 Windows.

> 지금은 **무료 베타**예요. 앞으로 일부 기능이 유료 요금제(Pro)로 바뀔 수 있으며, 그 전에 미리 알려 드려요.

---

## 설치

### Mac
*macOS 13 Ventura 이상 · Apple Silicon · Intel*

1. **[Onbyeol-mac.dmg](https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-mac.dmg)** 를 내려받아 엽니다.
2. **Onbyeol** 아이콘을 옆의 **Applications** 폴더로 끌어다 놓습니다.
3. 응용 프로그램 폴더에서 Onbyeol을 엽니다.

> **"Onbyeol을(를) 열 수 없습니다" / "확인되지 않은 개발자" 경고가 나오면** (처음 한 번만)
> 1. 경고 창에서 **완료**(또는 취소)를 누릅니다.
> 2. **시스템 설정 › 개인정보 보호 및 보안** 으로 가서 아래쪽의 **그래도 열기** 를 누릅니다.
> 3. 다시 나오는 창에서 **열기** 를 누르고 Mac 암호를 입력합니다.
>
> macOS 14 이하는 Finder 에서 Onbyeol을 **Control-클릭 › 열기** 로도 열 수 있어요.

### Windows
*Windows 10 (1809 이상) · 11, 64비트*

1. **[Onbyeol-windows-x64.exe](https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-windows-x64.exe)** 를 내려받습니다.
2. 원하는 폴더(예: `문서`)로 옮긴 뒤 더블클릭합니다. 설치 과정 없이 이 파일 하나가 앱 전체예요.

> **"Windows의 PC 보호" 파란 창이 나오면** (처음 한 번만)
> **추가 정보** 를 누른 뒤 **실행** 을 누르세요.
>
> "WebView2 런타임이 필요해요" 라는 안내가 나오면 안내에 따라 Microsoft 페이지에서 설치한 뒤 다시 실행하세요.
> (Windows 11 과 최신 Windows 10 에는 이미 들어 있어요.)

### 공식 배포처
Onbyeol은 **이 저장소의 [Releases](https://github.com/jaykang-dev/onbyeol/releases)** 와 **[onbyeol.app](https://onbyeol.app)** 에서만 배포합니다.
다른 사이트에서 받은 파일은 바뀌었을 수 있으니 쓰지 마세요.
내려받은 파일이 맞는지 확인하려면 각 릴리스에 함께 올린 `SHA256SUMS.txt` 와 비교하세요.

```bash
# Mac
shasum -a 256 Onbyeol-mac.dmg
```
```powershell
# Windows (PowerShell)
Get-FileHash .\Onbyeol-windows-x64.exe -Algorithm SHA256
```

---

## 처음 쓸 때

- 실행하면 바탕화면에 대시보드가 깔리고 **내 일정 관리** 창이 함께 열려요.
- **로그인 (선택)**: 설정 › 계정 에서 Google 계정 또는 이메일 코드로 로그인하면 다른 컴퓨터와 동기화돼요.
- **구글 캘린더 연결**: 설정 › 구글 캘린더 연동 의 안내대로 구글 캘린더의 *iCal 형식의 비공개 주소* 를 붙여넣으세요.
  이 주소는 비밀번호처럼 다뤄 주세요. 누구든 이 주소가 있으면 캘린더를 볼 수 있어요.
- **컴퓨터를 켤 때 자동 실행**: 설정 › 로그인 시 자동 실행 (Windows: Windows 시작 시 자동 실행)
- 대시보드 때문에 바탕화면 아이콘을 누를 수 없으면 **바탕화면 클릭 통과** 를 켜세요. (Mac ⌥⌘T · Windows Ctrl+Alt+T)
- 모니터가 여러 대면 설정 › **표시할 모니터** 에서 고를 수 있어요.

## 업데이트
새 버전을 내려받아 예전 앱을 바꾸면 돼요 (Mac: Applications 로 다시 끌어다 놓기, Windows: exe 파일 바꾸기). 데이터는 그대로 남아요.
아주 오래된 버전은 동기화가 멈추고 업데이트 안내가 나올 수 있어요.

## 삭제
자동 실행을 끄고 앱을 종료한 뒤 (Mac: 메뉴 › Onbyeol 종료, Windows: 알림 영역 아이콘 › 종료)
Mac 은 응용 프로그램 폴더의 Onbyeol을 휴지통으로, Windows 는 exe 파일을 지우면 돼요.
- 내 컴퓨터의 데이터까지 지우려면: Mac `~/Library/Application Support/Onbyeol/`, Windows `%APPDATA%\Onbyeol\` 폴더를 지우세요.
- 계정과 서버에 동기화된 데이터를 지우려면: [개인정보 처리방침 › 삭제 요청](PRIVACY.md#7-데이터-삭제와-계정-삭제)을 보세요.

---

## 정책

| 문서 | 내용 |
|---|---|
| [개인정보 처리방침](PRIVACY.md) | 어떤 정보를 왜 모으고, 어디에 얼마나 두며, 어떻게 지울 수 있는지 |
| [이용약관](TERMS.md) | 계정 · 동기화 · 이웃은하(커뮤니티) · 요금제 이용 규칙 |
| [사용 조건 (LICENSE.txt)](LICENSE.txt) | 앱 파일을 설치하고 쓰는 조건 (복사 · 수정 · 재배포 금지) |

## 문의 · 제보
버그나 아이디어는 [Issue](https://github.com/jaykang-dev/onbyeol/issues) 로, 개인정보 · 계정 관련 요청은 **jaykang.dev0@gmail.com** 으로 보내 주세요.
Issue 는 누구나 볼 수 있으니 이메일 주소, 캘린더 iCal 주소 같은 개인정보를 적지 마세요.

이 저장소에는 배포 파일과 문서만 있고, 앱의 소스 코드는 공개하지 않습니다.

© 2026 Jay.k. All rights reserved.

---

<a id="english"></a>
## English

**Onbyeol** is a free personal dashboard for macOS and Windows that sits on your desktop wallpaper:
to-dos, monthly goals, notes, Google Calendar, a "universe" view of how your goals and tasks connect,
progress reports, reflective questions (Polaris) and a small community board. Sign in with Google or an
email code to sync between computers, or use it without an account and keep everything on your computer.
Onbyeol is currently a **free beta**; some features may move to a paid plan later, with advance notice.

**Download:** [Mac (.dmg)](https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-mac.dmg) ·
[Windows (.exe)](https://github.com/jaykang-dev/onbyeol/releases/latest/download/Onbyeol-windows-x64.exe) ·
[All versions](https://github.com/jaykang-dev/onbyeol/releases)

- **Mac** (macOS 13+, Apple Silicon and Intel): open the DMG and drag Onbyeol into Applications.
  If macOS says it can't be opened, go to **System Settings › Privacy & Security** and click **Open Anyway**.
- **Windows** (10 version 1809+ or 11, 64-bit): the `.exe` is the whole app, no installer. If you see
  "Windows protected your PC", click **More info › Run anyway**.
- Onbyeol is distributed only from this repository's Releases and [onbyeol.app](https://onbyeol.app).
  Check downloads against `SHA256SUMS.txt` in each release.

Policies: [Privacy Policy](PRIVACY.md#english) · [Terms of Service](TERMS.md#english) · [License](LICENSE.txt) · [Changelog](CHANGELOG.md)

Bugs and ideas: [open an issue](https://github.com/jaykang-dev/onbyeol/issues) (it's public — don't include personal data).
Privacy and account requests: **jaykang.dev0@gmail.com**. The app's source code is not published here.
