# foreverha13-hub.github.io — 생활 도구함 (무료 웹앱 통합 포털)

정윤수 님의 무료 웹앱 7종을 한곳에 모은 GitHub Pages 사용자 사이트 포털입니다.

- 라이브 주소: https://foreverha13-hub.github.io/
- 배포: GitHub Pages (`main` 브랜치 루트, 정적 파일만 사용·외부 API 없음)
- 네이버 서치어드바이저 소유확인: `index.html` `<head>` 최상단의
  `<meta name="naver-site-verification" content="d0a84755718ace58fb2a4a2a92ff39d72401d26b" />`
  (한 글자도 바꾸지 말 것)

## 파일

| 파일 | 설명 |
|---|---|
| `index.html` | 포털 메인 페이지 (인라인 CSS + JSON-LD `CollectionPage`, 외부 요청 없음) |
| `sitemap.xml` | 통합 사이트맵 — 포털 루트 1 + 웹앱 7 + 가이드 글 8 = 16개 URL (전부 HTTP 200 확인) |
| `robots.txt` | 전체 허용 + 통합 사이트맵 주소 |
| `og-image.png` | Open Graph / 트위터 공유 이미지 (1200×630) |

## 연결된 무료 웹앱 7종

| # | 이름 | URL | 가이드 |
|---|---|---|---|
| 1 | 연말정산·2027 실수령액 계산기 | https://foreverha13-hub.github.io/salary-tax-calc/ | 2편 (`guides/2026-yearend-tax-5.html`, `guides/2027-salary-netpay.html`) |
| 2 | 2027 전세대출·청약·DSR 진단기 | https://foreverha13-hub.github.io/housing-2027/ | 2편 (`guides/2027-jeonse-loan-changes.html`, `guides/2027-dsr-cheongyak-guide.html`) |
| 3 | 2027 출산·육아 지원금 계산기 | https://foreverha13-hub.github.io/baby-benefit-2027/ | 2편 (`guides/2027-jan-baby-benefit.html`, `guides/2027-birth-checklist.html`) |
| 4 | 2027 PSST 사업계획서 작성기 | https://foreverha13-hub.github.io/business-plan-psst/ | 2편 (`guides/2027-psst-3steps.html`, `guides/startup-bep-budget.html`) |
| 5 | 건강·제철 밥상 | https://foreverha13-hub.github.io/seasonal-table/ | — |
| 6 | 2027 정미년 신년운세·사주 | https://foreverha13-hub.github.io/fortune-2027/ | — |
| 7 | 포켓몬 카드 시세 도감 | https://foreverha13-hub.github.io/pokemon-card-price-Public-/ | — |

## 하단 안내 링크 (AI 머니노트, 유료 — 전부 HTTP 200 확인)

- 래피드: `mv6gS`, `R5A-t`, `Ig5kh`, `Qaato`, `BzIF7`, `7Svqd`
- 크몽: `935202`, `936313`, `938053`

## 고칠 때

1. 파일 수정 후 로컬 검증: `python3 tools/verify_portal.py`
2. 7개 웹앱 중 새 가이드가 추가되면 `sitemap.xml`에 절대경로(`https://foreverha13-hub.github.io/...`)로 추가하고 HTTP 200을 확인합니다.
3. `main`에 push하면 GitHub Pages가 자동 배포합니다(보통 1분 내 반영).
