# 🏢 나의 비서실

피클 · 모아 · 알림이 근무하는 인터랙티브 비서실 웹앱입니다. 단일 `index.html` 파일로 만들어져 있고, 외부 라이브러리나 서버 없이 브라우저에서 바로 동작합니다. 화면에 보이는 업무·일정·이름은 모두 동작을 보여주기 위한 샘플 문구이고, 오른쪽 업무 목록은 `tasks.json`에서 불러옵니다.

**바로 열기 → https://edu-data.github.io/secretary-office/**

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (HTML·CSS·JS 한 파일) |
| `tasks.json` | 오른쪽 `📋 진행 중 업무` 목록의 원본 데이터 (피클이 갱신) |
| `preview.png` | 전체 화면 미리보기 |
| `preview-chat.png` | 대화 장면 미리보기 |
| `preview-meeting.png` | 회의 장면 미리보기 |

## 업무 현황 동기화 (`tasks.json`)

페이지를 열면 `fetch('./tasks.json?t=…')`으로 업무 현황을 불러와 오른쪽 목록과 상단 `동기화: MM/DD HH:mm` 표시에 반영합니다.

```json
{
  "updatedAt": "2026-11-29 09:36 KST",
  "tasks": [
    {
      "id": "t101",
      "title": "주간 4인 저녁 식사 예약 (후보 선택 대기)",
      "owner": "알림",
      "status": "대기",
      "due": "12/3",
      "progress": 60,
      "category": "일정"
    }
  ]
}
```

- `owner`: `피클` · `모아` · `알림` / `status`: `진행 중` · `대기` · `완료` / `progress`: 0~100
- 상단 **🔄 새로고침** 버튼을 누르면 최신 `tasks.json`을 다시 불러옵니다. 모바일 화면에서는 같은 시각이 오른쪽 업무 목록 머리에 표시됩니다.
- `tasks.json`을 못 불러오면(로컬 `file://`로 열었거나 오프라인) 기본 샘플 업무로 대체하고 상단에 `동기화: 샘플 모드`로 표시합니다.
- 동기화된 업무 목록은 읽기 전용입니다. 상태·진행률은 피클이 `tasks.json`을 갱신할 때 바뀌고, 웹앱 채팅은 데모 대화라 목록에 반영되지 않습니다.
- **이 저장소는 PUBLIC입니다.** 전화번호·이메일·금액·병원/학교/식당 실명·개인 실명은 넣지 말고, 본인만 알아볼 수 있는 요약 제목만 적습니다.

## 배포

GitHub Pages가 켜져 있습니다: **https://edu-data.github.io/secretary-office/**

- 게시 경로: `gh-pages` 브랜치 루트(`/`) — GitHub Pages가 이 브랜치를 보고 사이트를 빌드합니다.
- 원본·이력: `main` 브랜치. 내용은 두 브랜치가 같습니다.
- `index.html`·`tasks.json`을 고친 뒤에는 `main`과 `gh-pages` 두 브랜치에 모두 푸시해야 사이트에 반영됩니다.
  (`git push origin main && git push origin main:gh-pages`)
- `tasks.json`만 갱신할 때도 같은 두 브랜치에 푸시해야 웹앱에 보입니다. Pages 캐시 때문에 반영까지 수십 초 걸릴 수 있습니다.
- Pages 설정에서 게시 브랜치를 `main`으로 바꾸면(`Settings → Pages → Branch: main / (root) → Save`) 한 번의 푸시로 반영됩니다. 이 설정 변경은 저장소 관리 권한이 있는 사람이 직접 해야 합니다.
