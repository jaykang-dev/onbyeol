# 온별(Onbyeol) 개인정보처리방침

시행일: 2026년 11월 18일 · [English summary](#english-summary)

Jay.k(이하 "운영자")는 온별 앱과 이웃은하 서비스(이하 "서비스")를 운영하면서 이용자의 개인정보를 「개인정보 보호법」 등 관련 법령에 따라 처리합니다.

## 1. 한눈에 보기

| 사용 방식 | 저장 위치 | 운영자 서버로 전송 |
|---|---|---|
| 로그인 없이 사용 | 내 컴퓨터 | 없음 |
| Google 로그인 + 동기화 | 내 컴퓨터 + 서버 | 계정 정보, 동기화 데이터 |
| 이웃은하 사용 | 서버 | 별명, 글, 댓글, 추천, 신고, 차단 정보 |

온별에는 광고, 행동 분석 도구, 제3자 추적 도구가 없습니다.

## 2. 처리하는 개인정보와 목적

| 구분 | 항목 | 목적 |
|---|---|---|
| 회원 식별 (Google 로그인 시 필수) | Google 계정 식별자, 이메일, 이름, 프로필 사진 주소, 서비스 내부 사용자 ID, 가입 · 로그인 시각 | 로그인, 본인 확인, 부정 이용 방지, 문의 대응 |
| 프로필 | 표시 이름, 시간대, 언어, 요금제 구분(현재 무료) | 서비스 제공 |
| 동기화 데이터 (로그인 시) | 할 일, 목표, 부주제, 생각 메모, 내가 만든 일정(제목, 시각, 장소, 설명, 반복), 항목 사이의 연결, 생성 · 수정 · 삭제 시각 | 여러 기기에서 같은 데이터 제공 |
| 목표에 연결한 구글 캘린더 일정 (해당 기능 사용 시) | 일정 제목, 시각, 일정 식별자, iCal 주소로 만든 복원 불가능한 해시값 | 일정과 목표의 연결을 기기 간 유지 |
| 이웃은하 | 가입한 행성, 별명, 글, 댓글, 추천, 신고 대상과 사유, 차단한 사용자, 작성 시각 | 커뮤니티 제공, 운영정책 집행, 이용자 보호 |
| 자동 생성 정보 | 접속 IP, 요청 시각, 기기 · 브라우저 정보 등 서버 접속 기록 | 보안, 장애 대응 |

**구글 캘린더 안내:** iCal 주소는 내 컴퓨터에만 저장되며 서버로 보내지 않습니다. 앱이 Google에서 직접 일정을 읽어 옵니다. 구글 캘린더 일정을 목표에 연결하고 로그인 상태로 동기화하면 위 표의 일정 정보만 서버에 저장됩니다. 0.1.0 버전에서는 이때 iCal 주소도 함께 저장될 수 있었으며, 0.1.1 이상을 실행하고 로그인하면 서버의 값이 해시값으로 교체됩니다.

온별은 Google 로그인으로 Gmail이나 Google Calendar API 데이터에 접근하지 않습니다.

## 3. 보유 기간과 파기

- 계정 정보, 동기화 데이터, 이웃은하 데이터는 **회원 탈퇴(계정 삭제) 시까지** 보관합니다.
- 앱에서 항목이나 글을 지우면 화면에서는 사라지지만, 동기화와 운영을 위해 서버에는 삭제 표시 상태로 남을 수 있습니다. 이 정보도 계정 삭제 시 함께 파기합니다.
- 계정 삭제 요청을 받으면 본인 확인 후 **10일 이내에** 서버의 계정과 관련 데이터를 파기합니다. 법령상 보존 의무가 있는 정보는 해당 기간 동안 분리 보관합니다.
- 서버 데이터는 복구할 수 없는 방법으로 삭제합니다. 서비스 제공업체의 백업과 접속 기록은 해당 업체의 보존 주기에 따라 삭제될 수 있습니다.
- 내 컴퓨터의 데이터는 **설정 › 데이터 › 이 기기 데이터 지우기**로 직접 지울 수 있습니다. 이 기능, 앱 삭제, 로그아웃으로는 서버 데이터가 삭제되지 않습니다.

## 4. 제3자 제공

운영자는 이용자의 개인정보를 제3자에게 판매하거나 제공하지 않습니다. 다만 이용자가 동의했거나 법령에 따라 요구되는 경우는 예외입니다. 이웃은하에 쓴 별명, 글, 댓글은 로그인한 다른 이용자에게 공개됩니다.

## 5. 처리 위탁과 국외 이전

서비스 운영을 위해 아래와 같이 개인정보 처리를 위탁하며, 이 과정에서 개인정보가 국외로 이전됩니다.

| 받는 자 | 국가 · 위치 | 연락처 | 이전 항목 | 시기 · 방법 | 목적 | 보유 기간 |
|---|---|---|---|---|---|---|
| Supabase, Inc. | 미국 법인, 데이터베이스 서버는 일본 도쿄(ap-northeast-1) | privacy@supabase.com | 2항의 서버 저장 항목 전체 | 로그인, 동기화, 이웃은하 이용 시 암호화된 통신(HTTPS)으로 전송 | 인증, 데이터베이스 운영 | 계정 삭제 또는 위탁 계약 종료 시까지 |

Google 로그인 과정은 Google LLC(미국)가 자체 [개인정보처리방침](https://policies.google.com/privacy)에 따라 처리합니다. 다운로드 페이지는 GitHub, Inc.(미국)가 운영합니다.

국외 이전을 원하지 않으면 로그인하지 않고 사용할 수 있습니다. 이 경우 동기화와 이웃은하는 이용할 수 없습니다. 이미 가입했다면 계정 삭제를 요청할 수 있습니다.

## 6. 이용자의 권리

이용자는 자신의 개인정보에 대해 열람, 정정, 삭제, 처리 정지, 동의 철회를 요청할 수 있습니다. 아래 연락처로 요청하면 본인 확인 후 10일 이내에 처리 결과를 알려 드립니다. 앱의 **설정 › 데이터 › 내보내기**로 기기에 있는 데이터를 파일로 받을 수 있습니다.

## 7. 아동의 개인정보

Google 로그인이 필요한 기능(동기화, 이웃은하)은 **만 14세 이상**만 이용할 수 있습니다. 만 14세 미만의 계정을 확인하면 관련 정보를 지체 없이 파기합니다.

## 8. 안전성 확보 조치

- 서버와의 통신을 HTTPS로 암호화합니다.
- 데이터베이스의 행 단위 접근 제어(RLS)로 다른 이용자의 비공개 데이터에 접근할 수 없게 합니다.
- 로그인 토큰은 Mac 키체인 또는 Windows 자격 증명 관리자에 보관합니다.
- 관리자 권한과 비밀 키를 앱에 넣지 않고 접근을 최소화합니다.

서버 데이터는 종단간 암호화되어 있지 않습니다. 운영자는 장애 대응, 신고 처리, 법령 준수에 필요한 범위에서만 접근합니다. 개인정보 유출을 알게 되면 관련 법령에 따라 이용자와 관계 기관에 알립니다.

## 9. 자동 수집 장치

앱은 광고 쿠키를 쓰지 않습니다. 화면 설정과 알림 목록 같은 정보는 앱의 로컬 저장소에 보관되며 서버로 보내지 않습니다.

## 10. 개인정보 보호책임자

- 책임자: Jay.k (운영자)
- 이메일: jaykang.dev0@gmail.com

## 11. 권익 침해 구제

- 개인정보침해신고센터: 118, privacy.kisa.or.kr
- 개인정보분쟁조정위원회: 1833-6972, www.kopico.go.kr
- 대검찰청: 1301, www.spo.go.kr
- 경찰청: 182, ecrm.police.go.kr

## 12. 변경

이 방침이 바뀌면 시행 전에 이 페이지와 [변경 내역](CHANGELOG.md)에 알립니다. 이용자에게 불리하거나 중요한 변경은 시행 7일 전까지 알립니다.

---

## English summary

This summary is for convenience; the Korean text prevails.

- **Without sign-in**, your data stays on your computer and is not sent to our servers.
- **With Google sign-in**, we process your Google account identifier, email, name, profile photo URL, and synced to-dos, goals, notes, your own events and their links.
- Your private iCal address stays on your computer. If you link a Google Calendar event to a goal while signed in, the event's title, times and identifier are synced with a one-way hash of the address. Version 0.1.0 could store the address itself; running 0.1.1 or later while signed in replaces it.
- **Neighbor galaxy** stores your joined planets, nickname, posts, comments, votes, reports and blocks. Nicknames, posts and comments are visible to other signed-in users.
- Data is processed by **Supabase, Inc.** (USA), with the database hosted in **Tokyo, Japan**.
- We keep data until your account is deleted. Items you delete in the app may remain server-side, marked as deleted, until then. Deletion requests are handled within 10 days.
- Sign-in features are for people aged **14 or older**. There are no ads or third-party analytics.
- Contact: **jaykang.dev0@gmail.com**
