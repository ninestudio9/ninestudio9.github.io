# 딱이거 — 제품 모음 페이지

유튜브 쇼츠 채널 **딱이거**의 영상 속 제품을 모아 둔 1페이지 사이트입니다. GitHub Pages로 공개됩니다:

https://ninestudio9.github.io/ddakigeo/

## 파일 구성

| 경로 | 설명 |
| --- | --- |
| `index.html` | 페이지 전체. 에피소드 1개 = `<section class="episode">` 블록 1개. |
| `assets/` | 에피소드 대표 컷 (`ep07-hero.webp` + `.jpg` 대체용). |
| `favicon.svg`, `robots.txt`, `sitemap.xml` | 부가 정적 파일. |

## 새 에피소드 추가 (EP08, EP09 …)

1. 새 에피소드 대표 컷을 `assets/ep08-hero.webp`, `assets/ep08-hero.jpg`로 저장합니다 (세로 9:16, 폭 750px 정도면 충분).
2. `index.html`에서 `<!-- 에피소드 블록 -->`부터 `<!-- 에피소드 블록 끝 (ep07) -->`까지 통째로 복사합니다.
3. 복사한 블록을 **맨 위(최신)**에 붙이고 `id="ep07"` → `id="ep08"`, eyebrow·제목·이미지 경로·제품 카드를 바꿉니다.
4. 제휴 링크는 `target="_blank" rel="nofollow sponsored noopener"`를 유지합니다.
   - 오늘의집: `https://ozip.me/...`
   - 쿠팡 파트너스: `https://link.coupang.com/a/...`
5. 상단·하단의 쿠팡 파트너스·오늘의집 고지 문구는 그대로 둡니다.

## 참고

- 순수 HTML/CSS이며 빌드 단계가 없습니다.
- `.nojekyll`로 GitHub Pages의 Jekyll 처리를 끕니다.
