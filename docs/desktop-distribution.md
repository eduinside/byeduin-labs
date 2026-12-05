# byeduin 데스크톱 앱 배포 규약

작성: 2026-10-09 · 상태: 첫 적용(에듀나비 교원업무지원 자동 로그인) — R2 업로드 완료(0.5.2, 2026-10-10), 사이트 배포 전

byeduin에서 내놓는 Windows 앱(첫 사례: Login Helper, `apps.json` id `login-helper`)을 같은 방식으로 배포·업데이트하기 위한 규약. 앱 쪽 계획: `D:\Proj\local-edunavi-cowork\docs\02-plan-csharp.md` §3.3.

## 왜

- 크롬 확장 zip처럼 작은 파일은 `public/downloads/`(정적)로 충분하지만, 데스크톱 앱은 수십~수백 MB라 Pages 정적 파일 한도(25MB)를 넘고 버전마다 바뀌어 git에 넣을 수 없다.
- 주소는 기존과 같이 `/downloads/` 아래로 맞추고 실제 파일은 **R2 `byeduin-media`**(바인딩 `MEDIA_R2`, 마당 이미지와 공유)에 둔다.

## 규약

| 항목 | 규칙 |
|---|---|
| 앱 ID | `public/apps.json`의 `id` |
| R2 키 | `apps/{id}/{파일명}` (마당 `madang/…`과 프리픽스로 구분) |
| 공개 주소 | `https://eduin.info/downloads/apps/{id}/{파일명}` |
| 서빙 | `functions/downloads/apps/[[path]].js` 하나로 모든 앱 (GET/HEAD, Range, 허용 목록 `DESKTOP_APPS`) |
| 고정 주소 | `/downloads/apps/{id}/setup`, `/portable` → `latest.json`이 가리키는 파일로 302 |
| 업로드 | 개발자 PC에서 `npx wrangler r2 object put byeduin-media/apps/{id}/{파일} --file=… --remote` (업로드 API 없음) |
| 정적 소용량 파일 | 기존처럼 `public/downloads/*.zip` (경로 충돌 없음) |

## 파일 구성 (앱마다)

```
apps/{id}/
├── latest.json                 byeduin 공통 매니페스트 (사이트·포터블 사용자용)
├── releases.win.json           Velopack 매니페스트 (.NET 앱 자동 업데이트)
├── {Pkg}-{ver}-full.nupkg      Velopack 패키지 (최근 2개 버전만)
├── {Pkg}-{ver}-delta.nupkg
├── {Pkg}-{ver}-win-Setup.exe   버전이 붙은 설치 파일
├── {Pkg}-{ver}-win-Portable.zip
└── (앱 전용, 예: site-profile.json)
```

`latest.json`:

```json
{ "id": "login-helper", "name": "Login Helper", "version": "0.3.0", "date": "2026-10-09",
  "notes": ["…"],
  "files": { "setup": { "name": "LoginHelper-0.3.0-win-Setup.exe", "size": 0, "sha256": "…" },
             "portable": { "name": "LoginHelper-0.3.0-win-Portable.zip", "size": 0, "sha256": "…" } } }
```

## 응답 규칙

- `*.json`: `Cache-Control: no-cache` · 별칭(302): `no-store` · 그 밖(버전이 붙은 파일): `public, max-age=31536000, immutable`
- `exe/zip/msi`: `Content-Disposition: attachment`
- `Range` 요청 → 206 (큰 패키지 이어받기)
- 허용 목록에 없는 앱, 하위 폴더, `..`, 허용되지 않은 문자 → 404

## 업로드 순서

1. 패키지(nupkg)·Setup·Portable
2. `releases.win.json`
3. **`latest.json`은 마지막** (아직 없는 파일을 가리키지 않게)
4. 오래된 버전(최근 2개 초과) 삭제

## 무료 티어

- 업데이트 확인은 앱마다 15일 주기(±2일) → 사용자 수백 명이어도 하루 수십 요청. Pages Functions 일 10만 요청에 영향 미미.
- 저장: 앱당 약 0.3~0.5GB(2개 버전). `byeduin-media` 10GB 공유. R2 송신 무료.

## 사이트 연결 (앱 완성 후)

