# 전나도 프리미엄 솥뚜껑구이 건대점 — 정적 웹사이트

이 폴더(`websites/jeonnado/`)를 통째로 웹 호스팅에 올리면 그대로 서비스됩니다.
빌드 도구 없이 `index.html`과 `assets/`만 있으면 됩니다.

## 파일 구성

| 파일 | 설명 |
|---|---|
| `index.html` | 페이지 본문, SEO 메타(description·Open Graph·Twitter Card), JSON-LD `Restaurant` 구조화 데이터 |
| `assets/style.css` | 스타일 — 풀스크린 영상 히어로·풀블리드 사진·헤어라인 중심의 묵직한 에디토리얼 레이아웃 (모바일·PC 반응형) |
| `assets/promo.mp4`, `assets/promo-poster.jpg` | 히어로 풀스크린 배경 영상(무음 자동재생 루프)과 포스터 |
| `assets/reel-20261218.mp4`, `assets/reel-20261218-poster.jpg` | 05 전나도와 고객 섹션 01편 — 연말 단체 회식 릴스(9:16 세로, 18초)와 포스터 |
| `assets/reel-20261219-birthday.mp4`, `-poster.jpg` | 05 전나도와 고객 섹션 02편 — 생일파티 릴스(9:16 세로, 19초)와 포스터 |
| `assets/reel-20261219-wedding.mp4`, `-poster.jpg` | 05 전나도와 고객 섹션 03편 — 청첩장모임 릴스(9:16 세로, 16.6초)와 포스터 |
| `assets/reel-20261225-christmas.mp4`, `-poster.jpg` | 05 전나도와 고객 섹션 04편 — 크리스마스 릴스(9:16 세로, 14초)와 포스터 |
| `assets/hero-sokttukkeong.jpg` | 05 메뉴 섹션의 시그니처 한 상 풀샷 (2026-12-18 사장님 제공) |
| `assets/story-grilling.jpg`, `story-meat-cuts.jpg`, `story-highball.jpg`, `story-table.jpg` | 01 솥뚜껑 한 판 풀블리드 사진과 두 번째 인사 배경 사진 |
| `assets/plates-*.jpg` | 한 상을 채우는 것들 시그니처 컷 (밑반찬·된장짜글이·한 상·전통주) |
| `assets/jeolla-map.jpg`, `specialty-gosari.jpg`, `specialty-minari.jpg` | 전라도 특산물 지도 포스터와 장수 고사리·나주 미나리 카드 |
| `assets/space-*.jpg` | 매장 내외부 사진 4장 (한옥 외관·간판·홀·로고 벽면) |
| `assets/poster-somtam.jpg` | 훈이님이 주신 『小貪大失(소탐대실)』 철학 포스터 |
| `assets/logo-light.png`, `logo-gold.png`, `logo-dark.png` | 포스터 오른쪽 아래 전나도 정식 로고를 크롭·투명 처리한 파일 |
| `assets/og-image.jpg` | 공유 미리보기 이미지 1200×630 |
| `assets/favicon.svg`, `favicon.png`, `apple-touch-icon.png` | 사이트 아이콘 (로고 육각형 마크) |
| `robots.txt`, `sitemap.xml` | 검색엔진용 |

## 올리기

### GitHub Pages
1. 새 저장소를 만들고 이 폴더의 내용물(`index.html`, `assets/`, `robots.txt`, `sitemap.xml`)을 저장소 루트에 올립니다.
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch** → `main` / `(root)` 선택 후 저장.
3. 잠시 뒤 `https://<계정>.github.io/<저장소>/`에서 열립니다.
4. 자체 도메인(`junnado.com` 등)을 붙이려면 Settings → Pages → Custom domain에 도메인을 입력하고, 도메인 DNS를 GitHub Pages에 맞게 설정합니다.

### Vercel / Netlify
- **Vercel**: 이 폴더에서 `vercel` CLI로 배포하거나, 대시보드에서 폴더를 끌어다 놓습니다.
- **Netlify**: app.netlify.com → Add new site → Deploy manually → 이 폴더를 끌어다 놓습니다.
- 두 서비스 모두 Custom domain 메뉴에서 도메인을 연결합니다.

### 일반 웹 호스팅 (카페24·가비아 등)
- FTP로 이 폴더의 내용물을 `public_html`(또는 www) 루트에 그대로 올립니다.

## 도메인을 바꾸면 함께 바꿀 곳
`index.html` 안의 `https://junnado.com/` — `canonical`, `og:url`, `og:image`, `twitter:image`, JSON-LD의 `@id`·`url`·`hasMenu`·`image` / `sitemap.xml`의 `<loc>` / `robots.txt`의 `Sitemap` 주소.

## 자주 고치는 곳
- **메뉴·가격**: `index.html` → `<section class="menu" id="menu">` 안의 `.dish` 항목
- **영업시간·전화**: `index.html`의 `.info`, `.visit__actions`, 푸터, JSON-LD `openingHoursSpecification`·`telephone`
- **사진·영상**: `assets/` 안의 같은 파일명으로 교체 (히어로 영상은 `promo.mp4`·`promo-poster.jpg`, 스토리는 `story-*.jpg`, 갤러리는 `plates-*.jpg`, 메뉴 시그니처 컷은 `hero-sokttukkeong.jpg`, 특산물은 `jeolla-map.jpg`·`specialty-*.jpg`, 매장은 `space-*.jpg`)
- **지도**: `.map-card iframe`의 구글 지도 embed 주소 (매장 좌표 `37.5423895, 127.0709291`)
- **전나도와 고객(릴스 아카이브)**: `index.html`의 `<section class="guests" id="customers">` 안 `.reels` 에 `<article class="reel" id="reel-날짜">` 를 하나씩 추가하고(영상·포스터는 `assets/reel-YYYYMMDD.mp4`·`-poster.jpg`), `.reels__index` 목록과 `.guests__archive-title small` 의 편수(`01편`)를 함께 고칩니다. 영상은 9:16 세로·faststart(moov 앞)로 넣어 주세요.

## 브랜드 문구 (훈이님 제공)
- `오메 반갑소잉` — 히어로 인사
- `솔찬히 잡수시고 째깐만 남기쇼잉` — 솥뚜껑 한 판 스토리 마무리 인사
- `小貪大失(소탐대실)` — “우리에게 작은 것은 곧 욕심이며 큰 것은 바로 당신입니다.”
- `전나도 삼유(3有)` — 18시 이전 군산 소고기무국 무료 · 소주·맥주 1,700원 · 3층 전나주막 대관

## 참고
- 지도 iframe은 구글 지도 embed(API 키 없이 동작)이며, 옆의 버튼(구글 지도·네이버 지도·카카오맵)은 각 지도 앱/웹으로 연결됩니다.
- 전화 버튼은 `tel:02-497-1005`로 연결됩니다.
- 메뉴·가격은 네이버 플레이스 메뉴판(2026.10.08 업데이트) 기준이며, 페이지 하단에도 그렇게 적어 두었습니다. 가격이 바뀌면 함께 고쳐 주세요.
- 웹폰트(Do Hyeon, Hahmlet, Pretendard)는 온라인 글꼴 서비스에서 불러오며, 불러오지 못해도 시스템 글꼴로 읽힙니다.
