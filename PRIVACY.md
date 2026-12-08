# Onbyeol 개인정보 처리방침

시행일: 2026년 12월 8일 · [English](#english)

Onbyeol(온별, 이하 "앱")을 만든 Jay.k(이하 "운영자")는 이용자의 개인정보를 소중히 다루며, 「개인정보 보호법」 등 관련 법령을 지킵니다.
이 문서는 앱이 어떤 정보를 왜 모으고, 어디에 얼마나 보관하며, 이용자가 어떻게 지울 수 있는지 설명합니다.

**짧게 요약하면**
- 로그인하지 않으면 모든 데이터는 **내 컴퓨터에만** 저장되고, 운영자에게 아무것도 보내지 않습니다.
- 로그인하면 여러 기기에서 쓰도록 데이터를 **동기화 서버(Supabase, 일본 도쿄)** 에 저장합니다.
- 광고를 넣지 않고, 사용 행태를 추적하는 분석 도구를 쓰지 않으며, 개인정보를 팔거나 마케팅에 쓰지 않습니다.
- 언제든 계정과 서버의 데이터 삭제를 요청할 수 있습니다.

---

## 1. 모으는 정보와 이유

### 1-1. 로그인하지 않고 쓸 때
할 일 · 목표 · 메모 · 일정 · 설정 등 모든 데이터는 이용자 컴퓨터의 아래 폴더에만 저장됩니다. 운영자는 이 데이터를 받지도, 볼 수도 없습니다.
- Mac: `~/Library/Application Support/Onbyeol/`
- Windows: `%APPDATA%\Onbyeol\`

### 1-2. 로그인해서 쓸 때 (선택)

| 항목 | 언제 | 이유 |
|---|---|---|
| 이메일 주소, 계정 고유 ID | 가입할 때 | 계정 만들기 · 로그인 · 본인 확인 · 중요한 안내 |
| 이름(표시 이름), 프로필 사진 주소 | Google 계정으로 로그인할 때 Google 이 알려 주는 정보 | 앱 안에서 이름 표시 |
| 할 일, 목표 · 부주제, 생각 메모, 내 일정, 사람(@이름), 이들 사이의 연결, 북극성 질문에 남긴 답, 완료 · 연결 같은 활동 기록 | 앱을 쓰는 동안 | 여러 기기 사이 동기화, 관제실 · 내 온별 같은 기능 제공 |
| 언어, 온별 이름, 내 별(프로필 아이콘), 시작 화면, 집 시간대, 북극성 질문 상태 | 설정을 바꿀 때 | 다른 컴퓨터에서도 같은 설정 유지 |
| 요금제 종류 | 가입할 때 (지금은 모두 무료 베타) | 이용 가능한 기능 판단 |
| 로그인 기록, 접속 IP 주소, 앱 버전, 기기 종류 | 로그인 · 동기화할 때 (서버가 자동으로 남김) | 보안 · 부정 이용 방지 · 오류 대응 |

구글 캘린더 **iCal 주소**, 화면 투명도 · 모니터 · 자동 실행 같은 기기별 설정은 계정에 올리지 않고 그 컴퓨터에만 둡니다.

### 1-3. 이웃은하(커뮤니티)를 쓸 때 (선택)
- 행성마다 정한 **별명**, 내 별 아이콘, 쓴 **글 · 댓글**, 추천, 신고, 차단 목록을 서버에 저장합니다.
- **글 · 댓글 · 별명은 로그인하지 않은 사람을 포함해 누구나 읽을 수 있습니다.** 이메일 주소와 실제 이름은 다른 사람에게 보이지 않습니다.
  개인정보를 글에 적지 마세요.

### 1-4. 구글 캘린더
- 지금 버전은 이용자가 붙여넣은 **iCal 주소**로 캘린더를 읽기만 합니다. 이 주소와 일정 내용은 내 컴퓨터에만 저장됩니다.
- 공휴일은 Google 의 공개 공휴일 캘린더에서 받아 옵니다 (이용자 정보는 보내지 않음).
- 앞으로 **Google 캘린더 양방향 연동**(앱에서 만든 일정을 구글 캘린더에 쓰기)을 켜면, 이용자가 따로 동의한 경우에만
  Google 캘린더 권한(`calendar.events`)을 요청합니다. 이렇게 받은 데이터는 아래 [5. Google 사용자 데이터](#5-google-사용자-데이터)를 따릅니다.

### 1-5. 모으지 않는 것
광고 ID, 위치, 연락처, 사진, 마이크 · 카메라, 다른 앱 사용 기록은 모으지 않습니다. 사용 행태 분석 · 광고 SDK 를 넣지 않았습니다.

## 2. 보관 기간과 파기
- 서버의 데이터는 **계정을 삭제할 때까지** 보관합니다. 앱에서 무언가를 지우면 먼저 "삭제 표시"를 해서 모든 기기에서 사라지게 하고, 계정을 삭제하면 실제로 지웁니다.
- 계정 삭제를 요청하면 **30일 안에** 계정과 서버의 모든 데이터를 복구할 수 없게 지웁니다. 서버 백업에 남은 사본은 백업 보관 주기에 따라 순차적으로 지워집니다.
- 이웃은하에 쓴 글 · 댓글은 계정을 삭제하면 함께 지우거나, 다른 사람의 대화 흐름을 위해 작성자를 알 수 없게 바꿉니다.
- 법령이 보관을 요구하는 정보(예: 유료 결제가 생긴 뒤의 거래 기록, 「전자상거래법」 5년)는 그 기간 동안만 따로 보관한 뒤 지웁니다.
- 로그인하지 않고 쓴 데이터는 이용자 컴퓨터에 있으므로, 앱 데이터 폴더를 지우면 사라집니다.

## 3. 다른 곳에 맡기는 일 (처리 위탁)과 국외 이전
운영자는 서버를 직접 두지 않고 아래 업체에 맡깁니다. 정보는 인터넷(암호화된 HTTPS)으로 옮겨집니다.

| 받는 곳 | 하는 일 | 옮기는 정보 | 위치 | 보관 기간 |
|---|---|---|---|---|
| Supabase, Inc. (AWS 사용) | 계정 · 로그인 · 데이터 저장 · 동기화 | 1-2, 1-3 의 정보 | 일본 도쿄 (ap-northeast-1) | 계정 삭제 또는 위탁 계약 종료까지 |
| Resend, Inc. | 이메일 로그인 코드 보내기 | 이메일 주소, 보낸 시각 | 일본 도쿄 (ap-northeast-1) | 발송 기록 보관 기간 (최대 30일) |
| Google LLC | Google 계정으로 로그인 | Google 이 로그인 처리 (운영자는 이메일 · 이름 · 프로필 사진 주소만 받음) | 미국 등 | Google 정책에 따름 |

국외 이전은 로그인 · 동기화를 쓸 때 이용자가 동의한 경우에만 일어납니다. 원하지 않으면 로그인하지 않고 쓰면 되며, 이때는 정보가 국외로 옮겨지지 않습니다.
운영자는 법령에 따른 요청이 있거나 이용자가 동의한 경우가 아니면 개인정보를 제3자에게 **제공하지 않습니다**.

## 4. 이용자의 권리
이용자는 언제든 자기 개인정보를 **보기 · 고치기 · 지우기 · 처리 멈추기 · 동의 철회**를 요청할 수 있습니다.
- 대부분은 앱 안에서 바로 할 수 있습니다: 내용 고치기 · 지우기, 설정 › 계정 › 로그아웃, 설정 › 데이터 › 내보내기.
- 그 밖의 요청은 아래 [9. 연락처](#9-개인정보-보호책임자와-연락처)로 보내 주시면 **10일 안에** 답합니다.
- 만 14세 미만은 앱에 가입할 수 없습니다.

## 5. Google 사용자 데이터
Google API 로 받은 정보의 사용과 다른 앱으로의 전송은
[Google API 서비스 사용자 데이터 정책](https://developers.google.com/terms/api-services-user-data-policy)의 **제한적 사용(Limited Use)** 요구 사항을 지킵니다.
- Google 데이터는 이용자가 앱에서 보는 기능(로그인, 캘린더 표시 · 일정 추가 · 수정)에만 씁니다.
- 광고, 판매, 신용 평가에 쓰지 않으며, 이용자의 동의 · 보안 · 법적 의무 외에는 사람이 읽지 않습니다.
- Google 데이터를 AI · 머신러닝 모델을 학습시키는 데 쓰지 않습니다.
- Google 계정 연결은 [Google 계정 › 타사 연결](https://myaccount.google.com/connections)에서 언제든 끊을 수 있습니다.

## 6. 안전하게 지키는 방법
- 모든 통신은 HTTPS 로 암호화합니다. 비밀번호는 쓰지 않습니다 (Google 로그인 또는 일회용 이메일 코드).
- 로그인 정보는 Mac 키체인 · Windows 자격 증명 관리자에 둡니다.
- 서버에서는 행 단위 보안(RLS)으로 본인 데이터에만 접근하게 하고, 관리자 권한은 운영자만 갖습니다.
- 운영자는 서비스 운영 · 장애 대응 · 법적 의무를 위한 경우가 아니면 이용자의 할 일 · 메모 · 북극성 답 내용을 열람하지 않습니다.

## 7. 데이터 삭제와 계정 삭제
- **이 컴퓨터의 데이터만**: 앱을 종료한 뒤 1-1 의 폴더를 지우세요.
- **계정과 서버의 모든 데이터**: 가입한 이메일 주소에서 아래 연락처로 "Onbyeol 계정 삭제"라고 보내 주세요.
  본인 확인 후 2 의 기간 안에 지우고 결과를 알려 드립니다. (앱 안의 계정 삭제 버튼은 준비 중입니다.)

## 8. 바뀔 때
이 방침이 바뀌면 시행 **7일 전**(이용자에게 불리한 변경은 30일 전)에 이 페이지와 앱 · [onbyeol.app](https://onbyeol.app)에서 알립니다.
지난 버전은 이 저장소의 [변경 기록](https://github.com/jaykang-dev/onbyeol/commits/main/PRIVACY.md)에서 볼 수 있습니다.

## 9. 개인정보 보호책임자와 연락처
- 개인정보 보호책임자: Jay.k (운영자)
- 이메일: **jaykang.dev0@gmail.com**

개인정보 침해에 대한 상담이 필요하면 아래 기관에도 문의할 수 있습니다.
- 개인정보침해 신고센터 (privacy.kisa.or.kr / 국번 없이 118)
- 개인정보 분쟁조정위원회 (www.kopico.go.kr / 1833-6972)

---

<a id="english"></a>
# Onbyeol Privacy Policy

Effective December 8, 2026. If the Korean and English versions differ, the Korean version prevails.

**In short**
- Without signing in, all your data stays **on your computer** and nothing is sent to us.
- If you sign in, your data is stored on our sync server (**Supabase, Tokyo, Japan**) so you can use it on several computers.
- No ads, no behavioral analytics or tracking, and we never sell your data or use it for marketing.
- You can ask us to delete your account and server data at any time.

**What we collect when you sign in (optional):** email address and account ID; name and profile picture URL
from Google if you sign in with Google; your to-dos, goals, notes, events, people tags, links between them,
Polaris answers and activity history (completions, links); synced settings (language, Onbyeol name, profile
icon, start screen, home time zone, Polaris status); your plan; and sign-in logs, IP address, app version and
device type kept by the server for security. Your Google Calendar iCal address and per-device settings stay on
your computer.

**Community (Neighbor Galaxy, optional):** your per-planet nickname, profile icon, posts, comments, votes,
reports and blocks. **Posts, comments and nicknames are public, even to people who are not signed in.**
Your email and real name are never shown.

**Google user data:** Onbyeol's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements. We use Google data only to provide user-facing features (sign-in and
showing or editing your calendar), never for ads, resale or credit decisions, never to train AI/ML models, and
no human reads it except with your consent, for security, or as required by law. Calendar access
(`calendar.events`) is requested only if you turn on two-way calendar sync. You can disconnect at
[Google Account › Third-party connections](https://myaccount.google.com/connections).

**Service providers and international transfer:** Supabase, Inc. (database, sign-in and sync; Tokyo, Japan),
Resend, Inc. (email sign-in codes; Tokyo, Japan) and Google LLC (Google sign-in). We do not share your data
with anyone else unless the law requires it or you agree.

**Retention and deletion:** server data is kept until you delete your account. To delete it, email
**jaykang.dev0@gmail.com** from your account's email address with "Delete my Onbyeol account"; we delete
everything within 30 days (backups roll off on their normal cycle). Records the law requires us to keep
(for example payment records once paid plans exist) are kept only for that period. To delete local data,
quit the app and remove `~/Library/Application Support/Onbyeol/` (Mac) or `%APPDATA%\Onbyeol\` (Windows).

**Your rights:** you can access, correct, delete, restrict or export your data, or withdraw consent, in the
app or by emailing us; we reply within 10 days. Onbyeol is not for children under 14.

**Security:** HTTPS everywhere, no passwords (Google sign-in or one-time email codes), sign-in tokens kept in
the Mac Keychain / Windows Credential Manager, and row-level security on the server.

**Changes:** we announce changes at least 7 days in advance (30 days for changes that reduce your rights) here,
in the app and on [onbyeol.app](https://onbyeol.app).

**Contact:** Jay.k, **jaykang.dev0@gmail.com**