앱마다 안내 페이지 `src/pages/apps/{id}/index.astro`(AppLayout·공용 카드/버튼)를 두고, `apps.json` 항목은 모달이 아닌 일반 페이지(`href: /apps/{id}/`)로 둔다. 페이지의 내려받기 버튼은 고정 주소 `/downloads/apps/{id}/setup`·`/portable`, 버전·날짜·크기는 `latest.json`을 읽어 표시. 첫 사례: `/apps/login-helper/`.

## 상태

- [x] Function 구현 + 로컬 시험(`scripts/test-desktop-dist.mjs`)
- [x] 실제 R2 업로드: login-helper 0.5.2 (2026-10-10)
- [x] 안내 페이지 `/apps/login-helper/` + `apps.json` 일반 페이지로 전환
- [ ] main 병합·Pages 배포 (사람 확인 후)

## 데스크톱 앱 저장소는 여기 하나 (2026-10-11 결정)

공용 설치·업데이트 모듈 **DesktopKit**(`LOCAL/local-desktop-kit`)를 쓰는 앱은 dgedu 계열이어도 **모두 이 R2(`byeduin-media` `apps/<id>/`)와 이 서빙 함수**로 배포한다. 각 앱의 웹페이지(eduin.info·dic.dgedu.link·team.dgedu.link)는 **내려받기 단추만** 단다 — `https://eduin.info/downloads/apps/<id>/setup`.

| id | 앱 | 상태 |
|---|---|---|
| `gnote` | G노트 | kit 0.9.0 준비 — R2 업로드 전 |
| `login-helper` | 에듀나비 | kit 0.6.0(+ Velopack 다리 판) — R2 업로드·페이지 배포 (2026-10-12). 같은 경로, 아래 ‘에듀나비’ |
| `edu-dic` | 어린이 쉬운 사전 | **kit 0.6.0(다리 판) 배포됨 (2026-10-12)** — R2 `apps/edu-dic/`, dic.dgedu.link 단추는 `…/edu-dic/setup`. 옛 `edu-dic-downloads` 는 다리 판 객체만 남겨 0.6.2 뒤 비움. 안내·단추는 dic.dgedu.link (`dgedu-dic/docs/plan-desktop-kit.md`) |
| `notion-sync` | 노션 폴더 동기화 | **kit 0.1.0 배포됨 (2026-10-19)** — R2 `apps/notion-sync/`, 안내 `/apps/notion-sync/`(유틸리티 › 노션도구). 아래 ‘노션 폴더 동기화’ |
| `edu-team` | 에듀팀 데스크탑 | **닫음 (2026-12-06)** - 에듀팀 서비스 파기. R2 `apps/edu-team/`·옛 `edu-team-downloads` 버킷 삭제, 함수 허용 목록에서 뺌(`/downloads/apps/edu-team/*` 404). 기록: `dgedu-team/docs/close-2026-12-06.md` |
| `rec-note` | Rec Note | **kit 0.6.0 배포됨 (2026-10-31)** — R2 `apps/rec-note/`, 안내 `/apps/rec-note/`(교육 › 업무경감). 아래 ‘Rec Note’ |
| `font-manager` | 글꼴 돋보기 | kit 0.1.0 준비 (2026-11-15) — 함수 허용 목록·apps.json·안내 `/apps/font-manager/`(응용프로그램). R2 업로드·사이트 배포 전. 아래 ‘글꼴 돋보기’ |
| (`music-to-score`) | 악보 만들기 | byeduin 계열 — 준비만, 아직 배포 안 함 |
| (`keyvault`) | 키 관리 | byeduin 계열 — 준비만, 아직 배포 안 함 |

안내 페이지는 계열별로 나뉜다 — byeduin(eduin.info/apps/…): G노트·에듀나비·노션 폴더 동기화·Rec Note(+ 준비 중 2개), dgedu: 사전(dic.dgedu.link)·에듀팀(team.dgedu.link). 수업꾸러미(dgedu-kit)는 앱이 아니라 해당 없음.

예외: 에듀포털(교내 설치형·인증 배포) — 이 저장소를 쓰지 않는다.

## G노트 (`gnote`) — 공용 모듈 DesktopKit (2026-10-11)

