# 청돌함 — 교육(지원)청을 잘 돌아가게 하는 도구함

학돌함의 기관(본청·지원청) 버전. 서버 없이 동작하는 정적 사이트로, GitHub Pages에 그대로 올리면 됩니다.

## 구성

| 파일 | 기능 |
|---|---|
| `index.html` | **기관 통합달력** — 공통일정·매월루틴·월별필수업무·나의루틴·계약만료를 레이어로 겹쳐 보는 달력 + 월별 필수업무 체크리스트 + 연간 계약보드(간트) |
| `gongmun.html` | **공문핏** — 템플릿 기반 공문 본문 생성기(항목기호·"끝." 자동) + 금액 한글 변환 |
| `map.html` | **카드 사용처 지도** — 사용 가능처 / 간담회 식당 / 클린카드 제한업종 지도 (Leaflet + OpenStreetMap, API 키 불필요) |

## 데이터 수정 (★ 여기만 고치면 됨)

모든 표시 데이터는 `data/` 폴더에 분리되어 있고, 현재 값은 전부 샘플입니다.

- `data/calendar-data.js` — 기관 공통일정(ANNUAL_EVENTS), 매월 루틴(MONTHLY_ROUTINE), 월별 필수업무(MONTHLY_TASKS)
- `data/contracts-data.js` — 연간 계약 목록(CONTRACTS)
- `data/map-data.js` — 지도 중심좌표(MAP_CENTER), 사용처 목록(PLACES)

체크리스트 완료 여부, 나의 루틴, 직접 등록한 지도 장소는 각자 브라우저(localStorage)에만 저장됩니다.

## GitHub Pages 배포

1. GitHub에서 새 저장소 생성 (예: `cheongdolham`)
2. 이 폴더의 파일 전체를 업로드 (Add file → Upload files)
3. Settings → Pages → Branch: `main` / 폴더 `/ (root)` → Save
4. 1~2분 후 `https://<아이디>.github.io/cheongdolham/` 접속

## 커스터마이징

- 색상: `assets/common.css` 상단 `:root` 변수만 수정
- 기관명·사이트명: 각 html의 `.brand` 부분과 `<title>` 수정
- 공문 템플릿 추가: `gongmun.html`의 `TEMPLATES` 배열에 항목 추가
