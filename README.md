# 🏢 나의 비서실

피클 · 모아 · 알림이 근무하는 인터랙티브 비서실 웹앱입니다. 단일 `index.html` 파일로 만들어져 있고, 외부 라이브러리나 서버 없이 브라우저에서 바로 동작합니다. 화면에 보이는 업무·일정·이름은 모두 동작을 보여주기 위한 샘플 문구입니다.

**바로 열기 → https://edu-data.github.io/secretary-office/**

## 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 앱 본체 (HTML·CSS·JS 한 파일, 1,824줄) |
| `preview.png` | 전체 화면 미리보기 |
| `preview-chat.png` | 대화 장면 미리보기 |
| `preview-meeting.png` | 회의 장면 미리보기 |

## 특징

- 오픈형 사무실 · 다용도 회의실 · 셀프카페 · 사랑방 · 놀이공간으로 이루어진 사무실 평면도
- 방을 클릭하면 비서(피클·모아·알림)가 달려가고, 자리와 대사를 바꾸며 움직이는 연출
- 비서와 대화, 회의 소집, 첨부 서류 보관함(브라우저 저장소 사용)
- 스마트폰 화면에서도 열리도록 반응형 레이아웃

## 배포

GitHub Pages가 켜져 있습니다: **https://edu-data.github.io/secretary-office/**

- 게시 경로: `gh-pages` 브랜치 루트(`/`) — GitHub Pages가 이 브랜치를 보고 사이트를 빌드합니다.
- 원본·이력: `main` 브랜치. 내용은 두 브랜치가 같습니다.
- `index.html`을 고친 뒤에는 `main`과 `gh-pages` 두 브랜치에 모두 푸시해야 사이트에 반영됩니다.
  (`git push origin main && git push origin main:gh-pages`)
- Pages 설정에서 게시 브랜치를 `main`으로 바꾸면(`Settings → Pages → Branch: main / (root) → Save`) 한 번의 푸시로 반영됩니다. 이 설정 변경은 저장소 관리 권한이 있는 사람이 직접 해야 합니다.