G노트는 Velopack 대신 공용 설치·업데이트 모듈(`LOCAL/local-desktop-kit`, docs/spec.md)을 쓴다. 같은 서빙 함수·같은 R2 경로 규칙, 파일만 다르다.

```
apps/gnote/
├── latest.json                kit 1 매니페스트 (byeduin latest.json 확장 — version·date·files.setup 은 같음, packs·sig 추가)
├── GNote-<판>-Setup.exe        설치 파일(net48, 약 0.1MB) — 고정 주소 /downloads/apps/gnote/setup
└── pack-<sha256>.zip           팩(app·lib·runtime·tools). 내용 주소라 판이 바뀌어도 같은 팩은 다시 올리지 않음
```

- 올리기: `LOCAL/local-law/tools/release.ps1 -Upload` (이 폴더의 wrangler 로 팩 → 설치 파일 → latest.json)
- 정리: 최근 2판의 latest.json 이 가리키지 않는 팩·설치 파일은 손으로 지운다
- 페이지: `/apps/gnote/`(안내), `/apps/gnote/terms/`(이용 안내 — `src/pages/apps/gnote/_terms.md` 는 local-law `docs/terms.md` 복사본)
- [x] 함수 허용 목록 `gnote`, apps.json, 안내·이용 안내 페이지, Pages 배포 (2026-10-11 — latest.json 없으면 ‘준비 중’)
- [x] R2 첫 업로드 0.9.1 (2026-10-11) — `/setup` 으로 받아 실제 설치까지 확인

## 노션 폴더 동기화 (`notion-sync`) — 공용 모듈 DesktopKit (2026-10-19)

노션 페이지를 PC 폴더처럼 양방향 동기화하는 트레이 앱(`LOCAL/local-notion-sync`, 계획 `docs/phase4.md`). 안내 페이지는 **유틸리티 › 노션도구(`util-notion`)** 아래(노션 수식 꾸미기·노션 이미지 내려받기와 같은 곳).

```
apps/notion-sync/
├── latest.json                     kit 1 매니페스트
├── NotionSync-<판>-Setup.exe        설치 파일(net48, 약 0.1MB) — 고정 주소 /downloads/apps/notion-sync/setup
└── pack-<sha256>.zip                팩(app·data·runtime). 처음 설치 약 66MB, 업데이트는 보통 app 팩(0.3MB)만
```

- 올리기: `LOCAL/local-notion-sync/scripts/release.ps1 -Upload` (이 폴더의 wrangler 로 팩 → 설치 파일 → latest.json)
- 페이지: `/apps/notion-sync/` — latest.json 이 없으면 단추가 ‘준비 중’
- 사용 통계: 0.1.0 은 보내지 않음(`X-Kit-Install` 없음)
- [x] 함수 허용 목록 `notion-sync`, apps.json, 안내 페이지 — main 병합·Pages 배포 (2026-10-19)
- [x] R2 첫 업로드 0.1.0 (2026-10-19) — `/setup` 으로 받아(해시 일치) 실제 설치·실행까지 확인

## Rec Note (`rec-note`) — 공용 모듈 DesktopKit (2026-10-31)

회의·연수 녹음 → Gemini 전사·요약·문서 Windows 앱(`LOCAL/local-rec-note-v2`, 계획 `docs/plan.md` §3.14). 안내 페이지는 **교육 › 업무경감(`edu-work`)**, G노트 옆.

```
apps/rec-note/
├── latest.json                  kit 1 매니페스트
├── RecNote-<판>-Setup.exe        설치 파일(net48, 약 0.07MB) — 고정 주소 /downloads/apps/rec-note/setup
└── pack-<sha256>.zip             팩(app 0.5 · lib 5.3 · whisper 17.9 · winsdk 6.0 · runtime 70.2 MB). 처음 설치 약 100MB, 업데이트는 보통 app 팩만
```

- 올리기: `LOCAL/local-rec-note-v2/tools/release.ps1 -Upload` (이 폴더의 wrangler 로 팩 → 설치 파일 → latest.json)
- 사용자가 자기 Gemini 키를 넣는다 — 페이지에 발급·저장 위치(문서 › RecNote › secrets.bin, DPAPI) 안내
- 사용 통계: 보내지 않음(`X-Kit-Install` 없음)
- [x] 함수 허용 목록 `rec-note`, apps.json, 안내 페이지 (2026-10-31)
- [x] R2 첫 업로드 0.6.0 (2026-10-31)

