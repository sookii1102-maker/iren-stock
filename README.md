# 아이렌 세력/수급 탐색기

이 프로젝트는 아이폰에서 홈 화면에 추가해 앱처럼 사용할 수 있도록 PWA 구성이 포함되어 있습니다.

## 1) 로컬에서 먼저 확인 (PC)

1. VS Code에서 프로젝트 폴더를 연다.
2. `index.html`을 열고 Live Server로 실행한다.
3. 브라우저에서 화면이 정상 렌더링되는지 확인한다.
4. `최신값 갱신` 버튼을 눌렀을 때 시간이 업데이트되는지 확인한다.

## 2) 아이폰에서 테스트 (같은 와이파이)

1. PC와 아이폰을 같은 와이파이에 연결한다.
2. PC의 IP를 확인한다. (예: 192.168.0.10)
3. 아이폰 Safari에서 아래처럼 접속한다.
   - http://PC_IP:5500/index.html
4. 화면이 열리면 공유 버튼을 누른다.
5. `홈 화면에 추가`를 선택한다.
6. 아이콘 이름을 확인하고 `추가`를 누른다.

참고: HTTP 로컬 주소에서는 오프라인 캐시가 제한될 수 있습니다. 설치는 가능하지만, 완전한 PWA 동작(안정적 서비스워커/오프라인)은 HTTPS 배포를 권장합니다.

## 3) 실제 사용 권장: GitHub Pages 배포 (HTTPS)

1. 이 폴더를 GitHub 저장소로 업로드한다.
2. GitHub 저장소 Settings > Pages로 이동한다.
3. Source를 `Deploy from a branch`로 설정한다.
4. Branch를 `main` / `/ (root)`로 선택 후 Save 한다.
5. 발급된 URL(https://...github.io/...)에 Safari로 접속한다.
6. 공유 버튼 > `홈 화면에 추가`를 실행한다.

HTTPS 주소에서는 PWA 구성(manifest, service worker)이 정상적으로 적용되어 앱처럼 더 안정적으로 동작합니다.

## 4) 문제 해결

- 아이폰에서 홈 화면에 추가 메뉴가 안 보일 때
  - Safari로 열었는지 확인 (크롬 iOS가 아니라 Safari)
- 아이콘이 늦게 바뀔 때
  - 홈 화면에서 기존 아이콘 삭제 후 다시 추가
- 이전 화면이 계속 보일 때
  - Safari 방문 기록/웹사이트 데이터 정리 후 재접속

## 포함 파일

- index.html
- manifest.webmanifest
- service-worker.js
- icons/app-icon.svg
