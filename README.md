# 통신문링크 (옛 이름 PDF 링크공유기, SafeShare)

> PDF를 링크 하나로 안전하게 공유합니다. 회원가입 없이 드래그앤드롭 한 번, 정해진 기간이 지나면 자동으로 사라집니다.

**[pdf-link-share.pages.dev](https://pdf-link-share.pages.dev/)**

## 무엇을 푸는가

교사나 공무원이 학부모와 민원인에게 PDF 자료를 보내야 할 때, 대부분 메신저로 파일을 그대로 보냅니다. 파일은 받는 사람의 기기에 영구히 남고, 어디까지 퍼졌는지 보낸 쪽이 알 수 없습니다.

통신문링크는 파일 대신 **만료되는 링크**를 보냅니다. 업로더가 1일, 7일, 30일, 90일 중에서 고르면 그 시점에 원본이 삭제됩니다. 다운로드를 막고 열람만 허용할 수도 있습니다.

## 받는 사람 쪽이 진짜 문제였습니다

열람자는 대부분 **카카오톡 인앱 브라우저**로 링크를 엽니다. 일반 브라우저를 가정하고 만들면 여기서 무너집니다.

- **iOS Safari의 PDF 핸들링** — 기본 뷰어로 넘어가면 상단 안내 문구와 다운로드 정책이 통째로 사라집니다. 그래서 브라우저 기본 동작에 맡기지 않고 `pdf.js`로 직접 그립니다.
- **인앱 브라우저의 클립보드 제약** — 링크 복사가 막히는 환경이 있어 대체 경로를 단계적으로 둡니다.
- **모바일 뷰어 성능** — 페이지가 많은 문서를 한 번에 렌더하면 저사양 기기에서 멈춥니다.

이런 제약과 대응을 저장소 안에 문서로 남겼습니다. [05-ISSUES-AND-SOLUTIONS.md](05-ISSUES-AND-SOLUTIONS.md)에 보안, 성능, UX, 법적 이슈를 항목별로 정리했습니다.

## 구조

```
업로드  →  R2에 원본 저장 + D1에 메타(만료일·다운로드 허용 여부) 기록
        →  nanoid로 추측하기 어려운 shareId 발급

열람    →  /api/doc/[shareId]  메타 조회, 만료 확인
        →  /api/file/[shareId] 원본 스트리밍 (R2 직접 접근은 막음)
        →  pdf.js로 브라우저에서 직접 렌더

정리    →  cleanup-worker가 주기적으로 만료분 삭제
```

- `src/app/api/upload` · `doc/[shareId]` · `file/[shareId]` · `cron/cleanup`
- `cleanup-worker/` — 만료 문서 정리를 담당하는 별도 Worker
- `migrations/0001_initial.sql` — D1 스키마

## 기술 스택

| 영역 | 사용 |
|---|---|
| Framework | Next.js 15 (App Router) · React 18 · TypeScript |
| PDF | pdfjs-dist |
| Styling | Tailwind CSS |
| Infra | Cloudflare Pages · Workers · R2 · D1 |
| 기타 | nanoid(shareId) · qrcode |

## 저장소 안의 설계 문서

기능을 만들기 전에 적어둔 것들입니다.

| 문서 | 내용 |
|---|---|
| [01-PROJECT-OVERVIEW.md](01-PROJECT-OVERVIEW.md) | 대상 사용자, 핵심 플로우, 기술 선택 이유 |
| [02-ARCHITECTURE.md](02-ARCHITECTURE.md) | 구조 |
| [03-UI-DESIGN.md](03-UI-DESIGN.md) | 화면 설계 |
| [05-ISSUES-AND-SOLUTIONS.md](05-ISSUES-AND-SOLUTIONS.md) | 보안·성능·UX·법적 이슈와 대응 |

## 실행

```bash
npm install
npm run dev

npm run preview   # Cloudflare Pages 로컬 미리보기
npm run deploy    # 배포
```