## 글꼴 돋보기 (`font-manager`) — 공용 모듈 DesktopKit (2026-11-15)

설치된 글꼴 보기·에듀넷 무료 글꼴 장바구니 설치·견본 인쇄·보관함·용량 정리 Windows 앱(`LOCAL/local-font-manager`, 계획 `docs/plan.md`). 안내 페이지는 **응용프로그램(`app`)**.

```
apps/font-manager/
├── latest.json                     kit 1 매니페스트
├── FontManager-<판>-Setup.exe       설치 파일(net48, 약 0.07MB) — 고정 주소 /downloads/apps/font-manager/setup
└── pack-<sha256>.zip                팩(app 0.3 · runtime 60 MB). 처음 설치 약 60MB, 업데이트는 보통 app 팩만
```

- 올리기: `LOCAL/local-font-manager/tools/release.ps1 -Upload` (이 폴더의 wrangler 로 팩 → 설치 파일 → latest.json)
- 에듀넷 글꼴 목록·파일은 앱이 에듀넷에서 직접 받는다(이 저장소와 무관)
- 사용 통계: 보내지 않음(`X-Kit-Install` 없음)
- [x] 함수 허용 목록 `font-manager`, apps.json, 안내 페이지 (2026-11-15, 가지 `feat/font-manager-page`)
- [ ] main 병합·Pages 배포, R2 첫 업로드 0.1.0 (운영자 확인 뒤)

## 에듀팀 데스크탑 (`edu-team`) — 공용 모듈 DesktopKit (2026-10-11)

> **닫음 (2026-12-06)**: 에듀팀 서비스를 파기하면서 아래 R2 파일·옛 버킷을 모두 지웠다. 아래는 기록으로만 둔다.

옛 방식(team.dgedu.link Worker + R2 `edu-team-downloads`, 폴더 바꿔치기)에서 옮겨 온다. 계획: `DGEDU-LINK/dgedu-team/docs/plan-2026-10-11-desktop-kit.md`.

```
apps/edu-team/
├── latest.json                 kit 1 매니페스트
├── EduTeam-<판>-Setup.exe       설치 파일(net48, 약 0.14MB) — 고정 주소 /downloads/apps/edu-team/setup (team.dgedu.link 마이페이지 단추)
└── pack-<sha256>.zip            팩(app 약 0.6MB · web 1.3MB · runtime 71MB)
```

- 올리기: `DGEDU-LINK/dgedu-team/desktop-net/tools/release.ps1 -Upload` (이 폴더의 wrangler). 다리 판 기간(0.8.0 + 다음 판)엔 `-Bridge` 로 옛 버킷에도 같은 판을 올린다 — 옛 판이 그것으로 다리 판을 받고, 다리 판이 이 설치 파일로 옮긴다.
- 사용 통계: 앱 설정 › 업데이트 › ‘사용 통계 보내기’ + 이용 안내(앱 설정·team.dgedu.link 도움말).
- [x] 함수 허용 목록 `edu-team` (2026-10-11)
- [x] R2 첫 업로드 0.8.0 (2026-10-12) — `/setup` 302 → 설치 파일 해시가 서명 매니페스트와 같음, 팩 3개 200, team.dgedu.link 단추 배포

## 에듀나비 (`login-helper`) — Velopack → DesktopKit (0.6.0, 2026-10-12)

같은 폴더에 kit 파일을 더하고, 옛 Velopack 파일은 다리 판 기간 동안 그대로 둔다. 계획·실측: `LOCAL/local-edunavi-cowork/docs/03-plan-desktopkit.md`.

```
apps/login-helper/
├── latest.json                        kit 1 매니페스트 + files.portable (사이트·/setup·/portable·포터블 0.5.x 의 새 판 안내가 읽음)
├── LoginHelper-<판>-Setup.exe          kit 설치 파일(net48, 약 0.1MB) — 고정 주소 /setup
├── LoginHelper-<판>-win-Portable.zip   포터블 — 고정 주소 /portable (files.portable)
├── pack-<sha256>.zip                   팩(app 0.8MB · web 0.4MB · runtime 65MB)
├── releases.win.json · LoginHelper-*.nupkg   Velopack 피드 — 0.5.x 설치판이 읽음. 0.6.0(다리)에서 멈추고 2027-04까지 유지
└── LoginHelper-0.5.x-win-Setup.exe     옛 Velopack 설치 파일 — 0.6.0 올린 뒤 지워도 됨
```

