# toss-front-desk

토스 프론트 800×1280 화면용 클레이 코기(버터 크림) 데스크테리어 위젯 — 시계·날씨(상세 모달), 사진/3D 클레이 코기 히어로, 🎵 지금 재생 중 미니 바, 포모도로 타이머, 7일 캘린더 일정을 한 화면에 보여줍니다. 단일 `index.html` 파일로 동작하며, 기본 캐릭터(3D 클레이 코기)는 파일 안에 내장되어 있습니다. 사진은 브라우저 안에서만 다뤄집니다.

## 🎵 지금 재생 중 미니 바
- 재생 중인 곡이 있을 때만 히어로와 포모도로 사이에 나타나고, 없으면 자리를 차지하지 않고 숨습니다.
- `?api=<웹앱URL>&token=<비밀번호>`와 함께 쓰면 **10초마다** `…&action=now_playing`을 조회합니다(실패는 조용히 무시, 연속 실패 시 60초 간격으로 완화). 기본 일정 응답의 `nowPlaying` 필드도 함께 읽습니다.
- `nowPlaying` 형식: `{ title, artist, state: "playing"|"paused"|"stopped", source, updatedAt }` — `source`(또는 `app`)는 `ytmusic`/`youtube`/앱 패키지명을 `YouTube Music`·`YouTube` 배지로 바꿔 표시하고, 없으면 배지 없이 둡니다.
- `updatedAt` 기준 재생 중 **10분**, 일시정지 **3분**이 지나면 자동으로 숨고 `stopped`는 즉시 숨습니다. 긴 제목은 한 줄 마퀴, 그 외에는 말줄임 처리합니다.
- 미리보기: `?demo_music=1`(YouTube Music 배지) 또는 `?demo_music=youtube` — 기본 화면(파라미터 없음)에는 표시되지 않습니다.

## 이벤트 현황 페이지
- `events.html` — 토스 프론트용 고정 URL 이벤트 목록(`https://skc1136-lab.github.io/toss-front-desk/events.html`). **해야 할 것 / 안 한 것 / 한 것** 탭으로 정리하며, 데이터는 `events-data.json`에서 5분마다 다시 불러옵니다. 데이터만 고치면 링크는 그대로 유지됩니다.
- 각 카드 오른쪽에 참여 링크(없으면 원문 링크) **QR 코드**(순백 배경 + 흑색 모듈 · 조용한 여백 3모듈, 112×112px)가 자동 생성됩니다. QR을 탭하면 360×360px 확대 모달이 열리고, 참여·원문 링크가 둘 다 있으면 모달에서 전환할 수 있습니다. QR은 `events.html`에 인라인된 MIT 라이선스 `qrcode-generator`로 브라우저 안에서만 만들며 **외부 CDN·네트워크 요청은 0**입니다. `events-data.json`에 `link`(또는 `alt_link`)가 있는 이벤트를 추가하면 QR도 자동으로 붙습니다.
