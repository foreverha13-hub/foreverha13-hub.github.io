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

## 하단 안내 링크 (AI 머니노트, 유료 — 판매 중 상품만)

- 래피드 판매 중 15종: `mJ7xb`(설날 추리북 1호 · 설날 가족 추리·방탈출 PDF 게임북 「사건 파일 #01: 사라진 붉은 양 세뱃돈 봉투」 · 6,900원), `KQmiT`(12호 · 2027 새해 목표 가계부 자산관리 올인원 엑셀 키트 · 18,000원), `JbeM_`(15,000원), `7Svqd`(19,000원), `BzIF7`(17,000원), `GBCyq`(16,000원), `zVjfd`(18,000원), `mv6gS`(29,000원), `Ig5kh`(19,000원), `Qaato`(12,900원), `R5A-t`(24,000원), `sublb`(19,000원), `jHVGN`(16,000원), `Cjqg-`(6,900원), `D-Am_`(설날 봉투팩 2호 · 2027 설날 세뱃돈 봉투 도안 + 굿노트·다꾸 스티커 96종 올인원 팩 · 7,900원)
- 크몽 판매 중 12종: `984032`(맞춤 1호 · 엑셀·구글시트 자동화 제작 · 첫 주문 29,000원~), `983895`(2027 PSST 사업계획서 실전 가이드 엑셀 키트 · 29,000원), `996435`(2027 출산 지원금 실전 가이드 엑셀 키트 · 19,000원), `1006592`(2026 연말정산 2027 실수령액 엑셀 키트 · 19,000원), `998021`(2027 정미년 사주 오행 워크북 PDF 키트 · 13,000원), `1001218`(2027 전세대출 청약 DSR 실전 엑셀 키트 · 24,000원), `1011856`(4계절 건강 제철 밥상 식단 장보기 엑셀 키트 · 16,000원), `963440`(16,000원), `965259`(18,000원), `938053`(13,000원), `935202`(12,000원), `936313`(11,000원)
- 크몽·래피드 가격은 서로 다를 수 있습니다(크몽만 인하된 상품 있음: `935202`·`936313`·`938053`). 승인 전 상품 URL은 넣지 않습니다.

## 고칠 때

1. 파일 수정 후 로컬 검증: `python3 tools/verify_portal.py`
2. 7개 웹앱 중 새 가이드가 추가되면 `sitemap.xml`에 절대경로(`https://foreverha13-hub.github.io/...`)로 추가하고 HTTP 200을 확인합니다.
3. `main`에 push하면 GitHub Pages가 자동 배포합니다(보통 1분 내 반영).