- 옛 판이 읽는 것: Velopack 판(0.5.2~0.5.4)은 `releases.win.json`·nupkg 만(`latest.json` 은 읽지 않음), 포터블 0.5.x 는 `latest.json` 의 `version`·`files.portable` 만 → `latest.json` 을 kit 형식으로 바꿔도 깨지지 않는다.
- 올리는 순서(`local-edunavi-cowork/scripts/release.ps1 -Bridge -Upload`): 팩 → 설치 파일 → 포터블 → **latest.json** → 다리 nupkg → **releases.win.json**. 다리 판은 kit `latest.json` 을 읽어 옮기므로 이 순서. 0.6.1~ 은 `-Bridge` 없이(`releases.win.json` 그대로).
- 사용 통계: 앱 설정 → 추가 설정 → 업데이트 → ‘사용 통계 보내기’ + 안내 페이지 ‘사용 통계’ 칸(`/apps/login-helper/#lhStats`). `DESKTOP_APPS` 에 이미 있음.
- [x] 안내 페이지: 설치(관리자 권한 없음·약 66MB)·옛 설치판 자동 옮김·사용 통계 칸, 받는 양 = 팩 합계
- [x] R2 업로드 0.6.0 (2026-10-12) — 팩·설치 파일·포터블을 eduin.info 에서 받아 해시 확인 → latest.json → 다리 nupkg → releases.win.json. `/setup`·`/portable` 302, Velopack 피드에 0.6.0 확인

## 옛 판 파일 정리 (2026-10-31)

기존 이용자가 거의 없어 현재 매니페스트가 가리키지 않고 옛 판 업데이트도 읽지 않는 파일을 지운다. `scripts/prune-r2-desktop-old.ps1` (`-WhatIf`로 목록 확인). 지운 것: login-helper 0.5.x 설치 파일 3개·포터블 zip 3개, gnote 0.9.1~0.9.3 설치 파일 3개·옛 팩 5개(약 443MB). 남긴 것: `releases.win.json`과 모든 nupkg(Velopack 0.5.x 판이 읽음), edu-dic·edu-team·notion-sync 전부(모두 현재 판 파일).

## 사용자 수 (DesktopKit kit 0.2, 2026-10-11~)

앱이 `latest.json` 요청에 `X-Kit-Install`(무작위 32자 16진수)을 붙이면 서빙 함수가 D1 `desktop_pings(app, day, inst, version)` 에 하루 한 줄 — `inst` 는 SHA-256(`app:번호`) 앞 16자, **번호 원문·IP·User-Agent 는 저장하지 않는다**. `/setup` 고정 주소는 `desktop_downloads(app, day, n)` +1. 90일 지난 줄은 가끔(약 1/200 요청) `desktop_daily(app, day, users)` 로 접는다. 기록은 `waitUntil` + 실패 무시라 표가 없어도 내려받기는 정상.

- 표: `migrations/0015_desktop_stats.sql`. **원격 적용은 `npx wrangler d1 execute byeduin --remote --file migrations/0015_desktop_stats.sql`** — ⚠ `d1 migrations apply --remote` 는 쓰지 말 것: 원격 추적표(`d1_migrations`)에 0001 만 기록돼 있어 0002~0014 를 다시 돌린다(0014 는 색인 삭제).
- 새 앱: `DESKTOP_APPS` 에 id 를 더하고, 그 앱 이용 안내에 ‘무엇을·왜·얼마나·끄는 법’을 먼저 적는다(kit docs/integrate.md §2-6).
- 보기: `npx wrangler d1 execute byeduin --remote --command "SELECT app, day, COUNT(*) AS users FROM desktop_pings GROUP BY app, day ORDER BY day DESC LIMIT 30"`
- [x] 원격 D1 에 0015 적용 (2026-10-11, `d1 execute --file`) — 설치 1분 뒤 ping 기록 확인
