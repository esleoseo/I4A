# I4A 작업 규칙

## CI(GitHub Actions)는 꼭 필요할 때만, 허락받고

GitHub Actions 이용량이 넉넉하지 않다. 꼭 필요하지 않으면 CI를 돌리지 않는다.

- **금지**: 워크플로 추가, 수동 실행(workflow_dispatch), 재실행, 빈 커밋으로 CI 깨우기.
- 검사는 세션 안에서 직접 한다(아래 목록).
- CI가 꼭 필요하면 **먼저 사용자에게 이유를 말하고 허락을 받는다.**
- `.github/workflows/ci.yml`은 수동 실행(workflow_dispatch)으로만 돈다. push와 PR로는 실행되지 않는다(2026-12-13부터). 그래도 만일을 위해 커밋 메시지에는 계속 `[skip ci]`를 넣는다.
- 기본 브랜치는 `main`이다(2026-12-13에 바꿈).
- 실행 기록이나 로그를 읽는 것은 괜찮다(이용량을 쓰지 않음).

## 세션 안에서 하는 검사

Xcode가 없는 환경이라 Swift 컴파일과 단위 테스트는 세션에서 돌릴 수 없다. 그 외에는 직접 확인한다.

- **페이지 스크립트**(`I4A/ContentScripts.swift`): Swift 문자열에서 CSS/JS를 뽑아 `node --check`로 문법을 보고, Playwright Chromium으로 모의 인스타그램 DOM에서 동작을 확인한다.
  - Swift 여러 줄 문자열 안의 JS 백슬래시는 `\\`로 써야 한다. `\/`처럼 하나만 쓰면 Swift 컴파일 에러가 난다(JS 추출 테스트로는 안 잡힘). 고친 뒤 `grep -nP '(?<!\\)\\[^\\(n"]' I4A/ContentScripts.swift`로 남은 게 없는지 확인한다.
- **관리자 서버**(`admin/`): `npx wrangler dev`로 띄워 curl과 Playwright로 API와 페이지를 확인한다. `.dev.vars`에 `ADMIN_TOKEN=...`을 넣는다(커밋하지 않음).
- **프로젝트 파일**: `xmllint --noout`로 plist/scheme을, Python `openstep_parser`로 `project.pbxproj`를 파싱하고 모든 ID 참조가 존재하는지 확인한다.
- Swift 코드를 바꿨을 때는 API 시그니처와 iOS 16 배포 대상 호환성을 직접 꼼꼼히 검토한다. 컴파일 확인이 꼭 필요하면 위 규칙대로 허락을 받는다.

## 프로젝트 구조 메모

- `I4A.xcodeproj/project.pbxproj`는 `scripts/gen_xcodeproj.py`로 생성한다. 소스 파일을 추가·삭제하면 `python3 scripts/gen_xcodeproj.py`를 다시 돌린다(손으로 고치지 않는다).
- 개인 값(서명 Team, 번들 ID, 관리자 서버 호스트)은 git이 무시하는 `I4A/Config/Local.xcconfig`에 둔다. 추적되는 파일(프로젝트 파일, 소스)에 넣으면 사용자의 `git pull`이 막힌다.
- 사용자는 `bash scripts/mac-update.sh`로 업데이트한다. 이 스크립트가 다루는 파일(프로젝트 파일, 스킴, `Local.xcconfig`)을 바꿀 때는 스크립트도 함께 맞추고, 옛 버전 클론에서 첫 업데이트가 되는지 세션 안에서 시뮬레이션한다.
