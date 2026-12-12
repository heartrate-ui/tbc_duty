# TBC 보도국 당직표

취재기자 평일·휴일 당직과 데스크·PD 휴일편집당직 순번을 자동으로 계산해 보여주는 페이지입니다.

- 사이트 주소: https://tbc-duty.pages.dev (Cloudflare Pages)
  - 같은 사이트: https://heartrate-ui.github.io/tbc_duty/ (GitHub Pages)
  - 이 저장소에 올리면 두 주소 모두 자동으로 바뀝니다.
- 이름을 입력해야 들어갈 수 있고, 들어가면 내 다음 당직 · 오늘의 당직자 · 월별 당직표가 보입니다.
- 당직 교환과 관리자 설정을 모두가 함께 보려면 Firebase 연결이 필요합니다 → `설치안내.md`

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 당직표 페이지 전체 |
| `config.js` | Firebase 연결 정보 (비어 있으면 각자 브라우저에만 저장) |
| `firestore.rules` | Firebase 저장소 권한 규칙 (Firebase 콘솔에 붙여넣는 용도) |
| `설치안내.md` | Firebase 설정과 사이트 공개 방법 |
