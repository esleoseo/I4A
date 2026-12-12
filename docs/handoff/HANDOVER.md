# I4A 인계서 (2026-12-13)

새 Claude 세션이 이 저장소를 처음 열 때 읽는 문서다. 예전 대화는 넘어오지 않는다. 이 문서와 `CLAUDE.md`, `README.md`, `admin/README.md`로 이어받는다.
이 저장소는 공개다. 비밀 값, 개인 설정 값, 내부 계정 정보는 여기에 적지 않는다.

## (a) 이 프로젝트

- 인스타그램을 릴스 없이, 하루 정해진 시간만 쓰게 하는 iOS 앱(SwiftUI + WKWebView). 기능과 설계는 `README.md`.
- 관리자 페이지·API는 Cloudflare Worker(`admin/worker.js`, Durable Object). 설정법은 `admin/README.md`.
- 작업 규칙은 `CLAUDE.md`: CI는 허락받고만, 허락받지 않은 push는 커밋 메시지에 `[skip ci]`, Swift 문자열 안의 JS 백슬래시 규칙, 세션 안에서 하는 검사 목록.

## (b) 세션 구조

- 지금 진행 중인 일이 없어 상시 세션을 두지 않는다.
- 일이 생기면 클라우드에 `I4A · HEAD`를 만들고 아래 지시문으로 시작한다. 끝나면 보관한다.
- Xcode 빌드, 서명, 기기 설치, App Store Connect 업로드, 관리자 서버 배포(`wrangler deploy`)는 사용자가 자기 Mac에서 한다.

### `I4A · HEAD` 첫 지시문 (그대로 붙여넣기)

```
너는 `I4A · HEAD` 세션이다. 저장소 esleoseo/I4A 의 CLAUDE.md, README.md, docs/handoff/HANDOVER.md 를 읽어라.
이 저장소는 공개라서 비밀·개인 값을 커밋하지 않는다. push 할 때는 사용자가 CI 를 허락하지 않은 한 커밋 메시지에 [skip ci] 를 넣는다.
docs/handoff/STATUS.md 가 없으면 HANDOVER.md (c)절로 만들고, 사용자와는 한국어로 이야기한다.
```

## (c) 현재 상태와 다음 할 일

- 대기 중. 마지막 커밋 `6c08713`, 커밋 안 된 변경 없음(옛 세션 보고).
- 열린 요청은 없다.
- 답을 기다리는 것: Xcode 업로드 오류("Fetching DVTActor... timed out") 해결 안내 뒤, 사용자의 재시도 결과.
- 보류: 스토리 편집기는 사용자가 건드리지 말자고 해서 손대지 않는다.
- 안내만 한 것: 저장소를 비공개로 바꿔도 된다. 바꾸면 사용자 Mac의 `git pull`에 GitHub 인증이 필요하다.
- 사용자는 한 명이라 여러 사용자 관리는 필요 없다.

새 세션이 꼭 알아야 할 것:
- 세션 환경에는 Xcode가 없어 Swift를 빌드하지 못한다. 페이지 JS는 `I4A/ContentScripts.swift`에서 뽑아 `node --check`와 Playwright 모의 DOM으로 검사한다. 예전 검사 도구는 옛 세션의 임시 폴더에만 있어 사라졌다. 다시 만들어야 한다(아래 "다음 정리").
- `I4A.xcodeproj/project.pbxproj`는 `scripts/gen_xcodeproj.py`로 만든다. 사용자는 `scripts/mac-update.sh`로 업데이트하고 `scripts/bump-build.sh`로 빌드 번호를 올린다. 이 스크립트들을 바꾸면 옛 클론에서 첫 업데이트가 되는지 시뮬레이션한다.
- iOS 26에서는 창이 생기기 전에 만든 WKWebView가 첫 터치에 멈춘다. 그래서 `WebController.attach(to:)`에서 늦게 만드는 구조를 유지한다.

## (d) 브랜치와 배포

| 무엇 | 지금 |
|---|---|
| 기본 브랜치 | `claude/i4a-instagram-app-8vytm3` (브랜치는 이것 하나) |
| CI | `.github/workflows/ci.yml`이 모든 push와 PR에서 macOS로 돈다. 허락 없이는 `[skip ci]` |
| 앱 배포 | 사용자 Mac의 Xcode |
| 관리자 서버 | 사용자 Mac에서 `wrangler deploy` |

- **계획(아직 안 함)**: 기본 브랜치를 `main`으로 바꾸고, CI를 push마다가 아니라 수동 실행으로 바꾼다. 바꿀 때는 `README.md`의 첫 업데이트 명령(브랜치 이름이 들어 있음)과 사용자 Mac 클론의 추적 브랜치도 함께 맞춰야 `scripts/mac-update.sh`의 `git pull`이 계속 된다.

## (e) 외부 서비스와 자격 증명 (이름만)

| 이름 | 쓰는 곳 | 지금 위치 | 새 위치 |
|---|---|---|---|
| `ADMIN_TOKEN` | 관리자 서버 | Cloudflare Worker 비밀 | 그대로. 이름·위치만 비공개 보관소 목록에 |
| `admin/.dev.vars` | 로컬 시험용 `ADMIN_TOKEN` | 로컬(깃 제외) | 필요할 때 임의 값으로 만든다 |
| `I4A/Config/Local.xcconfig` | 서명 Team, 번들 ID, 관리자 서버 주소, 버전 | 사용자 Mac(깃 제외) | 비공개 보관소에 암호화 사본 |

- 외부 서비스: Apple Developer·App Store Connect(사용자 Mac의 Xcode 계정), Cloudflare(사용자 Mac의 wrangler).
- 이 프로젝트가 쓰는 Claude 클라우드 환경 변수는 없다.

## (f) 예약 작업

없다.

## (g) 넘기지 않은 것

- 옛 세션의 대화. 필요한 내용은 위와 `CLAUDE.md`에 옮겼다.
- 옛 세션 임시 폴더의 JS 검사 도구(사라짐).

## (h) 연락 규칙

- 세션은 이름(`I4A · HEAD`)으로 찾는다. 세션 ID를 문서·프롬프트에 적지 않는다.
- 알림은 세션 메시지로, 오래 남아야 하는 것은 `docs/handoff/STATUS.md`(현재 상태)와 `docs/handoff/LOG.md`(결정 기록)에 적는다. 공개 저장소라 개인 정보는 적지 않는다.

## 다음 정리 (이번에는 바꾸지 않은 것)

1. JS 검사 도구를 저장소(예: `tests/js`)에 넣기.
2. 기본 브랜치를 `main`으로, CI를 수동 실행으로(사용자 승인 뒤, (d) 참고).
3. Swift 컴파일 확인이 CI에만 기대는 문제. CI를 돌릴 때마다 사용자 허락이 필요하다.

## 바뀔 링크

- 이 저장소에는 claude.ai 링크와 세션 ID가 없다. 바꿀 것 없음.

## 미확인

- Xcode 업로드 오류를 사용자가 재시도해 해결했는지.
- 저장소를 비공개로 바꿀지.
